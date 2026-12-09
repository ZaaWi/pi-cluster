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

The database history came from a `pi-mix` subtree split. The import preserved authors, dates, and commit messages while removing credential manifests from every imported revision. The `database/secrets/` examples describe the private Secret inputs and are excluded from the Kustomize build.

The database and IoT Applications continue to sync from `pi-mix`. The LAN DNS and monitoring Applications target the published `pi-cluster` repository and use manual sync for initial adoption. Host Grafana is managed with Docker Compose. Its dashboard JSON files can be imported into Grafana using the cluster Prometheus data source.
