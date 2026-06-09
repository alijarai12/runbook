# operations/rollback Runbook: `<service-name>`

## Purpose

Use this runbook when a deployment or configuration change needs to be reverted.

---

## When to Roll Back

Rollback if:

* Service is down after deployment
* Error rate increased
* Latency increased
* Pods are crashing
* Critical user flow is broken

---

## Pre-Rollback Checks

```bash
argocd app get <argocd-app-name>
argocd app history <argocd-app-name>
kubectl get pods -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
```

Record:

| Item                        | Value         |
| --------------------------- | ------------- |
| Bad version/tag             | `<tag>`       |
| Last known good version/tag | `<tag>`       |
| Git commit to revert        | `<commit-id>` |

---

## Preferred Rollback: GitOps Revert

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
argocd app wait <argocd-app-name> --health
```

---

## Alternative Rollback: Argo CD

```bash
argocd app history <argocd-app-name>
argocd app rollback <argocd-app-name> <history-id>
```

After this, make sure Git also matches the rollback state.

---

## Emergency Rollback: Kubernetes

Use only if immediate recovery is required.

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

Important:

```text
This may conflict with GitOps self-heal.
Fix GitOps after emergency rollback.
```

---

## Verification

Confirm:

* Pods are running
* Correct image tag is deployed
* Argo CD is healthy
* Error rate is normal
* User flow works

```bash
kubectl get pods -n <namespace>
argocd app get <argocd-app-name>
```

---

## Escalation

Escalate if:

* Rollback fails
* Database migration is involved
* Data loss is suspected
* Argo CD cannot sync

---

**Last Updated:** `YYYY-MM-DD`
