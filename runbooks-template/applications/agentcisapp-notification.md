# Service Runbook: Notification Services (Broadcast & Socket)

## 1. Purpose

Real-time notification delivery for Agentcis: the **broadcast API** (publishes events) and the **socket API** (WebSocket/realtime connections to clients). Failures break in-app live notifications and realtime updates.

## 2. Scope

- **In scope:** `notification-broadcast-api` and `notification-socket-api` in `agentcisapp-web-server`.
- **Out of scope:** parent/registration/webhook APIs.

## 3. Service Summary

| Field | Value |
|---|---|
| Services | notification-broadcast, notification-socket |
| Type | api / realtime (Laravel + nginx) |
| Tier | P2 (realtime UX) |
| Source repo | `agentcis-app` |

## 4. Repository & Deployment Mapping

| Concern | Broadcast | Socket |
|---|---|---|
| Argo CD app name | `agentcisapp-notification-broadcast-api` | `agentcisapp-notification-socket-api` |
| Values file (`apps/web-server/`) | `agentcisapp-notification-broadcast.yml` | `agentcisapp-notification-socket.yml` |
| Manifest | `application/services/agentcisapp-webserver.yml` | same |
| Chart | `helm-charts/self-managed/backend` | same |
| Image (ECR) | `.../agentcisapp-parent` | same |
| Namespace | `agentcisapp-web-server` | `agentcisapp-web-server` |

> Paths apply to both `staging` and `production` (swap the env in the path).

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | pub/sub + cache for broadcasting | `dependencies/dragonfly.md` |
| Gateway/HTTPRoute | socket needs WebSocket-capable routing | `infrastructure/ingress-or-gateway.md` |
| External Secrets | broadcaster credentials | `dependencies/external-secrets.md` |
| NFS | logs | `infrastructure/nfs-storage.md` |

## 6. Health Checks

| Probe | Path | Port |
|---|---|---|
| Liveness | `/api/v2/health` | 80 |
| Readiness | `/nginx-health` | 80 |

```bash
kubectl get pods,deploy,hpa -n agentcisapp-web-server | grep notification
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| No realtime updates | broadcast→Dragonfly pub/sub broken | `dependencies/dragonfly.md` |
| Clients can't connect socket | WebSocket routing / pod down | socket pod, gateway |
| Frequent disconnects | resource pressure / restarts | `kubectl top`, events |
| CrashLoop | startup/secret error | `kubectl logs --previous` |

## 8. Detection

Users report missing live notifications, socket connection errors in browser, alerts on notification endpoints.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-web-server -o wide | grep notification
kubectl logs deploy/notification-broadcast -n agentcisapp-web-server --tail=200
kubectl logs deploy/notification-socket -n agentcisapp-web-server --tail=200
kubectl get httproute -n agentcisapp-web-server
argocd app get agentcisapp-notification-socket-api
```

## 10. Resolution Steps

1. Identify which side fails (publish vs connect).
2. Pub/sub issues → Dragonfly (`dependencies/dragonfly.md`).
3. Connectivity → gateway/WebSocket routing (`infrastructure/ingress-or-gateway.md`).
4. Transient → `kubectl rollout restart deployment/<notification-deploy> -n agentcisapp-web-server`.
5. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync agentcisapp-notification-broadcast-api   # or -socket-api, after reverting values
kubectl rollout undo deployment/<notification-deploy> -n agentcisapp-web-server   # emergency
```

## 12. Verification

- [ ] Both pods Running/Ready
- [ ] Socket connects and stays connected (browser/devtools)
- [ ] A broadcast event reaches a connected client
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agentcis-app backend team | broadcasting/socket logic |
| L3 | Platform lead | Dragonfly/gateway-wide |

## 14. References

`service-inventory.md`, `dependencies/dragonfly.md`, `infrastructure/ingress-or-gateway.md`

---

**Last updated:** 2026-06-09
