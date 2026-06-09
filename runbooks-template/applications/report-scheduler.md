# Service Runbook: Report Scheduler Microservice

## 1. Purpose

Report scheduler microservice (frontend + API) for scheduling and generating reports. Outage delays/blocks scheduled and on-demand reports.

## 2. Scope

- **In scope:** `report-scheduler-frontend` and `report-scheduler-api` in `microservice-report-scheduler`.
- **Out of scope:** report queue consumers (`applications/queue-consumers.md`) and cron schedulers.

## 3. Service Summary

| Field | Value |
|---|---|
| Services | report-scheduler-frontend (FE), report-scheduler-api (BE) |
| Type | frontend + api (Laravel) |
| Tier | P2/P3 |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Frontend | API |
|---|---|---|
| Argo CD app name | `report-scheduler-frontend` | `report-scheduler-api` |
| Chart | `helm-charts/self-managed/frontend` | `helm-charts/self-managed/backend` |
| Values file (`apps/microservice/`) | `report-scheduler-fe.yml` | `report-scheduler-api.yml` |
| Manifest | `application/services/report-scheduler.yml` | same |
| Namespace | `microservice-report-scheduler` | `microservice-report-scheduler` |

> Paths apply to `staging` and `production` (swap env).

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Report queue consumers | `report`/`report-custom` queues | `applications/queue-consumers.md` |
| Cron schedulers | trigger scheduled reports | `applications/queue-consumers.md` |
| Dragonfly | cache/queue | `dependencies/dragonfly.md` |
| MySQL | report definitions/results | — |
| NFS | generated report files / logs | `infrastructure/nfs-storage.md` |
| External Secrets | credentials | `dependencies/external-secrets.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-report-scheduler
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Reports never generated | consumer/cron down | `applications/queue-consumers.md` |
| Report files missing | NFS issue | `infrastructure/nfs-storage.md` |
| API 5xx | DB/cache/bad release | API logs, deps |
| CrashLoop | startup failure | `kubectl logs --previous` |

## 8. Detection

Missing/late reports, generation failures in logs, 5xx on report routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-report-scheduler -o wide
kubectl logs deploy/report-scheduler-api -n microservice-report-scheduler --tail=200
kubectl get pods -n agentcisapp-queue-consumer | grep report
argocd app get report-scheduler-api
```

## 10. Resolution Steps

1. Distinguish API fault vs report generation pipeline (consumers/cron).
2. Generation backlog → `applications/queue-consumers.md`; file storage → `infrastructure/nfs-storage.md`.
3. Transient → `kubectl rollout restart deployment/<deploy> -n microservice-report-scheduler`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync report-scheduler-api    # or -frontend, after reverting values
kubectl rollout undo deployment/<deploy> -n microservice-report-scheduler   # emergency
```

## 12. Verification

- [ ] FE + API pods Running/Ready
- [ ] A scheduled/on-demand report generates successfully
- [ ] Report files written to NFS
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | reporting/backend team | generation logic |
| L3 | Platform lead | queue/NFS-wide |

## 14. References

`service-inventory.md`, `applications/queue-consumers.md`, `infrastructure/nfs-storage.md`

---

**Last updated:** 2026-06-09
