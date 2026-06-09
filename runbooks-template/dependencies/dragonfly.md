# Dependency Runbook: Dragonfly (Cache & Laravel Queue)

## 1. Purpose

Operate and troubleshoot Dragonfly, the Redis-compatible store used by Agentcis Laravel apps for **caching, sessions, and the queue backend**. A Dragonfly outage is platform-wide (P1).

## 2. Scope

- **Applies to:** Dragonfly instance + operator serving all Laravel apps/consumers.
- **Out of scope:** AMQP messaging for v2 Rust services (`dependencies/lavinmq.md`).

## 3. Summary

| Field | Value |
|---|---|
| Component | Dragonfly (Redis-compatible) |
| Namespace | `agentcisapp-self-hosted` (operator in `dragonfly-operator-system`) |
| In-cluster DNS | `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local` |
| Ports | `6379` (redis), `9999` (admin) |
| Argo CD apps | `agentcisapp-dragonfly-cache`, `dragonfly-operator` |
| Used by | Laravel `REDIS_HOST` + `QUEUE_REDIS_HOST` in every service `startupCommand` |

## 4. Repo Mapping

| Concern | Path |
|---|---|
| Helm chart | `GH-infra-and-k8s-charts-central/helm-charts/public/dragonflyoss` |
| Values | `gitops-values/<env>/apps/third-party-services/dragonfly-cache-agentcisapp.yml` |
| Argo CD manifest | `apps/<env>/external-service/caching-dragonfly.yml` |
| Operator source | `github.com/dragonflydb/dragonfly-operator` (manifests) |

Key values: `replicas: 2`, `--maxmemory` (~1.3 GB), `--cache_mode=true`, eviction flags, NodePort service on `6379`, node affinity `type=default-server-worker` + pod anti-affinity.

## 5. Dependencies

- Kubernetes nodes labelled `type=default-server-worker`
- Dragonfly operator (CRD `Dragonfly`)

## 6. Health Checks

```bash
kubectl get pods -n agentcisapp-self-hosted -l app.kubernetes.io/name=dragonfly -o wide
kubectl get dragonfly -n agentcisapp-self-hosted
kubectl logs -n agentcisapp-self-hosted <dragonfly-pod> --tail=100
# Connectivity / latency from an app pod
kubectl run redis-tmp --rm -it --image=redis:7-alpine -n agentcisapp-self-hosted -- \
  redis-cli -h dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local -p 6379 PING
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| App `connection refused` to cache | Dragonfly pods down / svc issue | pods in `agentcisapp-self-hosted` |
| Queue jobs not processing | queue backend (Dragonfly) unreachable | PING + consumers (`applications/queue-consumers.md`) |
| Evictions / cache misses spike | `--maxmemory` hit | `INFO memory`, eviction flags |
| Pod won't schedule | node affinity / anti-affinity unsatisfiable | node labels, node count vs `replicas` |
| Operator errors | CRD/operator down | `dragonfly-operator-system` pods |

## 8. Detection

- Multiple Laravel services erroring with Redis/connection errors simultaneously
- Queue depth growing, jobs stalled
- Cache-related latency alerts

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-self-hosted
kubectl describe dragonfly dragonfly-cache -n agentcisapp-self-hosted
kubectl exec -it <dragonfly-pod> -n agentcisapp-self-hosted -- \
  redis-cli -p 6379 INFO | grep -E "used_memory_human|evicted_keys|connected_clients"
kubectl -n dragonfly-operator-system logs deploy/dragonfly-operator-controller-manager --tail=100
```

## 10. Resolution

1. **Pods down:** check events/affinity; ensure enough labelled nodes for `replicas`. Re-sync the Argo CD app if drifted.
2. **Memory pressure/evictions:** raise `--maxmemory` (and node memory) in values; commit; sync. Cache-mode eviction is expected behavior, not data loss.
3. **Operator issue:** restart operator; re-sync `dragonfly-operator`.
4. **Restart instance (last resort):** deleting the Dragonfly pod loses cache (rebuilds on demand) — acceptable for cache, but **queue jobs in-flight may be lost**; coordinate.
   ```bash
   kubectl delete pod <dragonfly-pod> -n agentcisapp-self-hosted
   ```

All sizing/config changes go through the GitOps values file.

## 11. Rollback

Revert the Dragonfly values commit and sync (`templates/rollback-template.md`).

## 12. Verification

- [ ] Dragonfly pods `Running`/`Ready`; `Dragonfly` CR healthy
- [ ] `PING` returns `PONG`
- [ ] App Redis errors cleared; queue jobs processing
- [ ] `evicted_keys` not runaway; memory within limit
- [ ] Argo CD app `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | connectivity/restart |
| L2 | Platform lead | memory/affinity/operator tuning |
| L3 | Data/app owner | queue data-loss decisions |

---

**Last updated:** 2026-06-09
