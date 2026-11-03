# Week 9 Lab: Data Observability and Backup

## What you'll be able to do after this lab

- Explain the difference between watching a system and watching its data, and define RPO and RTO
- Add a database exporter to your cluster through the pipeline, and read database metrics in Prometheus
- Read the plan behind a deploy that your script stopped, and approve it on purpose
- Back up a PostgreSQL database on a schedule, and check that every backup can be read
- Keep a copy of a backup somewhere that survives the VM
- Wipe your database on purpose, restore it, and time the recovery
- Explain what your backups would not protect you from

Week 8 ended on a gap. Your loop checks every change, and a destroyed database volume would still be gone for good. Prometheus has watched your cluster since Week 6, and it counts pods, memory and CPU. It has no idea whether your tickets exist. This week you add the missing half, which is seeing the data itself, and then you protect that data and practice getting it back.

Everything runs on your VM. The only new software is a small exporter container. The backup tools are `pg_dump` and `pg_restore`, which are already inside your Postgres container.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Data observability** | Being able to tell from the outside whether your data is there, how big it is, and whether it looks the way you expect. |
| **Exporter** | A small program that makes a system's numbers readable by Prometheus. You met `node-exporter` in Week 6. This week's reads from Postgres. |
| **Backup** | A copy of your data kept so you can get it back after it is lost or damaged. |
| **Logical backup** | A file of the database's contents, tables and rows, made by `pg_dump` and read back by `pg_restore`. |
| **Restore** | Loading a backup back into the database. |
| **RPO (recovery point objective)** | How much recent data you can afford to lose, measured in time. How often you back up sets the best you can do. |
| **RTO (recovery time objective)** | How long you can afford to be without the data, measured from the moment it is lost until it is back. |
| **Retention** | How many backups you keep, and for how long. |
| **Failure domain** | A group of things that fail together. A backup in the same failure domain as the original is lost with it. |
| **Drill** | Practicing a recovery on purpose, before you need it. |

---

## Before You Begin

Pick up where Week 8 left off. SSH or reconnect through VS Code, then confirm the stack and the delivery loop are running:

```
kubectl get pods
kubectl get pods --namespace monitoring
tail -n 3 ~/deploy.log
```

`web` and `db` should be `Running`, and so should the three Prometheus pods. The last lines of the log should say `up to date`. If you see `BLOCKED`, `SKIPPED` or `FAILED` lines, fix those using Week 8 first.

If they are not running, then most likely your Kubernetes pods are running into issues such as disk pressure or memory pressure. This just means that your pods either lack the disk space they need from your VM or memory/RAM.

This lab adds container images and backup files, and a VM with a nearly full disk stops running pods. Check yours:

```
df -h /
```

Look at the `Use%` column. Under 80% is fine. Over 80%, stop and read **If Your VM Runs Out of Disk Space** near the end of this page before you go on.


After verifying your resources and the status of your pods, start from a clean repository:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
```

`git status` should end with `nothing to commit, working tree clean`.

You need some data to protect. If your app has fewer than three tickets, start the port-forward from Week 5 in a terminal of its own (`tofu output -raw port_forward_command` in `week-5/` prints it), open `http://localhost:8080`, add a few tickets, and stop the port-forward with `Ctrl+C`.

Create a new Google Doc for Week 9, same as previous weeks.

> **Discussion Q1:** If your VM were deleted right now, which parts of your project could you rebuild from your repository, and which could you not? Be specific about the data.

---

## Part 1: Two Ideas, One Database

**Data observability** asks questions about the data itself. Is the database up? How big is it? How many rows does each table have? Would you notice if a table vanished? Week 6's Prometheus watches containers and the VM, and it can only answer these questions for the database if something translates Postgres's internal numbers into metrics. That translator is an exporter.

**Backup** answers a different question: if the data is gone, can you get it back? Two numbers describe how well:

- **RPO** is how much recent data you can lose. If you back up every five minutes, the worst case is about five minutes of data.
- **RTO** is how long recovery takes. It starts when the data is lost, and it includes the time it takes someone to notice.

There are two ways to back up a database. One is to copy the files on its volume. That is risky on a running database, because the files change while you copy them and the copy may not open. The other is a **logical backup**: ask Postgres for a consistent snapshot of its contents and save it as a file. That is what `pg_dump` does, while your app keeps running, and it is what you will use.

Here is the week in one table:

| Question | What answers it | Where you build it |
| --- | --- | --- |
| Is the database up, how big is it, how many rows? | Exporter metrics in Prometheus | Part 5 |
| Could I get the data back? | `backup.sh` and `restore.sh` | Part 3 |
| Would the data survive losing the VM? | A copy kept off the VM | Part 4 |
| Does the backup actually work? | A drill | Part 6 |

> **Discussion Q2:** Prometheus has told you whether your pods are running since Week 6. Why is a running database pod not the same as having your data? Give one example of a situation where the pod is healthy and the data is not.

---

## Part 2: Look at Your Data

