# Pi Cluster cutover

Run this in a separately authorized window. Keep Argo CD sync manual and pruning
off throughout. Record the old Argo CD source revisions, replica counts, live
Service selectors and ports, ingress rules, and PV and PVC identities before the
window. Keep the Step 0 PostgreSQL, control-plane, SealedSecrets key, Signal and
OpenCode backups available and verify their checksums. Snapshot Ollama models
before releasing that claim. Keep all exports that contain credentials private.

The ApplicationSet describes the app sources and target namespaces. Step 1 source
manifests still contain legacy namespaces and dependencies. Before syncing each
application, render its reviewed convergence revision and confirm workloads,
ServiceAccounts, RBAC subjects, PVCs, Secrets, policies and routes match the
target. Publish those revisions at the declared paths or update the source paths
to the reviewed overlays. Move required cross-namespace grants to a
platform-owned manifest with the new ServiceAccount subjects. Keep namespace
objects under `namespace-baselines`. The `apps` project permits app namespaces
and namespaced resources.

## 1. Label the nodes

```sh
kubectl label node the-bear zaawi.github.io/node-role=edge --overwrite
kubectl label node vaio-server zaawi.github.io/node-role=compute --overwrite
kubectl get nodes -L zaawi.github.io/node-role
```

Check both nodes are Ready. Preserve hostname-based constraints for existing
local storage and attached hardware until the affected pods and affinities have
been verified. Bring the ApplicationSet controller up with the reviewed
`argocd/install` overlay and wait for it to be Available.

## 2. Repoint database with prune off

Turn off legacy `iot` auto-sync and self-heal. Record its live revision and
the live `database` revision. Prepare a private copy of the last-known-good
deployable manifests and images so rollback works after old refs change.
Schedule publication of the rewritten pi-mix refs after the database repoint.
Keep `iot` suspended while its old source is being replaced. Reattach the
intended public remotes to both rewritten clones in the approved publication
window. Existing checkouts will need to rebase or be recloned.

1. Publish `pi-cluster` and the private `pi-cluster-vault` as authorized.
   Register the vault SSH repository and verify that Argo CD can read it. From
   the root Application, sync the `platform` and `apps` projects and the
   `namespace-baselines` and `pi-cluster-vault` Application definitions.
   Sync `namespace-baselines` manually to create the four target namespaces.
2. Repoint the existing `argocd/database` Application in place to
   `https://github.com/ZaaWi/pi-cluster.git`, revision `main`, path
   `database`, project `platform`, with `syncPolicy: {}`. Use the staged
   Application definition to remove the legacy directory source configuration.
   Inspect the live diff before invoking a manual sync with pruning unchecked.
3. Verify `postgres-0`, its PVC and PV, the PostgreSQL Service and the backup
   claim and job keep their identities. Verify Redis preserves its existing
   volume and Service. The NetworkPolicies must accept both the legacy callers
   and the opted-in new namespaces. Review any Redis pod-template diff and plan
   for one in-memory cache reset if a rollout is triggered.
4. In the vault Application compare the three `database` SealedSecrets. Where
   an expected Secret already exists, check its current owner and identity.
   Adopt it explicitly using the Sealed Secrets managed annotation only if
   ownership needs to transfer. Selectively sync the database SealedSecrets
   with pruning off. Verify their SealedSecret conditions and corresponding
   Secret metadata. If PostgreSQL credential data differs, resolve it against
   the running database credentials before continuing. Confirm `postgres-0`
   is Ready and existing clients connect.

## 3. Reload the Redis ACL

Wait until kubelet projects the refreshed `redis-acl` Secret into the Redis
pod, then load it from the mounted ACL file. The Redis container already has the
admin password in `REDISCLI_AUTH`. Keep shell tracing off.

```sh
kubectl -n database exec deploy/redis -- redis-cli --user admin ACL LOAD
kubectl -n database exec deploy/redis -- redis-cli --user admin ACL DRYRUN integrations GET integrations:cutover
kubectl -n database exec deploy/redis -- redis-cli --user admin ACL DRYRUN backops SET backops:cutover 1
kubectl -n database exec deploy/redis -- redis-cli --user admin ACL DRYRUN integrations GET backops:cutover
kubectl -n database exec deploy/redis -- redis-cli --user admin ACL DRYRUN backops GET integrations:cutover
```

