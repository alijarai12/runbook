# Integration Runbook: <New Service / Component>

> Use this when onboarding a new service, dependency, or integration into the Agentcis GitOps platform.

## 1. Purpose

What is being integrated and the outcome expected once complete.

## 2. Scope

- **In scope:** <repos, charts, environments affected>
- **Out of scope:** <explicitly excluded>

## 3. Integration Summary

| Field | Value |
|---|---|
| Component | `<name>` |
| Type | `api` / `frontend` / `consumer` / `dependency` |
| Source repo | `<repo>` |
| Target environments | `staging` then `production` |
| Owner | `<team>` |
| Target date | `<YYYY-MM-DD>` |

## 4. Pre-Integration Checklist

- [ ] App source repo builds and pushes image to ECR (`834033184010.dkr.ecr.ap-southeast-2.amazonaws.com/<image>`)
- [ ] Image tag convention `<image>-<mm-dd>-<shortsha>` followed by CI
- [ ] Namespace decided: `<namespace>`
- [ ] Required secrets defined in AWS Secrets Manager (`dependencies/external-secrets.md`)
- [ ] Dependencies available (Dragonfly / DB / LavinMQ / NFS)
- [ ] DNS / hostname reserved (if user-facing)

## 5. Repo Mapping (target state)

| Concern | Path |
|---|---|
| Helm chart template | `GH-infra-and-k8s-charts-central/helm-charts/self-managed/<chart>` |
| Argo CD app manifest | `gitops-agentcisapp-deployments/apps/<env>/application/services/<file>.yml` |
| GitOps values file | `gitops-values/<env>/apps/<group>/<file>.yml` |
| Persistent volume values (if any) | `gitops-values/<env>/persistent-volume/<file>.yml` |
| Public traffic (if user-facing) | `apps/<env>/public-traffic/<file>.yml` |

## 6. Integration Steps

1. Create the GitOps values file from the matching chart `values.yaml`.
2. Create the Argo CD `Application` manifest (two sources: `$values` + chart `path`, `targetRevision: <env-branch>`).
3. Configure dependencies (cache/queue/secret/volume).
4. Configure routing (HTTPRoute / Gateway) if user-facing.
5. Commit to the env branch and let Argo CD sync (or `argocd app sync <app>`).

## 7. Verification

- [ ] Argo CD app `Synced` + `Healthy`
- [ ] Pods `Running` / `Ready`
- [ ] Health endpoint returns 200
- [ ] Dependency connectivity confirmed
- [ ] Routing reachable via expected hostname
- [ ] Logs flowing to NFS / monitoring

## 8. Rollback / Backout

```bash
# Remove the Argo CD application (and pruned resources)
argocd app delete <argocd-app-name>
# Or revert the Git commit that added the manifest/values, then sync the parent app.
```

## 9. Post-Integration

- [ ] Create a service runbook from `templates/service-template.md`
- [ ] Add the service to `service-inventory.md`
- [ ] Add dependencies to `architecture/dependency-map.md`
- [ ] Configure alerts / dashboards

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | integration failure |
| L2 | Service owner | app/config issue |
| L3 | Platform lead | cluster/infra issue |

---

**Last updated:** <YYYY-MM-DD> by `<author>`
