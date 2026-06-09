# Service Runbook: Webhook API (agentcisapp-webhook-api)

## 1. Purpose

Receives and processes inbound webhooks/integration callbacks for Agentcis (Laravel, parent image with dedicated nginx config). Failures cause lost/late third-party events.

## 2. Scope

- **In scope:** `webhook-api` deployment in `agentcisapp-web-server`.
- **Out of scope:** parent/registration/notification APIs.

## 3. Service Summary

| Field | Value |
|---|---|
| Service name | webhook-api |
| Type | api (Laravel + nginx + php-fpm) |
| Tier | P1, externally-triggered |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Staging | Production |
|---|---|---|
| App source repo | `agentcis-app` | `agentcis-app` |
| Image (ECR) | `.../agentcisapp-parent` | same |
| Helm chart | `helm-charts/self-managed/backend` | same |
| Argo CD app manifest | `apps/staging/application/services/agentcisapp-webserver.yml` | `apps/production/.../agentcisapp-webserver.yml` |
| Argo CD app name | `agentcisapp-webhook-api` | `agentcisapp-webhook-api` |
| Values file | `gitops-values/staging/apps/web-server/agentcisapp-webhook-api.yml` | `gitops-values/production/apps/web-server/agentcisapp-webhook-api.yml` |
| Namespace | `agentcisapp-web-server` | `agentcisapp-web-server` |

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | cache + queue | `dependencies/dragonfly.md` |
| MySQL | webhook/event data | — |
| External Secrets | signing keys/credentials | `dependencies/external-secrets.md` |
| Queue consumers | downstream processing of queued events | `applications/queue-consumers.md` |
| Gateway/HTTPRoute | inbound webhook paths | `infrastructure/ingress-or-gateway.md` |
| NFS | logs | `infrastructure/nfs-storage.md` |

## 6. Health Checks

| Probe | Path | Port |
|---|---|---|
| Liveness | `/api/v2/health` | 80 |
| Readiness | `/nginx-health` | 80 |

```bash
kubectl get pods,deploy,hpa -n agentcisapp-web-server | grep webhook
kubectl get httproute -n agentcisapp-web-server
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Webhooks rejected (5xx/401) | secret/signature config / bad release | logs, External Secret, `image.tag` |
| Events accepted but not processed | queue/consumer issue (Dragonfly) | `applications/queue-consumers.md`, `dependencies/dragonfly.md` |
| Path 404 | `httproute` paths changed | values `httproute` |
| CrashLoop | `startupCommand` failure | `kubectl logs --previous` |

## 8. Detection

Third-party integration failures, webhook 5xx spikes, missing downstream events, alerts on webhook routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-web-server -o wide | grep webhook
kubectl logs deploy/webhook-api -n agentcisapp-web-server --tail=200
kubectl logs deploy/webhook-api -n agentcisapp-web-server --previous --tail=200
argocd app get agentcisapp-webhook-api
```

## 10. Resolution Steps

1. Triage per `incidents/` (outage vs errors).
2. If accepted-but-unprocessed → check Dragonfly queue + consumers.
3. Secret/signature → `dependencies/external-secrets.md`.
4. Transient → `kubectl rollout restart deployment/webhook-api -n agentcisapp-web-server`.
5. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync agentcisapp-webhook-api          # after reverting image.tag in values
kubectl rollout undo deployment/webhook-api -n agentcisapp-web-server   # emergency
```

## 12. Verification

- [ ] Pods Running/Ready
- [ ] Webhook endpoint returns expected 2xx for a test event
- [ ] Queued events processed downstream
- [ ] Argo CD `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agentcis-app backend team | webhook logic / signatures |
| L3 | Platform lead | queue/dependency-wide |

## 14. References

`service-inventory.md`, `applications/queue-consumers.md`, `dependencies/dragonfly.md`

---

**Last updated:** 2026-06-09
