# Service Runbook: Microservices Set

## Purpose

This runbook is used to troubleshoot and operate Agentcis microservices in staging and production.

Microservices covered:

- Onboarding
- SMS Campaign
- Report Scheduler
- Data Import
- Email Summary

---

## Scope

Applies to:

- Microservice frontend apps
- Microservice API apps
- Microservice consumers where applicable

Environments:

- Staging
- Production

Does not apply to:

- Parent Set
- Authentication
- Queue Consumers
- SuperAdmin
- Agentcis V2

---

## Service Details

| Item | Value |
|---|---|
| Source repo | `agentcis-app` |
| GitOps manifest path | `apps/<env>/application/services/*.yml` |
| Values path | `gitops-values/<env>/apps/microservice/*.yml` |
| Frontend chart | `helm-charts/self-managed/frontend` |
| Backend chart | `helm-charts/self-managed/backend` |
| Consumer chart | `helm-charts/self-managed/consumer` |
| Runbook owner | DevOps Team |

---

## Services Covered

| Service | Namespace | Manifest | Argo CD Applications | Values files (`gitops-values/<env>/apps/microservice/`) |
|---|---|---|---|---|
| Onboarding | `microservice-onboarding` | `onboarding.yml` | onboarding-frontend, onboarding-api | onboarding-fe.yml, onboarding-api.yml |
| SMS Campaign | `microservice-sms-campaign` | `sms-campaign.yml` | sms-campaign-frontend, sms-campaign-api | sms-campaign-fe.yml, sms-campaign-api.yml |
| Report Scheduler | `microservice-report-scheduler` | `report-scheduler.yml` | report-scheduler-frontend, report-scheduler-api | report-scheduler-fe.yml, report-scheduler-api.yml |
| Data Import | `microservice-data-import` | `data-import.yml` | data-import-frontend, data-import-api, data-import-consumer | data-import-fe.yml, data-import-api.yml, data-import-consumer.yml |
| Email Summary | `microservice-email-summary` | `email-summary.yml` | email-summary-frontend, email-summary-api | email-summary-fe.yml, email-summary-api.yml |

> Each service typically has a frontend app (chart `frontend`) and an API app (chart `backend`); Data Import additionally has a consumer app (chart `consumer`). Use the specific Argo CD application name with `argocd app get/sync`.

---

## Dependencies

| Dependency | Purpose | Related Runbook |
|---|---|---|
| Database | Service data | `dependencies/database.md` |
| Dragonfly | Cache / sessions / jobs | `dependencies/dragonfly-cache.md` |
| Gateway | Public access | `infrastructure/ingress-gateway.md` |
| Kubernetes | Runtime platform | `infrastructure/kubernetes.md` |
| Argo CD | Deployment management | `infrastructure/argocd.md` |

---

## Common Symptoms

- Frontend not loading
- API returning 5xx errors
- Slow response
- Pod CrashLoopBackOff
- Data import stuck
- Reports not generated
- SMS campaign not processing

---

## Quick Checks

```bash
kubectl get pods -n <namespace>

kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30

argocd app get <app-name>

kubectl logs <pod-name> -n <namespace> --tail=100
```

---

## Troubleshooting Order

```text
Gateway
    ↓
Frontend / API Pod Health
    ↓
Application Logs
    ↓
Dragonfly
    ↓
Database
```

---

## Diagnosis

| Symptom              | First Check                      |
| -------------------- | -------------------------------- |
| Frontend not loading | Frontend pod + Gateway/route     |
| API 5xx              | API application logs             |
| Slow response        | CPU/Memory, Dragonfly, Database  |
| Data import stuck    | data-import-consumer logs        |
| Reports not generated| report-scheduler-api logs        |
| SMS not processing   | sms-campaign-api logs            |
| CrashLoopBackOff     | Pod events + logs                |

---

## Resolution

Identify the affected service and namespace, then:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl rollout restart deployment/<deployment-name> -n <namespace>
```

If the issue began after a deployment, follow `operations/rollback.md`.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <app-name>
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

After emergency rollback, correct the GitOps state so Argo CD does not re-apply the bad version.

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD app is `Synced` and `Healthy`
* Frontend loads and API responds
* No errors in logs

```bash
kubectl get pods -n <namespace>
argocd app get <app-name>
```

---

## Escalation

Escalate if:

* A microservice remains unavailable in production
* Data import/report jobs are failing or lost
* Database corruption is suspected

| Role         | Contact                 |
| ------------ | ----------------------- |
| DevOps Team  | Current DevOps Engineer |
| Backend Team | Backend Team Lead       |

---

## Related Runbooks

* `dependencies/database.md`
* `dependencies/dragonfly-cache.md`
* `infrastructure/argocd.md`
* `infrastructure/ingress-gateway.md`
* `operations/rollback.md`

---

**Last Updated:** 2026-06-09