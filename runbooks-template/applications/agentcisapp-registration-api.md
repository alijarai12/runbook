# Service Runbook: Registration API (agentcisapp-registration-api)

## 1. Purpose

Handles tenant registration, invitation, and subscription-webhook routes for Agentcis (Laravel, served from the parent image with a dedicated nginx config). User-facing onboarding path.

## 2. Scope

- **In scope:** `registration-api` deployment in `agentcisapp-web-server`.
- **Out of scope:** parent/webhook/notification APIs (separate runbooks).

## 3. Service Summary

| Field | Value |
|---|---|
| Service name | registration-api |
| Type | api (Laravel + nginx + php-fpm) |
| Tier | P1, user-facing |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Staging | Production |
|---|---|---|
| App source repo | `agentcis-app` | `agentcis-app` |
| Image (ECR) | `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com/agentcisapp-parent` | same |
| Helm chart | `helm-charts/self-managed/backend` | same |
| Argo CD app manifest | `apps/staging/application/services/agentcisapp-webserver.yml` | `apps/production/application/services/agentcisapp-webserver.yml` |
| Argo CD app name | `agentcisapp-registration-api` | `agentcisapp-registration-api` |
| Values file | `gitops-values/staging/apps/web-server/agentcisapp-registration-api.yml` | `gitops-values/production/apps/web-server/agentcisapp-registration-api.yml` |
| Namespace | `agentcisapp-web-server` | `agentcisapp-web-server` |

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | `REDIS_HOST`/`QUEUE_REDIS_HOST` → `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local` | `dependencies/dragonfly.md` |
| MySQL | tenant/registration data | — |
| External Secrets | credentials, pubsub key | `dependencies/external-secrets.md` |
| NFS | logs `subPath: registration-api/` | `infrastructure/nfs-storage.md` |
| Gateway/HTTPRoute | host `staging.agentcis.com`; routed paths below | `infrastructure/ingress-or-gateway.md` |

Routed paths (`httproute.httpMultipleRoute.paths`):
`/api/v2/subscriptions/webhook`, `/api/v2/tenants/invite`, `/api/v2/tenants/register`.

## 6. Health Checks

| Probe | Path | Port |
|---|---|---|
| Liveness | `/api/v2/health` | 80 |
| Readiness | `/nginx-health` | 80 |
| Startup | `/nginx-health` | 80 |
| ALB target | `/nginx-health` | matcher `200-399,401-404` |

```bash
kubectl get pods,deploy,hpa -n agentcisapp-web-server | grep registration
```
HPA: min 1 / max 3, CPU 50%. Resources: requests 1500Mi / limits 3000Mi.

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| CrashLoop | `startupCommand` (composer/nginx/mysql-client/secret) | `kubectl logs --previous` |
| Registration 5xx | bad release / DB / Redis | logs, `image.tag`, Dragonfly |
| Webhook path 404 | `httproute` paths changed | values `httpMultipleRoute.paths` |
| 504 at gateway | readiness/ALB target unhealthy | `infrastructure/ingress-or-gateway.md` |

## 8. Detection

Failed sign-ups/invites, 5xx on `/api/v2/tenants/*`, subscription webhook errors, alerts on registration routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-web-server -o wide | grep registration
kubectl logs deploy/registration-api -n agentcisapp-web-server --tail=200
kubectl logs deploy/registration-api -n agentcisapp-web-server --previous --tail=200
kubectl get httproute -n agentcisapp-web-server
argocd app get agentcisapp-registration-api
```

## 10. Resolution Steps

1. Triage per `incidents/` (outage vs errors).
2. Routing issue → fix `httproute` paths in values; sync.
3. Dependency → `dependencies/dragonfly.md` / `external-secrets.md`.
4. Transient → `kubectl rollout restart deployment/registration-api -n agentcisapp-web-server`.
5. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
# Revert image.tag in values, then:
argocd app sync agentcisapp-registration-api
# Emergency:
kubectl rollout undo deployment/registration-api -n agentcisapp-web-server
```

## 12. Verification

- [ ] Pods Running/Ready
- [ ] `/api/v2/health` 200; registration/invite flow works end-to-end
- [ ] Routed webhook/tenant paths reachable
- [ ] ALB target healthy; Argo CD `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agentcis-app backend team | registration logic / DB |
| L3 | Platform lead | dependency/cluster-wide |

## 14. References

`service-inventory.md`, `applications/agentcisapp-parent-api.md`, `incidents/`

---

**Last updated:** 2026-06-09
