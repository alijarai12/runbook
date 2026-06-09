# Rollback Runbook

## Purpose

This runbook describes how to safely rollback a deployment, configuration change, or GitOps update.

---

## When To Rollback

Rollback if:

* Service became unavailable after deployment
* Error rate increased
* Application crashes started after deployment
* Configuration change caused failures

---

## Pre-Rollback Checks

Identify:

* Affected service
* Deployment time
* Last known working version
* Git commit causing the issue

Verify:

```bash
argocd app get <app-name>

argocd app history <app-name>

kubectl rollout history deployment/<deployment>
```

---

## Preferred Rollback (GitOps)

Git is the source of truth.

```bash
git revert <commit-id>

git push origin <branch>
```

Sync Argo CD:

```bash
argocd app sync <app-name>
```

---

## Argo CD Rollback

View history:

```bash
argocd app history <app-name>
```

Rollback:

```bash
argocd app rollback <app-name> <history-id>
```

---

## Emergency Kubernetes Rollback

Use only if immediate recovery is required.

```bash
kubectl rollout undo deployment/<deployment>

kubectl rollout status deployment/<deployment>
```

Important:

```text
Argo CD may re-apply the bad state.
Always fix Git after emergency rollback.
```

---

## Verification

Confirm:

* Pods are Running
* Application is healthy
* Argo CD is Synced
* Error rate is normal

```bash
kubectl get pods

argocd app get <app-name>
```

---

## Escalation

Escalate if:

* Rollback fails
* Data loss is possible
* Database migrations are involved
* Production remains impacted

---

## Related Runbooks

* infrastructure/argocd.md
* incidents/deployment-failure.md
* applications/parent-set.md

---

**Last Updated:** 2026-06-09
