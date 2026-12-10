# Argo CD installation

The Kustomize overlay pins Argo CD to v3.4.3. It adds `--insecure` to the server for the LAN HTTP route at `argocd.pi` and scales Dex and Notifications to zero. The ApplicationSet controller runs one replica for `app-repos`.

Inspect the overlay with `kubectl kustomize argocd/install`. On a fresh cluster, install it with the following commands from the repository root. Server-side apply accommodates the large Argo CD CRDs. The Ingress assumes Traefik is installed.

```sh
kubectl apply --server-side -k argocd/install
kubectl -n argocd rollout status deployment/argocd-server
kubectl apply -f argocd/project-default.yaml -f argocd/ingress.yaml
```

`project-default.yaml` captures the live project, which the root Application uses to install the scoped `platform` and `apps` projects. Configure repository access and follow the [cutover runbook](../../docs/CUTOVER_RUNBOOK.md) for the existing database and IoT Applications. The monitoring Application keeps the live `kps` release name. Review its diff against the existing Helm release before the first manual sync.

The database directory expects its Secrets to be provisioned privately. Keep the database Application on its current source through initial publication and coordinate its migration with private secret provisioning.

- [Argo CD v3.4.3 release](https://github.com/argoproj/argo-cd/releases/tag/v3.4.3)
- [Argo CD multi-source Applications](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/)
