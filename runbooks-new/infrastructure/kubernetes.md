# Service Runbook: Kubernetes

## Purpose

This runbook is used to troubleshoot and operate the Kubernetes clusters running Agentcis workloads.

Kubernetes is responsible for:

* Running application pods
* Managing deployments
* Service discovery
* Networking
* Storage attachments

---

## Scope

Applies to:

* All Agentcis applications
* Dragonfly
* LavinMQ
* Argo CD

Environments:

* Staging
* Production

---

## Service Details

| Item          | Value                   |
| ------------- | ----------------------- |
| Component     | Kubernetes              |
| Cluster Type  | Self-managed Kubernetes |
| Runbook Owner | DevOps Team             |

---

## Dependencies

| Dependency  | Purpose               |
| ----------- | --------------------- |
| Nodes       | Run workloads         |
| NFS Storage | Persistent volumes    |
| Argo CD     | Deployment management |

---

## Common Symptoms

* Pod CrashLoopBackOff
* Pod Pending
* ImagePullBackOff
* Node NotReady
* Service unavailable
* PVC mount failure

---

## Quick Checks

```bash
kubectl get nodes

kubectl get pods -A

kubectl get events -A --sort-by=.lastTimestamp | tail -50

kubectl top nodes
```

---

## Troubleshooting Order

```text
Node Health
    ↓
Pod Status
    ↓
Events
    ↓
Storage
    ↓
Networking
```

---

## Diagnosis

| Symptom          | First Check           |
| ---------------- | --------------------- |
| Pod Pending      | Resource availability |
| CrashLoopBackOff | Pod logs              |
| ImagePullBackOff | Image and registry    |
| Node NotReady    | Node status           |
| PVC issue        | PV/PVC status         |

---

## Resolution

Common actions:

```bash
kubectl describe pod <pod>

kubectl logs <pod>

kubectl rollout restart deployment/<deployment>
```

---

## Rollback

Use GitOps rollback first.

```bash
git revert <commit-id>
git push origin <branch>
```

Then sync through Argo CD.

---

## Verification

Confirm:

* Nodes are Ready
* Pods are Running
* Deployments are Healthy
* Applications are reachable

---

## Escalation

Escalate if:

* Multiple nodes fail
* Cluster networking fails
* Storage is unavailable

---

## Related Runbooks

* infrastructure/argocd.md
* dependencies/database.md
* dependencies/dragonfly-cache.md

---

**Last Updated:** 2026-06-09
