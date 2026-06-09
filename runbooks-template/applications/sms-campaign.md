# Service Runbook: SMS Campaign Microservice

## 1. Purpose

SMS campaign microservice (frontend + API) for composing and dispatching SMS campaigns. Outage blocks campaign management/sending.

## 2. Scope

- **In scope:** `sms-campaign-frontend` and `sms-campaign-api` in `microservice-sms-campaign`.
- **Out of scope:** queue consumers that may dispatch messages (`applications/queue-consumers.md`).

## 3. Service Summary

| Field | Value |
|---|---|
| Services | sms-campaign-frontend (FE), sms-campaign-api (BE) |
| Type | frontend + api (Laravel) |
| Tier | P2 |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Frontend | API |
|---|---|---|
| Argo CD app name | `sms-campaign-frontend` | `sms-campaign-api` |
| Chart | `helm-charts/self-managed/frontend` | `helm-charts/self-managed/backend` |
| Values file (`apps/microservice/`) | `sms-campaign-fe.yml` | `sms-campaign-api.yml` |
| Manifest | `application/services/sms-campaign.yml` | same |
| Namespace | `microservice-sms-campaign` | `microservice-sms-campaign` |

> Paths apply to `staging` and `production` (swap env).

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| SMS provider (external) | upstream gateway API | — (provider status) |
| Dragonfly | cache/queue | `dependencies/dragonfly.md` |
| Queue consumers | async send/processing | `applications/queue-consumers.md` |
| MySQL | campaign data | — |
| External Secrets | provider API keys | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | FE/API routing | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n microservice-sms-campaign
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Campaigns not sending | provider key/credit / consumer down | secret, `applications/queue-consumers.md` |
| API 5xx | DB/cache/bad release | API logs, deps |
| FE blank | frontend pod/routing | FE pod, gateway |
| CrashLoop | startup/secret failure | `kubectl logs --previous` |

## 8. Detection

Campaign send failures, provider errors in logs, 5xx on sms-campaign routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n microservice-sms-campaign -o wide
kubectl logs deploy/sms-campaign-api -n microservice-sms-campaign --tail=200
kubectl get externalsecret -n microservice-sms-campaign
argocd app get sms-campaign-api
```

## 10. Resolution Steps

1. Distinguish app fault vs external SMS provider.
2. Provider key → `dependencies/external-secrets.md`; sending backlog → `applications/queue-consumers.md`.
3. Transient → `kubectl rollout restart deployment/<deploy> -n microservice-sms-campaign`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync sms-campaign-api    # or -frontend, after reverting values
kubectl rollout undo deployment/<deploy> -n microservice-sms-campaign   # emergency
```

## 12. Verification

- [ ] FE + API pods Running/Ready
- [ ] Test campaign queues and sends
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | campaign/backend team | send logic / provider config |
| L3 | Platform lead | queue/dependency-wide |

## 14. References

`service-inventory.md`, `applications/queue-consumers.md`, `dependencies/external-secrets.md`

---

**Last updated:** 2026-06-09