You cannot protect what you have not measured. Your data lives in one Postgres database inside the `db` pod, on the volume from Week 5. This week's scripts need a way to talk to it, so start with a small helper, the way Week 6 started with `pq.sh`. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b observe-and-backup
mkdir -p week-9
cat > week-9/sql.sh << 'EOF'
#!/usr/bin/env bash
# Run SQL in the database pod. With no argument, print the row count of every table.
# Usage: ./week-9/sql.sh                    (row counts)
#        ./week-9/sql.sh 'SELECT version()' (any one statement)

set -eu

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

if [ "$#" -gt 1 ]; then
  echo "Usage: $0 ['SQL statement']" >&2
  exit 2
fi

psql_in_pod() {
  kubectl exec -i deploy/db -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 "$@"' sh "$@"
}

if [ "$#" -eq 1 ]; then
  printf '%s\n' "$1" | psql_in_pod
  exit 0
fi

# No argument: ask Postgres for the table names, then count the rows in each one.
counts="$(printf '%s\n' \
  "SELECT format('SELECT %L || '': '' || count(*) FROM %I.%I', relname, schemaname, relname) FROM pg_stat_user_tables ORDER BY relname \\gexec" \
  | psql_in_pod -tA)"

if [ -z "$counts" ]; then
  echo "(no tables)"
else
  echo "$counts"
fi
EOF
chmod +x week-9/sql.sh
bash -n week-9/sql.sh
```

`bash -n` prints nothing when the syntax is fine. What the script does:

- It runs `psql` inside the `db` pod with `kubectl exec`. The pod already has `POSTGRES_USER` and `POSTGRES_DB` set, from the ConfigMap in Week 5, so the script never needs your password.
- With one argument, it runs that SQL and prints the result. With no argument, it asks Postgres for the name of every table, and counts the rows in each one.

Now look at your data:

```
./week-9/sql.sh
./week-9/sql.sh '\dt'
./week-9/sql.sh 'SELECT pg_size_pretty(pg_database_size(current_database())) AS size'
```

You should see the name of your app's table and how many rows it has, such as `tickets: 3`, then the list of tables with their owner, then the size of the database. Write the table name, the row count and the size in your Google Doc. This is your baseline.

> **⚠️ If the first command prints `(no tables)`,** the app has not created its table yet. Open the app once, as in Before You Begin, and run it again. If the row count is `0`, add a few tickets first.

**Take a screenshot of the output of all three commands, and add it to your Google Doc.**

> **Discussion Q3:** Your data lives on a volume on this VM. Name three different things that could destroy it. For each one, say whether a backup stored in `~/backups` on the same VM would survive.

---

## Part 3: Back It Up

This part adds a backup script, a restore script, and a schedule. From your repo root:

```
cd ~/inet4031-<your-username>
cat > week-9/backup.sh << 'EOF'
#!/usr/bin/env bash
# Back up the database to ~/backups, check the file, and keep only the newest few.
# Safe to run by hand or from cron. Usage: ./week-9/backup.sh

set -eu

# Same PATH and settings whether you run it by hand or cron runs it.
export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"
umask 077

BACKUPS="$HOME/backups"
KEEP=12

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $*"; }
trap 'log "FAILED. Nothing was kept, and the next run tries again."' ERR

# Take turns: only one backup at a time.
exec 9>"$HOME/.backup.lock"
if ! flock -n 9; then
  log "another backup is running, skipping"
  exit 0
fi

# A VM that was just booted may not have its cluster or database up yet.
if ! kubectl get nodes >/dev/null 2>&1; then
  log "WAITING: the cluster is not answering yet (is k3s running?)"
  exit 0
fi
if ! kubectl wait --for=condition=Ready pod -l app=db --timeout=30s >/dev/null 2>&1; then
  log "WAITING: the database pod is not ready yet"
  exit 0
fi

mkdir -p "$BACKUPS"
FILE="$BACKUPS/db-$(date +%Y%m%d-%H%M%S).dump"
PARTIAL="$FILE.partial"
trap 'rm -f "$PARTIAL"' EXIT

# Dump to a temporary name first, so a half-written file never looks like a backup.
kubectl exec deploy/db -- sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --format=custom' > "$PARTIAL"

# Check it before keeping it. A file you cannot read is not a backup, and a dump
# of an empty database must not replace the good ones.
listing="$(kubectl exec -i deploy/db -- pg_restore --list < "$PARTIAL")"
tables="$(printf '%s\n' "$listing" | grep -c ' TABLE DATA ' || true)"
if [ "$tables" -eq 0 ]; then
  log "SKIPPED: the database has no tables, so the existing backups are kept as they are"
  exit 1
fi

mv "$PARTIAL" "$FILE"

# Keep the newest $KEEP backups and delete the rest.
ls -1t "$BACKUPS"/db-*.dump | tail -n +$((KEEP + 1)) | xargs -r rm --

log "backed up ${FILE##*/} ($(du -h "$FILE" | cut -f1), $tables table(s)), keeping the newest $KEEP"
EOF
chmod +x week-9/backup.sh
bash -n week-9/backup.sh
```

```
cat > week-9/restore.sh << 'EOF'
#!/usr/bin/env bash
# Restore the database from a backup file.
# Usage: ./week-9/restore.sh [backup-file]
# With no file, it uses the newest backup in ~/backups.

set -eu

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

FILE="${1:-}"
if [ -z "$FILE" ]; then
  FILE="$(ls -1t "$HOME"/backups/db-*.dump 2>/dev/null | head -n 1 || true)"
