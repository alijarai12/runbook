# Service Runbook: Dragonfly Cache

## Purpose

This runbook is used to troubleshoot and operate the Dragonfly cache service in staging and production.

Dragonfly is used for:

* Cache storage
* Session storage
* Queue backend
* Temporary application data

---

## Scope

Applies to:

* Parent Set
* Authentication
* Microservices
* Queue Consumers
* SuperAdmin

Environments:

* Staging
* Production

Namespace:

* `agentcisapp-self-hosted`

---

## Service Details

| Item              | Value                                              |
| ----------------- | -------------------------------------------------- |
| Component         | Dragonfly Cache                                    |
| Cache namespace   | `agentcisapp-self-hosted`                          |
| Operator namespace| `dragonfly-operator-system`                        |
| Argo CD apps      | `agentcisapp-dragonfly-cache`, `dragonfly-operator` |
| Chart             | `helm-charts/public/dragonflyoss`                  |
| Values file       | `gitops-values/<env>/apps/third-party-services/dragonfly-cache-agentcisapp.yml` |
| Deployment Method | Helm Chart (managed by the Dragonfly operator)     |
| Runbook Owner     | DevOps Team                                        |

> Dragonfly runs as a `Dragonfly` custom resource managed by the operator. The cache instance is the `agentcisapp-dragonfly-cache` Argo CD app in namespace `agentcisapp-self-hosted`; the operator is the `dragonfly-operator` app in `dragonfly-operator-system`.

---

## Dependencies

| Dependency       | Purpose               | Related Runbook                    |
| ---------------- | --------------------- | ---------------------------------- |
| Kubernetes       | Runtime platform      | `infrastructure/kubernetes.md`     |

---

## Common Symptoms

* Slow API responses
* Session issues
* Queue processing delays
* Cache connection errors
* High memory usage
* Consumer backlog

---

## Quick Checks

```bash
kubectl get pods -n agentcisapp-self-hosted

kubectl logs <dragonfly-pod> -n agentcisapp-self-hosted

kubectl describe pod <dragonfly-pod> -n agentcisapp-self-hosted
```

---

## Troubleshooting Order

```text
Application Logs
    ↓
Dragonfly Pod Health
    ↓
Memory Usage
    ↓
Connectivity
    ↓
Queue Processing
```

---

## Diagnosis

| Symptom        | First Check            |
| -------------- | ---------------------- |
| Cache errors   | Dragonfly logs         |
| Slow APIs      | Dragonfly availability |
| Session issues | Cache connectivity     |
| Queue delays   | Consumer backlog       |

---

## Resolution

Common actions:

```bash
kubectl rollout restart statefulset/<dragonfly-statefulset> -n agentcisapp-self-hosted
```

Verify pod health before restarting dependent applications.

---

## Rollback

Use GitOps rollback if a configuration or chart change caused the issue.

```bash
git revert <commit-id>
git push origin <branch>
```

---

## Verification

Confirm:

* Dragonfly pod is Running
* Applications can connect
* Queue processing resumes
* No cache-related errors appear

---

## Escalation

Escalate if:

* Cache remains unavailable
* Data inconsistency is suspected
* Multiple services are impacted

---

## Related Runbooks

* dependencies/database.md
* applications/parent-set.md
* applications/queue-consumers.md
* incidents/cache-failure.md

---

**Last Updated:** 2026-06-09
