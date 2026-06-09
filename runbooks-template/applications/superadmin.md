# Service Runbook: SuperAdmin (Frontend / API / Consumer)

## 1. Purpose

Internal super-admin platform for managing tenants, plans, and platform operations. Three tiers: frontend, API, and a consumer for async tasks. Internal-facing (lower user-blast-radius, but admin-critical).

## 2. Scope

- **In scope:** `superadmin-frontend`, `superadmin-api`, `superadmin-consumer` in `agentcisapp-superadmin`.
- **Out of scope:** tenant-facing apps.

## 3. Service Summary

| Field | Value |
|---|---|
| Services | superadmin-frontend (FE), superadmin-api (BE), superadmin-consumer (worker) |
| Type | frontend + api + consumer |
| Tier | P2 (internal admin) |
| Source repo | `agentcis-super-admin` |

## 4. Repository & Deployment Mapping

| Concern | Frontend | API | Consumer |
|---|---|---|---|
| Argo CD app name | `superadmin-frontend` | `superadmin-api` | `superadmin-consumer` |
| Chart | `frontend` | `backend` | `consumer` |
| Values file (`apps/superadmin/`) | `superadmin-fe.yml` | `superadmin-api.yml` | `superadmin-consumer.yml` |
| Manifest | `application/services/superadmin.yml` | same | same |
| Namespace | `agentcisapp-superadmin` | same | same |

> Source repo `agentcis-super-admin`. Charts under `helm-charts/self-managed/`. Paths apply to `staging` + `production`.

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | cache/queue | `dependencies/dragonfly.md` |
| MySQL | admin/tenant data | — |
| External Secrets | credentials | `dependencies/external-secrets.md` |
| NFS | logs | `infrastructure/nfs-storage.md` |
| Gateway/HTTPRoute | routing | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n agentcisapp-superadmin
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Admin UI down | FE pod / routing | FE pod, gateway |
| API 5xx | DB/cache/bad release | API logs, deps |
| Async admin tasks stuck | consumer down / Dragonfly | consumer pod, `dependencies/dragonfly.md` |
| CrashLoop | startup failure | `kubectl logs --previous` |

## 8. Detection

Admin team reports of failures, 5xx on superadmin routes, stuck admin background tasks.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-superadmin -o wide
kubectl logs deploy/superadmin-api -n agentcisapp-superadmin --tail=200
kubectl logs deploy/superadmin-consumer -n agentcisapp-superadmin --tail=200
argocd app get superadmin-api
```

## 10. Resolution Steps

1. Identify tier (FE/API/consumer).
2. Dependency → `dependencies/`; consumer backlog → restart consumer.
3. Transient → `kubectl rollout restart deployment/<deploy> -n agentcisapp-superadmin`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync superadmin-api    # or -frontend / -consumer, after reverting values
kubectl rollout undo deployment/<deploy> -n agentcisapp-superadmin   # emergency
```

## 12. Verification

- [ ] FE + API + consumer pods Running/Ready
- [ ] Admin login + a key admin action works
- [ ] Async tasks processing
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | superadmin team | admin logic |
| L3 | Platform lead | dependency-wide |

## 14. References

`service-inventory.md`, `dependencies/dragonfly.md`, `dependencies/external-secrets.md`

---

**Last updated:** 2026-06-09
