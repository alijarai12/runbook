# Service Runbook: Onboarding Microservice

## 1. Purpose

Onboarding microservice (frontend + API) guiding new tenants/users through setup. Outage blocks onboarding flows but not existing-user core app.

## 2. Scope

- **In scope:** `onboarding-frontend` and `onboarding-api` in `microservice-onboarding`.
- **Out of scope:** registration API (`applications/agentcisapp-registration-api.md`).

## 3. Service Summary

| Field | Value |
|---|---|
| Services | onboarding-frontend (FE), onboarding-api (BE) |
| Type | frontend + api (Laravel) |
| Tier | P2 |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Frontend | API |
|---|---|---|
| Argo CD app name | `onboarding-frontend` | `onboarding-api` |
| Chart | `helm-charts/self-managed/frontend` | `helm-charts/self-managed/backend` |
| Values file (`apps/microservice/`) | `onboarding-fe.yml` | `onboarding-api.yml` |
| Manifest | `application/services/onboarding.yml` | same |
| Namespace | `microservice-onboarding` | `microservice-onboarding` |

> Paths apply to both `staging` and `production` (swap env). Source repo `agentcis-app`.

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Authentication microservice | login gate | `applications/microservice-authentication.md` |
| Dragonfly | cache/queue | `dependencies/dragonfly.md` |
| MySQL | onboarding state | — |
| External Secrets | credentials | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | FE/API routing | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-onboarding
```
Probe paths per values files.

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| FE loads blank / 5xx | frontend pod / build / routing | FE pod, gateway |
| API errors mid-onboarding | DB/cache/secret/bad release | API logs, deps |
| Auth redirect loop | auth microservice issue | `applications/microservice-authentication.md` |
| CrashLoop | startup failure | `kubectl logs --previous` |

## 8. Detection

Onboarding step failures, 5xx on onboarding routes, user reports of stuck signup.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-onboarding -o wide
kubectl logs deploy/onboarding-api -n microservice-onboarding --tail=200
kubectl logs deploy/onboarding-frontend -n microservice-onboarding --tail=100
argocd app get onboarding-api
```

## 10. Resolution Steps

1. Identify FE vs API fault.
2. Dependency → relevant `dependencies/` runbook; auth → auth runbook.
3. Transient → `kubectl rollout restart deployment/<deploy> -n microservice-onboarding`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync onboarding-api      # or onboarding-frontend, after reverting values
kubectl rollout undo deployment/<deploy> -n microservice-onboarding   # emergency
```

## 12. Verification

- [ ] FE + API pods Running/Ready
- [ ] Onboarding flow completes end-to-end
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | onboarding/backend team | flow/logic |
| L3 | Platform lead | dependency-wide |

## 14. References

`service-inventory.md`, `applications/microservice-authentication.md`

---

**Last updated:** 2026-06-09
