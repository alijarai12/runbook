# System Overview

## Purpose

Provides a high-level overview of the Agentcis platform.

Use this document to understand:

* Major repositories
* Major services
* Shared dependencies
* Deployment architecture

---

## Repositories

| Repository                      | Purpose                                            |
| ------------------------------- | -------------------------------------------------- |
| agentcis-app                    | Main application services                          |
| agentcis-agent-portal           | Agent Portal                                       |
| agentcis-super-admin            | SuperAdmin                                         |
| agentcis-v2                     | Agentcis V2 services                               |
| GH-infra-and-k8s-charts-central | Infrastructure, Helm, Terraform, Ansible, Runbooks |
| gitops-agentcisapp-deployments  | Argo CD applications and deployment values         |

---

## Application Groups

* Parent Set
* Authentication
* Microservices
* Queue Consumers
* Agent Portal
* SuperAdmin
* Agentcis V2
* Website

---

## Shared Dependencies

* Database
* Dragonfly Cache
* LavinMQ
* NFS Storage
* Argo CD
* Kubernetes

---

## Environments

* Staging
* Production

---

## Deployment Model

```text
Application Code
      ↓
Docker Image
      ↓
GitOps Values
      ↓
Argo CD
      ↓
Helm Charts
      ↓
Kubernetes
```

---

## Related Documents

* repository-map.md
* dependency-map.md
* service-inventory.md

---

**Last Updated:** 2026-06-09
