# dashboard — Kubernetes manifests for the SMtrack web dashboard

Next.js web app at `https://siamatic.work`. Source:
`efangly/smtrack-v2`. Argo CD syncs this directory through `kustomization.yaml`. It talks to
`https://api.siamatic.work` (`/auth`, `/log`) from the browser.

| File | Synced by Argo CD | What |
|---|---|---|
| `kustomization.yaml` | — | The list Argo CD applies, and the image tag |
| `deploy.yaml` | yes | Deployment (2 replicas) and Service `smtrack-dashboard` (http 3100) |
| `ingress.yaml` | yes | `https://siamatic.work`; TLS Secret `smtrack-dashboard-tls` |
| `argocd/application.yaml` | **no** | The Argo CD Application, applied once |

No ConfigMap and no Secret.

## First install (in this order)

1. **DNS:** point `siamatic.work` at the cluster ingress (the same addresses as
   `api.siamatic.work`). Check first that nothing still in use is served from the old address.
2. **This directory:** commit and push it. It must be on `main` before the CI deploy job runs.
3. **CI settings** (`efangly/smtrack-v2`, Settings → Secrets and variables → Actions):

   | Kind | Name | Value |
   |---|---|---|
   | variable | `GITOPS_REPOSITORY` | `efangly/thanes-configs` |
   | secret | `GITOPS_PAT` (`GITOPS_TOKEN` also works) | fine-grained PAT for that repository, Contents: read and write |
   | secret | `DOCKER_USERNAME`, `DOCKER_PASSWORD` | allowed to push `siamatic/smtrack-dashboard` |
   | secret | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | notifications (optional) |
   | variable | `DOCKERHUB_NAMESPACE` | optional, default `siamatic` |

4. Push the app repository's `main` and wait for one successful run, so the image exists.
   If the Docker Hub repository is private and the nodes have no credentials, add
   `imagePullSecrets` to `deploy.yaml`.
5. Argo CD:
   ```bash
   kubectl apply -n argocd -f argocd/application.yaml
   kubectl -n smtrack rollout status deploy/smtrack-dashboard
   ```

## Build-time settings

`NEXT_PUBLIC_*` values are compiled into the JavaScript, so they are **not** set here. Change
the repository variable of the same name in `efangly/smtrack-v2` (defaults are in the
workflow), then run the `ci-cd` workflow on `main`.

| Variable | Default | Change when |
|---|---|---|
| `NEXT_PUBLIC_ENABLED_PRODUCTS` | `smtrack,legacy,tlog` | Legacy pages are read only while sync runs. `tlog`: only with `TLOG_API_BASE_URL` set in `deploy.yaml` |
| `NEXT_PUBLIC_AUTH_SYNC_ACTIVE` | `true` | `false` after the auth cutover (removes the "edits may be overwritten" warning) |
| `NEXT_PUBLIC_LEGACY_WRITES_ENABLED` | `false` | `true` only after the legacy cutover and after sync is stopped |

## Checks

```bash
kubectl -n smtrack get pods -l app.kubernetes.io/name=smtrack-dashboard
curl -fsS -o /dev/null -w '%{http_code}\n' https://siamatic.work/login
kubectl -n smtrack get certificate smtrack-dashboard-tls
```

Roll back by setting `newTag` in `kustomization.yaml` to an earlier `sha-` tag and pushing.
Check locally before pushing: `kubectl kustomize .`
