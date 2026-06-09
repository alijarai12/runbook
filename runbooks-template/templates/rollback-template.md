# Rollback Runbook: <Service / Application Name>

> Git is the source of truth. The preferred rollback is to revert the GitOps change and let Argo CD reconcile.
> In-cluster rollbacks (`kubectl rollout undo`) are emergency-only and WILL drift from Git — you must fix Git afterwards.

## 1. Purpose

Use this runbook when a deployment, configuration, or infrastructure change must be reverted.

## 2. Scope

- **Applies to:** <service / Argo CD app / namespace>
- **Out of scope:** data/schema rollbacks (handle with the DB owner).

## 3. When to Roll Back

- Service outage immediately after a deploy
- Error rate or latency increased after a release
- `CrashLoopBackOff` after a new image tag
- Critical user flow broken

## 4. Repo Mapping (what controls this release)

| Concern | Path |
|---|---|
| GitOps values file (image tag, config) | `gitops-values/<env>/apps/<group>/<file>.yml` |
| Argo CD app manifest | `apps/<env>/application/services/<file>.yml` |
| Argo CD Application name | `<argocd-app-name>` |
| Helm chart template | `helm-charts/self-managed/<chart>` |
| Namespace | `<namespace>` |

## 5. Pre-Rollback Checks

```bash
kubectl rollout history deployment/<deployment> -n <namespace>
kubectl get pods -n <namespace>
kubectl logs deployment/<deployment> -n <namespace> --tail=100
argocd app history <argocd-app-name>
```

Record the **known-good** image tag / Git commit before changing anything.

## 6. Rollback Procedure

### Option A — GitOps revert (preferred)

1. In `gitops-agentcisapp-deployments`, set `image.tag` back to the last known-good tag in the values file (section 4), or `git revert <bad-commit>`.
2. Commit and push to the env branch.
3. Sync:
   ```bash
   argocd app sync <argocd-app-name>
   argocd app wait <argocd-app-name> --health
   ```

### Option B — Argo CD rollback to previous synced revision

```bash
argocd app history <argocd-app-name>
argocd app rollback <argocd-app-name> <history-id>
```
> Note: with `automated.selfHeal: true`, Argo will re-sync to Git HEAD. Still fix Git (Option A) to make it durable.

### Option C — Emergency in-cluster rollback (last resort)

```bash
kubectl rollout undo deployment/<deployment> -n <namespace>
kubectl rollout status deployment/<deployment> -n <namespace>
```
Then immediately reconcile Git (Option A) to prevent self-heal from reverting your fix.

## 7. Verification

- [ ] Pods `Running` / `Ready` on the known-good tag
- [ ] Argo CD `Synced` + `Healthy`
- [ ] Error rate / latency back to baseline
- [ ] Key user flow confirmed

## 8. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | rollback in progress |
| L2 | Service owner | rollback does not resolve issue |
| L3 | Platform lead | infra/data risk |

---

**Last updated:** <YYYY-MM-DD> by `<author>`