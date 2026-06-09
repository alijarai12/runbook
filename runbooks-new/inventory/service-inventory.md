# Service Inventory

## Purpose

This document provides a quick reference for all Agentcis services, their repositories, namespaces, deployment manifests, and dependencies.

Use this document to identify:

* Service ownership
* Namespace
* Source repository
* Argo CD application (the `metadata.name` of the Argo CD `Application`)
* GitOps manifest (the file under `apps/<env>/...` that defines the Argo CD application)
* Helm values file (under `gitops-values/<env>/...`)
* Major dependencies

## Conventions

* **GitOps repo:** `gitops-agentcisapp-deployments` (branches: `staging`, `production`, `development`).
* **Chart repo:** `GH-infra-and-k8s-charts-central` (charts under `helm-charts/self-managed/*`).
* A single GitOps manifest file usually defines **multiple** Argo CD `Application` objects. Use the Argo CD application name (not the file name) with `argocd app get/sync`.
* Paths below use `<env>` = `staging` | `production`.

---

# Parent Set

* **Source repo:** `agentcis-app`
* **Namespace:** `agentcisapp-web-server`
* **GitOps manifest:** `apps/<env>/application/services/agentcisapp-webserver.yml`
* **Helm chart:** `helm-charts/self-managed/backend`

| Argo CD Application                       | Values file (`gitops-values/<env>/apps/web-server/`) | Dependencies  |
| ----------------------------------------- | ---------------------------------------------------- | ------------- |
| agentcisapp-parent-api                    | agentcisapp-parent-api.yml                           | DB, Dragonfly |
| agentcisapp-registration-api              | agentcisapp-registration-api.yml                     | DB, Dragonfly |
| agentcisapp-webhook-api                   | agentcisapp-webhook-api.yml                          | DB, Dragonfly |
| agentcisapp-notification-broadcast-api    | agentcisapp-notification-broadcast.yml               | DB, Dragonfly |
| agentcisapp-notification-socket-api       | agentcisapp-notification-socket.yml                  | DB, Dragonfly |

---

# Authentication

* **Source repo:** `agentcis-app` · **Namespace:** `microservice-authentication`
* **GitOps manifest:** `apps/<env>/application/services/microservice-authentication.yml`
* **Helm chart:** `helm-charts/self-managed/backend`

| Argo CD Application              | Values file (`gitops-values/<env>/apps/microservice/`) | Dependencies  |
| -------------------------------- | ------------------------------------------------------ | ------------- |
| microservice-authentication-api  | microservice-api-authentication.yml                    | DB, Dragonfly |

---

# Microservices Set

* **Source repo:** `agentcis-app` · **Charts:** `frontend`, `backend`, `consumer`
* **Manifests:** `apps/<env>/application/services/<service>.yml`
* **Values dir:** `gitops-values/<env>/apps/microservice/`

| Service          | Namespace                     | Manifest             | Argo CD Applications                                                       |
| ---------------- | ----------------------------- | -------------------- | ------------------------------------------------------------------------- |
| Onboarding       | microservice-onboarding       | onboarding.yml       | onboarding-frontend, onboarding-api                                       |
| SMS Campaign     | microservice-sms-campaign     | sms-campaign.yml     | sms-campaign-frontend, sms-campaign-api                                   |
| Report Scheduler | microservice-report-scheduler | report-scheduler.yml | report-scheduler-frontend, report-scheduler-api                          |
| Data Import      | microservice-data-import      | data-import.yml      | data-import-frontend, data-import-api, data-import-consumer              |
| Email Summary    | microservice-email-summary    | email-summary.yml    | email-summary-frontend, email-summary-api                                |

---

# Portal Set

* **Source repo:** `agentcis-agent-portal` · **Charts:** `frontend`, `backend`
* **Values dir:** `gitops-values/<env>/apps/microservice/`

| Service          | Namespace                     | Manifest             | Argo CD Applications                          |
| ---------------- | ----------------------------- | -------------------- | --------------------------------------------- |
| Agent Portal     | microservice-agent-portal     | agent-portal.yml     | agent-portal-frontend, agent-portal-api       |
| Sub Agent Portal | microservice-sub-agent-portal | sub-agent-portal.yml | sub-agent-portal-frontend, sub-agent-portal-api |

---

# SuperAdmin Set

