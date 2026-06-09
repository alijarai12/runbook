# Service Runbook: Ingress & Gateway

## Purpose

This runbook is used to troubleshoot external traffic routing into Agentcis services.

Responsible for:

* HTTP routing
* Public access
* Load balancing
* Gateway API resources

---

## Scope

Applies to:

* Frontend applications
* Backend APIs
* Public endpoints

Environments:

* Staging
* Production

---

## Service Details

| Item          | Value             |
| ------------- | ----------------- |
| Component     | Ingress / Gateway |
| Runbook Owner | DevOps Team       |

---

## Dependencies

| Dependency        | Purpose           |
| ----------------- | ----------------- |
| Kubernetes        | Gateway resources |
| AWS Load Balancer | External access   |
| DNS               | Domain resolution |

---

## Common Symptoms

* Website unavailable
* API inaccessible
* 404 errors
* 502 errors
* 504 errors
* DNS issues

---

## Quick Checks

```bash
kubectl get gateways -A

kubectl get httproutes -A

kubectl get svc -A

kubectl get ingress -A
```

---

## Troubleshooting Order

```text
DNS
    ↓
Load Balancer
    ↓
Gateway
    ↓
HTTPRoute / Ingress
    ↓
Service
    ↓
Pod
```

---

## Diagnosis

| Symptom            | First Check          |
| ------------------ | -------------------- |
| 404                | Route configuration  |
| 502                | Backend service      |
| 504                | Application timeout  |
| DNS issue          | DNS records          |
| Connection refused | Service availability |

---

## Resolution

Verify:

* Gateway exists
* HTTPRoute is attached
* Service endpoints are healthy
* Backend pods are running

---

## Rollback

Rollback route or gateway changes through GitOps.

```bash
git revert <commit-id>
git push origin <branch>
```

Sync through Argo CD.

---

## Verification

Confirm:

* Domain resolves
* Load balancer reachable
* Endpoint returns expected response

---

## Escalation

Escalate if:

* Load balancer unavailable
* Multiple services inaccessible
* DNS issue affects production

---

## Related Runbooks

* infrastructure/kubernetes.md
* infrastructure/argocd.md
* incidents/service-outage.md

---

**Last Updated:** 2026-06-09
