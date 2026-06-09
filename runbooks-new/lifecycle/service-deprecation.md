# Lifecycle Runbook: Service Deprecation

## Purpose

Safely retire or replace a service/component managed by Argo CD.

---

## Deprecation Summary

| Item                 | Value                                              |
| -------------------- | -------------------------------------------------- |
| Deprecated component | `<old-component>`                                  |
| Replacement          | `<new-component>` (or none)                        |
| Reason               | security / cost / EOL / performance / architecture |
| Environment          | staging then production                            |
| Owner                | DevOps Team                                        |

---

## Discovery

```bash
# Find Argo CD applications
argocd app list | grep <old-component>

# Find Kubernetes resources
kubectl get all -A | grep <old-component>

# Find GitOps references
grep -R "<old-component>" apps/ gitops-values/
```

---

## Deprecation Plan

1. Confirm no active traffic/consumers depend on the service.
2. If replacing, deploy and validate the replacement in staging first.
3. Disable the Argo CD application (rename manifest to `*.yml.disable`, or remove it) on `staging`.
4. Confirm Argo CD prunes the resources and the namespace is clean.
5. Repeat on `production` after sign-off.
6. Remove the values file, PV manifests, routes, and inventory entry.

---

## Decommission Checklist

* [ ] No active traffic / routes
* [ ] No active consumers / queues bound
* [ ] No GitOps references remain (`apps/`, `gitops-values/`)
* [ ] No Kubernetes resources remain
* [ ] No DNS references
* [ ] Secrets removed (External Secrets)
* [ ] Backups retained if data was involved
* [ ] Inventory and runbooks updated
* [ ] Team approval received

---

## Rollback

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Re-enable the manifest (`*.yml.disable` -> `*.yml`) if the service must come back.

---

## Verification

```bash
argocd app list | grep <old-component>   # expect: nothing
kubectl get all -A | grep <old-component> # expect: nothing
```

---

## Escalation

Escalate if removal breaks production, data loss is possible, or shared dependencies are affected.

---

**Last Updated:** 2026-06-09
