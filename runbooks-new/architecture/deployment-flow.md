# Deployment Flow

## Purpose

Describes how application changes are deployed to Kubernetes using GitOps.

---

## Deployment Flow

```text
Developer
    ↓
Application Repository
    ↓
Docker Image Build
    ↓
Container Registry (ECR)
    ↓
GitOps Repository Update
    ↓
Argo CD Sync
    ↓
Helm Chart Render
    ↓
Kubernetes Deployment
```

---

## Repositories Involved

### Application Repository

Examples:

* agentcis-app
* agentcis-agent-portal
* agentcis-super-admin
* agentcis-v2

Responsible for:

* Source code
* Docker image build

---

### Infrastructure Repository

Repository:

```text
GH-infra-and-k8s-charts-central
```

Responsible for:

* Helm charts
* Terraform
* Ansible
* Shared infrastructure

---

### GitOps Repository

Repository:

```text
gitops-agentcisapp-deployments
```

Responsible for:

* Argo CD applications
* Environment values
* Deployment manifests

---

## Argo CD

Argo CD continuously compares:

```text
Git Desired State
        vs
Cluster Actual State
```

If a difference is detected:

```text
Argo CD Sync
        ↓
Cluster Updated
```

---

## Important Rule

Git is the source of truth.

Avoid manual changes to Argo-managed Kubernetes resources.

Most applications use:

* Automated Sync
* Self Heal
* Prune

Manual changes may be reverted automatically.

---

## Related Documents

* repository-map.md
* dependency-map.md
* service-inventory.md
* infrastructure/argocd.md

---

**Last Updated:** 2026-06-09