Require `OK` from the load and the two allowed dry-runs, and permission denials
from the two cross-prefix dry-runs. If a change has yet to reach the mount,
wait for the Secret volume refresh and repeat. Confirm legacy clients still work
before beginning the app phases.

## 4. Apply pi-mix migration 004

Verify the PostgreSQL backup and migration prerequisites on `appdb`, including
the `pi_mix_writer` role. From a checkout containing both repositories, run the
reviewed transactional SQL through the existing PostgreSQL container.

```sh
kubectl -n database exec -i postgres-0 -- sh -ec \
  'psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d appdb' \
  < pi-mix/agents/ingestor/migrations/004_cudy_cycles.sql
kubectl -n database exec -i postgres-0 -- sh -ec \
  'psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d appdb' <<'SQL'
SELECT tablename, tableowner FROM pg_tables
WHERE schemaname = 'public' AND tablename IN ('cudy_cycles', 'cudy_cycle_ledger');
SELECT singleton, version FROM public.cudy_cycle_ledger WHERE singleton;
SQL
```

Confirm both tables exist, are owned by `pi_mix_writer`, and the singleton ledger
row exists. Keep the legacy Cudy ledger available for the next pi-mix phase.

## 5. Cut over Dimora

1. Selectively sync `dimora/home-keep-secrets` and verify the generated Secret
   metadata. Use the legacy IoT API while pi-mix still serves it.
2. Sync Dimora's target allow policies and workload to `dimora`. Check Traefik
   ingress and egress to PostgreSQL, Redis, the IoT API and cluster DNS from
   the workload, then validate `dimora-new.pi` before switching `dimora.pi` and
   its `home-keep.pi` alias.
3. Verify sign-in and a read from existing data. Route clients back to the old
   instance if these checks fail. Avoid running competing writers while
   switching traffic.

## 6. Cut over pi-mix and cudy-ctl

1. Selectively sync the eight pi-mix SealedSecrets. Verify broker, ingestor,
   API and device credential references. Use the published `cudy-ctl` image by
   digest under the pi-mix Application and set its MQTT sink to the new broker.
   Map `CUDY_PASSWORD`, `CUDY_MQTT_USERNAME`, and `CUDY_MQTT_PASSWORD` to the
   corresponding keys in `cudy-mqtt-credentials`.
2. Sync reviewed allow policies, Services and the target broker. Verify MQTT
   clients and subscriptions before redirecting publishers. Stop legacy
   hardware consumers and the old ingestor before starting replacements that
   use the same devices, client IDs or subscription. Run only one Cudy
   publisher during the switch.
3. Start the target ingestor and verify the canonical cycle import against
   the retained legacy ledger. Check that new device and Cudy telemetry
   reaches the ingestor, rollups advance, and the API is Ready. Verify
   `pi-mix-new.pi`, then switch the dashboard route and enable needed IoT and
   database compatibility names from the shim section.
4. Keep Argo CD's legacy `iot` Application suspended and legacy manifests
   available through the rollback window. Remove the legacy Application only
   after deciding which managed resources remain as shims.

## 7. Cut over Backops with Signal last

The `backops` Application reads `labops` and `deploy/integrations` from `main`
at `https://github.com/ZaaWi/pi-backops.git` and targets the `backops` namespace.

1. Selectively sync the Backops SealedSecrets. Verify the LabOps Redis
   account and the integrations account both authenticate from their own
   workloads. Verify any existing LabOps database schema before starting
   the target Deployment.
2. Sync LabOps, Watchdog and Trello with reviewed allow policies and RBAC.
   Point them to the current pi-mix services and the still-legacy inference
   services. Validate `labops-new.pi`, dashboard reads, Watchdog health and a
   controlled webhook test. Keep outgoing integration activity single-owner.
3. Move `integrations/signal-cli-data` to `backops/signal-cli-data` using the
   retained-PV procedure below. Stop the legacy Signal bot, then the API.
   Bring up the target API on the rebound claim, verify account identity
   and `/v1/about`, then start the target bot and send a single approved
   test message. Switch Signal traffic only after the bot and webhook gates pass.

## 8. Cut over llm-router with Ollama last

