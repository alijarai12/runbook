# Service Runbook: Queue Consumers & Cron Schedulers

## 1. Purpose

Operate the Laravel queue consumers and cron schedulers that process Agentcis background jobs (analytics, automation, campaign, crm, inbound, outbound, partner, report, default) plus even/odd cron schedulers. A consumer outage stalls async processing even when APIs are healthy.

## 2. Scope

- **In scope:** all consumers + cron schedulers in namespace `agentcisapp-queue-consumer`.
- **Out of scope:** per-microservice consumers (e.g. `data-import-consumer`), agentcis-v2 consumers.

## 3. Environment note (important)

| Env | State |
|---|---|
| Staging | **Disabled** — manifest `application/services/agentcisapp-queue-consumer.yml.disable` |
| Production | **Enabled** — manifest `application/services/agentcisapp-queue-consumer.yml` |

Cron schedulers (`cron-schedular.yml`) are enabled in both.

## 4. Repository & Deployment Mapping

| Concern | Value |
|---|---|
| App source repo | `agentcis-app` |
| Image (ECR) | `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com/agentcisapp-consumer` |
| Helm chart | `helm-charts/self-managed/consumer` |
| Queue manifest | `apps/<env>/application/services/agentcisapp-queue-consumer.yml[.disable]` |
| Cron manifest | `apps/<env>/application/services/cron-schedular.yml` |
| Values | `gitops-values/<env>/apps/queue-consumer/<queue>.yml` |
| Namespace | `agentcisapp-queue-consumer` |

| Consumer | Argo CD app | Values |
|---|---|---|
| analytics / automation / campaign / crm / default / inbound / outbound / partner / report | `agentcisapp-<name>-consumer` | `<name>-queue.yml` |
| report-custom | (see manifest) | `report-custom-queue.yml` |
| cron even / odd | `agentcisapp-even/odd-cron-schedular` | `cron-even/odd-schedular.yml` |

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| Dragonfly | **queue backend** (`QUEUE_REDIS_HOST`) + cache | `dependencies/dragonfly.md` |
| MySQL | job data | — |
| Supervisor | runs queue workers inside the container (`startupCommand`) | — |
| NFS | logs | `infrastructure/nfs-storage.md` |

## 6. Health Checks

```bash
kubectl get pods -n agentcisapp-queue-consumer -o wide
# Workers run under supervisor; probes are disabled — confirm Running + processing
kubectl exec -it <consumer-pod> -n agentcisapp-queue-consumer -- supervisorctl status
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Jobs not processed (all queues) | Dragonfly down | `dependencies/dragonfly.md` |
| One queue stalled | that consumer pod down / supervisor stopped | pod + `supervisorctl status` |
| Failed jobs piling up | app error in handler / bad release | consumer logs |
| Cron not firing | cron scheduler pod down | cron pods |
| CrashLoop | startup (`build.env`/composer/supervisor) | `kubectl logs --previous` |

## 8. Detection

Growing queue depth, delayed downstream effects (emails, reports, webhooks), failed-job alerts.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcisapp-queue-consumer
kubectl logs deploy/<consumer-deploy> -n agentcisapp-queue-consumer --tail=200
kubectl exec -it <consumer-pod> -n agentcisapp-queue-consumer -- supervisorctl status
# Queue depth via Dragonfly
kubectl run redis-tmp --rm -it --image=redis:7-alpine -n agentcisapp-self-hosted -- \
  redis-cli -h dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local -p 6379 LLEN <queue-key>
argocd app get agentcisapp-default-consumer
```

## 10. Resolution Steps

1. **All queues stalled** → fix Dragonfly (`dependencies/dragonfly.md`).
2. **Single consumer down** → restart it:
   ```bash
   kubectl rollout restart deployment/<consumer-deploy> -n agentcisapp-queue-consumer
   # or inside pod:
   kubectl exec -it <pod> -n agentcisapp-queue-consumer -- supervisorctl restart all
   ```
3. **Backlog** → scale replicas (`hpa`/`replicaCount` in values), commit, sync.
4. **Failed jobs from a bad release** → roll back the consumer (section 11), then reprocess.
5. **Staging consumers needed** → they are disabled by design; enabling requires renaming `.yml.disable` → `.yml` and syncing (coordinate).

## 11. Rollback Steps

```bash
argocd app sync agentcisapp-<name>-consumer     # after reverting image.tag in values
kubectl rollout undo deployment/<consumer-deploy> -n agentcisapp-queue-consumer   # emergency
```

## 12. Verification

- [ ] Consumer/cron pods Running
- [ ] `supervisorctl status` shows workers RUNNING
- [ ] Queue depth draining; failed jobs cleared
- [ ] Cron jobs firing on schedule
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | restart/scale |
| L2 | agentcis-app backend team | job handler bugs / data |
| L3 | Platform lead | Dragonfly/queue-wide |

## 14. References

`service-inventory.md`, `dependencies/dragonfly.md`, `incidents/app-errors.md`

---

**Last updated:** 2026-06-09
