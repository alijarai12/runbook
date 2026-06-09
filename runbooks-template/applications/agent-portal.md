# Service Runbook: Agent Portal & Sub Agent Portal

## 1. Purpose

Agent-facing portals: the **agent portal** and **sub agent portal** (each frontend + API). Outage blocks agents/sub-agents from their workspace.

## 2. Scope

- **In scope:** `agent-portal-frontend`/`agent-portal-api` (`microservice-agent-portal`) and `sub-agent-portal-*` (`microservice-sub-agent-portal`).
- **Out of scope:** main client app (parent API).

## 3. Service Summary

| Field | Value |
|---|---|
| Services | agent-portal (FE/API), sub-agent-portal (FE/API) |
| Type | frontend + api |
| Tier | P2 |
| Source repo | `agentcis-agent-portal` (built into `agentcis-app` microservice deploys) |

## 4. Repository & Deployment Mapping

| Concern | Agent Portal | Sub Agent Portal |
|---|---|---|
| Namespace | `microservice-agent-portal` | `microservice-sub-agent-portal` |
| Manifest | `application/services/agent-portal.yml` | `application/services/sub-agent-portal.yml` |
| FE Argo app / values | `agent-portal-frontend` / `agent-portal-fe.yml` | `sub-agent-portal-frontend` / `sub-agent-portal-fe.yml` |
| API Argo app / values | `agent-portal-api` / `agent-portal-api.yml` | `sub-agent-portal-api` / `sub-agent-portal-api.yml` |
| Charts | `frontend` / `backend` | `frontend` / `backend` |

> Values under `gitops-values/<env>/apps/microservice/`. Source repo `agentcis-agent-portal`.

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Authentication microservice | login | `applications/microservice-authentication.md` |
| Parent/Core API | data | `applications/agentcisapp-parent-api.md` |
| Dragonfly | cache | `dependencies/dragonfly.md` |
| External Secrets | credentials | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | routing | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-agent-portal
kubectl get pods,deploy,hpa -n microservice-sub-agent-portal
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Portal won't load | FE pod / routing | FE pod, gateway |
| API errors after login | auth/core API/dependency | auth + parent API runbooks |
| Data missing | upstream core API issue | `applications/agentcisapp-parent-api.md` |
| CrashLoop | startup failure | `kubectl logs --previous` |

## 8. Detection

Agent reports of portal down/errors, 5xx on portal routes, login failures.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-agent-portal -o wide
kubectl logs deploy/agent-portal-api -n microservice-agent-portal --tail=200
kubectl logs deploy/agent-portal-frontend -n microservice-agent-portal --tail=100
argocd app get agent-portal-api
```
(Repeat with `microservice-sub-agent-portal` / `sub-agent-portal-*` for the sub portal.)

## 10. Resolution Steps

1. Identify FE vs API vs upstream (auth/core).
2. Upstream → relevant runbook; dependency → `dependencies/`.
3. Transient → `kubectl rollout restart deployment/<deploy> -n <namespace>`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync agent-portal-api     # or sub-agent-portal-*/frontend, after reverting values
kubectl rollout undo deployment/<deploy> -n <namespace>   # emergency
```

## 12. Verification

- [ ] FE + API pods Running/Ready (both portals as applicable)
- [ ] Agent can log in and load workspace
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agent-portal team | portal logic |
| L3 | Platform lead | auth/core/dependency-wide |

## 14. References

`service-inventory.md`, `applications/microservice-authentication.md`, `applications/agentcisapp-parent-api.md`

---

**Last updated:** 2026-06-09
