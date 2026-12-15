# t-log — Kubernetes manifests for the mCOLD backend

Receives mCOLD logger data over MQTT, stores it in PostgreSQL/TimescaleDB and serves REST
and SSE at `https://api.siamatic.work/tlog`. Source: `efangly/thanes-tlog`. Argo CD syncs
this directory through `kustomization.yaml`. The database and the MQTT broker are external:
nothing here installs them.

| File | Synced by Argo CD | What |
|---|---|---|
| `kustomization.yaml` | — | The list Argo CD applies, and the image tag |
| `configmap.yaml` | yes | `t-log-backend-config`: non-secret settings |
| `deploy.yaml` | yes | Deployment (1 replica) and Service `t-log-backend` (http 8080) |
| `ingress.yaml` | yes | `https://api.siamatic.work/tlog`; TLS Secret `t-log-backend-tls` |
| `secrets.example.yaml` | **no** | Template of the Secret |
| `secrets/` | **no** | Real Secret manifest; ignored by Git, exists only on the operator's machine |
| `argocd/application.yaml` | **no** | The Argo CD Application, applied once |

## First install (in this order)

1. **Database:** create it. With TimescaleDB, the role must be able to
   `CREATE EXTENSION timescaledb` (or create the extension first). No migration Job: the app
   migrates its tables at startup.
2. **ConfigMap:** resolve the `TODO` in `configmap.yaml`, then commit and push this
   directory. It must be on `main` before the CI deploy job runs.
3. **CI settings** (`efangly/thanes-tlog`, Settings → Secrets and variables → Actions):

   | Kind | Name | Value |
   |---|---|---|
   | variable | `GITOPS_REPOSITORY` | `efangly/thanes-configs` |
   | secret | `GITOPS_PAT` (`GITOPS_TOKEN` also works) | fine-grained PAT for that repository, Contents: read and write |
   | secret | `DOCKER_USERNAME`, `DOCKER_PASSWORD` | allowed to push `siamatic/t-log` |
   | secret | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | notifications (optional) |
   | variable | `DOCKERHUB_NAMESPACE` | optional, default `siamatic` |

4. Push the app repository's `main` and wait for one successful run, so the image exists.
   If the Docker Hub repository is private and the nodes have no credentials, add
   `imagePullSecrets` to `deploy.yaml`.
5. Secret, then Argo CD:
   ```bash
   mkdir -p secrets && cp secrets.example.yaml secrets/t-log-backend-secrets.yaml   # fill in
   kubectl apply -f secrets/t-log-backend-secrets.yaml
   kubectl apply -n argocd -f argocd/application.yaml
   kubectl -n smtrack rollout status deploy/t-log-backend
   ```

## Checks

```bash
kubectl -n smtrack get pods -l app.kubernetes.io/name=t-log-backend
kubectl -n smtrack logs deploy/t-log-backend      # "mqtt connected and subscribed"
curl -fsS https://api.siamatic.work/tlog/healthz
curl -fsS https://api.siamatic.work/tlog/readyz   # fails if the database or broker is down
kubectl -n smtrack get certificate t-log-backend-tls
```

A Secret change needs `kubectl -n smtrack rollout restart deploy/t-log-backend`.
Check locally before pushing: `kubectl kustomize .`

## Limits and cautions

- One replica only; a rollout stops the old pod first, so the API is down for a few seconds.
  Device data is safe: unacknowledged chunks are resent.
- **Do not run a local server against the production database and broker.** It would consume
  and acknowledge device data alongside this one.
- Devices must be registered (`POST /tlog/api/v1/devices`) before their data is accepted.
- The server connects to the broker over TLS (`mqtts://siamatic.co.th:8883`). Plain MQTT on
  1883 is still open on the broker, so Wi-Fi passwords in device config still cross it in
  clear when a device uses that port. Close it, and set per-device logins and ACLs, once the
  devices use TLS.
- The `MQTT_BROKER_URL` change needs `kubectl -n smtrack rollout restart deploy/t-log-backend`
  (the ConfigMap is read with `envFrom`). `MQTT_USERNAME` and `MQTT_PASSWORD` in the Secret
  must be valid on the 8883 listener.