1. Selectively sync the llm-router SealedSecrets. Verify the new Service
   targets and any service names embedded in the OpenCode configuration.
   Keep LiteLLM pointed at the still-running Ollama service during this phase.
2. Sync LiteLLM and check readiness and an authenticated model request.
   Suspend the old OpenCode CronJob, stop OpenCode, and rebind
   `opencode/opencode-data` to `llm-router/opencode-data`. Keep the host-mounted
   workspace on the same node and verify its permissions. Start the target
   OpenCode deployment, validate `opencode-new.pi`, then enable the reviewed
   CronJob and switch the canonical route.
3. Move `llms/ollama-models-pvc` to `llm-router/ollama-models-pvc` last.
   Stop the legacy Ollama deployment before rebinding the claim. Verify its
   model inventory and run a local inference request on the target. Switch
   LiteLLM to the target Ollama Service, repeat the inference check through
   LiteLLM, and update remaining legacy callers or install the shims below.
4. Verify all migrated endpoints and workloads together. If monitoring is part
   of the window, review the `kps` diff and confirm Prometheus discovers the
   intended ServiceMonitors across the target namespaces.

## Root Application adoption and post-cutover checks

1. Capture live Application UIDs, sources, sync policies and ownership. Record
   the Redis and PostgreSQL pod UIDs, start times and restart counts, and capture
   Secret, SealedSecret and PVC identities using metadata only.
2. Compare `argocd/apps` with the live Applications. Confirm the ApplicationSet
   generates the existing names, destinations and workload manifests. Start
   the ApplicationSet controller with `create-update` and keep child resource
   preservation enabled. Review the root diff, then manually sync the root with
   pruning disabled. Keep sync manual for the children during adoption.
3. Verify each adopted Application against its published source. Check for
   unwanted deletions or replacements, including the workload and Secret UIDs
   recorded above. Sync namespace baselines after reviewing their diff and keep
   DNS and monitoring sync manual until their existing installations have been
   reviewed. When the adopted apps are healthy and the identity checks pass,
   enable root auto-sync with pruning disabled. Leave workload and vault sync
   manual.
4. Verify the nodes, workload readiness, NetworkPolicy enforcement, vault
   SealedSecret conditions and the suspended `llm-router/iot-report` CronJob.
   Verify the four `/var/backups/step-4*.json` files on `the-bear` by checking
   file size, `root:root` ownership and mode `0600` without reading contents.
5. Keep `iot/api-server` as an `ExternalName` to
   `api-server.pi-mix.svc.cluster.local` on port 8080 while Dimora's
   `home-keep` Deployment uses `api-server.iot.svc.cluster.local`. Move
   Dimora's URL through its deployment source and test the canonical endpoint
   before removing the shim. Handle the two retained IoT metrics PVCs
   separately from the DNS shim.
6. Check the target of `labops-cert-renew.service` on `the-bear` and
   validate the timer. The `backops/labops-tls` Secret is owned by a
   SealedSecret in `pi-cluster-vault`. Preserve its ownership when arranging
   certificate renewal.

## Retained-PV rebind

Use this procedure for Signal, OpenCode and Ollama. Record the source claim's
`spec.volumeName`, storage class, capacity, access modes and volume mode. Record
the PV's backing path and node affinity. Confirm a restorable backup and enough
destination quota before releasing the old claim. Rebinding reuses storage on
the original node.

1. Set the existing PV's reclaim policy to `Retain`, then read it back.
   Stop the source workload and any Job or CronJob that could reopen the
   claim. Wait for all pods using the claim to terminate. Keep the destination
   workload and dynamic provisioners for the target claim from racing the move.
2. Delete the retired source PVC only after confirming the data backup and
   the `Retain` policy. Wait for the PV to become `Released`. Confirm its
   original backing path still exists.
3. Create the target PVC with `spec.volumeName` set to the original PV name,
   the recorded matching storage class, access modes and volume mode, and a
   request within the PV capacity. Include the same prebinding in the reviewed
   desired state for the new claim. Replace the old PV `claimRef` with a
   reservation naming the target PVC and namespace and omit the retired PVC's
   UID. Leave the backing path and node affinity intact.
