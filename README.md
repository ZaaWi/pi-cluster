# pi-cluster

A two-node k3s homelab with LAN DNS, application routing, observability, and persistent services. The repository records the cluster configuration for GitOps and keeps deployable credentials in a separate private repository.

## Architecture

| Node | Architecture | Responsibilities |
| --- | --- | --- |
| `the-bear` | ARM64 Raspberry Pi, k3s control plane | LAN DNS at `192.168.10.189`, Traefik LAN entry point, host Grafana on port `3000`, and retained PostgreSQL backups |
| `vaio-server` | AMD64 worker | PostgreSQL, Redis, Prometheus, and the Argo CD application controller |

PostgreSQL keeps durable application data on the Vaio and a daily compressed dump on the Pi with 14-day retention. Redis uses a 512 MiB memory cap with eviction, and both RDB snapshots and AOF are disabled to spare the Vaio HDD. Prometheus drops high-volume metric series, including apiserver histogram buckets, and caps its time series database at 60 days or 25 GB. Host Grafana stores its data in a Docker volume on the Pi.

## LAN DNS and routing

LAN clients use CoreDNS on `192.168.10.189` over TCP or UDP port 53. CoreDNS answers `.pi` A queries locally and forwards other domains to Cloudflare over DNS-over-TLS. Its forwarding cache can serve stale answers for up to one hour while refreshing upstream.

Traefik routes `argocd.pi` to Argo CD. For `grafana.pi`, the Ingress targets a selectorless Service with an EndpointSlice pointing to host Grafana at `192.168.10.189:3000`. The Helm stack runs Prometheus under release `kps`, with its bundled Grafana disabled.

## GitOps layout

| Path | Contents |
| --- | --- |
| [`database/`](database/) | PostgreSQL, Redis, storage, backups, network policies, and credential examples. Kustomize includes the deployable resources. |
| [`lan-dns/`](lan-dns/) | CoreDNS deployment, LoadBalancer, and Prometheus ServiceMonitor. |
| [`monitoring/`](monitoring/) | Helm overrides, exported Grafana dashboards, host Compose configuration, and the Grafana Ingress. |
| [`argocd/`](argocd/) | Argo CD install overlay, LAN Ingress, default AppProject, and Application definitions. |

The database history came from a `pi-mix` subtree split. The import preserved authors, dates, and commit messages while removing credential manifests from every imported revision. The `database/sealed-secrets/` examples describe the private Secret inputs and are excluded from the Kustomize build.

## Argo CD applications

The root Application at `argocd/app-of-apps.yaml` reads the eight child
Applications from `argocd/apps/` on `main`.

| Application | Source |
| --- | --- |
| `database`, `lan-dns`, `monitoring` | `pi-cluster` and the Prometheus community Helm chart |
| `iot` | `pi-mix/k8s` |
| `backops` | LabOps and integrations sources in `backops` |
| `llm-router` | Gateway, Ollama and OpenCode sources in `llm-router` |
| `dimora` | `dimora/k8s` |
| `homelab-secrets` | Strict-scope SealedSecrets in the private repository |

Directory sources exclude `*.example.yaml`. The integrations and LiteLLM
Kustomize sources explicitly list their manifests and generate their code
or configuration ConfigMaps.

For initial adoption, register the private repository and verify the existing
Namespaces and Secrets before syncing `homelab-secrets`. Sync `database`
after the updated Redis ACL is healthy. Load the image tags declared in the
Backops and Dimora Deployments on their assigned nodes before syncing those
Applications. Use the pi-mix API release with the canonical cycle and rollup-health
endpoints. Verify the ingestor has imported the legacy ledger before using the
Backops cycle view. Host Grafana continues to run under Docker Compose.
