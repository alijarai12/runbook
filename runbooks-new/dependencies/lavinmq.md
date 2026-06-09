# Service Runbook: LavinMQ

## Purpose

This runbook is used to troubleshoot and operate LavinMQ in staging and production.

LavinMQ is responsible for asynchronous message processing between services.

---

## Scope

Applies to:

* Queue Consumers
* Agentcis V2
* Any service using AMQP messaging

Environments:

* Staging
* Production

Namespace:

* `lavinmq-infra`

---

## Service Details

| Item              | Value           |
| ----------------- | --------------- |
| Component         | LavinMQ         |
| Namespace         | `lavinmq-infra` |
| Deployment Method | Helm Chart      |
| Runbook Owner     | DevOps Team     |

---

## Dependencies

| Dependency  | Purpose            | Related Runbook                |
| ----------- | ------------------ | ------------------------------ |
| Kubernetes  | Runtime platform   | `infrastructure/kubernetes.md` |
| NFS Storage | Persistent storage | `dependencies/nfs-storage.md`  |

---

## Common Symptoms

* Queue backlog increasing
* Messages not processing
* Consumers disconnected
* High queue depth
* Message delivery failures

---

## Quick Checks

```bash
kubectl get pods -n lavinmq-infra

kubectl logs <lavinmq-pod> -n lavinmq-infra

kubectl get pvc -n lavinmq-infra
```

---

## Troubleshooting Order

```text
Consumer Logs
    ↓
LavinMQ Health
    ↓
Queue Depth
    ↓
Storage
    ↓
Connectivity
```

---

## Diagnosis

| Symptom               | First Check          |
| --------------------- | -------------------- |
| Messages stuck        | Queue depth          |
| Consumer disconnected | Consumer logs        |
| Message failures      | LavinMQ logs         |
| Slow processing       | Resource utilization |

---

## Resolution

Common actions:

```bash
kubectl rollout restart deployment/<consumer-deployment>

kubectl rollout restart statefulset/<lavinmq-statefulset> -n lavinmq-infra
```

---

## Rollback

Use GitOps rollback for configuration or chart changes.

```bash
git revert <commit-id>
git push origin <branch>
```

---

## Verification

Confirm:

* LavinMQ pods are Running
* Queue depth returns to normal
* Messages process successfully
* Consumers reconnect

---

## Escalation

Escalate if:

* Messages are lost
* Persistent queue corruption is suspected
* Storage issues are present

---

## Related Runbooks

* applications/queue-consumers.md
* applications/agentcis-v2-set.md
* dependencies/nfs-storage.md
* incidents/queue-failure.md

---

**Last Updated:** 2026-06-09
