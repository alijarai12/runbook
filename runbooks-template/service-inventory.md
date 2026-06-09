# Agentcis Service Inventory

## Purpose

Single lookup table mapping every deployed Agentcis service to its **namespace, Argo CD app, chart, GitOps values file, and source repo**. Start here when an incident names a service — it points you to the controlling files and the detailed runbook.

## Scope

All services deployed via `gitops-agentcisapp-deployments` for `staging` and `production`. Paths use `<env>` = `staging` or `production`. GitHub org `GlobalyHub`; ECR `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com`.

## How to read this

- **Argo CD app manifest** → `gitops-agentcisapp-deployments/apps/<env>/application/services/<file>`
- **Values file** → `gitops-agentcisapp-deployments/gitops-values/<env>/apps/<path>`
- **Chart** → `GH-infra-and-k8s-charts-central/helm-charts/self-managed/<chart>`

## Web Server Tier — namespace `agentcisapp-web-server`

Manifest file: `application/services/agentcisapp-webserver.yml` · chart: `backend` · source: `agentcis-app` (image `agentcisapp-parent`)

| Service | Argo CD app | Values file (`apps/web-server/`) | Runbook |
|---|---|---|---|
| Parent API | `agentcisapp-parent-api` | `agentcisapp-parent-api.yml` | `applications/agentcisapp-parent-api.md` |
| Registration API | `agentcisapp-registration-api` | `agentcisapp-registration-api.yml` | `applications/agentcisapp-registration-api.md` |
| Webhook API | `agentcisapp-webhook-api` | `agentcisapp-webhook-api.yml` | `applications/agentcisapp-webhook-api.md` |
| Notification Broadcast | `agentcisapp-notification-broadcast-api` | `agentcisapp-notification-broadcast.yml` | `applications/agentcisapp-notification.md` |
| Notification Socket | `agentcisapp-notification-socket-api` | `agentcisapp-notification-socket.yml` | `applications/agentcisapp-notification.md` |

## Laravel Microservices — namespace `microservice-*`

Source: `agentcis-app` (+ `agentcis-agent-portal` for portals) · charts: `frontend` / `backend` / `consumer` · values under `apps/microservice/`

| Service | Namespace | Manifest file | Argo CD app(s) | Values file(s) | Runbook |
|---|---|---|---|---|---|
| Authentication | `microservice-authentication` | `microservice-authentication.yml` | `microservice-authentication-api` | `microservice-api-authentication.yml` | `applications/microservice-authentication.md` |
| Onboarding | `microservice-onboarding` | `onboarding.yml` | `onboarding-frontend`, `onboarding-api` | `onboarding-fe.yml`, `onboarding-api.yml` | `applications/onboarding.md` |
| SMS Campaign | `microservice-sms-campaign` | `sms-campaign.yml` | `sms-campaign-frontend`, `sms-campaign-api` | `sms-campaign-fe.yml`, `sms-campaign-api.yml` | `applications/sms-campaign.md` |
| Report Scheduler | `microservice-report-scheduler` | `report-scheduler.yml` | `report-scheduler-frontend`, `report-scheduler-api` | `report-scheduler-fe.yml`, `report-scheduler-api.yml` | `applications/report-scheduler.md` |
| Data Import | `microservice-data-import` | `data-import.yml` | `data-import-frontend`, `data-import-api`, `data-import-consumer` | `data-import-fe.yml`, `data-import-api.yml`, `data-import-consumer.yml` | `applications/data-import.md` |
| Email Summary | `microservice-email-summary` | `email-summary.yml` | `email-summary-*` | `email-summary-fe.yml`, `email-summary-api.yml` | — |
| Agent Portal | `microservice-agent-portal` | `agent-portal.yml` | `agent-portal-frontend`, `agent-portal-api` | `agent-portal-fe.yml`, `agent-portal-api.yml` | `applications/agent-portal.md` |
| Sub Agent Portal | `microservice-sub-agent-portal` | `sub-agent-portal.yml` | `sub-agent-portal-*` | `sub-agent-portal-fe.yml`, `sub-agent-portal-api.yml` | `applications/agent-portal.md` |

## Queue Consumers & Cron — namespace `agentcisapp-queue-consumer`

Source: `agentcis-app` (image `agentcisapp-consumer`) · chart: `consumer` · values under `apps/queue-consumer/`
> Staging: `application/services/agentcisapp-queue-consumer.yml.disable` (disabled). Production: `agentcisapp-queue-consumer.yml` (enabled).

