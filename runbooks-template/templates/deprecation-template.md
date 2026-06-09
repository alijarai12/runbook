# Deprecation Runbook: <Deprecated Service / Component>

> Use when replacing, upgrading, or removing a deprecated service/component across the Agentcis platform.

## 1. Purpose

Why this component is being retired and what replaces it.

## 2. Scope

- **Applies to:** <component / repos / environments>
- **Out of scope:** <related components kept>

## 3. Deprecation Summary

| Field | Value |
|---|---|
| Deprecated component | `<name>` |
| Replacement | `<replacement>` |
| Reason | security / EOL / performance / cost / architecture |
| Risk level | `low` / `medium` / `high` |
| Owner | `<team>` |
| Target removal date | `<YYYY-MM-DD>` |

## 4. Impacted Areas

- Applications: <list>
- Databases / Cache / Queue: <list>
- CI/CD: <list>
- Argo CD apps: `<app names>`
- GitOps values / manifests: <paths>
- Helm charts: <paths>
- Terraform / Ansible: <paths>
- Monitoring / dashboards: <list>

## 5. Usage Discovery

```bash
# Search all repos for references
grep -Rn "<deprecated-name>" .
# Find Argo CD apps referencing it
grep -Rn "<deprecated-name>" gitops-agentcisapp-deployments/apps
```

## 6. Migration / Removal Steps

1. Confirm the replacement is live and verified in `staging`.
2. Cut traffic over to the replacement (routing / config).
3. Disable the deprecated Argo CD app (rename to `.disable` or `argocd app delete <app>`).
4. Remove values + manifest from GitOps; remove unused chart/infra.
5. Clean up secrets, volumes, DNS, and monitoring.

## 7. Detection (is anything still using it?)

```bash
kubectl get pods -A | grep <deprecated-name>
# Check for live traffic / connections / queue activity before removal
```

## 8. Rollback / Backout

```bash
# Re-enable the Argo CD app (restore manifest / rename back), then:
argocd app sync <argocd-app-name>
```

## 9. Verification

- [ ] Replacement healthy and serving traffic
- [ ] No pods/refs to the deprecated component remain
- [ ] Secrets/volumes/DNS cleaned up
- [ ] Inventory + dependency map updated

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | removal causes regression |
| L2 | Service owner | dependent service breaks |
| L3 | Platform lead | infra/data risk |

---

**Last updated:** <YYYY-MM-DD> by `<author>`