fi
if [ -z "$FILE" ] || [ ! -s "$FILE" ]; then
  echo "No backup file found. Pass one as an argument: ./week-9/restore.sh ~/backups/<file>" >&2
  exit 1
fi

echo "Restoring from $FILE"
kubectl exec -i deploy/db -- sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists --no-owner --exit-on-error' < "$FILE"

echo "Restore finished. Rows now:"
"$(dirname "$0")/sql.sh"
EOF
chmod +x week-9/restore.sh
bash -n week-9/restore.sh
```

What `backup.sh` does:

- **`set -eu`, the `export` lines and the lock** do the same jobs as in `deploy.sh`: stop on the first error, run the same way by hand and from cron, and take turns so two backups never overlap. `umask 077` makes every file it creates private to you, as in Week 8.
- **The two `WAITING` checks** handle a VM that just booted, when cron may run before k3s or the database pod is ready. They exit quietly and the next run tries again.
- **`pg_dump --format=custom`** runs inside the `db` pod and streams a compressed snapshot to a file on the VM. The app keeps running while it works.
- **The file is written under a temporary name first,** and renamed only after it passes a check, so a half-written file never looks like a backup.
- **`pg_restore --list` is the check.** It reads the dump back and lists what is inside. A file you cannot read is not a backup. If the list has no tables, the script stops with `SKIPPED` and leaves the existing backups alone, so a dump of an empty database can never replace good ones.
- **The last lines keep the newest 12 backups** and delete the rest. That is the retention policy.

`restore.sh` runs `pg_restore --clean --if-exists` inside the pod. `--clean` drops each table in the backup before it recreates it from the file, so it works whether the table is missing, empty or full. With no argument it uses the newest backup. You will use it in Part 6.

### Step 1: Run it once by hand

```
./week-9/backup.sh
ls -l ~/backups
```

The script should print a line like `backed up db-20261110-014502.dump (8.0K, 1 table(s)), keeping the newest 12`. The folder should list one file, and its permissions should start with `-rw-------`, readable by you alone.

### Step 2: Put it on a schedule

Cron runs it for you, the same way it runs your deploy. This adds one line to your crontab. Run it **once**, because running it twice adds a second line:

```
cd ~/inet4031-<your-username>
( crontab -l 2>/dev/null; echo "*/5 * * * * $PWD/week-9/backup.sh >> $HOME/backup.log 2>&1" ) | crontab -
crontab -l
```

You should now see two lines, the deploy from Week 7 and the new backup. A five-minute schedule is only for the lab, so you can watch it work. A real database would back up hourly or daily, depending on its RPO. Wait for the next five-minute mark on the clock, then run:

```
tail -n 3 ~/backup.log
ls -l ~/backups
```

You should see at least two backups, your manual one and one made by cron.

**Take a screenshot of the output of `crontab -l`, `tail -n 3 ~/backup.log` and `ls -l ~/backups`, and add it to your Google Doc.**

> **⚠️ If the log stays empty after six minutes,** run `crontab -l` and check that the line is there, then `systemctl is-active cron`. If `crontab -l` shows the backup line twice, run `crontab -e` and delete one of them.

> **Discussion Q4:** The schedule runs every five minutes, but your VM is often off. What is the most recent data you could lose while the VM is running? What happens to your RPO over a weekend when the VM is shut down?

---

## Part 4: Get a Copy Off the VM

Every backup so far sits on the same disk as the database, so it shares its fate. Q3 was about exactly this. A backup is only as safe as the place it lives, and the place has to survive whatever destroys the original. Your VM will not run forever, so a copy has to live somewhere else.

You already have a way to reach the VM: the SSH port you forward from your own computer. The simplest safe copy is to pull a backup to your own computer. As in Week 7, nothing needs to connect in to anything new, and the VM never has to reach out.

First find the newest backup's name, on the VM:

```
ls -1t ~/backups | head -n 1
sha256sum ~/backups/$(ls -1t ~/backups | head -n 1)
```

Copy the file name, and note the long hash. Then, in a terminal **on your own computer, not on the VM**, from a folder that is **not** inside a Git repository:

```
scp -P 2222 <your-username>@127.0.0.1:backups/<backup-file> .
```

Replace `<backup-file>` with the name you copied. It asks for your VM password, as in Week 3. VS Code can do the same thing: in the Explorer, find your `backups` folder, right-click the file, and choose Download.

Check that the copy is identical, by hashing it on your own computer and comparing it with the hash from the VM:

```
shasum -a 256 <backup-file>
```

On Windows PowerShell, use `Get-FileHash <backup-file> -Algorithm SHA256` instead. The two hashes should match exactly.

**Take a screenshot showing the hash from the VM and the hash from your own computer, and add it to your Google Doc.**

> **⚠️ Never put a backup in your repository.** A dump holds your data in plain form, and your repository is public. Keep the copy somewhere private, and do not run `git add` on it.

This copy is manual, and it is only as fresh as the last time you made it. Automating it is what real teams do, and it brings new questions about where the copy goes and who holds the credentials.

> **Discussion Q5:** Your computer pulled this backup, and the VM never pushed it anywhere. Name one advantage and one drawback of that, compared with a script on the VM that uploads each backup to a cloud bucket.

---

## Part 5: Watch the Data

Now the other half. Prometheus needs something that can read from Postgres. You will run the Postgres exporter as a third Deployment, and add it the way every change is added: through a pull request, the gate, and the deploy.

### Step 1: Back up before you change anything

You are about to change infrastructure, and one of the changes is a deletion. Take a backup first, as a habit:

```
cd ~/inet4031-<your-username>
./week-9/backup.sh
```

### Step 2: Write the exporter

From your repo root:

```
cat > week-5/exporter.tf << 'EOF'
# A small program that reads numbers from Postgres and publishes them for Prometheus.
resource "kubernetes_deployment_v1" "db_exporter" {
  metadata {
    name   = "db-exporter"
    labels = { app = "db-exporter" }
  }

  spec {
    replicas = 1

    selector {
      match_labels = { app = "db-exporter" }
    }

    template {
      metadata {
        labels = { app = "db-exporter" }
      }

      spec {
        security_context {
          run_as_non_root = true
          run_as_user     = "65534"
          run_as_group    = "65534"
        }

        container {
          name  = "db-exporter"
          image = "quay.io/prometheuscommunity/postgres-exporter:v0.20.1"

          port {
            container_port = 9187
          }

          security_context {
            allow_privilege_escalation = false

            capabilities {
              drop = ["ALL"]
            }
          }

          resources {
            requests = {
              cpu    = "10m"
              memory = "32Mi"
            }
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }

          # The exporter builds its connection from these. $(POSTGRES_DB) is filled in by
          # Kubernetes from the variable defined just above it.
          env {
            name = "POSTGRES_DB"

            value_from {
              config_map_key_ref {
                name = kubernetes_config_map_v1.app_config.metadata[0].name
                key  = "POSTGRES_DB"
              }
            }
          }

          env {
            name  = "DATA_SOURCE_URI"
            value = "db:5432/$(POSTGRES_DB)?sslmode=disable"
          }

          env {
            name = "DATA_SOURCE_USER"

            value_from {
              config_map_key_ref {
                name = kubernetes_config_map_v1.app_config.metadata[0].name
                key  = "POSTGRES_USER"
              }
            }
          }

          env {
            name = "DATA_SOURCE_PASS"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "POSTGRES_PASSWORD"
              }
            }
          }

          readiness_probe {
            http_get {
              path = "/"
              port = "9187"
            }

            initial_delay_seconds = 5
            period_seconds        = 10
            timeout_seconds       = 5
          }
        }
      }
    }
  }

  depends_on = [kubernetes_deployment_v1.db]
}

