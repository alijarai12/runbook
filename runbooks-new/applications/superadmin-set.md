# Service Runbook: SuperAdmin Set

## Purpose

This runbook is used to troubleshoot and operate the SuperAdmin services in staging and production.

The SuperAdmin platform provides administrative access and management capabilities for the Agentcis platform.

---

## Scope

Applies to:

- SuperAdmin Frontend
- SuperAdmin API
- SuperAdmin Consumer

Environments:

- Staging
- Production

Namespace:

- `agentcisapp-superadmin`

---

## Service Details

| Item            | Value                                                |
| --------------- | ---------------------------------------------------- |
| Source repo     | `agentcis-super-admin`                               |
| Namespace       | `agentcisapp-superadmin`                             |
| GitOps manifest | `apps/<env>/application/services/superadmin.yml`     |
| Values dir      | `gitops-values/<env>/apps/superadmin/`               |
| Runbook owner   | DevOps Team                                          |

| Argo CD Application | Role     | Chart    | Values file             |
| ------------------- | -------- | -------- | ----------------------- |
| superadmin-frontend | Frontend | frontend | superadmin-fe.yml       |
| superadmin-api      | API      | backend  | superadmin-api.yml      |
| superadmin-consumer | Consumer | consumer | superadmin-consumer.yml |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| Database | Admin data |
| Dragonfly | Cache and sessions |
| Kubernetes | Runtime platform |
| Argo CD | Deployment management |
| Gateway | External access |

---

## Common Symptoms

- Admin portal unavailable
- Admin login failure
- API 5xx errors
- Consumer not processing jobs
- Slow admin dashboard

---

## Quick Checks

```bash
kubectl get pods -n agentcisapp-superadmin

argocd app get superadmin-api

kubectl logs <pod-name> -n agentcisapp-superadmin --tail=100

kubectl get events -n agentcisapp-superadmin --sort-by=.lastTimestamp | tail -30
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
    ↓
Consumer
```

---

## Diagnosis

| Symptom               | First Check                 |
| --------------------- | --------------------------- |
| Admin portal down     | superadmin-frontend pod + Gateway |
| Admin login failure   | superadmin-api logs         |
| API 5xx               | superadmin-api logs         |
| Jobs not processing   | superadmin-consumer logs    |
| Slow dashboard        | CPU/Memory, Dragonfly, Database |

---

## Resolution

```bash
kubectl describe pod <pod-name> -n agentcisapp-superadmin
kubectl rollout restart deployment/<deployment-name> -n agentcisapp-superadmin
```

If the issue began after a deployment, follow `operations/rollback.md`.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync superadmin-api
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n agentcisapp-superadmin
```

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD apps are `Synced` and `Healthy`
* Admin login and dashboard work
* Consumer is processing jobs

```bash
kubectl get pods -n agentcisapp-superadmin
argocd app get superadmin-api
```

---

## Escalation

Escalate if:

* Admin platform remains unavailable in production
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
* `operations/rollback.md`
* `incidents/service-outage.md`

---

**Last Updated:** 2026-06-09