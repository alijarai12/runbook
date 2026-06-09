# Lifecycle Runbook: Queue Migration

## Purpose

Migrate asynchronous messaging/queue workloads between brokers (for example RabbitMQ to **LavinMQ**) with minimal message loss.

---

## Target State

| Item         | Value                                          |
| ------------ | ---------------------------------------------- |
| Broker       | LavinMQ (AMQP)                                 |
| Namespace    | `lavinmq-infra`                                |
| Argo CD apps | `lavinmq-operator`, `lavinmq-instance`         |
| Charts       | `helm-charts/public/lavinmq-operator`, `helm-charts/public/lavinmq-instance` |
| Consumers    | `agentcisapp-queue-consumer`, Agentcis V2 services |

See `dependencies/lavinmq.md`. Note: in `staging` the LavinMQ manifests currently live under `apps/staging/disabled/lavinmq/`.

---

## Migration Plan

1. **Provision the target broker** in `staging` (operator + instance + storage via `nfs-provisioner`).
2. **Define exchanges/queues/bindings** to match the existing topology.
3. **Dual-publish / drain strategy**:
   * Point producers at the new broker.
   * Keep old consumers running until the old queues are drained.
   * Start new consumers against the new broker.
4. **Verify** message flow end to end and that no backlog accumulates.
5. **Cutover** consumers fully; update `gitops-values/<env>/apps/queue-consumer/*` and V2 values to the new broker connection.
6. Repeat in `production` after staging sign-off.
7. **Decommission** the old broker (`lifecycle/service-deprecation.md`).

---

## Rollback

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Repoint producers/consumers to the previous broker; re-drain if needed.

---

## Verification

```bash
kubectl get pods -n lavinmq-infra
kubectl get pvc -n lavinmq-infra
kubectl get pods -n agentcisapp-queue-consumer
```

Confirm queue depth returns to normal and jobs (emails, SMS, reports) process successfully.

---

## Escalation

Escalate if messages are lost, queue corruption is suspected, or production background processing is blocked.

---

**Last Updated:** 2026-06-09