# The two annotations tell the Prometheus from Week 6 to scrape this Service.
resource "kubernetes_service_v1" "db_exporter" {
  metadata {
    name = "db-exporter"

    annotations = {
      "prometheus.io/scrape" = "true"
      "prometheus.io/port"   = "9187"
    }
  }

  spec {
    selector = { app = "db-exporter" }

    port {
      port        = 9187
      target_port = 9187
    }
  }
}
EOF
```

What it does:

- **The image** is the exporter's official one. It runs as the user `nobody`, listens on port 9187, and publishes its metrics at `/metrics`. Pinning an exact version follows the Week 8 habit.
- **The `env` lines** tell it how to connect to Postgres. The user comes from your ConfigMap and the password from your Secret, the same ones the web app uses. `$(POSTGRES_DB)` is filled in by Kubernetes from the variable defined just above it.
- **The security context and the `resources` block** follow Week 8. Your gate's scan requires CPU and memory requests and limits, so the exporter cannot be added without them. That is your own guardrail doing its job.
- **The two annotations on the Service** are what the Prometheus from Week 6 looks for. It scrapes every Service with `prometheus.io/scrape` set to `true`, on the port in `prometheus.io/port`. You do not change Prometheus at all.

### Step 3: Let the exporter reach the database

Week 8's NetworkPolicy lets only `web` pods connect to the database, which is exactly what stops the exporter. The policy has to change. Replace `week-5/network.tf`:

```
cat > week-5/network.tf << 'EOF'
# Only the web pods and the database exporter may open connections to the database pods.
resource "kubernetes_network_policy_v1" "db_clients" {
  metadata {
    name = "db-clients"
  }

  spec {
    pod_selector {
      match_labels = { app = "db" }
    }

    policy_types = ["Ingress"]

    ingress {
      from {
        pod_selector {
          match_labels = { app = "web" }
        }
      }

      from {
        pod_selector {
          match_labels = { app = "db-exporter" }
        }
      }

      ports {
        port     = "5432"
        protocol = "TCP"
      }
    }
  }
}
EOF
```

The policy now allows both `web` and `db-exporter`. It also has a new name and a new resource label, because `db-from-web-only` would be a lie. A new name means OpenTofu has to **delete** the old policy and create the new one, which is a deletion, and your deploy script from Week 8 will stop at it. That is the point. You will read the plan, and approve it yourself.

### Step 4: Read the plan before you ship it

```
cd week-5
tofu fmt -check
tofu validate
tofu plan -no-color | grep -E 'will be destroyed|must be replaced|Plan:'
cd ..
```

`tofu fmt -check` and `tofu validate` should print nothing and then `Success!`. The last command should print exactly one `will be destroyed` line, which names the old policy, and a summary:

```
  # kubernetes_network_policy_v1.db_from_web_only will be destroyed
