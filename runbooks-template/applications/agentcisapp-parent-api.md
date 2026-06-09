# Service Runbook: Parent API (agentcisapp-parent-api)

## 1. Purpose

Core Agentcis backend API (Laravel) serving the main client application. The primary user-facing API in the web-server tier.

## 2. Scope

- **In scope:** the `parent-api` deployment in `agentcisapp-web-server`.
- **Out of scope:** registration, webhook, notification APIs (same namespace/image, separate runbooks).

## 3. Service Summary

| Field | Value |
|---|---|
| Service name | parent-api |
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
| Argo CD app name | `agentcisapp-parent-api` | `agentcisapp-parent-api` |
| Values file | `gitops-values/staging/apps/web-server/agentcisapp-parent-api.yml` | `gitops-values/production/apps/web-server/agentcisapp-parent-api.yml` |
| Namespace | `agentcisapp-web-server` | `agentcisapp-web-server` |
| Sync wave | `-10` (backend installs first) | `-10` |

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | cache + queue, `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local:6379` | `dependencies/dragonfly.md` |
| MySQL | app database | — |
| External Secrets | env/credentials from AWS Secrets Manager | `dependencies/external-secrets.md` |
| NFS | logs at `/home/agentcis/storage/logs/` | `infrastructure/nfs-storage.md` |
| Gateway/HTTPRoute | `mainapp-stage-alb-gateway`, host `staging.agentcis.com` | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

| Probe | Path | Port |
|---|---|---|
| Liveness | `/api/v2/health` | 80 |
| Readiness | `/nginx-health` | 80 |
| ALB target | `/nginx-health` | 80 (matcher `200-399,401-404`) |

```bash
kubectl get pods,deploy,hpa -n agentcisapp-web-server | grep parent
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| CrashLoop on startup | `startupCommand` (composer/nginx/secret) failure | `kubectl logs --previous` |
| 5xx after deploy | bad image tag / migration | `image.tag` in values, rollback |
| Redis connection errors | Dragonfly down | `dependencies/dragonfly.md` |
| 504 at gateway | readiness/ALB target unhealthy | `infrastructure/ingress-or-gateway.md` |
| OOMKilled | memory limit (`requests 1500Mi`/`limits 3000Mi`) | raise limits in values |

## 8. Detection

5xx/latency alerts on `staging.agentcis.com`, error-rate dashboards, user reports of main app failing.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-web-server -o wide | grep parent
kubectl logs deploy/parent-api -n agentcisapp-web-server --tail=200
kubectl logs deploy/parent-api -n agentcisapp-web-server --previous --tail=200
kubectl describe pod <parent-pod> -n agentcisapp-web-server
argocd app get agentcisapp-parent-api
```

## 10. Resolution Steps

1. Triage per `incidents/service-outage.md` (down) or `app-errors.md` (errors).
2. Config-driven → edit `agentcisapp-parent-api.yml`, commit, sync.
3. Transient → `kubectl rollout restart deployment/parent-api -n agentcisapp-web-server`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
# Revert image.tag in values (preferred), then:
argocd app sync agentcisapp-parent-api
# Emergency:
kubectl rollout undo deployment/parent-api -n agentcisapp-web-server
```
See `templates/rollback-template.md`.

## 12. Verification

- [ ] Pods Running/Ready; HPA not maxed
- [ ] `/api/v2/health` and `/nginx-health` return 200
- [ ] ALB target healthy; no gateway 5xx
- [ ] Argo CD `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agentcis-app backend team | code/migration issue |
| L3 | Platform lead | cluster/dependency-wide |

## 14. References

`service-inventory.md`, `architecture/dependency-map.md`, `incidents/`

---

**Last updated:** 2026-06-09
