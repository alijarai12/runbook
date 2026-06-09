# Agentcis Repository Map

## Purpose

This document explains how the Agentcis application repositories, infrastructure repository, and GitOps deployment repository are connected, so an on-call engineer can trace any running pod back to the exact file that controls it.

## Scope

Covers the four application repos, the infra/Helm repo, and the GitOps repo for `staging` and `production`. GitHub org: `GlobalyHub`. Container registry: `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com` (region `ap-southeast-2`).

## Repository Layers

### 1. Application Code Repositories

These repositories contain the application source code and build the container images.

| Repository | Purpose | Deployed services | Image(s) |
|---|---|---|---|
| `agentcis-app` | Main Laravel application | parent-api, registration-api, webhook-api, notification-broadcast/socket, Laravel microservices (onboarding, sms-campaign, report-scheduler, data-import, email-summary, agent-portal, sub-agent-portal), queue consumers | `agentcisapp-parent`, `agentcisapp-consumer`, per-microservice images |
| `agentcis-agent-portal` | Agent / sub-agent portal | agent-portal, sub-agent-portal | portal images |
| `agentcis-super-admin` | Super admin platform | superadmin fe / api / consumer | superadmin images |
| `agentcis-v2` | Rust microservices + v2 CRM | proxy, crm-frontend, checkin-grpc, checkin-consumer, auditlog, mailer | per-service images |

> Image tag convention (set by CI, written into GitOps values): `<image>-<mm-dd>-<shortsha>` (e.g. `agentcisapp-parent-06-09-c199f8d`).

## 2. Infrastructure Repository

Repository:

`GH-infra-and-k8s-charts-central`

Purpose:

- Ansible server setup
- Terraform infrastructure setup
- Reusable Helm chart templates
- Kubernetes base templates
- Argo CD bootstrap setup
- Runbooks

Important paths:

| Path | Purpose |
|---|---|
| `helm-charts/self-managed/backend` | Backend service Helm template |
| `helm-charts/self-managed/frontend` | Frontend service Helm template |
| `helm-charts/self-managed/consumer` | Consumer/worker Helm template |
| `helm-charts/public/dragonflyoss` | Dragonfly cache Helm chart |
| `helm-charts/public/lavinmq-instance` | LavinMQ instance Helm chart |
| `terraform-iaac` | AWS infrastructure |
| `ansible-config-mgmt` | Server/Kubernetes setup |
| `runbooks` | Operational runbooks |

## 3. GitOps Deployment Repository

Repository:

`gitops-agentcisapp-deployments`

Purpose:

- Argo CD application manifests
- Environment-specific values
- Staging deployment config
- Production deployment config
- Persistent volume manifests
- External service manifests

Important paths:

| Path | Purpose |
|---|---|
| `apps/staging/application/services` | Staging Argo CD service applications |
| `apps/production/application/services` | Production Argo CD service applications |
| `gitops-values/staging/apps` | Staging service values |
| `gitops-values/production/apps` | Production service values |
| `apps/staging/external-service` | Staging external dependencies |
| `apps/production/external-service` | Production external dependencies |
| `apps/staging/public-traffic` | Staging public routing |
| `apps/production/public-traffic` | Production public routing |

## Deployment Flow

1. Developer updates application code.
2. CI pipeline builds Docker image.
3. Image tag is updated in GitOps values file.
4. Argo CD detects the Git change.
5. Argo CD applies the Helm chart using:
   - chart template from `GH-infra-and-k8s-charts-central`
   - values from `gitops-agentcisapp-deployments`
6. Kubernetes creates/updates pods, services, ingress/routes, HPA, secrets, and volumes.

### Argo CD Application shape (important)

Every Argo CD `Application` uses **two sources**:

```yaml
sources:
- repoURL: https://github.com/GlobalyHub/gitops-agentcisapp-deployments.git   # values
  targetRevision: "staging"          # branch == environment
  ref: values
- repoURL: https://github.com/GlobalyHub/GH-infra-and-k8s-charts-central.git  # chart
  path: "helm-charts/self-managed/<chart>"
  targetRevision: "staging"
  helm:
    valueFiles:
      - $values/gitops-values/<env>/apps/<group>/<file>.yml
```

- **Branch = environment**: staging apps track `staging`, production apps track `production`.
- Most apps run `automated.prune: true` + `selfHeal: true` → manual `kubectl` edits are reverted; fix Git.

### Kubernetes Namespaces

| Namespace | Contents |
|---|---|
| `agentcisapp-web-server` | parent, registration, webhook, notification-broadcast, notification-socket APIs |
| `agentcis-v2` | v2 proxy, CRM frontend, checkin-grpc, checkin-consumer, auditlog, mailer |
| `microservice-authentication` | authentication microservice |
| `microservice-agent-portal` | agent portal fe/api |
| `microservice-data-import` | data import fe/api/consumer |
| `microservice-onboarding` | onboarding fe/api |
| `microservice-sms-campaign` | sms campaign fe/api |
| `microservice-report-scheduler` | report scheduler fe/api |
| `microservice-email-summary` | email summary fe/api |
| `microservice-sub-agent-portal` | sub agent portal fe/api |
| `agentcisapp-superadmin` | superadmin fe/api/consumer |
| `agentcisapp-queue-consumer` | queue consumers + cron schedulers |
| `agentcis-website` | marketing/website |
| `agentcisapp-self-hosted` | Dragonfly cache, external-secrets |
| `gateways-agentcisapp` | AWS Gateway API (ALB) gateway + HTTPRoutes |
| `dragonfly-operator-system` | Dragonfly operator |

## Troubleshooting Flow

When a service has an issue, check in this order:

1. Kubernetes runtime state
2. Argo CD app health/sync status
3. GitOps values file
4. Helm chart template
5. Application logs
6. Application source repo if code issue is suspected
7. Dependencies such as DB, Dragonfly, LavinMQ, NFS

## Cross-References

- Dependency map: `dependency-map.md`
- Service inventory: `../service-inventory.md`
- Environment inventory: `../environment-inventory.md`

---

**Last updated:** 2026-06-09