Plan: 3 to add, 0 to change, 1 to destroy.
```

> **⚠️ If the destroyed line names anything else,** especially `db_data` or a Deployment, stop and tell your TA/professor. Do not go on.

### Step 5: Ship it

Everything from this week so far goes into one pull request: the exporter, the policy, and the three scripts. From your repo root:

```
git add week-5/exporter.tf week-5/network.tf week-9/sql.sh week-9/backup.sh week-9/restore.sh
git status
```

`git status` should list exactly five files under `Changes to be committed`. Then:

```
git commit -m "feat: add database exporter and backup scripts"
git push origin observe-and-backup
gh pr create --fill
gh pr checks observe-and-backup --watch
```

All the checks should pass, including `security scan`. When they do, merge it, confirm it merged, and watch the deploy:

```
gh pr merge observe-and-backup --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
```

The last command should print `observe-and-backup MERGED`. If it does not, the merge did not happen. Run `gh pr checks observe-and-backup` and merge again. Then:

```
tail -f ~/deploy.log
```

You should see `the gate passed`, the whole plan, and then `BLOCKED: this plan would delete or replace 1 resource(s)`. Press `Ctrl+C`.

### Step 6: Approve it

Your deploy waited for a person, and the person is you. You read the plan in Step 4. Check it once more, and approve it by running the apply yourself:

```
cd week-5
tofu plan -no-color | grep -E 'will be destroyed|must be replaced|Plan:'
tofu apply
cd ..
```

The `grep` should print the same two lines as before. If it does, type `yes` at the prompt. OpenTofu creates the exporter, its Service and the new policy, and deletes the old policy. Then watch the deploy script carry on by itself:

```
tail -f ~/deploy.log
```

Within a couple of minutes you should see a plan that says `No changes`, then `deployed`. Press `Ctrl+C`.

**Take a screenshot of the `BLOCKED` line from the log and the plan lines from Step 6, and add it to your Google Doc.**

### Step 7: Read your database in Prometheus

```
kubectl get pods
```

You should see `db-exporter` `Running` and `1/1`. Now open the path to Prometheus from Week 6, in a **terminal of its own**:

```
kubectl port-forward --namespace monitoring service/prometheus-server 9090:80
```

In another terminal, from your repo root, ask three questions. Prometheus scrapes once a minute and has to discover the new Service first, so the first answers can take a minute or two:

```
./week-6/pq.sh 'pg_up'
./week-6/pq.sh 'pg_database_size_bytes{datname!~"template.*"} / 1024 / 1024'
./week-6/pq.sh 'sum by (relname) (pg_stat_user_tables_n_live_tup)'
```

You should see `pg_up` equal to `1`, then the size in MiB of your app's database (and of the `postgres` database), then your table's name with its row count. Compare that count with `./week-9/sql.sh`. The metric is Postgres's own running estimate, so it can differ slightly from an exact count.

**Take a screenshot of the output of all three queries, and add it to your Google Doc.**

> **⚠️ If `pg_up` says `(no results)` after three minutes,** the exporter pod is not ready or Prometheus has not found it yet. Check `kubectl get pods`.
>
> **If `pg_up` says `0`,** the exporter cannot reach the database. Run `kubectl logs deploy/db-exporter --tail=5` and read the error, then `kubectl get networkpolicy`. It should list `db-clients`. If it still lists `db-from-web-only`, Step 6 did not finish.

> **Discussion Q6:** Your deploy stopped and waited for you. What did you check before you typed `yes`? What would you have done differently if the destroyed line had named `db_data`?

> **Discussion Q7:** `pg_up` is `1` whenever the exporter can reach Postgres. Describe one way your data could be gone or wrong while `pg_up` stays `1`, and say which metric you used above might notice. Then say how you would make Prometheus tell you the newest backup is too old. Week 6 turned the pushgateway off, so think about what that is for.

---

## Part 6: Break It and Restore It

A backup you have never restored is a hope. This part wipes your data on purpose and gets it back, and times how long that takes. **Run everything in this part in one terminal window,** because the timer and your measurements live in shell variables.

### Step 1: Pick the backup and write down what you have

```
cd ~/inet4031-<your-username>
./week-9/sql.sh
BEFORE="$(ls -1t ~/backups/db-*.dump | head -n 1)"
ROWS_BEFORE="$(./week-9/sql.sh | tr '\n' ' ')"
BACKUP_AGE=$(( $(date +%s) - $(stat -c %Y "$BEFORE") ))
echo "backup:      $BEFORE"
echo "rows before: $ROWS_BEFORE"
echo "backup age:  $BACKUP_AGE seconds"
```

The row counts should not be `(no tables)` or all zeros. If they are, add tickets and start this step again. `BACKUP_AGE` is how much data you would lose if the data vanished right now, which is your RPO at this moment. Do not add tickets during the drill.

### Step 2: The disaster

Start the timer and delete every table in your app's database. The pod and the volume stay fine. Only the data goes:

```
START=$(date +%s)
./week-9/sql.sh 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'
./week-9/sql.sh
```

The second command should print `(no tables)`.

### Step 3: Did your monitoring notice?

In real life, finding out is part of the outage, so leave the timer running. Wait about a minute, until Prometheus has scraped again, then ask:

```
./week-6/pq.sh 'sum by (relname) (pg_stat_user_tables_n_live_tup)'
./week-6/pq.sh 'pg_up'
```

The first should say `(no results)`, because your table no longer exists, while `pg_up` is still `1`. The database is up and the data is gone. If the first still shows your table, wait another half minute and ask again.

### Step 4: Restore

```
./week-9/restore.sh "$BEFORE"
```

The script prints the file it is restoring from, and ends with `Restore finished. Rows now:` and your row counts.

### Step 5: Stop the timer and compare

```
RTO=$(( $(date +%s) - START ))
echo "recovery took $RTO seconds"
./week-9/sql.sh
echo "rows before: $ROWS_BEFORE"
```

The row counts should match what you wrote down. Look at your backup log too, because cron may have run while your data was gone:

```
tail -n 5 ~/backup.log
```

If it ran during the outage, you will see `SKIPPED: the database has no tables, so the existing backups are kept as they are`. That is the check in `backup.sh` protecting your good backups from your empty database.

**Take a screenshot of the terminal showing `(no tables)`, the restore, and the recovery time, and add it to your Google Doc.**

> **⚠️ If you opened a new terminal and the variables are empty,** type the numbers by hand from what you wrote down. `BEFORE` is the path of a file in `~/backups`.

> **Discussion Q8:** Suppose your app had recreated its table, empty, before your next backup ran. Cron would then have made a valid backup of an empty table. Which backup would you restore from, and what does that tell you about how many backups to keep?

> **Discussion Q9:** You measured a backup age (your RPO at that moment) and a recovery time (your RTO). Compare them with the targets in Part 7, five minutes and ten minutes. Which was closer, and what is the one change that would improve each?

### Security checkpoint

**Covered:**

- Backups are written by a script that makes private files, and a dump has to be readable and contain tables before it replaces anything
- A backup of an empty database cannot overwrite the good ones
- The exporter runs as an ordinary user, with limits, and only it and `web` can connect to the database
- The exporter reuses your existing ConfigMap and Secret, so no new password was created
- A copy of one backup lives on your own computer, so it survives the VM
- The one deletion this week was stopped by your deploy script and approved by you after reading the plan

**Not covered, worth knowing about:** the backups are not encrypted, so anyone who can read your account on the VM, or your own computer, can read your data. The copy off the VM is manual, and only as fresh as the last time you made it. Everything else, including the backups and the cron line, lives on the VM. The exporter connects as the database superuser, and a read-only account made just for monitoring would be safer. Nothing tells you when `pg_up` drops or when backups stop, because Prometheus has no alerts. The drill restored into the same cluster, and nothing has proven a restore onto a brand-new VM works. The Postgres image is still a floating tag, and Prometheus loses its history when its pod restarts.

---

## Part 7: Document What You Built

This part adds a script that checks the whole setup, and a README that doubles as a runbook, which is a short page that tells whoever is on call how to fix a known problem. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b document-week-9
cat > week-9/check.sh << 'EOF'
#!/usr/bin/env bash
# Check this week's setup and print PASS or FAIL for each item.
# Usage: ./week-9/check.sh

set -u

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

failed=0
ok()  { echo "PASS  $*"; }
bad() { echo "FAIL  $*"; failed=1; }

# 1. The database answers.
if kubectl exec deploy/db -- sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"' >/dev/null 2>&1; then
  ok "the database is accepting connections"
else
  bad "the database is not accepting connections"
fi

# 2. The exporter publishes metrics, and it can reach the database.
metrics="$(kubectl exec deploy/web -- python -c "import urllib.request; print(urllib.request.urlopen('http://db-exporter:9187/metrics').read().decode())" 2>/dev/null || true)"
if printf '%s\n' "$metrics" | grep -q '^pg_up 1'; then
  ok "the exporter is running and reaches the database (pg_up is 1)"
else
  bad "the exporter does not answer, or cannot reach the database (pg_up is not 1)"
fi

# 3. There is a recent backup that Postgres can read.
newest="$(ls -1t "$HOME"/backups/db-*.dump 2>/dev/null | head -n 1 || true)"
if [ -z "$newest" ]; then
  bad "there are no backups in ~/backups"
else
  age=$(( $(date +%s) - $(stat -c %Y "$newest") ))
  if [ "$age" -le 900 ]; then
    ok "the newest backup is $age seconds old"
  else
    bad "the newest backup is $age seconds old, which is more than 15 minutes (is cron running?)"
  fi
  if kubectl exec -i deploy/db -- pg_restore --list < "$newest" 2>/dev/null | grep -q ' TABLE DATA '; then
    ok "the newest backup is readable and contains table data"
  else
    bad "the newest backup cannot be read, or contains no table data"
  fi
fi

# 4. Cron runs the backup.
if crontab -l 2>/dev/null | grep -q 'week-9/backup.sh'; then
  ok "cron has a line for week-9/backup.sh"
else
  bad "cron has no line for week-9/backup.sh"
fi

if [ "$failed" -eq 0 ]; then
  echo "All checks passed."
else
  echo "Some checks failed."
  exit 1
fi
EOF
chmod +x week-9/check.sh
bash -n week-9/check.sh
```

