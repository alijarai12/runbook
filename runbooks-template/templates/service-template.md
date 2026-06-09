# Service Runbook: <Service Name>

> Copy this file into `runbooks/applications/<service>.md` and replace every `<placeholder>`.
> Keep it short, factual, and operational. Never paste secrets — use placeholders.

## 1. Purpose

What this service does in one or two sentences, and why it matters to users.

## 2. Scope

- **In scope:** the deployable unit(s) this runbook covers (API, frontend, consumer, gRPC, etc.).
- **Out of scope:** linked services that have their own runbook (link them).

## 3. Service Summary

| Field | Value |
|---|---|
| Service name | `<service>` |
| Type | `api` / `frontend` / `consumer` / `grpc` / `cron` |
| Owner / team | `<team>` |
| Tier / criticality | `P1` / `P2` / `P3` |
| User-facing | `yes` / `no` |
| On-call escalation | `<slack-channel>` / `<pagerduty>` |

## 4. Repository & Deployment Mapping

> This is the most important table. It tells you exactly which file controls the running service.

| Concern | Staging | Production |
|---|---|---|
| App source repo | `<repo>` | `<repo>` |
| Container image (ECR) | `834033184010.dkr.ecr.ap-southeast-2.amazonaws.com/<image>` | same |
| Image tag format | `<image>-<mm-dd>-<shortsha>` | same |
| Helm chart template | `GH-infra-and-k8s-charts-central/helm-charts/self-managed/<chart>` | same |
| Argo CD app manifest | `gitops-agentcisapp-deployments/apps/staging/application/services/<file>.yml` | `apps/production/application/services/<file>.yml` |
| Argo CD Application name | `<argocd-app-name>` | `<argocd-app-name>` |
| GitOps values file | `gitops-values/staging/apps/<group>/<file>.yml` | `gitops-values/production/apps/<group>/<file>.yml` |
| Kubernetes namespace | `<namespace>` | `<namespace>` |
| GitOps branch tracked | `staging` | `production` (verify `targetRevision`) |

## 5. Dependencies

| Dependency | Endpoint / Detail | Failure impact | Runbook |
|---|---|---|---|
| Dragonfly (cache/queue) | `dragonfly-cache.agentcisapp-self-hosted.svc.cluster.local:6379` | <impact> | `dependencies/dragonfly.md` |
| Database (MySQL/Mongo) | `<host>` | <impact> | — |
| LavinMQ (AMQP) | `<host>` | <impact> | `dependencies/lavinmq.md` |
| External Secrets | AWS Secrets Manager `<secret-key>` | <impact> | `dependencies/external-secrets.md` |
| NFS log storage | `<nfs-host>:<path>` | <impact> | `infrastructure/nfs-storage.md` |
| Gateway / HTTPRoute | `<gateway>` / `<hostname>` | <impact> | `infrastructure/ingress-or-gateway.md` |

## 6. Health Checks

| Probe | Path | Port | Notes |
|---|---|---|---|
| Liveness | `<path>` | `<port>` | from values file |
| Readiness | `<path>` | `<port>` | |
| Startup | `<path>` | `<port>` | |
| External (ALB target) | `<healthCheckPath>` | `<port>` | `targetGroupConfiguration` |

```bash
# Pods, deployment and HPA status
kubectl get pods,deploy,hpa -n <namespace> -l app=<service>
# Live health from inside the cluster
kubectl run curl-tmp --rm -it --image=curlimages/curl -n <namespace> -- \
  curl -sS http://<service>.<namespace>.svc.cluster.local:<port><health-path>
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First place to look |
|---|---|---|
| `CrashLoopBackOff` | bad image / startupCommand / missing secret | `kubectl logs`, values `startupCommand` |
| `ImagePullBackOff` | wrong/missing tag in values | values `image.tag`, ECR |
| 5xx at gateway | pod down, readiness failing, target group unhealthy | ALB target health, pods |
| OOMKilled | memory limit too low | `resources.limits.memory` in values |
| Stuck `Progressing` in Argo | sync/health failure | `infrastructure/argocd.md` |

## 8. Detection

- Alerts: `<alert names>`
- Dashboards: `<grafana/alloy/elastic dashboards>`
- User reports: `<symptom>`

## 9. Diagnosis Commands

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --tail=200
kubectl logs <pod> -n <namespace> --previous --tail=200   # after a crash
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -30
kubectl top pod -n <namespace>
# Argo CD
argocd app get <argocd-app-name>
argocd app diff <argocd-app-name>
```

## 10. Resolution Steps

1. Confirm the trigger (recent deploy? dependency down? infra event?).
2. <ordered, copy-pasteable remediation steps>
3. If config-driven, fix the **GitOps values file** (section 4), commit, let Argo CD sync.
4. If transient, restart the workload:
   ```bash
   kubectl rollout restart deployment/<deployment> -n <namespace>
   ```

## 11. Rollback Steps

> Prefer reverting the GitOps change (Git is the source of truth). See `templates/rollback-template.md`.

```bash
# Option A — revert the values change in Git, then:
argocd app sync <argocd-app-name>
# Option B — emergency in-cluster rollback (will drift from Git, fix Git after):
kubectl rollout undo deployment/<deployment> -n <namespace>
kubectl rollout status deployment/<deployment> -n <namespace>
```

## 12. Verification

- [ ] Pods `Running` and `Ready`: `kubectl get pods -n <namespace>`
- [ ] Argo CD app `Synced` + `Healthy`
- [ ] Health endpoint returns 200
- [ ] ALB target group healthy (if user-facing)
- [ ] Error rate / latency back to baseline on dashboards
- [ ] Key user flow works end-to-end

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | first responder |
| L2 | Service owner / `<team>` | code-level issue, > <X> min unresolved |
| L3 | Platform/Infra lead | cluster/infra/data-loss risk |

Include links: Slack channel, ticket queue, escalation contact placeholders.

## 14. References

- Repository map: `architecture/repository-map.md`
- Dependency map: `architecture/dependency-map.md`
- Related incident runbooks: `incidents/`

---

**Last updated:** <YYYY-MM-DD> by `<author>`
