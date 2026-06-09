# Service Runbook: `<service-name>`

## Purpose

Explain what this service/component does.

Example:

```text
This runbook is used to troubleshoot <service-name> in staging and production.
```

---

## Scope

Applies to:

* Service:
* Environment:
* Namespace:

Does not apply to:

* Related services:

---

## Service Details

| Item            | Value                   |
| --------------- | ----------------------- |
| Source repo     | `<repo-name>`           |
| Namespace       | `<namespace>`           |
| Argo CD app     | `<argocd-app-name>`     |
| GitOps manifest | `<path-to-manifest>`    |
| Values file     | `<path-to-values-file>` |
| Helm chart      | `<chart-name>`          |
| Runbook owner   | `<team/person>`         |

---

## Dependencies

| Dependency       | Purpose                 | Related Runbook                     |
| ---------------- | ----------------------- | ----------------------------------- |
| Database         | Data storage            | `dependencies/database.md`          |
| Dragonfly        | Cache / session / queue | `dependencies/dragonfly-cache.md`   |
| LavinMQ          | Message queue           | `dependencies/lavinmq.md`           |
| Gateway          | Public routing          | `infrastructure/ingress-gateway.md` |

Remove dependencies that are not used by this service.

---

## Common Symptoms

* Service unavailable
* High latency
* HTTP 5xx errors
* Pod CrashLoopBackOff
* ImagePullBackOff
* Missing secrets
* Dependency connection errors

---

## Quick Checks

```bash
kubectl get pods -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30
argocd app get <argocd-app-name>
kubectl logs deployment/<deployment-name> -n <namespace> --tail=100
```

---

## Troubleshooting Order

```text
Gateway / Ingress
    ↓
Pod Health
    ↓
Application Logs
    ↓
Secrets
    ↓
Cache / Queue
    ↓
Database
    ↓
Storage
```

---

## Diagnosis

| Symptom                 | First Check            | Possible Cause              |
| ----------------------- | ---------------------- | --------------------------- |
| Pod not running         | `kubectl describe pod` | image/config/resource issue |
| 5xx errors              | app logs               | app bug/dependency failure  |
| Slow response           | CPU/memory/dependency  | resource or DB/cache issue  |
| Missing env             | ExternalSecret status  | secret sync issue           |
| External access failing | Gateway/HTTPRoute      | routing or ALB issue        |

---

## Resolution

Write safe recovery steps here.

Examples:

```bash
kubectl get <deployment-name> -n agentcisapp-web-server
kubectl rollout restart deployment/<deployment-name> -n <namespace>
```

If the issue was caused by a recent deployment, use rollback.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

After emergency rollback, fix GitOps state.

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD app is `Synced` and `Healthy`
* Health endpoint works
* Logs are clean
* User flow works

```bash
kubectl get pods -n <namespace>
argocd app get <argocd-app-name>
```

---

## Escalation

Escalate if:

* Production impact continues
* Data loss is suspected
* Database/storage issue is found
* Issue is not resolved within agreed time

| Role | Contact |
|------|---------|
| DevOps Engineer | subash.chaudhary@globalyhub.com |
| Backend Team  | xx.xx@globalyhub.com |

---

## Related Runbooks

* `incidents/service-outage.md`
* `incidents/service-slowdown.md`
* `incidents/app-errors.md`
* `operations/rollback.md`

---

**Last Updated:** `YYYY-MM-DD`
