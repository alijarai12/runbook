# Runbook Template Guide

Use this guide when creating new runbooks.

---

## service-template.md

Use for:

* Application runbooks
* Dependency runbooks
* Infrastructure runbooks

Examples:

```text
applications/parent-set.md
applications/authentication.md
applications/queue-consumers.md

dependencies/database.md
dependencies/dragonfly-cache.md
dependencies/lavinmq.md

infrastructure/argocd.md
infrastructure/kubernetes.md
```

Purpose:

```text
How to operate, troubleshoot, and recover a service or platform component.
```

---

## incident-template.md

Use for incident response procedures.

Examples:

```text
incidents/service-outage.md
incidents/service-slowdown.md
incidents/app-errors.md
incidents/deployment-failure.md
```

Purpose:

```text
Step-by-step actions during an active incident.
```

---

## rollback-template.md

Use for rollback procedures.

Examples:

```text
operations/rollback.md
operations/service-rollback.md
```

Purpose:

```text
How to safely revert a deployment or configuration change.
```

---

## deprecation-template.md

Use for upgrades, migrations, and service retirement.

Examples:

```text
lifecycle/service-deprecation.md
lifecycle/database-upgrade.md
lifecycle/queue-migration.md
lifecycle/redis-to-dragonfly-migration.md
```

Purpose:

```text
How to replace, upgrade, migrate, or remove a component.
```

---

## Decision Matrix

| Creating a runbook for... | Template                |
| ------------------------- | ----------------------- |
| Application               | service-template.md     |
| Database                  | service-template.md     |
| Cache                     | service-template.md     |
| Queue                     | service-template.md     |
| Argo CD                   | service-template.md     |
| Kubernetes                | service-template.md     |
| Service outage            | incident-template.md    |
| Service slowdown          | incident-template.md    |
| Deployment failure        | incident-template.md    |
| Rollback process          | rollback-template.md    |
| Service deprecation       | deprecation-template.md |
| Database upgrade          | deprecation-template.md |
| Queue migration           | deprecation-template.md |

---