Run it:

```
./week-9/check.sh
```

You should see five `PASS` lines and `All checks passed.` The newest backup has to be less than 15 minutes old, so if your VM was off, wait for cron or run `./week-9/backup.sh` first.

**Take a screenshot of `./week-9/check.sh` passing, and add it to your Google Doc.**

Now the README. The three measurements are the ones you saved in Part 6, and the commands below put them in. First write the file:

```
cat > week-9/README.md << 'EOF'
# Week 9, Data Observability and Backup

## What this does
- `week-5/exporter.tf` runs a Postgres exporter, so Prometheus can report whether the database is up, how big it is, and how many rows each table has. `week-5/network.tf` lets only the web pods and the exporter connect to the database.
- `week-9/backup.sh` dumps the database to `~/backups` every five minutes (cron), checks each dump, and keeps the newest 12. It will not replace good backups with a dump of an empty database.
- `week-9/restore.sh` restores a backup into the running database. `week-9/sql.sh` runs SQL in the database pod, and `week-9/check.sh` checks the whole setup.

## What lives where
| Where | What | Survives deleting the VM? |
| --- | --- | --- |
| This repository | The scripts, the OpenTofu files, this README | Yes |
| My own computer | A copy of one backup, made by hand | Yes, but only as fresh as my last copy |
| The VM | `~/backups`, the cron line, the database volume | No |
| Prometheus | The database metrics | No, they are lost when its pod restarts |

## Runbook: restore the database
- **Incident:** every table in the database is gone.
- **Symptom:** the app shows errors or no tickets, and `./week-9/sql.sh` prints `(no tables)`. Prometheus stops reporting the table's row count while `pg_up` stays 1.
- **Fix:**
  1. List the backups with `ls -1t ~/backups`, and pick one taken before the data was lost.
  2. Restore it with `./week-9/restore.sh ~/backups/<file>`.
  3. Check the rows with `./week-9/sql.sh`.
- **Measured in the drill:**
  - Rows before: ROWS_BEFORE_HERE
  - Age of the backup used: BACKUP_AGE_HERE seconds (target: 5 minutes)
  - Recovery time: RTO_HERE seconds (target: 10 minutes)

## Rebuild on a fresh VM
The cron lines, the backups and the database volume live on the VM, so a new VM starts without them.
1. Finish the Week 7 and Week 8 rebuild steps, so the stack, the deploy and the cron job are back.
2. Make a private folder for the backups: `mkdir -m 700 ~/backups`.
3. From my own computer, copy a backup to the VM: `scp -P 2222 <file> <username>@127.0.0.1:backups/`.
4. Restore it: `./week-9/restore.sh ~/backups/<file>`.
5. Put the backup schedule back, from the repository root: `( crontab -l 2>/dev/null; echo "*/5 * * * * $PWD/week-9/backup.sh >> $HOME/backup.log 2>&1" ) | crontab -`

## Known limitations
The backups are not encrypted, and the copy off the VM is manual. The exporter connects as the database superuser. Nothing alerts me when `pg_up` drops or when backups stop. The drill restored into the same cluster, so a restore onto a new VM is untested. The Postgres image is a floating tag.
EOF
```

