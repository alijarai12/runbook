# Incident Runbook: Service Outage

## Purpose

Used when a service is completely unavailable.

Examples:

* API returns no response
* Website is down
* Queue processing stopped
* Database unavailable

---

## Impact

| Item             | Value                |
| ---------------- | -------------------- |
| Environment      | Staging / Production |
| Affected Service | Service Name         |
| User Impact      | Description          |

---

## Detection

* User reports
* Monitoring alerts
* Health check failures
* HTTP 5xx errors

---

## Troubleshooting Workflow

```text
Identify Service
      ↓
Check Argo CD
      ↓
Check Kubernetes
      ↓
Check Application
      ↓
Check Dependencies
      ↓
Restore Service
```

---

## Checks

```bash
argocd app list

kubectl get pods -A

kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

---

## Common Causes

* Failed deployment
* Pod crash
* Database unavailable
* Dragonfly unavailable
* LavinMQ unavailable
* Gateway issue

---

## Resolution

* Fix root cause
* Restart deployment if required
* Sync Argo CD
* Rollback if needed

See:

* infrastructure/argocd.md
* operations/rollback.md

---

## Verification

* Service reachable
* Pods Running
* Argo CD Healthy
* User workflow works

---

## Escalation

* Production outage continues
* Multiple services affected
* Root cause unknown

---

## Related Runbooks

* applications/parent-set.md
* applications/queue-consumers.md
* dependencies/database.md
* dependencies/dragonfly-cache.md
* dependencies/lavinmq.md
* infrastructure/argocd.md
* infrastructure/kubernetes.md

---

**Last Updated:** 2026-06-09
