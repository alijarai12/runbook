# Service Runbook: Queue Consumers

## Purpose

This runbook is used to troubleshoot and operate the Agentcis queue consumers and cron schedulers in staging and production.

The queue consumers process background jobs that should not be handled directly by APIs.

Examples:

* Email sending
* SMS processing
* Campaign processing
* Report generation
* Automation workflows
* Scheduled tasks

---

## Scope

Applies to:

* Analytics Consumer
* Automation Consumer
* Campaign Consumer
* CRM Consumer
* Default Consumer
* Inbound Consumer
* Outbound Consumer
* Partner Consumer
* Report Consumer
* Report Custom Consumer
* Even Cron Scheduler
* Odd Cron Scheduler

Environments:

* Staging
* Production

Namespace:

* `agentcisapp-queue-consumer`

---

## Service Details

| Item            | Value                                                            |
| --------------- | ---------------------------------------------------------------- |
| Source repo     | `agentcis-app`                                                   |
| Namespace       | `agentcisapp-queue-consumer`                                     |
| GitOps manifest | `apps/<env>/application/services/agentcisapp-queue-consumer.yml` |
| Cron manifest   | `apps/<env>/application/services/cron-schedular.yml`             |
| Helm chart      | `helm-charts/self-managed/consumer`                              |
| Runbook owner   | DevOps Team                                                      |

---

## Dependencies

| Dependency      | Purpose                       | Related Runbook                   |
| --------------- | ----------------------------- | --------------------------------- |
| Database        | Job data and processing state | `dependencies/database.md`        |
| Dragonfly Cache | Queue backend and cache       | `dependencies/dragonfly-cache.md` |
| LavinMQ         | Message queue (if used)       | `dependencies/lavinmq.md`         |
| Kubernetes      | Runtime platform              | `infrastructure/kubernetes.md`    |

---

## Common Symptoms

* Jobs not processing
* Queue backlog increasing
* Emails not sent
* SMS not sent
* Reports not generated
* Consumer CrashLoopBackOff
* High queue latency
* Cron jobs not executing
* Delayed notifications

---

## Quick Checks

Check consumer pods:

```bash
kubectl get pods -n agentcisapp-queue-consumer
```

Check logs:

```bash
kubectl logs <consumer-pod> -n agentcisapp-queue-consumer --tail=100
```

Check deployments:

```bash
kubectl get deployments -n agentcisapp-queue-consumer
```

Check events:

```bash
kubectl get events -n agentcisapp-queue-consumer --sort-by=.lastTimestamp | tail -30
```

---

## Troubleshooting Order

```text
Consumer Logs
    ↓
Consumer Pod Health
    ↓
Queue Backend
    ↓
Database
    ↓
Cron Scheduler
    ↓
Application Dependency
```

---

## Diagnosis

| Symptom                   | First Check             |
| ------------------------- | ----------------------- |
| Jobs not processing       | Consumer logs           |
| Queue backlog             | Queue backend           |
| Consumer crash            | Pod logs                |
| Delayed emails            | Email-related consumers |
| Delayed SMS               | Campaign/SMS consumers  |
| Report generation failure | Report consumer         |
| Cron not running          | Cron scheduler logs     |

---

## Resolution

### Consumer Pod Failure

Check:

```bash
kubectl describe pod <pod-name> -n agentcisapp-queue-consumer
```

Review logs:

```bash
kubectl logs <pod-name> -n agentcisapp-queue-consumer
```

Restart deployment if required:

```bash
kubectl rollout restart deployment/<deployment-name> -n agentcisapp-queue-consumer
```

---

### Queue Backlog

Verify:

* Dragonfly health
* LavinMQ health
* Database connectivity
* Consumer pod count

Scale consumers if required.

---

### Cron Failure

Check:

```bash
kubectl get pods -n agentcisapp-queue-consumer

kubectl logs <cron-pod> -n agentcisapp-queue-consumer
```

Verify cron scheduler deployment is healthy.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
```

Sync Argo CD:

```bash
argocd app sync <app-name>
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n agentcisapp-queue-consumer
```

After emergency rollback, ensure GitOps state is corrected.

---

## Verification

Confirm:

* Consumer pods are Running
* Queue backlog is decreasing
* Jobs are processing successfully
* Cron jobs are executing
* No consumer-related errors appear in logs

```bash
kubectl get pods -n agentcisapp-queue-consumer
```

---

## Escalation

Escalate if:

* Queue processing is completely stopped
* Jobs are being lost
* Database corruption is suspected
* Queue backlog continues growing
* Production processing is blocked

| Role         | Contact                 |
| ------------ | ----------------------- |
| DevOps Team  | Current DevOps Engineer |
| Backend Team | Backend Team Lead       |

---

## Related Runbooks

* `dependencies/database.md`
* `dependencies/dragonfly-cache.md`
* `dependencies/lavinmq.md`
* `infrastructure/kubernetes.md`
* `incidents/service-outage.md`

---

**Last Updated:** 2026-06-09