Then fill in your measurements, and check that nothing was left blank:

```
sed -i "s|ROWS_BEFORE_HERE|$ROWS_BEFORE|; s|BACKUP_AGE_HERE|$BACKUP_AGE|; s|RTO_HERE|$RTO|" week-9/README.md
grep -c '_HERE' week-9/README.md
grep -n 'Measured' -A 4 week-9/README.md
```

The `grep -c` should print `0`, and the last command should show your three numbers. If it printed anything above `0`, the variables were empty. Open `week-9/README.md` in VS Code and type the numbers in over the `..._HERE` placeholders.

---

## Part 8: Branch, Commit, and Open a Pull Request

Same workflow as the last weeks. You are already on the `document-week-9` branch. From your repo root:

```
cd ~/inet4031-<your-username>
git add week-9/check.sh week-9/README.md
git status
```

`git status` should list exactly two files under `Changes to be committed`. If a `.dump` file or `terraform.tfvars` appears, stop. Then:

```
git commit -m "docs: add week 9 check script and runbook"
git push origin document-week-9
gh pr create --fill
gh pr checks document-week-9 --watch
```

When the checks pass, merge it, confirm it merged, and watch the deploy:

```
gh pr merge document-week-9 --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The third command should print `document-week-9 MERGED`. The plan should say `No changes`, because nothing in this pull request touches the cluster. When the log says `deployed`, press `Ctrl+C`.

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

---

## Deliverables

Screenshots showing:

1. The row counts, the table list and the database size from Part 2
2. `crontab -l`, `tail -n 3 ~/backup.log` and `ls -l ~/backups` after cron has run
3. The hash of a backup on the VM, and the same hash on your own computer
4. The `BLOCKED` line and the plan lines from the exporter deploy
5. The three Prometheus queries from Part 5 Step 7
6. The drill: `(no tables)`, the restore and the recovery time
7. `./week-9/check.sh` passing
8. Your merged pull request for the check script and the README

Files that should exist in your repo:

- `week-5/exporter.tf` and `week-5/network.tf` (the new policy)
- `week-9/sql.sh`, `week-9/backup.sh`, `week-9/restore.sh` and `week-9/check.sh`
- `week-9/README.md`

Things that should **not** appear anywhere in your repo's latest `master`:

- A `.dump` file, or anything from `~/backups`
- `week-5/terraform.tfvars`, any `.tfstate` file, or `week-5/.terraform/`
- A `week-5/network.tf` that still mentions `db-from-web-only`

Leave the exporter, the cron jobs and your stack running when you finish.

Plus answers to all nine discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

Your loop now sees the data and protects it. Prometheus reports whether the database is up, how big it is and how many rows each table holds, and a backup runs every few minutes, is checked every time, and has a copy on your own computer. You also practiced the recovery and measured it, which is the only way to know a backup works. The checkpoint above lists what is still open: backups that are not encrypted, a copy that depends on you, and no alert when something stops.

Anything you build from here goes through the same path, so next week's pull requests meet the ruleset, the scan and the approval step on the way in. Keep this week's exporter, scripts, cron jobs and backups in place, along with the gate, the ruleset and Week 7's script and cron job.

---

## If Your VM Runs Out of Disk Space

When the VM's disk gets close to full, Kubernetes puts a `disk-pressure` taint on the node, and a tainted node refuses to start any new pod. A VM that was 88% full was already refusing pods on ours. The signs are pods stuck in `Pending`, old pods marked `Evicted`, and a deploy that never finishes. Run these to confirm:

```
df -h /
kubectl describe node | grep -E "Taints|DiskPressure"
```

If `Taints` shows `node.kubernetes.io/disk-pressure:NoSchedule`, or `DiskPressure` says `True`, the disk is the problem. Restarting pods will not help until you free space, because the new pods have nowhere they are allowed to go.

### Step 1: Look for space you already have

Your VM's disk is split into a pool of space and a volume carved out of that pool. The installer often carves out less than the whole pool, so unused space may be sitting there. Check:

```
sudo vgs
```

You will see something like this:

```
  VG        #PV #LV #SN Attr   VSize   VFree
  ubuntu-vg   1   1   0 wz--n- <36.95g <2.77g
