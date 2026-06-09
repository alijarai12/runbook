# Incident Runbook: <Incident Name>

> Use for incident-class events (outage, slowdown, errors, deploy failure).
> Keep it action-first. Replace every `<placeholder>`. Never paste secrets.

## 1. Purpose

Use this runbook when <describe the incident condition / trigger>.

## 2. Scope

- **Applies to:** <services / namespaces / environments>
- **Does not apply to:** <link to the more specific runbook>

## 3. Severity & Impact

| Field | Value |
|---|---|
| Environment | `staging` / `production` |
| Severity | `P1` (critical) / `P2` (major) / `P3` (minor) |
| User impact | <who/what is affected> |
| Started at | `<UTC timestamp>` |
| Incident channel | `<slack-channel>` |

## 4. Detection

Possible signals:
- Alert: `<alert name>`
- Dashboard: `<metric / dashboard>`
- User report: `<symptom>`
- Argo CD: app `OutOfSync` / `Degraded`

## 5. First Place to Check

> Follow the platform troubleshooting order: Kubernetes → Argo CD → values → chart → app logs → dependencies.

```bash
kubectl get pods -n <namespace> -o wide
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30
kubectl get deploy,hpa -n <namespace>
argocd app get <argocd-app-name>
```

## 6. Diagnosis

```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --tail=200
kubectl logs <pod> -n <namespace> --previous --tail=200
kubectl top pod -n <namespace>
```

Identify which layer owns the fault:
- **Runtime** (pod/node/resources) → `infrastructure/kubernetes.md`
- **Delivery** (sync/drift) → `infrastructure/argocd.md`
- **Config** (values/chart) → fix GitOps values file
- **Dependency** (cache/queue/secret/storage) → `dependencies/` + `infrastructure/`

## 7. Resolution

1. <ordered, copy-pasteable remediation steps>
2. Prefer fixing the GitOps source of truth, then let Argo CD sync.

## 8. Rollback

See `templates/rollback-template.md`. Prefer reverting the Git change.

```bash
argocd app sync <argocd-app-name>          # after Git revert
kubectl rollout undo deployment/<deployment> -n <namespace>   # emergency only
```

## 9. Verification

- [ ] Pods `Running` / `Ready`
- [ ] Argo CD `Synced` + `Healthy`
- [ ] Error rate / latency back to baseline
- [ ] Key user flow confirmed working

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | Service owner | app-level issue unresolved in <X> min |
| L3 | Platform lead | cluster/infra/data risk |

## 11. Post-Incident

- [ ] Timeline captured
- [ ] Root cause identified
- [ ] Follow-up actions ticketed

---

**Last updated:** <YYYY-MM-DD> by `<author>`