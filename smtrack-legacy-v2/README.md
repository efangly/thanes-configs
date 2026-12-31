# smtrack-legacy-v2 — Kubernetes manifests for the SMtrack legacy backend

Temperature log ingestion, device management, graphs and archive for the old devices
(Go). Argo CD syncs this directory through `kustomization.yaml`. TimescaleDB, Redis,
RabbitMQ and S3/MinIO are external: nothing here installs them.

| File | Synced by Argo CD | What |
|---|---|---|
| `kustomization.yaml` | — | The list Argo CD applies, and the image tag |
| `configmap.yaml` | yes | `smtrack-legacy-v2-backend-config`: non-secret settings |
| `deploy.yaml` | yes | Deployment (1 replica) and Service `smtrack-legacy-v2-backend` (http 8080) |
| `ingress.yaml` | yes | `https://api.siamatic.work/legacy`; TLS Secret `smtrack-legacy-v2-backend-tls` |
| `migrate-job.yaml` | **no** | `migrate` (goose), applied by hand |
| `sync.yaml` | **no** | Temporary one-way sync from the old database; applied by hand, removed at cut-over. While it runs, leave `RABBITMQ_URL` out of the Secret and keep devices and users of the old system off `/legacy` here: the sync removes rows of the current day that the old database does not have |
| `archive.yaml` | **no** | Monthly export of TempLogs to object storage (`--previous-month`, 1st 03:00) and a daily `--check` that fails when a finished month still in the table has no archive. Kept after cut-over. Needs the Secret `smtrack-legacy-v2-archive-secrets` (`DATABASE_URL`, `ARCHIVE_S3_ACCESS_KEY`, `ARCHIVE_S3_SECRET_KEY`); applied by hand |
| `secrets.example.yaml` | **no** | Template of the Secret |
| `secrets/` | **no** | Real Secret manifest; ignored by Git, exists only on the operator's machine |
| `argocd/application.yaml` | **no** | The Argo CD Application, applied once |

## Before the first sync

1. **Database:** PostgreSQL with TimescaleDB. The role in `DATABASE_URL` must be able to run
   the migrations, including `CREATE EXTENSION timescaledb` (or create the extension first).
2. **Bucket:** create `ARCHIVE_S3_BUCKET`; the app does not create it.
3. **ConfigMap:** resolve the `TODO`s in `configmap.yaml` and commit.
4. **ingress-nginx and issuer:** `thanes-auth-issuer` comes from `../thanes-auth`.
5. **CI** (legacy backend repository, Settings → Secrets and variables → Actions):

   | Kind | Name | Value |
   |---|---|---|
   | variable | `GITOPS_REPOSITORY` | `efangly/thanes-configs` |
   | secret | `GITOPS_TOKEN` | fine-grained PAT for that repository, Contents: read and write |
   | secret | `DOCKER_USERNAME`, `DOCKER_PASSWORD` | allowed to push `siamatic/tms-backend` |
   | secret | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | notifications (optional) |
   | variable | `DOCKERHUB_NAMESPACE` | optional, default `siamatic`; if changed, update `migrate-job.yaml` too |

   Commit this directory **before** the CI deploy job runs, and let one CI run succeed so
   the images exist (`sha-0000000` is a placeholder). If the Docker Hub repositories are
   private and the nodes have no credentials, add an `imagePullSecrets` entry to every
   workload.

## First install

```bash
# 1. Secret: fill in secrets/ (never committed), then
kubectl apply -f secrets/smtrack-legacy-v2-backend-secrets.yaml

# 2. Database: see "Database migration" below.

# 3. Stop the old consumer: see "Cut-over from the old Deployment".

# 4. Hand the directory to Argo CD (after it is committed and pushed)
kubectl apply -n argocd -f argocd/application.yaml
kubectl -n smtrack rollout status deploy/smtrack-legacy-v2-backend
```

## Database migration

**`migrate` can delete data.** It applies every pending migration, and
`20260727000100_templogs_retention_policy` makes TimescaleDB drop `TempLogs` chunks older
than 6 months within minutes. Anything not exported by then is gone.

On a database that holds data, hold that migration back until the old months are archived:

1. Back up the database.
2. In the legacy backend repository, with `DATABASE_URL` pointing at this database, mark the
   retention migration as applied so that it is skipped:
   ```sql
   -- the table Prisma kept; `migrate` adopts it on its first run
   CREATE TABLE IF NOT EXISTS _prisma_migrations (migration_name text, finished_at timestamptz, rolled_back_at timestamptz);
   INSERT INTO _prisma_migrations VALUES ('20260727000100_templogs_retention_policy', now(), NULL);
   ```
3. Set the tag in `migrate-job.yaml`, then:
   ```bash
   kubectl -n smtrack delete job smtrack-legacy-v2-backend-migrate --ignore-not-found
   kubectl apply -f migrate-job.yaml
   kubectl -n smtrack logs -f job/smtrack-legacy-v2-backend-migrate
   ```
4. Once the app is running, export each month older than 6 months
   (`POST /legacy/backup/exports/YYYY-MM`, JWT with role `SUPER` or `SERVICE`) and check
   that `GET /legacy/backup/months` lists them all.
5. Only then add the policy by hand:
   ```sql
   SELECT add_retention_policy('"TempLogs"', INTERVAL '6 months');
   ```

On an empty database, step 3 alone is enough.

These steps migrate the schema only. They do not copy data from InfluxDB or from another
database.

## Cut-over from the old Deployment

The old manifests (`legacy` Deployment and Service in namespace `smtrack`) are not managed
here and are not removed by Argo CD.

- If the old and new pods consume the same queue (`tms_queue`) on the same broker, they
  split its messages. Scale the old one down first:
  `kubectl -n smtrack scale deploy/legacy --replicas=0`
- Find whatever still routes to Service `legacy` (`kubectl get ingress -A`) and move it.
  Another Ingress for `api.siamatic.work` with path `/legacy` conflicts with this one.
- After the new service is verified, delete the old Deployment and Service, and the old
  ConfigMaps if nothing else reads them (`tms-config`, `jwt-secret`, `redis-config`,
  `rabbitmq-config`, `influxdb-config`; some may be shared with other services).

## Checks

```bash
kubectl -n smtrack get pods,jobs -l app.kubernetes.io/name=smtrack-legacy-v2-backend
kubectl -n smtrack logs deploy/smtrack-legacy-v2-backend
curl -fsS https://api.siamatic.work/legacy/health
kubectl -n smtrack get certificate smtrack-legacy-v2-backend-tls
```

A Secret change needs `kubectl -n smtrack rollout restart deploy/smtrack-legacy-v2-backend`.

Check locally before pushing: `kubectl kustomize .`

## Limits

- One replica only, while the monthly archive export is an in-process cron.
- A rollout briefly runs two pods. Avoid deploying at 03:00 on the 1st of the month.
- Swagger (`/docs`) is off in production.
