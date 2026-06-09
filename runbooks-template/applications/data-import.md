# Service Runbook: Data Import Microservice

## 1. Purpose

Data import microservice (frontend + API + consumer) for bulk imports/migrations into Agentcis. The consumer processes import jobs asynchronously.

## 2. Scope

- **In scope:** `data-import-frontend`, `data-import-api`, `data-import-consumer` in `microservice-data-import`.
- **Out of scope:** global queue consumers in `agentcisapp-queue-consumer`.

## 3. Service Summary

| Field | Value |
|---|---|
| Services | data-import-frontend (FE), data-import-api (BE), data-import-consumer (worker) |
| Type | frontend + api + consumer (Laravel) |
| Tier | P2/P3 |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Frontend | API | Consumer |
|---|---|---|---|
| Argo CD app name | `data-import-frontend` | `data-import-api` | `data-import-consumer` |
| Chart | `frontend` | `backend` | `consumer` |
| Values file (`apps/microservice/`) | `data-import-fe.yml` | `data-import-api.yml` | `data-import-consumer.yml` |
| Manifest | `application/services/data-import.yml` | same | same |
| Namespace | `microservice-data-import` | same | same |

> Charts under `helm-charts/self-managed/`. Paths apply to `staging` + `production` (swap env).

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | queue backend for import jobs | `dependencies/dragonfly.md` |
| MySQL | imported data target | — |
| NFS | uploaded files / logs | `infrastructure/nfs-storage.md` |
| External Secrets | credentials | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | FE/API routing | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-data-import
```
> Consumer typically has probes disabled (worker). Verify it is `Running` and processing.

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Imports stuck/queued | consumer down or Dragonfly | consumer pod, `dependencies/dragonfly.md` |
| Upload fails | NFS / file size / API | `infrastructure/nfs-storage.md`, API logs |
| Partial import / errors | data validation / DB | consumer logs |
| CrashLoop | startup failure | `kubectl logs --previous` |

## 8. Detection

Imports not completing, upload errors, growing job backlog, 5xx on import routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-data-import -o wide
kubectl logs deploy/data-import-consumer -n microservice-data-import --tail=200
kubectl logs deploy/data-import-api -n microservice-data-import --tail=200
argocd app get data-import-consumer
```

## 10. Resolution Steps

1. If jobs queued but not processing → restart/scale the consumer; check Dragonfly.
   ```bash
   kubectl rollout restart deployment/data-import-consumer -n microservice-data-import
   ```
2. Upload/file issues → `infrastructure/nfs-storage.md`.
3. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync data-import-api      # or -consumer / -frontend, after reverting values
kubectl rollout undo deployment/<deploy> -n microservice-data-import   # emergency
```

## 12. Verification

- [ ] FE + API + consumer pods Running/Ready
- [ ] A test import processes to completion
- [ ] Job backlog draining
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | data/backend team | import logic / data integrity |
| L3 | Platform lead | queue/NFS/DB-wide |

## 14. References

`service-inventory.md`, `applications/queue-consumers.md`, `dependencies/dragonfly.md`

---

**Last updated:** 2026-06-09