```

The `VFree` column is the space in the pool that is not yet given to your VM's root volume. If it shows more than about 1G, use it. If it shows `0`, go to Step 3.

### Step 2: Add that space to the root volume

This takes a few seconds, runs while the VM is up, and deletes nothing:

```
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```

`df` should now show a larger `Size` and a lower `Use%`. On one lab VM it went from 19G at 88% to 34G at 48%. This only uses space your virtual machine was already given. It cannot take space from your laptop.

> **⚠️ If `lvextend` says the volume or the path was not found,** run `sudo lvs` and look at the `LV` and `VG` names, then tell your TA/professor. Do not guess at the names.

### Step 3: If there is no free space, clear the safe things

```
sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail -6
sudo apt clean
sudo journalctl --vacuum-size=100M
docker builder prune -f
docker image prune -f
df -h /
```

The first command shows what is using the space. The others remove package downloads, old logs, build cache, and unused untagged images. Keep going until `Use%` is comfortably under 80%.

> **⚠️ Do not run these, even if a search result suggests them:**
>
> - `docker system prune -a` or `docker image prune -a`. They delete your `week-4-web` image, and the web app cannot start without it.
> - `sudo k3s crictl rmi --prune`. It removes the images k3s has cached.
> - Anything under `/var/lib/rancher`. Your database volume lives there.
> - `tofu destroy`, or deleting the `db-data` claim. Both delete your database.

If you are still short after this, stop and ask your TA/professor, because the VM's disk may need to be enlarged from VirtualBox or UTM.

### Step 4: Let the pods come back

The taint does not clear the moment space returns. The kubelet waits up to five minutes. Check it:

```
kubectl describe node | grep -E "Taints|DiskPressure"
```

You want `Taints: <none>` and `DiskPressure False`. To skip the wait, run `sudo systemctl restart k3s`, give it a minute or two, and check again. Restarting k3s does not touch your data.

Once the taint is gone, the `Pending` pods start by themselves, so do not delete them. You can clear out the old dead ones, which is safe:

```
kubectl delete pods --all-namespaces --field-selector=status.phase=Failed
kubectl delete pods --all-namespaces --field-selector=status.phase=Succeeded
kubectl get pods
kubectl get pods --namespace monitoring
kubectl get pvc
```

After a few minutes `web`, `db` and the three Prometheus pods should be `Running`, and `db-data` should still say `Bound`, which means your data was never touched.

> **⚠️ If `web` shows `ErrImagePull` or `ImagePullBackOff`,** the web image was removed from k3s while the disk was full. Put it back, as in Week 5 Part 5:
>
> ```
> docker save week-4-web:latest -o /tmp/web-image.tar
> sudo k3s ctr images import /tmp/web-image.tar
> rm /tmp/web-image.tar
> ```
>
> If `docker images` does not list `week-4-web` either, run `docker compose build web` in your `week-4/` folder first.

---