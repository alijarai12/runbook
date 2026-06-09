# Deprecation Runbook: `<component-name>`

## Purpose

Use this runbook when replacing, upgrading, or removing an old service/component.

---

## Deprecation Summary

| Item                 | Value                                              |
| -------------------- | -------------------------------------------------- |
| Deprecated component | `<old-component>`                                  |
| Replacement          | `<new-component>`                                  |
| Reason               | security / cost / EOL / performance / architecture |
| Environment          | staging / production                               |
| Owner                | `<team>`                                           |

---

## What Is Affected

List affected services:

* Service 1
* Service 2
* Service 3

List affected dependencies:

* Database
* Cache
* Queue
* Gateway
* Secrets

---

## Discovery

Search for usage:

```bash
grep -R "<old-component>" .
```

Check Kubernetes:

```bash
kubectl get all -A | grep <old-component>
```

Check Argo CD:

```bash
argocd app list | grep <old-component>
```

---

## Migration Plan

1. Deploy replacement in staging.
2. Test affected services.
3. Update GitOps values/manifests.
4. Validate in staging.
5. Plan production change.
6. Apply production migration.
7. Monitor closely.

---

## Rollback Plan

Rollback if:

* Error rate increases
* Service becomes unavailable
* Data mismatch occurs
* Queue/message processing fails

Rollback steps:

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

---

## Decommission Checklist

Before removing old component:

* [ ] No active traffic
* [ ] No active consumers
* [ ] No GitOps references
* [ ] No Kubernetes resources
* [ ] No DNS references
* [ ] No secrets used
* [ ] Backups retained if needed
* [ ] Team approval received

---

## Verification

```bash
grep -R "<old-component>" .
kubectl get all -A | grep <old-component>
argocd app list | grep <old-component>
```

Expected:

```text
No active usage found.
```

---

## Escalation

Escalate if:

* Migration breaks production
* Data loss is possible
* Rollback is unclear
* Multiple services are affected

---

**Last Updated:** `YYYY-MM-DD`
