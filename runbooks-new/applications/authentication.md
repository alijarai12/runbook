# Service Runbook: Authentication

## Purpose

This runbook is used to troubleshoot and operate the Authentication service in staging and production.

The Authentication service is responsible for:

* User authentication
* Login and logout
* Token generation and validation
* User session management
* Access control

---

## Scope

Applies to:

* Authentication API

Environments:

* Staging
* Production

Namespace:

* `microservice-authentication`

Does not apply to:

* Parent Set
* Queue Consumers
* SuperAdmin
* Agent Portal
* Agentcis V2

---

## Service Details

| Item            | Value                                                                       |
| --------------- | --------------------------------------------------------------------------- |
| Source repo     | `agentcis-app`                                                              |
| Namespace       | `microservice-authentication`                                               |
| Argo CD app     | `microservice-authentication-api`                                           |
| GitOps manifest | `apps/<env>/application/services/microservice-authentication.yml`           |
| Values file     | `gitops-values/<env>/apps/microservice/microservice-api-authentication.yml` |
| Helm chart      | `helm-charts/self-managed/backend`                                          |
| Runbook owner   | DevOps Team                                                                 |

---

## Dependencies

| Dependency      | Purpose                      | Related Runbook                     |
| --------------- | ---------------------------- | ----------------------------------- |
| Database        | User and authentication data | `dependencies/database.md`          |
| Dragonfly Cache | Sessions and cache           | `dependencies/dragonfly-cache.md`   |
| Kubernetes      | Runtime platform             | `infrastructure/kubernetes.md`      |
| Argo CD         | Deployment management        | `infrastructure/argocd.md`          |
| Gateway         | External access              | `infrastructure/ingress-gateway.md` |

---

## Common Symptoms

* Login failures
* Invalid credentials errors
* Token generation failures
* Token validation failures
* HTTP 401 errors
* HTTP 403 errors
* Authentication API unavailable
* Database connection errors
* Session-related issues
* Pod CrashLoopBackOff

---

## Quick Checks

Check pods:

```bash
kubectl get pods -n microservice-authentication
```

Check deployment:

```bash
kubectl get deployments -n microservice-authentication
```

Check logs:

```bash
kubectl logs <pod-name> -n microservice-authentication --tail=100
```

Check Argo CD:

```bash
argocd app get microservice-authentication-api
```

---

## Troubleshooting Order

```text
Gateway
    ↓
Authentication API
    ↓
Application Logs
    ↓
Database
    ↓
Dragonfly Cache
    ↓
Kubernetes
```

---

## Diagnosis

| Symptom          | First Check                  |
| ---------------- | ---------------------------- |
| Login failure    | Application logs             |
| HTTP 401         | Authentication configuration |
| HTTP 403         | Authorization rules          |
| Token failure    | Application logs             |
| Session issue    | Dragonfly Cache              |
| Database error   | Database connectivity        |
| Pod restart loop | Pod logs and events          |

---

## Resolution

### Authentication API Unavailable

Check:

```bash
kubectl get pods -n microservice-authentication

kubectl describe pod <pod-name> -n microservice-authentication
```

Restart deployment if required:

```bash
kubectl rollout restart deployment/<deployment-name> -n microservice-authentication
```

---

### Login Failures

Verify:

* Database connectivity
* User records
* Authentication configuration
* Token configuration

Review logs:

```bash
kubectl logs <pod-name> -n microservice-authentication
```

---

### Session Issues

Verify:

* Dragonfly availability
* Cache connectivity
* Session configuration

See:

```text
dependencies/dragonfly-cache.md
```

---

### Deployment-Related Issue

If the issue started after deployment:

Follow:

```text
operations/rollback.md
```

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>

argocd app sync microservice-authentication-api
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n microservice-authentication
```

After emergency rollback, ensure GitOps state is corrected.

---

## Verification

Confirm:

* Pods are Running
* Argo CD is Synced and Healthy
* Login succeeds
* Token generation succeeds
* No authentication errors appear in logs

Verify:

```bash
kubectl get pods -n microservice-authentication

argocd app get microservice-authentication-api
```

---

## Escalation

Escalate if:

* Users cannot login
* Authentication service remains unavailable
* Database corruption is suspected
* Production authentication is impacted
* Rollback does not resolve the issue

| Role         | Contact                 |
| ------------ | ----------------------- |
| DevOps Team  | Current DevOps Engineer |
| Backend Team | Backend Team Lead       |

---

## Related Runbooks

* `dependencies/database.md`
* `dependencies/dragonfly-cache.md`
* `infrastructure/argocd.md`
* `infrastructure/kubernetes.md`
* `operations/rollback.md`
* `incidents/service-outage.md`
* `incidents/app-errors.md`

---

**Last Updated:** 2026-06-09
