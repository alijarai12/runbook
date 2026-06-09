# Incident Runbook: Service Slowdown

## Purpose

Used when a service is available but responding slowly.

Examples:

* Slow API
* Slow website
* Delayed notifications
* Queue backlog

---

## Impact

| Item             | Value                |
| ---------------- | -------------------- |
| Environment      | Staging / Production |
| Affected Service | Service Name         |
| User Impact      | Description          |

---

## Detection

* User complaints
* High response time alerts
* Queue backlog alerts
* Increased latency

---

## Troubleshooting Workflow

```text
Identify Service
      ↓
Check CPU / Memory
      ↓
Check Logs
      ↓
Check Database
      ↓
Check Cache
      ↓
Check Queue
```

---

## Checks

```bash
kubectl top nodes

kubectl top pods -A

kubectl logs <pod-name> -n <namespace>
```

---

## Common Causes

* High CPU
* High Memory
* Slow database queries
* Dragonfly issues
* Queue backlog
* Insufficient replicas

---

## Resolution

* Scale service
* Restart affected pods
* Resolve dependency bottleneck
* Rollback recent deployment if required

---

## Verification

* Response time normal
* Queue backlog decreasing
* Error rate reduced
* User workflow successful

---

## Escalation

* Performance continues degrading
* Multiple services affected
* Database saturation suspected

---

## Related Runbooks

* dependencies/database.md
* dependencies/dragonfly-cache.md
* dependencies/lavinmq.md
* infrastructure/kubernetes.md
* operations/rollback.md

---

**Last Updated:** 2026-06-09
