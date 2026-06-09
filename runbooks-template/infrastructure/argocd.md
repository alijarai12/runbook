# Infrastructure Runbook: Argo CD (GitOps Delivery)

## 1. Purpose

Operate and troubleshoot Argo CD, which reconciles all Agentcis workloads from Git. Use when apps are `OutOfSync`, `Degraded`, stuck `Progressing`, not auto-syncing, or self-heal is fighting a manual change.

## 2. Scope

- **Applies to:** Argo CD in namespace `argocd` and all `Application` resources for `staging`/`production`.
- **Out of scope:** the app's own code/runtime faults (see `incidents/`).

## 3. How Agentcis Uses Argo CD

- Each `Application` has **two sources**: values from `gitops-agentcisapp-deployments` (`$values`) + chart `path` from `GH-infra-and-k8s-charts-central`.
- `targetRevision` = environment branch (`staging` / `production`).
- Most apps: `automated.prune: true`, `selfHeal: true`, `ServerSideApply=true`, `CreateNamespace=true`, retry `limit: -1`.
- **Implication:** manual `kubectl edit` is reverted by self-heal. Fix Git, not the cluster.

## 4. Repo Mapping

| Concern | Path |
|---|---|
| App manifests | `gitops-agentcisapp-deployments/apps/<env>/...` |
| Values | `gitops-agentcisapp-deployments/gitops-values/<env>/...` |
| Charts | `GH-infra-and-k8s-charts-central/helm-charts/...` |
| Argo bootstrap | `GH-infra-and-k8s-charts-central/argocd-gitops/` |

## 5. Detection

- App status `OutOfSync` / `Degraded` / `Missing`
- `SyncFailed` condition
- Changes pushed to Git not appearing in cluster

## 6. Diagnosis

```bash
argocd app list
argocd app get <app>
argocd app diff <app>                       # Git vs live
argocd app history <app>
kubectl -n argocd get applications
kubectl -n argocd logs deploy/argocd-application-controller --tail=200
kubectl -n argocd logs deploy/argocd-repo-server --tail=200
```

| Symptom | Likely cause | Action |
|---|---|---|
| `OutOfSync`, not applying | auto-sync off / sync error | `argocd app sync <app>`; read condition |
| `SyncFailed` (SSA conflict) | field manager conflict | re-sync; if stuck, see Section 7 |
| Stuck `Progressing` | workload readiness never passes | fix probe/app (`incidents/`) |
| `ComparisonError` | bad values/chart path / repo auth | check `app diff`, repo-server logs |
| `Missing` after edit | pruned by Git state | restore manifest in Git |
| Repo not updating | repo-server cache / creds | refresh below |

## 7. Resolution

```bash
# Manual sync / hard refresh
argocd app sync <app>
argocd app get <app> --hard-refresh

# Re-sync with prune (matches Git exactly) — use with care in prod
argocd app sync <app> --prune

# Terminate a stuck operation, then retry
argocd app terminate-op <app>
argocd app sync <app>
```

Self-heal fighting a manual change: stop editing the cluster — make the change in Git. To pause reconciliation temporarily:
```bash
kubectl -n argocd patch application <app> --type merge \
  -p '{"spec":{"syncPolicy":{"automated":null}}}'   # disables auto-sync; revert when done
```

Finalizer stuck on delete:
```bash
kubectl -n argocd patch application <app> --type merge \
  -p '{"metadata":{"finalizers":[]}}'
```

## 8. Rollback

```bash
argocd app history <app>
argocd app rollback <app> <history-id>
```
With self-heal on, also revert the Git commit so HEAD matches. See `templates/rollback-template.md`.

## 9. Verification

- [ ] App `Synced` + `Healthy`
- [ ] `argocd app diff` shows no diff
- [ ] Auto-sync re-enabled (if it was paused)
- [ ] Workload pods Ready

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | sync/health issues |
| L2 | Service owner | app readiness/code cause |
| L3 | Platform lead | Argo CD controller/repo-server outage, repo auth |

---

**Last updated:** 2026-06-09
