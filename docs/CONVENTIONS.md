# Cluster conventions

## Labels and selectors

| Label | Scope | Values |
| --- | --- | --- |
| `zaawi.github.io/tier` | Namespace | `apps` for application namespaces |
| `zaawi.github.io/db-access` | Namespace | Quoted `"true"` authorizes PostgreSQL ingress |
| `zaawi.github.io/redis-access` | Namespace | Quoted `"true"` authorizes Redis ingress |
| `zaawi.github.io/node-role` | Node | `edge` on `the-bear` and `compute` on `vaio-server` |

Keep Namespace labels, ResourceQuotas, LimitRanges, default-deny policies and Pod
Security Admission settings in `pi-cluster/namespaces`. Database access labels
permit ingress at the database. Each application also needs an egress policy
and its own database credentials. Use `kubernetes.io/metadata.name` plus a pod
selector when an allow-list needs a particular destination or caller.

Use the standard `app.kubernetes.io/name`, `part-of`, `component`, and
`managed-by` keys for application metadata. Use the Kustomize `labels` field
with `includeSelectors: false` to avoid changing immutable workload selectors
or silently reselecting pods and Service endpoints.

```yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: pi-mix
      app.kubernetes.io/managed-by: argocd
    includeSelectors: false
    includeTemplates: true
```

Declare selectors explicitly and use `kubectl diff` or rendered YAML to verify
that existing workload and Service selectors match the pod labels. For a local
PV or attached hardware, preserve the node affinity needed to reach the storage
path or device. Use the node-role label for workloads that can follow their
assigned role.

## Names and exceptions

Use lowercase DNS-compatible names with hyphens. Use the app repository name for
its Argo CD Application and target Namespace. Within the namespace, give each
workload and Service a stable component name and use explicit named Service
ports. Use Service DNS in configuration and keep Secret references local to the
workload namespace. Seal a Secret for its exact name and namespace in
`pi-cluster-vault`. Keep public examples out of the deployable inventory.

| Identity | Convention |
| --- | --- |
| `postgres-0` | Keep the `postgres` StatefulSet name, ordinal, Service and existing database claim. |
| `kps` | Keep the kube-prometheus-stack Helm release name and its Prometheus storage identity. |
| `backops` | Use `https://github.com/ZaaWi/pi-backops.git` as the source for the `backops` Application and namespace. Preserve the namespace and Secret names used by the strict-scope SealedSecrets. |
| `pi-mix/cudy-ctl` | `cudy-ctl` produces its own image. Its Kubernetes workload and `cudy-mqtt-credentials` belong to the `pi-mix` Application and namespace. |
| `dimora/home-keep-secrets` | Keep the Secret name consumed by Dimora and use the new namespace as the strict sealing scope. |

Keep ApplicationSet workloads on manual sync throughout the cutover. Review
changes to published routes, RBAC, storage identity and selectors alongside each
namespace migration.
