# Incident Runbook: Service Slowdown

## 1. Purpose

Diagnose and resolve a service that is **up but slow** — high latency, timeouts under load, or degraded throughput. For full outage use `service-outage.md`.

## 2. Scope

- **Applies to:** any Agentcis service in `staging`/`production` exhibiting elevated latency.
- **Out of scope:** complete unavailability, functional errors (`app-errors.md`).

## 3. Severity & Impact

| Field | Value |
|---|---|
| Severity | `P2` (degraded UX) / `P1` (critical flow timing out) |
| Impact | Slow responses, intermittent timeouts |
| Incident channel | `<slack-channel>` |

## 4. Repo Mapping

Look up the service in `service-inventory.md` for namespace / values file / chart. Resource limits, HPA, and probes all live in the **GitOps values file**.

## 5. Detection

- Latency / p95 alert
- Gateway 504 (upstream timeout) spikes
- HPA at `maxReplicas`
- User reports of slowness

## 6. First Place to Check

```bash
kubectl get pods -n <namespace> -o wide
kubectl top pod -n <namespace>            # CPU/mem pressure
kubectl get hpa -n <namespace>            # scaled to max?
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -20
```

## 7. Diagnosis

| Signal | Likely cause | Where to look |
|---|---|---|
| CPU near limit + HPA maxed | under-provisioned / traffic spike | `hpa` + `resources` in values |
| Memory climbing, restarts | leak / GC / OOM near limit | `resources.limits.memory`, logs |
| Slow but low CPU | downstream dependency latency | Dragonfly/DB/LavinMQ |
| Many pods, still slow | DB/cache bottleneck (shared) | `dependencies/dragonfly.md` |
| 504 at gateway only | ALB target timeout / health flapping | `infrastructure/ingress-or-gateway.md` |

Dependency latency checks:
```bash
# Dragonfly responsiveness
kubectl exec -it deploy/<deployment> -n <namespace> -- \
  redis-cli -h dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local -p 6379 --latency
# App logs for slow queries / timeouts
kubectl logs deploy/<deployment> -n <namespace> --tail=200 | grep -iE "slow|timeout|deadlock"
```

## 8. Resolution

1. **Scale out (fast mitigation):** raise `hpa.maxReplicas` / `replicaCount` in the values file, commit, sync.
   ```bash
   kubectl scale deployment/<deployment> -n <namespace> --replicas=<n>   # temporary; reconcile in Git
   ```
2. **Raise resources:** bump `resources.requests/limits` in values if throttled/OOM-near.
3. **Fix dependency:** if Dragonfly/DB is the bottleneck, follow `dependencies/dragonfly.md` (memory eviction, connections).
4. **Gateway timeouts:** adjust target-group health/timeout config (`infrastructure/ingress-or-gateway.md`).
5. **Bad release:** if slowness began at a deploy, roll back (`templates/rollback-template.md`).

> Temporary `kubectl scale`/edits drift from Git and will be reverted by self-heal — persist the change in the GitOps values file.

## 9. Rollback

If a release introduced the regression, revert per `templates/rollback-template.md`.

## 10. Verification

- [ ] p95 latency back to baseline on dashboards
- [ ] HPA not pinned at max; CPU/mem within limits
- [ ] No 504s at gateway
- [ ] Dependency latency normal
- [ ] Argo CD `Synced` + `Healthy` after any values change

## 11. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | mitigation in progress |
| L2 | Service owner | app-level perf (queries/code) |
| L3 | Platform lead | shared dependency / cluster capacity |

## 12. Post-Incident

- [ ] Capacity/limits reviewed and persisted in Git
- [ ] Alert thresholds validated

---

**Last updated:** 2026-06-09
