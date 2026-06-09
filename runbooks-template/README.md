# Runbooks

This directory contains operational runbooks for handling incidents, troubleshooting infrastructure, managing deployments, and supporting service lifecycle tasks.

## Start Here

1. `architecture/repository-map.md` - how the app repos, infra/Helm repo, and GitOps repo connect.
2. `architecture/dependency-map.md` - what depends on what, and the blast radius of each dependency.
3. `service-inventory.md` - lookup table: service -> namespace, Argo CD app, chart, values file, runbook.
4. `environment-inventory.md` - staging vs production differences and key endpoints.

## Main Categories

- `architecture/` - repository map and dependency map
- `incidents/` - outage, slowdown, app errors, deployment failures
- `applications/` - per-service runbooks (web-server, microservices, consumers, superadmin, agentcis-v2)
- `infrastructure/` - Argo CD, Kubernetes, ingress/gateway, NFS storage
- `dependencies/` - Dragonfly, LavinMQ, external secrets
- `templates/` - service, incident, rollback, integration, deprecation templates
- `operations/` - rollback, scaling, backup, restore, health checks
- `lifecycle/` - new service integration and service deprecation

## Triage Order (every incident)

Kubernetes runtime -> Argo CD sync/health -> GitOps values -> Helm chart -> app logs -> dependencies (Dragonfly/LavinMQ/NFS/secrets/gateway).

> GitOps is the source of truth. Most Argo CD apps run `automated.prune` + `selfHeal`, so manual `kubectl` edits are reverted - fix the Git values/manifest, then sync.

## Rule

Every runbook must include:

1. Purpose
2. Scope
3. Repo mapping (repo / Argo CD app / values file / chart / namespace)
4. Environment (staging and production)
5. Detection
6. Diagnosis
7. Resolution
8. Verification
9. Rollback
10. Escalation
11. Last updated