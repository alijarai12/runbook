# Service Runbook: Agentcis V2

## Purpose

This runbook is used to troubleshoot and operate Agentcis V2 services in staging and production.

---

## Scope

Applies to:

- CRM Frontend
- Proxy Webserver
- Check-in gRPC
- Check-in Consumer
- Audit Log
- Mailer

Environments:

- Staging
- Production

Namespace:

- `agentcis-v2`

---

## Service Details

| Item            | Value                                               |
| --------------- | --------------------------------------------------- |
| Source repo     | `agentcis-v2`                                       |
| Namespace       | `agentcis-v2`                                        |
| GitOps manifest | `apps/<env>/application/services/agentcis-v2.yml`   |
| Values dir      | `gitops-values/<env>/apps/agentcis-v2/`             |
| Helm charts     | `helm-charts/self-managed/backend`, `frontend`      |
| Runbook owner   | DevOps Team                                         |

---

## Services Covered

| Argo CD Application          | Purpose                | Chart    | Values file                      |
| ---------------------------- | ---------------------- | -------- | -------------------------------- |
| agentcis-v2-proxy            | Request routing / API gateway | backend  | proxy.yml                 |
| agentcis-v2-crm-frontend     | CRM user interface     | frontend | agentcis-v2-crm-fe.yml           |
| agentcis-v2-checkin-grpc     | Check-in gRPC server   | backend  | agentcis-v2-checkin-grpc.yml     |
| agentcis-v2-checkin-consumer | Check-in background processing | backend | agentcis-v2-checkin-consumer.yml |
| agentcis-v2-auditlog         | Activity / audit logging | backend | agentcis-v2-auditlog.yml         |
| agentcis-v2-mailer           | Email delivery         | backend  | agentcis-v2-mailer.yml           |

The check-in, audit log, and mailer services are Rust gRPC services and consumers. The proxy routes traffic to the gRPC backends; the CRM frontend is the user-facing SPA.

---

## Dependencies

| Dependency | Purpose                              | Related Runbook                |
| ---------- | ------------------------------------ | ------------------------------ |
| MongoDB    | Primary data store for V2 services   | `dependencies/database.md`     |
| LavinMQ    | Message broker for consumers/events  | `dependencies/lavinmq.md`      |
| Kubernetes | Runtime platform                     | `infrastructure/kubernetes.md` |
| Argo CD    | Deployment management                | `infrastructure/argocd.md`     |
| Gateway    | External traffic routing             | `infrastructure/ingress-gateway.md` |

---

## Common Symptoms

- CRM unavailable
- Check-in failures
- Mail delivery failures
- gRPC communication errors
- Audit logs not generated

---

## Quick Checks

```bash
kubectl get pods -n agentcis-v2

argocd app get agentcis-v2-proxy

kubectl logs <pod-name> -n agentcis-v2 --tail=100

kubectl get events -n agentcis-v2 --sort-by=.lastTimestamp | tail -30
```

---

## Troubleshooting Order

```text
Gateway
    ↓
Proxy (agentcis-v2-proxy)
    ↓
gRPC / Consumer Pods
    ↓
Application Logs
    ↓
LavinMQ
    ↓
MongoDB
```

---

## Diagnosis

| Symptom                  | First Check                          |
| ------------------------ | ------------------------------------ |
| CRM unavailable          | `agentcis-v2-crm-frontend` pod + proxy |
| Check-in failures        | `agentcis-v2-checkin-grpc` logs      |
| Check-in backlog         | `agentcis-v2-checkin-consumer` + LavinMQ |
| Audit logs missing       | `agentcis-v2-auditlog` logs + MongoDB |
| Mail not delivered       | `agentcis-v2-mailer` logs + LavinMQ  |
| gRPC connection errors   | Proxy → gRPC service connectivity    |

---

## Resolution

Check pod and restart the affected deployment if required:

```bash
kubectl describe pod <pod-name> -n agentcis-v2
kubectl rollout restart deployment/<deployment-name> -n agentcis-v2
```

For consumer backlogs, verify LavinMQ health (`dependencies/lavinmq.md`) and MongoDB connectivity (`dependencies/database.md`) before scaling consumers.

If the issue began after a deployment, follow `operations/rollback.md`.

---

## Rollback

Preferred rollback is GitOps rollback.

```bash
git revert <commit-id>
git push origin <branch>
argocd app sync <agentcis-v2-app-name>
```

Emergency rollback:

```bash
kubectl rollout undo deployment/<deployment-name> -n agentcis-v2
```

After emergency rollback, correct the GitOps values/manifest so Argo CD does not re-apply the bad state.

---

## Verification

Confirm:

* Pods are `Running`
* Argo CD apps are `Synced` and `Healthy`
* CRM loads and check-in flow works
* Consumers are processing (no LavinMQ backlog)
* Audit logs are being written

```bash
kubectl get pods -n agentcis-v2
argocd app get agentcis-v2-proxy
```

---

## Escalation

Escalate if:

* Check-in or CRM remains unavailable in production
* Message loss is suspected in LavinMQ
* MongoDB corruption or data loss is suspected

| Role         | Contact                 |
| ------------ | ----------------------- |
| DevOps Team  | Current DevOps Engineer |
| Backend Team | Backend Team Lead       |

---

## Related Runbooks

* `dependencies/database.md`
* `dependencies/lavinmq.md`
* `infrastructure/argocd.md`
* `operations/rollback.md`
* `incidents/service-outage.md`

---

**Last Updated:** 2026-06-09