# Incident Runbook: Application Errors

## Purpose

Used when the application is running but returning errors.

Examples:

* HTTP 500
* Authentication failures
* Database exceptions
* Queue job failures
* Webhook failures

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
* Application logs
* Error monitoring
* Increased HTTP 4xx/5xx responses

---

## Troubleshooting Workflow

```text
Identify Service
      ↓
Review Logs
      ↓
Review Recent Changes
      ↓
Check Dependencies
      ↓
Fix or Rollback
```

---

## Checks

```bash
kubectl logs <pod-name> -n <namespace> --tail=200

kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

---

## Common Error Types

| Error              | First Check           |
| ------------------ | --------------------- |
| HTTP 500           | Application logs      |
| HTTP 400           | Request validation    |
| HTTP 401           | Authentication        |
| Database Exception | Database connectivity |
| Queue Failure      | Consumer logs         |
| Webhook Failure    | Webhook logs          |

---

## Resolution

* Fix configuration issue
* Fix dependency issue
* Restart deployment if required
* Rollback recent change if required

See:

* operations/rollback.md

---

## Verification

* Errors disappear
* Logs are clean
* API requests succeed
* User workflow succeeds

---

## Escalation

* Root cause unknown
* Error persists after rollback
* Multiple services affected

---

## Related Runbooks

* applications/parent-set.md
* applications/queue-consumers.md
* dependencies/database.md
* dependencies/dragonfly-cache.md
* dependencies/lavinmq.md
* operations/rollback.md

---

**Last Updated:** 2026-06-09
