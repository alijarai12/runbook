# Lifecycle Runbook: Database Upgrade

## Purpose

Safely upgrade or perform a major version change on a database used by Agentcis services (relational primary store and/or MongoDB for Agentcis V2).

---

## Scope

| Item        | Value                                                        |
| ----------- | ------------------------------------------------------------ |
| Targets     | Primary application database, MongoDB (Agentcis V2)          |
| Environment | staging first, then production                               |
| Owner       | DevOps Team + Backend Team                                   |

See `dependencies/database.md`.

---

## Pre-Upgrade Checklist

* [ ] Confirm current version and target version (and compatibility with app drivers)
* [ ] Take a verified backup / snapshot
* [ ] Confirm a tested restore procedure exists
* [ ] Identify all dependent services (see `inventory/service-inventory.md`)
* [ ] Schedule a maintenance window for production
* [ ] Prepare a rollback/restore plan

---

## Upgrade Plan

1. **Backup**: snapshot the database and verify the snapshot is restorable.
2. **Staging upgrade**: apply the upgrade in staging; run schema migrations if required.
3. **Validate**: run application smoke tests against staging (auth, parent APIs, consumers, V2 check-in).
4. **Production window**: notify stakeholders, scale down or pause heavy writers if needed.
5. **Production upgrade**: apply the upgrade; run migrations.
6. **Verify**: confirm connectivity and error rates across services.

---

## During Upgrade

```bash
# Watch dependent application pods for connection errors
kubectl get pods -A | grep -E 'web-server|microservice|queue-consumer|agentcis-v2'
kubectl logs deployment/<deployment-name> -n <namespace> --tail=100
```

---

## Rollback

* For **configuration** changes: `git revert` + Argo CD sync.
* For **engine/version** changes: restore from the pre-upgrade backup/snapshot following the approved restore procedure.
* For **schema migrations**: apply the down-migration only if it is known-safe; otherwise restore from backup.

```bash
git revert <commit-id>
git push origin <branch>
```

---

## Verification

* Applications connect and queries succeed
* Error rates and latency return to baseline
* Consumers process jobs; V2 check-in works
* Backups resume on the new version

---

## Escalation

Escalate immediately if data corruption or data loss is suspected, the restore fails, or production downtime exceeds the agreed window.

---

**Last Updated:** 2026-06-09
