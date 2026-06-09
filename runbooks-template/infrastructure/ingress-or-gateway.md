# Infrastructure Runbook: Ingress / AWS Gateway API (ALB)

## 1. Purpose

Troubleshoot north-south traffic for Agentcis: AWS Gateway API (`Gateway` + `HTTPRoute`) fronted by an ALB, and ALB target-group health. Use when pods are healthy but users get 5xx/timeouts, a route 404s, or TLS/hostname issues occur.

## 2. Scope

- **Applies to:** Gateway/HTTPRoute routing and ALB target groups for user-facing services.
- **Out of scope:** backend pod faults (`incidents/service-outage.md`).

## 3. How Routing Works

- Gateway lives in namespace `gateways-agentcisapp` (staging: `mainapp-stage-alb-gateway`, listener `https`).
- Each service's GitOps values define an `httproute` block (gateway ref, hostnames, paths) and a `targetGroupConfiguration` (health check path/protocol/matcher, `targetType: instance`, `nodeSelector`).
- Chart templates: `helm-charts/self-managed/backend/templates/aws-http-route.yml` and `aws-alb-target-healthcheck.yml`; gateway chart `helm-charts/self-managed/aws-gw-api`.
- Gateway Argo CD app: `agentcisapp-aws-api-gateway` (manifest `apps/<env>/public-traffic/aws-gw-agentcisapp-parent.yml` + `...-microservice.yml`).

## 4. Repo Mapping

| Concern | Path |
|---|---|
| Per-service route/health values | `gitops-values/<env>/apps/.../<service>.yml` (`httproute`, `targetGroupConfiguration`) |
| Gateway values | `gitops-values/<env>/others/alb-aws-gw-*.yml` |
| Gateway app manifest | `apps/<env>/public-traffic/aws-gw-*.yml` |
| Route/healthcheck templates | `helm-charts/self-managed/backend/templates/aws-http-route.yml`, `aws-alb-target-healthcheck.yml` |

## 5. Detection

- 5xx/504 at the public hostname while pods are `Ready`
- ALB target group shows unhealthy targets
- Specific path 404s; TLS/cert warnings

## 6. Diagnosis

```bash
# Gateway & routes
kubectl get gateway -n gateways-agentcisapp
kubectl describe gateway mainapp-stage-alb-gateway -n gateways-agentcisapp
kubectl get httproute -A
kubectl describe httproute <route> -n <namespace>

# Confirm backend is healthy internally (isolates routing vs app)
kubectl run curl-tmp --rm -it --image=curlimages/curl -n <namespace> -- \
  curl -sS -o /dev/null -w "%{http_code}\n" http://<svc>.<namespace>.svc.cluster.local:<port><health-path>
```

| Symptom | Likely cause | Action |
|---|---|---|
| Internal OK, external 5xx | ALB target group unhealthy | check `targetGroupConfiguration` health path/matcher; node label `type` |
| 504 timeout | health flapping / slow backend | `incidents/service-slowdown.md`; health timeout/interval |
| 404 on a path | `httproute.httpMultipleRoute.paths` mismatch | fix paths in values |
| Wrong host / cert | hostname/listener/cert config | gateway values + listener `sectionName: https` |
| Route not programmed | Gateway controller error / OutOfSync | gateway app in Argo CD |

> Check the AWS console (EC2 → Target Groups, or the gateway LoadBalancerConfiguration) for target health when in-cluster checks pass but external traffic fails.

## 7. Resolution

1. **Unhealthy targets:** verify `healthCheckPath` returns 200 (e.g. `/nginx-health`) and `matcher.httpCode` covers it; confirm worker nodes have the expected `type` label.
2. **Path/host fix:** correct `httproute` paths/hostnames in the values file; commit; sync.
3. **Gateway not programmed:** re-sync `agentcisapp-aws-api-gateway` (`infrastructure/argocd.md`); note `ignoreDifferences` on `parentRefs`/listener cert is expected.
4. **TLS:** verify cert/listener config in gateway values.

All routing config is GitOps-managed — change the values/manifest in Git, not the live ALB.

## 8. Rollback

Revert the routing/gateway values commit and sync (`templates/rollback-template.md`).

## 9. Verification

- [ ] `kubectl get httproute` shows route `Accepted`/programmed
- [ ] ALB target group healthy
- [ ] External `curl https://<hostname><path>` returns expected status
- [ ] No 5xx/504 at gateway; TLS valid
- [ ] Gateway Argo CD app `Synced` + `Healthy`

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | route/target triage |
| L2 | Platform lead | Gateway controller / ALB / DNS |
| L3 | Cloud owner | AWS ALB / certificate / Route53 issues |

---

**Last updated:** 2026-06-09
