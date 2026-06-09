# Agentcis Platform Runbooks

Operational runbooks for incident response, troubleshooting, deployments, platform operations, and service lifecycle management.

---

## Start Here

When investigating an issue, read these documents first:

1. `inventory/service-inventory.md`

   * Find the service, namespace, Argo CD application, values file, chart, and owner.

2. `architecture/system-overview.md`

   * Understand repositories, application groups, shared dependencies, and environments.

3. `architecture/deployment-flow.md`

   * Understand how application repos, Helm charts, and GitOps deployments connect through Argo CD.

4. `architecture/dependency-map.md`

   * Understand service dependencies and potential blast radius.

---

## Runbook Categories

### Architecture

Platform design and repository relationships.

```text
architecture/
├── system-overview.md
├── deployment-flow.md
└── dependency-map.md
```

### Inventory

Source of truth for services, environments, namespaces, dependencies, and Argo CD applications.

```text
inventory/
└── service-inventory.md
```

### Incidents

Used during active incidents.

```text
incidents/
├── service-outage.md
├── service-slowdown.md
└── app-errors.md
```

### Applications

Application-specific operational runbooks.

```text
applications/
├── parent-set.md
├── authentication.md
├── microservices-set.md   # includes the Portal set services
├── queue-consumers.md
├── superadmin-set.md
├── agentcis-v2-set.md
└── website.md
```

### Dependencies

Shared services used across the platform.

```text
dependencies/
├── database.md
├── dragonfly-cache.md
└── lavinmq.md
```

### Infrastructure

Platform-level operational runbooks.

```text
infrastructure/
├── kubernetes.md
├── argocd.md
└── ingress-gateway.md
```

### Operations

Common operational procedures.

```text
operations/
└── rollback.md
```

### Lifecycle

Service onboarding, migrations, upgrades, and deprecations.

```text
lifecycle/
├── new-service-integration.md
├── service-deprecation.md
├── redis-to-dragonfly-migration.md
├── queue-migration.md
└── database-upgrade.md
```

---

## Planned Runbooks (Not Yet Written)

The following runbooks are on the roadmap but do not exist yet. Create them from `templates/` as needed:

```text
inventory/      environment-inventory.md
architecture/   repository-map.md
incidents/      deployment-failure.md, database-failure.md, cache-failure.md, queue-failure.md, storage-failure.md
dependencies/   external-secrets.md, nfs-storage.md, monitoring.md
infrastructure/ backend-chart.md, frontend-chart.md, consumer-chart.md, terraform-infra.md, ansible-platform.md
operations/     scaling.md, backup-restore.md, cluster-health-check.md, deployment-process.md, release-process.md, secret-rotation.md
```

---

## Incident Triage Order

Follow this order during troubleshooting:

```text
Kubernetes Runtime
        ↓
Argo CD Sync / Health
        ↓
GitOps Values
        ↓
Helm Chart
        ↓
Application Logs
        ↓
Dependencies
    ├─ Dragonfly
    ├─ LavinMQ
    ├─ Database
    ├─ NFS Storage
    └─ Gateway / Ingress
```

Always investigate layer by layer.

Do not assume the application is the root cause until infrastructure and dependencies have been verified.

---

## GitOps Principles

* Git is the source of truth.
* Avoid manual changes to Kubernetes resources managed by Argo CD.
* Most applications use:

  * `automated`
  * `prune`
  * `selfHeal`
* Manual `kubectl edit` changes will usually be reverted by Argo CD.
* Fix the GitOps manifest or values file, commit the change, and allow Argo CD to reconcile.

---

## Runbook Standards

Every runbook should include:

1. Purpose
2. Scope
3. Repository Mapping

   * Source repository
   * Argo CD application
   * Values file
   * Helm chart
   * Namespace
4. Environment (Staging / Production)
5. Detection
6. Diagnosis
7. Resolution
8. Verification
9. Rollback
10. Escalation
11. Last Updated

---

## Guiding Principle

Runbooks are operational documents.

A runbook should answer:

* What is broken?
* How do I detect it?
* Where do I look first?
* Which repository controls it?
* Which Argo CD application deploys it?
* Which values file configures it?
* Which Helm chart renders it?
* How do I recover it safely?
* How do I verify recovery?
* When should I escalate?

