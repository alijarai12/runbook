# Service Runbook: Parent Set

## Purpose

This runbook is used to troubleshoot and operate the Parent Set services in staging and production.

The Parent Set includes:

* Parent API
* Registration API
* Webhook API
* Notification Broadcast
* Notification Socket

---

## Scope

* Parent API
* Registration API
* Webhook API
* Notification Services

Environment:

* Staging
* Production

Namespace:

* `agentcisapp-web-server`

Does not apply to:

* Authentication
* Microservices
* Queue Consumers
* SuperAdmin
* Agentcis V2

---

## Service Details

| Item            | Value                                                       |
| --------------- | ----------------------------------------------------------- |
| Source repo     | `agentcis-app`                                              |
| Namespace       | `agentcisapp-web-server`                                    |
| Argo CD apps    | `agentcisapp-parent-api`, `agentcisapp-registration-api`, `agentcisapp-webhook-api`, `agentcisapp-notification-broadcast-api`, `agentcisapp-notification-socket-api` |
| GitOps manifest | `apps/<env>/application/services/agentcisapp-webserver.yml` |
| Values file     | `gitops-values/<env>/apps/web-server/*.yml`                 |
| Helm chart      | `helm-charts/self-managed/backend`                          |
| Runbook owner   | DevOps Team                                                 |

> The manifest file `agentcisapp-webserver.yml` defines **five** Argo CD `Application` objects (one per API). There is no Argo CD application literally named `agentcisapp-webserver`. Use the per-API names below with `argocd app get/sync`.

| Argo CD Application                    | Values file (`gitops-values/<env>/apps/web-server/`) |
| -------------------------------------- | ---------------------------------------------------- |
| agentcisapp-parent-api                 | agentcisapp-parent-api.yml                           |
| agentcisapp-registration-api           | agentcisapp-registration-api.yml                     |
| agentcisapp-webhook-api                | agentcisapp-webhook-api.yml                          |
| agentcisapp-notification-broadcast-api | agentcisapp-notification-broadcast.yml               |
| agentcisapp-notification-socket-api    | agentcisapp-notification-socket.yml                  |


## Services Covered

| Service | Purpose |
|----------|----------|
| Parent API | Core parent service |
| Registration API | Registration workflows |
| Webhook API | External webhook processing |
| Notification Broadcast | Notification delivery |
| Notification Socket | Real-time notifications |

---

## Dependencies

| Dependency       | Purpose             | Related Runbook                     |
| ---------------- | ------------------- | ----------------------------------- |
| Database         | Application data    | `dependencies/database.md`          |
| Dragonfly        | Cache and sessions  | `dependencies/dragonfly-cache.md`   |
| Gateway          | Public API access   | `infrastructure/ingress-gateway.md` |


---

## Common Symptoms

* Registration API unavailable
* Webhook processing failures
* Notification delivery failures
* HTTP 5xx errors
* Pod CrashLoopBackOff
* Slow API responses
* Argo CD application degraded
* Pod restart loops
* Database connection errors
* Cache connection errors

---

## Quick Checks

```bash
kubectl get pods -n agentcisapp-web-server

kubectl get events -n agentcisapp-web-server --sort-by=.lastTimestamp | tail -30

# Inspect a specific API application (repeat per app as needed)
argocd app get agentcisapp-parent-api
```

---

## Troubleshooting Order

```text
Gateway
    ↓
Pod Health
    ↓
Application Logs
    ↓
External Secrets
    ↓
Dragonfly
    ↓
Database
```

---

## Diagnosis

| Symptom         | First Check                      |
| --------------- | -------------------------------- |
| Pod not running | Pod events                       |
| 5xx errors      | Application logs                 |
| Slow response   | CPU, Memory, Dragonfly, Database |
| Access issue    | Gateway / Ingress                |

---

## Resolution

Follow service-specific recovery procedures.

Common actions:
```bash
kubectl get deployments -n agentcisapp-web-server
kubectl rollout restart deployment/<deployment-name> -n agentcisapp-web-server
```

---

If the issue was caused by a recent deployment, use rollback.

---

## Rollback

Preferred rollback is GitOps rollback.

Use this when a recent GitOps change, image tag update, config change, or Helm values change caused the issue.

```bash
git revert <commit-id>
git push origin <branch>
# Sync the affected application(s) by name
argocd app sync agentcisapp-parent-api
```


For the Parent Set:
GitOps manifest:
apps/<env>/application/services/agentcisapp-webserver.yml

Values files:
gitops-values/<env>/apps/web-server/*.yml

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n agentcisapp-web-server
```
After emergency rollback, fix the GitOps values/manifest so Argo CD does not re-apply the bad state.

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD app is `Synced` and `Healthy`
* Health endpoint works
* Logs are clean
* User flow works

```bash
kubectl get pods -n agentcisapp-web-server
argocd app get agentcisapp-parent-api
```

---

## Escalation

Escalate if:

* Production impact continues
* Data loss is suspected
* Database/storage issue is found
* Issue is not resolved within agreed time

Escalation:

| Role | Contact |
|------|---------|
| DevOps Engineer | subash.chaudhary@globalyhub.com |
| Backend Team | xx.xx@globalyhub.com |

---

## Related Runbooks

* `incidents/service-outage.md`
* `incidents/service-slowdown.md`
* `incidents/app-errors.md`
* `operations/rollback.md`

---

**Last Updated:** 2026-06-09
