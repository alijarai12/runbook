# Incident Runbook: Service Outage

## 1. Purpose

Restore a service that is **completely down** (users get errors/timeouts, pods not serving, or an Argo CD app is `Degraded`). For "slow but up" use `service-slowdown.md`; for functional errors use `app-errors.md`.

## 2. Scope

- **Applies to:** any Agentcis service in `staging` or `production`.
- **Out of scope:** partial degradation, single-endpoint errors, deploy-only failures (`deployment-failure.md`).

## 3. Severity & Impact

| Field | Value |
|---|---|
| Severity | `P1` (production user-facing) / `P2` (staging or internal) |
| Impact | Service unavailable to users |
| Incident channel | `<slack-channel>` |

## 4. Repo Mapping

Identify the service in `service-inventory.md`, then note its: namespace, Argo CD app, values file (`gitops-values/<env>/apps/...`), chart (`helm-charts/self-managed/<chart>`), source repo.

## 5. Detection

- 5xx / connection timeouts at the gateway hostname
- Synthetic/health-check alert firing
- Argo CD app `Missing` / `Degraded`
- `kubectl get pods` shows 0 `Ready`

## 6. First Place to Check (triage order)

```bash
# 1) Confirm environment/context
kubectl config current-context
# 2) Pods & events for the service
kubectl get pods -n <namespace> -o wide
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30
# 3) Argo CD app status
argocd app get <argocd-app-name>
# 4) Is it the gateway or the pods? (user-facing services)
kubectl get httproute -n <namespace>
```

Decision: are pods `Running/Ready`?
- **No pods / not Ready** → Section 7A (workload).
- **Pods Ready but external 5xx** → Section 7B (routing/gateway) + `infrastructure/ingress-or-gateway.md`.

## 7. Diagnosis & Resolution

### 7A. Workload is down

```bash
kubectl describe pod <pod> -n <namespace>          # check Events / reason
kubectl logs <pod> -n <namespace> --tail=200
kubectl logs <pod> -n <namespace> --previous --tail=200
```

| Pod state | Cause | Action |
|---|---|---|
| `ImagePullBackOff` | bad/missing image tag | verify `image.tag` in values vs ECR; fix tag in GitOps, sync. See `deployment-failure.md`. |
| `CrashLoopBackOff` | app/startup/secret error | read logs; check `startupCommand`, External Secret, dependency. |
| `Pending` | no schedulable node / resources | `kubectl describe pod` events; `kubectl get nodes`; see `infrastructure/kubernetes.md`. |
| `ContainerCreating` (stuck) | volume/NFS mount failure | see `infrastructure/nfs-storage.md`. |
| `0/N Ready`, running | readiness probe failing or dependency down | check dependency (`dependencies/dragonfly.md`), probe path. |

Common quick remediations:
```bash
# Force a clean restart (only if config is correct)
kubectl rollout restart deployment/<deployment> -n <namespace>
kubectl rollout status deployment/<deployment> -n <namespace>
```
If a recent deploy caused it → roll back (`templates/rollback-template.md`).

### 7B. Pods healthy but service unreachable

```bash
# Internal reachability test (bypass gateway)
kubectl run curl-tmp --rm -it --image=curlimages/curl -n <namespace> -- \
  curl -sS -o /dev/null -w "%{http_code}\n" http://<svc>.<namespace>.svc.cluster.local:<port><health-path>
```
- Internal OK, external fails → routing/gateway issue → `infrastructure/ingress-or-gateway.md` (check HTTPRoute, ALB target group health).
- Internal also fails → back to 7A (readiness / app).

## 8. Check Shared Dependencies (if multiple services down)

If several services are down at once, suspect a platform dependency:
```bash
kubectl get pods -n agentcisapp-self-hosted        # Dragonfly, external-secrets
kubectl get pods -n gateways-agentcisapp           # Gateway
kubectl get nodes                                  # node-level outage
```
See `architecture/dependency-map.md` for blast radius and the matching `dependencies/` runbook.

## 9. Rollback

If the outage started right after a deploy, revert per `templates/rollback-template.md`:
```bash
# GitOps revert preferred; emergency:
kubectl rollout undo deployment/<deployment> -n <namespace>
```

## 10. Verification

- [ ] Pods `Running` and `Ready`
- [ ] Argo CD app `Synced` + `Healthy`
- [ ] Health endpoint returns 200 (internal + external)
- [ ] ALB target group healthy
- [ ] Error rate back to baseline; key user flow works

## 11. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | immediately |
| L2 | Service owner | app/code root cause, >15 min unresolved |
| L3 | Platform lead | node/cluster/dependency outage, data risk |

## 12. Post-Incident

- [ ] Timeline + root cause documented
- [ ] Follow-up actions ticketed (probe tuning, alerts, capacity)

---

**Last updated:** 2026-06-09
