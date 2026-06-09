# Incident Runbook: Deployment Failure

## 1. Purpose

Resolve a **deploy that did not roll out** — Argo CD `OutOfSync`/`Degraded`, new pods failing to start (`ImagePullBackOff`/`CrashLoopBackOff`), or sync errors after a GitOps change. The previous version may still be serving.

## 2. Scope

- **Applies to:** Argo CD-driven deployments of any Agentcis service.
- **Out of scope:** services failing without a recent deploy (`service-outage.md`).

## 3. Severity & Impact

| Field | Value |
|---|---|
| Severity | `P2` (old version still serving) / `P1` (new+old both broken) |
| Impact | New version not live; possible partial outage |
| Incident channel | `<slack-channel>` |

## 4. Repo Mapping

The deploy is driven by:
- **Values file** (image tag/config): `gitops-values/<env>/apps/<group>/<file>.yml`
- **Argo CD app manifest**: `apps/<env>/application/services/<file>.yml`
- **Chart**: `helm-charts/self-managed/<chart>`

Find exact paths via `service-inventory.md`.

## 5. Detection

- Argo CD app `OutOfSync` / `Degraded` / sync error
- New ReplicaSet pods not becoming Ready
- CI succeeded but cluster shows old/failed pods

## 6. First Place to Check

```bash
argocd app get <argocd-app-name>
argocd app history <argocd-app-name>
kubectl get pods -n <namespace> -o wide
kubectl rollout status deployment/<deployment> -n <namespace>
```

## 7. Diagnosis

| Failure | Cause | Action |
|---|---|---|
| `ImagePullBackOff` | image tag in values not in ECR (CI didn't push / typo) | `aws ecr describe-images --repository-name <image> --region ap-southeast-2`; fix `image.tag` in values |
| `CrashLoopBackOff` | bad code / startupCommand / missing secret | `kubectl logs --previous`; check `startupCommand`, ExternalSecret |
| Argo `OutOfSync`, won't apply | invalid manifest / values, chart error | `argocd app diff <app>`; validate YAML |
| Argo `SyncFailed` (hooks/SSA) | server-side apply conflict / CRD | read sync error; see `infrastructure/argocd.md` |
| Stuck `Progressing` | readiness never passes | check probe path/port in values |

```bash
# Inspect the sync error and rendered diff
argocd app get <argocd-app-name> -o yaml | grep -A5 conditions
argocd app diff <argocd-app-name>
# Validate the values YAML locally
yamllint gitops-values/<env>/apps/<group>/<file>.yml
```

## 8. Resolution

1. **Wrong image tag** → correct `image.tag` in the values file to a tag that exists in ECR; commit; `argocd app sync`.
2. **Bad config/manifest** → fix the values/manifest in Git; commit; sync.
3. **Transient sync error** → retry:
   ```bash
   argocd app sync <argocd-app-name>
   ```
4. **New version is broken, old still serving** → revert the values change (keep old tag) per `templates/rollback-template.md`. No user impact if old pods are healthy.
5. **Both broken** → treat as outage (`service-outage.md`) and roll back immediately.

## 9. Rollback

```bash
# Preferred: revert the GitOps commit, then
argocd app sync <argocd-app-name>
# Or roll back to last synced revision
argocd app rollback <argocd-app-name> <history-id>
```
See `templates/rollback-template.md`.

## 10. Verification

- [ ] Argo CD app `Synced` + `Healthy`
- [ ] New ReplicaSet pods `Running`/`Ready` (or cleanly rolled back)
- [ ] `kubectl rollout status` succeeds
- [ ] Health endpoint 200; key flow works
- [ ] No `ImagePull`/`CrashLoop` events remaining

## 11. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | sync/rollout failure |
| L2 | Service owner / CI owner | image not built/pushed, code crash |
| L3 | Platform lead | Argo CD / cluster-level sync issues |

## 12. Post-Incident

- [ ] Confirm CI pushes valid tags before GitOps update
- [ ] Document root cause; add pre-sync validation if recurring

---

**Last updated:** 2026-06-09
