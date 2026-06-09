# Incident Runbook: Application Errors

## 1. Purpose

Investigate **functional errors** while the service is up and reachable — HTTP 5xx/4xx spikes, exceptions in logs, failed jobs, or broken features. For total outage use `service-outage.md`; for latency use `service-slowdown.md`.

## 2. Scope

- **Applies to:** any Agentcis service emitting errors in `staging`/`production`.
- **Out of scope:** unreachable services, deploy pipeline failures (`deployment-failure.md`).

## 3. Severity & Impact

| Field | Value |
|---|---|
| Severity | `P1`–`P3` by error rate and affected flow |
| Impact | Failing requests / features / background jobs |
| Incident channel | `<slack-channel>` |

## 4. Repo Mapping

Use `service-inventory.md` to find namespace, source repo, and values file. Application config (env, secrets, queue host) is set in the values `startupCommand` + External Secrets.

## 5. Detection

- 5xx / error-rate alert
- Exception spike in Elastic/Alloy logs
- Failed queue jobs piling up
- User reports of a broken feature

## 6. First Place to Check

```bash
kubectl get pods -n <namespace>
kubectl logs deploy/<deployment> -n <namespace> --tail=300 | grep -iE "error|exception|fatal|500|stack"
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -20
```
For Laravel services, application logs are also written to the NFS-mounted `storage/logs/` path (see `infrastructure/nfs-storage.md`).

## 7. Diagnosis

| Symptom | Likely cause | Where to look |
|---|---|---|
| 500s after a deploy | bad release / migration / config | recent image tag, `deployment-failure.md`, rollback |
| `connection refused` to cache | Dragonfly down/unreachable | `dependencies/dragonfly.md` |
| Auth/permission errors | missing/expired secret | `dependencies/external-secrets.md` |
| DB errors (deadlock/timeout) | DB load or query issue | DB owner; check slow queries |
| Failed/stuck queue jobs | consumer down or queue backend issue | `applications/queue-consumers.md` |
| 4xx spike | client/integration/route change | HTTPRoute paths, recent API change |

Targeted checks:
```bash
# Confirm env/config inside the pod (no secret values printed)
kubectl exec -it deploy/<deployment> -n <namespace> -- printenv | cut -d= -f1 | sort
# Verify External Secret synced
kubectl get externalsecret -n <namespace>
kubectl get secret <k8s-secret-name> -n <namespace>
```

## 8. Resolution

1. **Config/secret error** → fix in AWS Secrets Manager / values, re-sync ExternalSecret, restart pods.
2. **Bad release** → roll back per `templates/rollback-template.md`.
3. **Dependency error** → follow the relevant `dependencies/` runbook.
4. **Queue job failures** → see `applications/queue-consumers.md` (retry/clear failed jobs).
5. **Code bug** → escalate to service owner; mitigate (feature flag / rollback) meanwhile.

## 9. Rollback

If errors started at a release, revert per `templates/rollback-template.md` and confirm error rate drops.

## 10. Verification

- [ ] Error rate back to baseline on dashboards/logs
- [ ] No new exceptions in `kubectl logs` / Elastic
- [ ] Failed jobs drained / reprocessed
- [ ] Affected user flow confirmed working
- [ ] Argo CD `Synced` + `Healthy`

## 11. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | triage, infra/config fixes |
| L2 | Service owner / dev | code-level bug |
| L3 | Platform / data lead | data integrity / dependency-wide impact |

## 12. Post-Incident

- [ ] Root cause + fix documented
- [ ] Add/adjust alert on the error signature
- [ ] Ticket code fixes if mitigated by rollback

---

**Last updated:** 2026-06-09