| Consumer | Argo CD app | Values file |
|---|---|---|
| analytics | `agentcisapp-analytics-consumer` | `analytics-queue.yml` |
| automation | `agentcisapp-automation-consumer` | `automation-queue.yml` |
| campaign | `agentcisapp-campaign-consumer` | `campaign-queue.yml` |
| crm | `agentcisapp-crm-consumer` | `crm-queue.yml` |
| default | `agentcisapp-default-consumer` | `default-queue.yml` |
| inbound | `agentcisapp-inbound-consumer` | `inbound-queue.yml` |
| outbound | `agentcisapp-outbound-consumer` | `outbound-queue.yml` |
| partner | `agentcisapp-partner-consumer` | `partner-queue.yml` |
| report | `agentcisapp-report-consumer` | `report-queue.yml` |
| report-custom | (see manifest) | `report-custom-queue.yml` |
| cron (even) | `agentcisapp-even-cron-schedular` | `cron-even-schedular.yml` |
| cron (odd) | `agentcisapp-odd-cron-schedular` | `cron-odd-schedular.yml` |

Manifest: `application/services/cron-schedular.yml` (crons) + `agentcisapp-queue-consumer.yml(.disable)` (queues). Runbook: `applications/queue-consumers.md`.

## SuperAdmin — namespace `agentcisapp-superadmin`

Source: `agentcis-super-admin` · manifest: `superadmin.yml` · values under `apps/superadmin/`

| Service | Argo CD app | Chart | Values file |
|---|---|---|---|
| Frontend | `superadmin-frontend` | `frontend` | `superadmin-fe.yml` |
| API | `superadmin-api` | `backend` | `superadmin-api.yml` |
| Consumer | `superadmin-consumer` | `consumer` | `superadmin-consumer.yml` |

Runbook: `applications/superadmin.md`.

## Agentcis v2 — namespace `agentcis-v2`

Source: `agentcis-v2` · manifest: `agentcis-v2.yml` · values under `apps/agentcis-v2/`

| Service | Argo CD app | Chart | Values file |
|---|---|---|---|
| Proxy webserver | `agentcis-v2-proxy` | `backend` | `proxy.yml` |
| CRM frontend | `agentcis-v2-crm-frontend` | `frontend` | `agentcis-v2-crm-fe.yml` |
| Check-in gRPC | `agentcis-v2-checkin-grpc` | `backend` | `agentcis-v2-checkin-grpc.yml` |
| Check-in consumer | `agentcis-v2-checkin-consumer` | `backend` | `agentcis-v2-checkin-consumer.yml` |
| Audit log | `agentcis-v2-auditlog` | `backend` | `agentcis-v2-auditlog.yml` |
| Mailer | `agentcis-v2-mailer` | `backend` | `agentcis-v2-mailer.yml` |

Runbook: `applications/agentcis-v2.md`.

## Website — namespace `agentcis-website`

| Service | Argo CD app | Chart | Values file |
|---|---|---|---|
| Website | `agentcis-website` | `backend` | `apps/agentcis-website/agentcis-website.yml` |

## Platform / External Services

| Component | Argo CD app | Namespace | Manifest | Runbook |
|---|---|---|---|---|
| Dragonfly cache | `agentcisapp-dragonfly-cache` (+ `dragonfly-operator`) | `agentcisapp-self-hosted` | `external-service/caching-dragonfly.yml` | `dependencies/dragonfly.md` |
| External Secrets | `agentcisapp-external-secrets` | `agentcisapp-self-hosted` | `external-service/aws-secret-manager.yml` | `dependencies/external-secrets.md` |
| LavinMQ | `lavinmq-instance` (+ operator/etcd) | `lavinmq-infra` | `apps/staging/disabled/lavinmq/` | `dependencies/lavinmq.md` |
| AWS API Gateway | `agentcisapp-aws-api-gateway` | `gateways-agentcisapp` | `public-traffic/aws-gw-agentcisapp-parent.yml`, `aws-gw-agentcisapp-microservice.yml` | `infrastructure/ingress-or-gateway.md` |
| NFS provisioner | `nfs-provisioner` | `nfs-provisioner` | `apps/staging/disabled/lavinmq/01-nfs-provisioner.yaml` | `infrastructure/nfs-storage.md` |
| Monitoring (Alloy/Elastic) | `alloy-*`, `elastic-stack` | various | `external-service/alloy-*.yml`, `elastic-stack.yml` | — |

---

**Last updated:** 2026-06-09
