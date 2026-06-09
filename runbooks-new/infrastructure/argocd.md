# Service Runbook: Argo CD

## Purpose

This runbook is used to troubleshoot and operate Argo CD for Agentcis staging and production deployments.

Argo CD manages GitOps deployments from the `gitops-agentcisapp-deployments` repo and applies Helm charts from the `GH-infra-and-k8s-charts-central` repo.

---

## Scope

Applies to:

- Argo CD application sync issues
- Degraded applications
- OutOfSync applications
- Failed Helm rendering
- GitOps deployment problems

Environments:

- Staging
- Production

Namespace:

- `argocd`

Does not apply to:

- Application code bugs
- Database issues
- Cache issues
- Queue issues

---

## Service Details

| Item | Value |
|---|---|
| Component | Argo CD |
| Namespace | `argocd` |
| GitOps repo | `gitops-agentcisapp-deployments` |
| Helm chart repo | `GH-infra-and-k8s-charts-central` |
| Runbook owner | DevOps Team |

---

## Dependencies

| Dependency | Purpose | Related Runbook |
|---|---|---|
| Kubernetes | Runs Argo CD and workloads | `infrastructure/kubernetes.md` |
| GitOps Repo | Source of deployment manifests and values | `architecture/deployment-flow.md` |
| Helm Charts | Templates used by Argo CD apps | `architecture/system-overview.md` |
| GitHub Access | Allows Argo CD to read repositories | `architecture/deployment-flow.md` |

---

## Common Symptoms

- Argo CD app is `OutOfSync`
- Argo CD app is `Degraded`
- Argo CD sync failed
- New deployment is not applied
- Wrong image tag deployed
- Helm values error
- Manual Kubernetes changes are reverted
- Application stuck in progressing state

---

## Quick Checks

```bash
kubectl get pods -n argocd

kubectl get applications -n argocd

argocd app list

argocd app get <argocd-app-name>
```

> Reminder: most Argo CD applications are defined across shared manifest files. Use the application's `metadata.name` (see `inventory/service-inventory.md`), not the file name.

---

## Troubleshooting Order

```text
Argo CD Pod Health (namespace argocd)
    v
Application Sync Status
    v
Git Source (repoURL / targetRevision / path)
    v
Helm Values Rendering
    v
Destination Cluster / Namespace
```

---

## Diagnosis

| Symptom                       | First Check                                   |
| ----------------------------- | --------------------------------------------- |
| App `OutOfSync`               | `argocd app diff <app>`                        |
| App `Degraded`                | Underlying pod/deployment health               |
| Sync failed                   | `argocd app get <app>` conditions + events     |
| Helm values error             | Values file path / syntax in GitOps repo       |
| Wrong image tag               | Values file image tag in GitOps repo           |
| Manual change reverted        | Expected - `selfHeal` is enabled; fix in Git   |
| Stuck `Progressing`           | Resource health (readiness probes, PVCs)       |

---

## Resolution

Inspect and sync the affected application:

```bash
argocd app diff <argocd-app-name>
argocd app sync <argocd-app-name>
```

Force a refresh from Git if the cache is stale:

```bash
argocd app get <argocd-app-name> --refresh
```

Most applications have `automated`, `prune`, and `selfHeal` enabled, so the correct fix is to update the GitOps manifest/values and commit - do **not** rely on `kubectl edit`, which will be reverted.

---

## Rollback

Preferred rollback is GitOps rollback (revert the commit in `gitops-agentcisapp-deployments`):

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Argo CD history rollback (temporary; Git is still source of truth):

```bash
argocd app history <argocd-app-name>
argocd app rollback <argocd-app-name> <history-id>
```

See `operations/rollback.md`.

---

## Verification

Confirm:

* Argo CD pods are `Running` in namespace `argocd`
* Application is `Synced` and `Healthy`
* Underlying workload pods are `Running`

```bash
kubectl get pods -n argocd
argocd app get <argocd-app-name>
```

---

## Escalation

Escalate if:

* Argo CD itself is down and cannot reconcile any application
* A production application cannot be synced or rolled back
* Repository access (GitHub token) is failing platform-wide

| Role        | Contact                 |
| ----------- | ----------------------- |
| DevOps Team | Current DevOps Engineer |

---

## Related Runbooks

* `inventory/service-inventory.md`
* `architecture/deployment-flow.md`
* `infrastructure/kubernetes.md`
* `operations/rollback.md`
* `incidents/service-outage.md`

---

**Last Updated:** 2026-06-09