* **Source repo:** `agentcis-super-admin` · **Namespace:** `agentcisapp-superadmin`
* **GitOps manifest:** `apps/<env>/application/services/superadmin.yml`
* **Values dir:** `gitops-values/<env>/apps/superadmin/`

| Argo CD Application | Values file               | Chart    | Dependencies  |
| ------------------- | ------------------------- | -------- | ------------- |
| superadmin-frontend | superadmin-fe.yml         | frontend | Dragonfly     |
| superadmin-api      | superadmin-api.yml        | backend  | DB, Dragonfly |
| superadmin-consumer | superadmin-consumer.yml   | consumer | DB, Dragonfly |

---

# Queue Consumers

* **Source repo:** `agentcis-app` · **Namespace:** `agentcisapp-queue-consumer`
* **Helm chart:** `helm-charts/self-managed/consumer`

| Group           | Manifest                       | Argo CD Applications                                       | Values dir                                  | Dependencies     |
| --------------- | ------------------------------ | ---------------------------------------------------------- | ------------------------------------------- | ---------------- |
| Queue Consumers | agentcisapp-queue-consumer.yml | (per-consumer apps)                                        | gitops-values/<env>/apps/queue-consumer/    | LavinMQ, DB, Dragonfly |
| Cron Schedulers | cron-schedular.yml             | agentcisapp-even-cron-schedular, agentcisapp-odd-cron-schedular | cron-even-schedular.yml, cron-odd-schedular.yml | DB         |

> Note: In **staging** the queue-consumer manifest is currently `agentcisapp-queue-consumer.yml.disable` (disabled). It is active in **production**.

---

# Agentcis V2

* **Source repo:** `agentcis-v2` · **Namespace:** `agentcis-v2`
* **GitOps manifest:** `apps/<env>/application/services/agentcis-v2.yml`
* **Values dir:** `gitops-values/<env>/apps/agentcis-v2/`

| Argo CD Application          | Values file                      | Chart    | Dependencies        |
| ---------------------------- | -------------------------------- | -------- | ------------------- |
| agentcis-v2-proxy            | proxy.yml                        | backend  | gRPC services       |
| agentcis-v2-crm-frontend     | agentcis-v2-crm-fe.yml           | frontend | Proxy               |
| agentcis-v2-checkin-grpc     | agentcis-v2-checkin-grpc.yml     | backend  | MongoDB, LavinMQ    |
| agentcis-v2-checkin-consumer | agentcis-v2-checkin-consumer.yml | backend  | MongoDB, LavinMQ    |
| agentcis-v2-auditlog         | agentcis-v2-auditlog.yml         | backend  | MongoDB, LavinMQ    |
| agentcis-v2-mailer           | agentcis-v2-mailer.yml           | backend  | LavinMQ             |

---

# Website

| Argo CD Application | Namespace        | Source Repo  | Manifest             | Values file                                                  | Chart   |
| ------------------- | ---------------- | ------------ | -------------------- | ------------------------------------------------------------ | ------- |
| agentcis-website    | agentcis-website | agentcis-app | agentcis-website.yml | gitops-values/<env>/apps/agentcis-website/agentcis-website.yml | backend |

---

# Shared Dependencies

| Component   | Argo CD Application(s)                          | Namespace                 | Chart / Source                          | Purpose                             |
| ----------- | ---------------------------------------------- | ------------------------- | --------------------------------------- | ----------------------------------- |
| Database    | external (managed) — see `dependencies/database.md` | n/a                   | external                                | Primary application data store      |
| Dragonfly   | dragonfly-operator, agentcisapp-dragonfly-cache | dragonfly-operator-system, agentcisapp-self-hosted | helm-charts/public/dragonflyoss | Cache and session storage |
| LavinMQ     | lavinmq-operator, lavinmq-instance             | lavinmq-infra             | helm-charts/public/lavinmq-*            | Message broker and queue processing |
| NFS Storage | nfs-provisioner                                | (storage)                 | helm-charts/public/nfs-provisioner      | Shared persistent storage           |
| Argo CD     | n/a (platform)                                 | argocd                    | platform                                | GitOps deployment management        |
| Kubernetes  | n/a (platform)                                 | n/a                       | self-managed                            | Application runtime platform        |

---

**Last Updated:** 2025-10-15 2026-06-09