4. Confirm the target PVC is `Bound` to the exact original PV. If the binding
   differs, stop and resolve it before starting a workload. Start the target
   on the original node and verify data and ownership in the application.
   Keep `Retain` during the rollback window.

For example, after creating the prebound Signal claim, replace the old PV
reservation as follows. Set `PV` to the verified original volume name.

```sh
kubectl patch pv "$PV" --type=json -p '[
  {"op":"replace","path":"/spec/claimRef","value":{
    "apiVersion":"v1","kind":"PersistentVolumeClaim",
    "namespace":"backops","name":"signal-cli-data"
  }}
]'
kubectl -n backops get pvc signal-cli-data \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName
```

## Compatibility and endpoint checks

For each move, add a temporary `ExternalName` Service in the old namespace
only after the target has passed its gates and the old Service has been retired
or deliberately switched. Record the old Service manifest and arrange the
handoff so an old Application cannot recreate it.

| Legacy Service | ExternalName target | Port to preserve |
| --- | --- | --- |
| `home-keep.home-keep` | `home-keep.dimora.svc.cluster.local` | 8080 |
| `api-server.iot` | `api-server.pi-mix.svc.cluster.local` | 8080 |
| `mosquitto.iot` | `mosquitto.pi-mix.svc.cluster.local` | 1883 |
| `ingestor-internal.database` | `ingestor-internal.pi-mix.svc.cluster.local` | 8080, 8090 |
| `labops.labops` | `labops.backops.svc.cluster.local` | 8080 |
| `signal-api.integrations` | `signal-api.backops.svc.cluster.local` | 8080 |
| `litellm.gateway` | `litellm.llm-router.svc.cluster.local` | 4000 |
| `opencode.opencode` | `opencode.llm-router.svc.cluster.local` | 4096 |
| `ollama.llms` | `ollama.llm-router.svc.cluster.local` | 11434 |

Use `type: ExternalName` and the fully qualified target, with no selector. DNS
aliases do not translate ports, preserve a Service ClusterIP or fix TLS
hostname checks. Use the canonical target for TLS clients if certificate
validation requires it. Verify DNS and a real request from the old caller under
its NetworkPolicy. Allow ingress to the new pods from the actual calling
namespaces. Retire each shim once no old caller needs it.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-server
  namespace: iot
spec:
  type: ExternalName
  externalName: api-server.pi-mix.svc.cluster.local
  ports:
    - name: http
      port: 8080
```

For LAN-facing routes, add a temporary hostname to the new ingress and keep
the old canonical route until the checks pass. Verify DNS from a LAN client,
verify the rendered ingress backends and EndpointSlices, and request the new
hostname through Traefik. Kube LAN DNS already serves a wildcard A record under
`.pi`; check the expected LAN address rather than adding conflicting records.
Use the matching protocol, trusted CA and temporary host certificate for TLS
checks. Keep credentials out of command lines, shell history and verification
output. Check `dimora-new.pi`, `pi-mix-new.pi`, `labops-new.pi` and
`opencode-new.pi` during their respective phases.

## Rollback

Stop at the first failed gate. Disable any pending sync operation, scale down
the new writer or device consumer, restore the original Service and ingress
routing, and resume the last-known-good workload with its captured replica
count. Use the retained private manifest snapshot or a reviewed reachable
revision for the legacy Argo CD source. Keep pruning off.

For moved storage, stop the new consumer and reverse the retained-PV procedure,
prebinding the original claim name and namespace to the same PV. If the new
version changed the on-disk schema, verify backwards compatibility before
starting the old consumer or restore the matching snapshot. Reverse any shim
in the affected traffic path before bringing back its previous Service.

For Redis rollback, stop the migrated clients using the new ACL users, restore
the previous ACL Secret through the authorized vault path, wait for projection,
and repeat `ACL LOAD` and the legacy connection checks. Migration 004 adds
tables used by the canonical ledger. Leave them in place during application
rollback and preserve any writes already accepted. Restore PostgreSQL from
backup only under a separately reviewed data recovery plan. Repeat the
original endpoint, storage and data checks before closing the window.

- [Argo CD selective sync](https://argo-cd.readthedocs.io/en/stable/user-guide/selective_sync/)
- [Kubernetes PersistentVolume reclaim and reservation](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
