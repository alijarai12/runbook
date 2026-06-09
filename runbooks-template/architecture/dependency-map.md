# Agentcis Dependency Map

## Purpose

Show what every Agentcis service depends on, where those dependencies run, and the blast radius if one fails. Use this to answer "if X is down, what breaks?" during an incident.

## Scope

Shared platform dependencies (cache, queue, secrets, storage, ingress, monitoring) for `staging` and `production`. Per-service detail lives in each service runbook under `applications/`.

## Platform Dependencies

| Dependency | What it is | Where it runs | Used by | Runbook |
|---|---|---|---|---|
| **Dragonfly** | Redis-compatible cache + Laravel queue backend | ns `agentcisapp-self-hosted`, operator in `dragonfly-operator-system` | All Laravel apps & consumers | `dependencies/dragonfly.md` |
| **External Secrets** | Syncs AWS Secrets Manager → K8s Secrets | operator in `agentcisapp-self-hosted` | Any service with `externalSecrets.enabled` | `dependencies/external-secrets.md` |
| **LavinMQ** | AMQP message broker (for v2 Rust services) | ns `lavinmq-infra` (staging manifests under `apps/staging/disabled/`) | agentcis-v2 consumers/mailer | `dependencies/lavinmq.md` |
| **NFS** | Shared `ReadWriteMany` log/file storage | external NFS host (`nfs.agentcis-staging.internal`, prod equiv.) | All services mounting `logs-storage` PVC | `infrastructure/nfs-storage.md` |
| **AWS Gateway API (ALB)** | North-south ingress via Gateway + HTTPRoute | ns `gateways-agentcisapp` (`mainapp-stage-alb-gateway`) | All user-facing APIs/frontends | `infrastructure/ingress-or-gateway.md` |
| **Argo CD** | GitOps delivery / reconciliation | ns `argocd` | All services | `infrastructure/argocd.md` |
| **Monitoring (Grafana Alloy + Elastic)** | Log scraping (NFS + console) & metrics | external-service apps | Observability (not request path) | — |
| **Databases (MySQL / Mongo)** | App data stores | external / managed | App + microservices (MySQL), agentcis-v2 (Mongo) | — |

## Key Endpoints (in-cluster)

| Service | DNS | Port |
|---|---|---|
| Dragonfly | `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local` | `6379` (redis), `9999` (admin) |
| LavinMQ | `<lavinmq-svc>.lavinmq-infra.svc.cluster.local` | `5672` (AMQP) |
| Gateway | `mainapp-stage-alb-gateway` in `gateways-agentcisapp` | `https` |

> Laravel queue uses Dragonfly via `REDIS_HOST` / `QUEUE_REDIS_HOST` (set in each service's `startupCommand`). The Laravel job queue is therefore **Redis/Dragonfly-backed**, not AMQP. LavinMQ/AMQP is for the agentcis-v2 Rust services.

## Dependency → Impact (blast radius)

| If this fails | Impact |
|---|---|
| **Dragonfly down** | Cache misses + Laravel queue/jobs stop; sessions/cache errors across all Laravel apps & consumers. **Platform-wide P1.** |
| **External Secrets broken** | New/rotated secrets don't sync; pods recreated without required env may CrashLoop. Existing running pods usually unaffected until restart. |
| **LavinMQ down** | agentcis-v2 message-driven flows (checkin consumer, mailer, auditlog) stall. v2 scope only. |
| **NFS down/full** | Pods can't write logs; mount failures can block pod start (`ContainerCreating`). Log shipping stops. |
| **Gateway/ALB unhealthy** | External 5xx / timeouts for all user-facing routes even if pods are healthy. |
| **Argo CD down** | No new deploys/self-heal; running workloads keep running. |

## Dependency Diagram (logical)

```text
                    ┌─────────────────────────┐
   Internet ───────▶│ AWS ALB Gateway API     │ (ns: gateways-agentcisapp)
                    │ HTTPRoutes / target grps │
                    └───────────┬─────────────┘
                                │
        ┌───────────────────────┼─────────────────────────────┐
        ▼                       ▼                              ▼
 web-server APIs          microservice-*               agentcis-v2 (Rust)
 (parent/registration/    (onboarding/sms/             (proxy/crm/checkin/
  webhook/notification)    report/data-import/...)      auditlog/mailer)
        │                       │                              │
        ├──────────┬────────────┴──────────────┐              │
        ▼          ▼                            ▼              ▼
   Dragonfly    MySQL                     NFS log storage    LavinMQ / Mongo
 (cache+queue)  (app data)               (RWX logs)         (v2 messaging/data)
        ▲
        │  secrets injected via
   External Secrets ◀─── AWS Secrets Manager (ap-southeast-2)
```

## Cross-References

- Repository map: `architecture/repository-map.md`
- Service inventory: `service-inventory.md`
- Environment inventory: `environment-inventory.md`

---

**Last updated:** 2026-06-09
