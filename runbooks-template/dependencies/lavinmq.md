# Dependency Runbook: LavinMQ (AMQP Broker)

## 1. Purpose

Operate and troubleshoot LavinMQ, the AMQP message broker intended for the **agentcis-v2 (Rust) services** (check-in consumer, mailer, auditlog). Use when v2 message-driven flows stall or the broker is unreachable.

> Status note: LavinMQ manifests currently live under `gitops-agentcisapp-deployments/apps/staging/disabled/lavinmq/`. Confirm whether it is enabled in the target environment before assuming it is in the request path. The Laravel queue does **not** use LavinMQ — it uses Dragonfly/Redis (`dependencies/dragonfly.md`).

## 2. Scope

- **Applies to:** LavinMQ instance + operator/etcd serving agentcis-v2 messaging.
- **Out of scope:** Laravel queue (Dragonfly), HTTP routing.

## 3. Summary

| Field | Value |
|---|---|
| Component | LavinMQ (AMQP) |
| Namespace | `lavinmq-infra` |
| Argo CD apps | `lavinmq-instance` (+ operator, etcd, nfs-provisioner) |
| Protocol/port | AMQP `5672` (+ management UI if enabled) |
| Used by | agentcis-v2 consumers/mailer/auditlog |
| Enablement | manifests under `apps/staging/disabled/lavinmq/` (verify per env) |

## 4. Repo Mapping

| Concern | Path |
|---|---|
| Instance chart | `GH-infra-and-k8s-charts-central/helm-charts/public/lavinmq-instance` |
| Instance manifest | `apps/<env>/disabled/lavinmq/04-lavinmq-instance.yaml` |
| Operator manifest | `apps/<env>/disabled/lavinmq/02-lavinmq-operator.yaml` |
| etcd manifest | `apps/<env>/disabled/lavinmq/03-etcd.yaml` |
| etcd values | `gitops-values/<env>/apps/third-party-services/lavinmq-etcd-values.yaml` |
| NFS provisioner | `apps/<env>/disabled/lavinmq/01-nfs-provisioner.yaml` |

## 5. Dependencies

- LavinMQ operator + etcd (cluster coordination)
- NFS provisioner / persistent storage
- agentcis-v2 services as producers/consumers

## 6. Health Checks

```bash
kubectl get pods -n lavinmq-infra -o wide
kubectl get lavinmq -n lavinmq-infra 2>/dev/null   # if CRD present
kubectl logs -n lavinmq-infra <lavinmq-pod> --tail=100
# AMQP port reachability from a v2 pod
kubectl exec -it deploy/<v2-deployment> -n agentcis-v2 -- \
  sh -c "nc -zv <lavinmq-svc>.lavinmq-infra.svc.cluster.local 5672"
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| v2 consumer not processing | broker down / connection lost | LavinMQ pods, AMQP reachability |
| Messages piling up | consumer down, not broker | v2 consumer pods (`applications/agentcis-v2.md`) |
| Broker won't start | etcd unhealthy / storage | etcd pods, NFS/PVC |
| Connection refused | not enabled in this env | confirm app moved out of `disabled/` |
| Data/queue loss on restart | non-durable queues / storage | storage config, queue durability |

## 8. Detection

- agentcis-v2 message-driven features (check-in processing, mailer, auditlog) stop
- Connection errors in v2 pod logs
- Queue depth growing

## 9. Diagnosis Commands

```bash
kubectl get pods -n lavinmq-infra
kubectl describe pod <lavinmq-pod> -n lavinmq-infra
kubectl get pvc -n lavinmq-infra
kubectl logs <etcd-pod> -n lavinmq-infra --tail=100
# v2 side
kubectl logs deploy/agentcis-v2-checkin-consumer -n agentcis-v2 --tail=150 | grep -iE "amqp|connect|broker"
```

## 10. Resolution

1. **Not enabled:** if the target env still has LavinMQ under `disabled/`, enabling requires moving the manifest into the active `application/`/`external-service/` path and syncing — coordinate with platform owner.
2. **Broker pods down:** check etcd + storage first; re-sync `lavinmq-instance` (`infrastructure/argocd.md`).
3. **etcd unhealthy:** inspect etcd pods/PVC; restore quorum.
4. **Consumer-side (not broker):** see `applications/agentcis-v2.md` to restart the consumer.
5. **Restart broker (last resort):** non-durable messages may be lost — coordinate with the v2 owner.

## 11. Rollback

Revert the LavinMQ values/manifest commit and sync (`templates/rollback-template.md`).

## 12. Verification

- [ ] LavinMQ + etcd pods `Running`/`Ready`
- [ ] AMQP `5672` reachable from `agentcis-v2`
- [ ] v2 consumers processing; queue depth draining
- [ ] No broker connection errors in v2 logs
- [ ] Argo CD app `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | reachability/restart |
| L2 | agentcis-v2 owner | consumer/producer behavior |
| L3 | Platform lead | operator/etcd/storage, enablement decisions |

---

**Last updated:** 2026-06-09
