# Service Runbook: Authentication Microservice

## 1. Purpose

Authentication microservice for Agentcis (login/token/identity). An outage blocks logins across dependent apps — treat as P1.

## 2. Scope

- **In scope:** `microservice-authentication-api` in namespace `microservice-authentication`.
- **Out of scope:** per-app authorization logic in other services.

## 3. Service Summary

| Field | Value |
|---|---|
| Service name | authentication microservice |
| Type | api (Laravel) |
| Tier | P1 (auth gate) |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Staging | Production |
|---|---|---|
| App source repo | `agentcis-app` | `agentcis-app` |
| Helm chart | `helm-charts/self-managed/backend` | same |
| Argo CD app manifest | `apps/staging/application/services/microservice-authentication.yml` | `apps/production/.../microservice-authentication.yml` |
| Argo CD app name | `microservice-authentication-api` | `microservice-authentication-api` |
| Values file | `gitops-values/staging/apps/microservice/microservice-api-authentication.yml` | `gitops-values/production/apps/microservice/microservice-api-authentication.yml` |
| Namespace | `microservice-authentication` | `microservice-authentication` |

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | sessions/tokens cache | `dependencies/dragonfly.md` |
| MySQL | identity store | — |
| External Secrets | JWT/app keys | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | auth endpoints | `infrastructure/ingress-or-gateway.md` |
| NFS | logs | `infrastructure/nfs-storage.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-authentication
```
Probe paths per values (`/api/v2/health`, `/nginx-health`). Confirm in the values file.

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| All logins fail | service down / DB / secret | pods, logs, External Secret |
| Token errors | JWT key mismatch (rotation) | `dependencies/external-secrets.md` |
| Latency on login | Dragonfly/DB pressure | `dependencies/dragonfly.md` |
| CrashLoop | startup/secret failure | `kubectl logs --previous` |

## 8. Detection

Login failure spikes, 401/5xx on auth endpoints, dependent apps reporting auth errors.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-authentication -o wide
kubectl logs deploy/<deployment> -n microservice-authentication --tail=200
kubectl logs deploy/<deployment> -n microservice-authentication --previous --tail=200
kubectl get externalsecret -n microservice-authentication
argocd app get microservice-authentication-api
```

## 10. Resolution Steps

1. Triage per `incidents/` (outage vs errors).
2. Secret/key issue → `dependencies/external-secrets.md`, then restart pods.
3. Transient → `kubectl rollout restart deployment/<deployment> -n microservice-authentication`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync microservice-authentication-api    # after reverting image.tag in values
kubectl rollout undo deployment/<deployment> -n microservice-authentication   # emergency
```

## 12. Verification

- [ ] Pods Running/Ready
- [ ] Test login succeeds; token issued/validated
- [ ] Dependent apps authenticate
- [ ] Argo CD `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | auth/backend team | token/identity logic |
| L3 | Platform/security | key rotation, dependency-wide |

## 14. References

`service-inventory.md`, `dependencies/external-secrets.md`, `dependencies/dragonfly.md`

---

**Last updated:** 2026-06-09
