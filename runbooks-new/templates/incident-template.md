# Incident Runbook: `<incident-name>`

## Purpose

Use this runbook when:

```text
<describe when this incident runbook should be used>
```

---

## Impact

| Item             | Value                |
| ---------------- | -------------------- |
| Environment      | staging / production |
| Affected service | `<service-name>`     |
| User impact      | `<impact>`           |

---

## Detection

Common signs:

* Alert fired
* User report
* 5xx errors
* High latency
* Pods not ready
* Argo CD app degraded

---

## First Checks

```bash
kubectl config current-context
kubectl get pods -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30
argocd app get <argocd-app-name>
```

---

## Triage Order

```text
Kubernetes runtime
    ↓
Argo CD health
    ↓
GitOps values
    ↓
Application logs
    ↓
Dependencies
```

---

## Diagnosis

| Finding              | Possible Cause         | Next Runbook                      |
| -------------------- | ---------------------- | --------------------------------- |
| Pod CrashLoopBackOff | bad config/app crash   | `incidents/app-errors.md`         |
| ImagePullBackOff     | image tag issue        | `incidents/deployment-failure.md` |
| Argo CD Degraded     | sync/deployment issue  | `infrastructure/argocd.md`        |
| Cache errors         | Dragonfly issue        | `dependencies/dragonfly-cache.md` |
| Queue backlog        | LavinMQ/consumer issue | `dependencies/lavinmq.md`         |
| DB timeout           | database issue         | `dependencies/database.md`        |

---

## Resolution

Write the recovery steps for this incident.

Examples:

```bash
kubectl rollout restart deployment/<deployment-name> -n <namespace>
argocd app sync <argocd-app-name>
```

If recent deployment caused the issue, rollback.

---

## Rollback

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Emergency only:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

---

## Verification

Confirm:

* Service is reachable
* Error rate is normal
* Latency is normal
* Pods are ready
* Argo CD is healthy
* User flow works

---

## Escalation

Escalate if:

* Production is down
* Data loss is suspected
* Multiple services are affected
* Root cause is unknown
* Issue is not resolved within agreed time

---

## Post-Incident Notes

Record:

* Start time:
* End time:
* Root cause:
* Fix applied:
* Follow-up tasks:

---

**Last Updated:** `YYYY-MM-DD`
