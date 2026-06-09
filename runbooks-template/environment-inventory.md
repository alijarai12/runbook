# Agentcis Environment Inventory

## Purpose

Describe the `staging` and `production` environments — how they map to Git branches, what differs between them, and the key endpoints/registries — so responders apply changes to the correct environment.

## Scope

The two live environments managed by `gitops-agentcisapp-deployments` (`development/` exists but is empty). Cluster: self-managed Kubernetes with Argo CD GitOps.

## Environment ↔ Git Branch Model

| Environment | GitOps branch (`targetRevision`) | Argo CD apps path | Values path |
|---|---|---|---|
| Staging | `staging` | `apps/staging/` | `gitops-values/staging/` |
| Production | `production` | `apps/production/` | `gitops-values/production/` |

> Helm chart repo (`GH-infra-and-k8s-charts-central`) is also referenced per-app via `targetRevision`. Verify the branch in the app manifest before editing.

## Common Properties (both environments)

| Property | Value |
|---|---|
| GitHub org | `GlobalyHub` |
| Container registry (ECR) | `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com` |
| AWS region | `ap-southeast-2` |
| GitOps delivery | Argo CD (`automated.prune` + `selfHeal` on most apps) |
| Ingress | AWS Gateway API (ALB) in `gateways-agentcisapp` |
| Cache / queue backend | Dragonfly (Redis-compatible) in `agentcisapp-self-hosted` |
| Secrets | External Secrets → AWS Secrets Manager |
| Shared storage | NFS (`ReadWriteMany`) for logs/files |
| Image tag format | `<image>-<mm-dd>-<shortsha>` |

## Staging

| Property | Value |
|---|---|
| Branch | `staging` |
| Primary domains | `staging.agentcis.com`, `client.staging.agentcis.com`, `*.staging.agentcis.com` |
| Gateway | `mainapp-stage-alb-gateway` (ns `gateways-agentcisapp`) |
| Dragonfly DNS | `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local:6379` |
| NFS host | `nfs.agentcis-staging.internal` (e.g. `/nfs-staging/pods-storage/<svc>`) |
| Queue consumers | **Disabled** (`agentcisapp-queue-consumer.yml.disable`) |
| Purpose | Pre-production validation; safe to test fixes first |

## Production

| Property | Value |
|---|---|
| Branch | `production` |
| Primary domains | `<app.agentcis.com>` / `*.agentcis.com` (verify in `apps/production/public-traffic/`) |
| Gateway | production ALB gateway (verify name in production values) |
| Dragonfly DNS | `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local:6379` |
| NFS host | production NFS host (verify in `gitops-values/production/persistent-volume/`) |
| Queue consumers | **Enabled** (`agentcisapp-queue-consumer.yml`) |
| Purpose | Live customer traffic; change-controlled |

## Key Differences (staging vs production)

| Area | Staging | Production |
|---|---|---|
| Git branch | `staging` | `production` |
| Domains | `*.staging.agentcis.com` | `*.agentcis.com` |
| Queue consumers | disabled | enabled |
| agentcis-v2 footprint | full set (proxy, crm-fe, checkin grpc/consumer, auditlog, mailer) | reduced set (verify `apps/production/application/services/agentcis-v2.yml`) |
| NFS host/path | `nfs.agentcis-staging.internal` | production NFS host |
| Resource sizing / replicas | smaller | larger (verify per values file) |

## Access & Tooling

```bash
# Confirm which cluster/context you are on BEFORE acting
kubectl config current-context
kubectl get nodes

# Argo CD
argocd login <argocd-server>        # placeholder
argocd app list

# AWS / ECR (image existence checks)
aws ecr describe-images --repository-name <image> --region ap-southeast-2
```

> Always verify `kubectl config current-context` and the target Git branch before applying changes — staging and production are reconciled from different branches.

## Cross-References

- Service inventory: `service-inventory.md`
- Repository map: `architecture/repository-map.md`
- Dependency map: `architecture/dependency-map.md`

---

**Last updated:** 2026-06-09
