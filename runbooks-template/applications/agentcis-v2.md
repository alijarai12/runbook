# Service Runbook: Agentcis v2 Services

## 1. Purpose

The agentcis-v2 stack: Rust microservices plus the CRM frontend and a proxy webserver. Covers `proxy`, `crm-frontend`, `checkin-grpc`, `checkin-consumer`, `auditlog`, and `mailer`. These power check-in processing, audit logging, transactional mail, and the v2 CRM UI.

## 2. Scope

- **In scope:** all services in namespace `agentcis-v2`.
- **Out of scope:** Laravel v1 services, LavinMQ broker itself (`dependencies/lavinmq.md`).

## 3. Service Summary

| Service | Type | Role |
|---|---|---|
| `agentcis-v2-proxy` | backend (proxy) | edge/proxy webserver for v2 |
| `agentcis-v2-crm-frontend` | frontend | v2 CRM UI |
| `agentcis-v2-checkin-grpc` | backend (gRPC, Rust) | office check-in gRPC server |
| `agentcis-v2-checkin-consumer` | consumer (Rust) | processes check-in messages |
| `agentcis-v2-auditlog` | backend (Rust) | audit log service |
| `agentcis-v2-mailer` | backend (Rust) | transactional mail service |

Source repo: `agentcis-v2`.

## 4. Repository & Deployment Mapping

| Service | Argo CD app | Chart | Values file (`apps/agentcis-v2/`) |
|---|---|---|---|
| Proxy | `agentcis-v2-proxy` | `backend` | `proxy.yml` |
| CRM FE | `agentcis-v2-crm-frontend` | `frontend` | `agentcis-v2-crm-fe.yml` |
| Check-in gRPC | `agentcis-v2-checkin-grpc` | `backend` | `agentcis-v2-checkin-grpc.yml` |
| Check-in consumer | `agentcis-v2-checkin-consumer` | `backend` | `agentcis-v2-checkin-consumer.yml` |
| Audit log | `agentcis-v2-auditlog` | `backend` | `agentcis-v2-auditlog.yml` |
| Mailer | `agentcis-v2-mailer` | `backend` | `agentcis-v2-mailer.yml` |

- Manifest: `apps/<env>/application/services/agentcis-v2.yml`
- Namespace: `agentcis-v2`
- Charts: `GH-infra-and-k8s-charts-central/helm-charts/self-managed/`
- **Env diff:** production runs a reduced set — verify `apps/production/application/services/agentcis-v2.yml` before assuming a service exists there.

## 5. Dependencies

| Dependency | Detail | Runbook |
|---|---|---|
| LavinMQ (AMQP) | messaging for consumer/mailer/auditlog | `dependencies/lavinmq.md` |
| MongoDB | v2 data store | — |
| External Secrets | credentials | `dependencies/external-secrets.md` |
| Gateway/HTTPRoute | proxy + CRM routing | `infrastructure/ingress-or-gateway.md` |
| NFS | logs | `infrastructure/nfs-storage.md` |

## 6. Health Checks

```bash
kubectl get pods,deploy,hpa -n agentcis-v2 -o wide
```
> gRPC/consumer/Rust services may not expose HTTP probes the same way as Laravel — verify probe config per values file. Confirm pods `Running`/`Ready` and processing.

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| CRM UI down | crm-frontend / proxy / routing | FE + proxy pods, gateway |
| Check-ins not processed | checkin-consumer down or LavinMQ | consumer pod, `dependencies/lavinmq.md` |
| gRPC errors | checkin-grpc down / Mongo | grpc pod logs |
| Mail not sent | mailer down / SMTP / LavinMQ | mailer logs |
| Audit gaps | auditlog down / messaging | auditlog logs |
| CrashLoop | image/config/secret | `kubectl logs --previous` |

## 8. Detection

CRM users report errors, check-in processing delays, missing audit entries, undelivered v2 mail, 5xx on v2 routes.

## 9. Diagnosis Commands

```bash
kubectl get pods -n agentcis-v2 -o wide
kubectl logs deploy/<v2-deploy> -n agentcis-v2 --tail=200
kubectl logs deploy/<v2-deploy> -n agentcis-v2 --previous --tail=200
# Messaging-driven services: confirm broker reachability
kubectl exec -it deploy/agentcis-v2-checkin-consumer -n agentcis-v2 -- sh -c \
  "nc -zv <lavinmq-svc>.lavinmq-infra.svc.cluster.local 5672"
argocd app get agentcis-v2-checkin-consumer
```

## 10. Resolution Steps

1. Identify the failing service (UI, grpc, consumer, mailer, auditlog).
2. Messaging stall → `dependencies/lavinmq.md`; data → Mongo owner.
3. Transient → `kubectl rollout restart deployment/<v2-deploy> -n agentcis-v2`.
4. Bad release → rollback (section 11).

## 11. Rollback Steps

```bash
argocd app sync <agentcis-v2-app>      # after reverting image.tag in values
kubectl rollout undo deployment/<v2-deploy> -n agentcis-v2   # emergency
```

## 12. Verification

- [ ] Affected v2 pods Running/Ready
- [ ] CRM UI loads; check-in flow processes; mail sends; audit entries written
- [ ] LavinMQ reachable; consumer backlog draining
- [ ] Argo CD apps `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | agentcis-v2 team | Rust service/code issue |
| L3 | Platform lead | LavinMQ/Mongo/cluster-wide |

## 14. References

`service-inventory.md`, `dependencies/lavinmq.md`, `infrastructure/ingress-or-gateway.md`

---

**Last updated:** 2026-06-09
