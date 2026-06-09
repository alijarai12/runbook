# Service Runbook: Website

## Purpose

This runbook is used to troubleshoot and operate the Agentcis public website.

---

## Scope

Applies to:

- Agentcis Website

Environments:

- Staging
- Production

Namespace:

- `agentcis-website`

---

## Service Details

| Item            | Value                                                          |
| --------------- | -------------------------------------------------------------- |
| Service         | Agentcis Website                                               |
| Namespace       | `agentcis-website`                                             |
| Source repo     | `agentcis-app`                                                 |
| Argo CD app     | `agentcis-website`                                             |
| GitOps manifest | `apps/<env>/application/services/agentcis-website.yml`         |
| Values file     | `gitops-values/<env>/apps/agentcis-website/agentcis-website.yml` |
| Helm chart      | `helm-charts/self-managed/backend`                            |
| Runbook owner   | DevOps Team                                                    |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| Kubernetes | Runtime platform |
| Argo CD | Deployment management |
| Gateway | Public access |

---

## Common Symptoms

- Website unavailable
- Slow page loading
- HTTP 404 errors
- HTTP 5xx errors
- Deployment failure

---

## Quick Checks

```bash
kubectl get pods -n agentcis-website

argocd app get agentcis-website

kubectl logs <pod-name> -n agentcis-website --tail=100

kubectl get events -n agentcis-website --sort-by=.lastTimestamp | tail -30
```

---

## Troubleshooting Order

```text
DNS / Gateway
    ↓
Pod Health
    ↓
Application Logs
    ↓
Argo CD Sync / Health
```

---

## Diagnosis

| Symptom        | First Check                  |
| -------------- | ---------------------------- |
| Website down   | Pod status + events          |
| HTTP 404       | Route / Gateway config       |
| HTTP 5xx       | Application logs             |
| Slow loading   | CPU/Memory, replica count    |
| Deploy failed  | Argo CD app status           |

---

## Resolution

```bash
kubectl describe pod <pod-name> -n agentcis-website
kubectl rollout restart deployment/<deployment-name> -n agentcis-website
```

If the issue began after a deployment, follow `operations/rollback.md`.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync agentcis-website
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n agentcis-website
```

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD app is `Synced` and `Healthy`
* Website loads over HTTPS
* No errors in logs

```bash
kubectl get pods -n agentcis-website
argocd app get agentcis-website
```

---

## Escalation

Escalate if:

* The public website remains unavailable
* Gateway/DNS issue affects production

| Role        | Contact                 |
| ----------- | ----------------------- |
| DevOps Team | Current DevOps Engineer |

---

## Related Runbooks

* `infrastructure/ingress-gateway.md`
* `infrastructure/argocd.md`
* `operations/rollback.md`
* `incidents/service-outage.md`

---

**Last Updated:** 2026-06-09