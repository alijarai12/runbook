# Lifecycle Runbook: Redis to Dragonfly Migration

## Purpose

Migrate cache/session/queue-backend workloads from Redis to **Dragonfly**, the current cache engine on the platform.

---

## Target State

| Item             | Value                                                         |
| ---------------- | ------------------------------------------------------------- |
| Engine           | Dragonfly (Redis-compatible, managed by the Dragonfly operator) |
| Argo CD apps     | `dragonfly-operator`, `agentcisapp-dragonfly-cache`           |
| Operator ns      | `dragonfly-operator-system`                                   |
| Cache ns         | `agentcisapp-self-hosted`                                     |
| Chart            | `helm-charts/public/dragonflyoss`                            |
| Values file      | `gitops-values/<env>/apps/third-party-services/dragonfly-cache-agentcisapp.yml` |

See `dependencies/dragonfly-cache.md`.

---

## Migration Plan

1. **Deploy Dragonfly** (operator + instance) in `staging` via Argo CD; confirm the pod is `Running` in `agentcisapp-self-hosted`.
2. **Validate compatibility**: Dragonfly speaks the Redis protocol, so most clients work unchanged. Confirm the data structures/commands used by each service are supported.
3. **Update application config** (in `gitops-values/<env>/apps/...`) to point cache/session host to the Dragonfly service. Commit per service.
4. **Cutover**: because cache is non-durable, prefer a clean cutover (let caches repopulate) rather than copying keys. For session data, schedule during low traffic to avoid forced re-logins.
5. **Verify** each migrated service (latency, session continuity, queue processing).
6. Repeat in `production` after staging sign-off.
7. **Decommission Redis** following `lifecycle/service-deprecation.md`.

---

## Rollback

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <argocd-app-name>
```

Repoint service config back to Redis if Dragonfly behaviour is incorrect.

---

## Verification

```bash
kubectl get pods -n agentcisapp-self-hosted
argocd app get agentcisapp-dragonfly-cache
```

Confirm services connect, sessions persist, and no cache errors appear in logs.

---

## Escalation

Escalate if sessions are lost at scale, queue processing stalls, or data inconsistency is suspected.

---

**Last Updated:** 2026-06-09
