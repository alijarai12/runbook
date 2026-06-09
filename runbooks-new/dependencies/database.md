# Service Runbook: Database

## Purpose

This runbook is used to troubleshoot and operate the database services used by Agentcis applications in staging and production.

The database stores application data, user information, transactions, registrations, notifications, reports, and service-specific records.

---

## Scope

Applies to:

- Parent Set
- Authentication
- Microservices
- Queue Consumers
- SuperAdmin
- Agentcis V2

Environments:

- Staging
- Production

Does not apply to:

- Application deployment issues
- Argo CD sync issues
- Kubernetes node failures

---

## Service Details

| Item | Value |
|--------|--------|
| Component | Database |
| Environment | Staging / Production |
| Database Type | TBD |
| Hosting | TBD |
| Runbook Owner | DevOps Team |

---

## Services Covered

| Service Group | Usage |
|--------------|---------|
| Parent Set | Core application data |
| Authentication | User and authentication data |
| Microservices | Service-specific data |
| Queue Consumers | Job processing data |
| SuperAdmin | Administrative data |
| Agentcis V2 | Service data |

---

## Dependencies

| Dependency | Purpose | Related Runbook |
|------------|----------|----------------|
| Kubernetes | Database connectivity | `infrastructure/kubernetes.md` |
| Argo CD | Configuration management | `infrastructure/argocd.md` |

---

## Common Symptoms

- Database connection timeout
- Database connection refused
- Slow queries
- High database CPU usage
- High database memory usage
- Lock contention
- Deadlocks
- Application 500 errors
- Slow API responses
- Consumer processing delays

---

## Quick Checks

Check application logs:

```bash
kubectl logs deployment/<deployment-name> -n <namespace> --tail=100
```

Check pod status:

```bash
kubectl get pods -A
```

Check database connectivity from application pod:

```bash
kubectl exec -it <pod-name> -n <namespace> -- sh
```

---

## Troubleshooting Order

```text
Application Logs
        ↓
Database Connectivity
        ↓
Database Health
        ↓
CPU / Memory Usage
        ↓
Slow Queries
        ↓
Storage Capacity
```

---

## Diagnosis

| Symptom | First Check |
|----------|------------|
| Connection refused | Database availability |
| Connection timeout | Network / Security Group |
| Slow API response | Query performance |
| Application 500 error | Database logs |
| Consumer delays | Database response time |
| Login failures | Authentication database access |

---

## Resolution

Common actions:

### Verify database is reachable

Check connectivity from application pod.

### Review slow queries

Identify long-running queries.

### Verify credentials

Confirm secrets are correct and current.

### Check resource utilization

Review CPU, memory, storage, and connections.

### Restart application pods

Only after database health is confirmed.

```bash
kubectl rollout restart deployment/<deployment-name> -n <namespace>
```

---

## Rollback

Database changes require special care.

Before rollback:

- Verify backups exist
- Verify recovery procedure
- Verify affected applications

For configuration changes:

```bash
git revert <commit-id>
git push origin <branch>
```

For database schema changes:

Follow approved database rollback procedures.

---

## Verification

Confirm:

- Applications can connect
- Database responds normally
- Error rates return to normal
- Queries complete successfully
- APIs function correctly
- Consumer jobs process successfully

Verify:

```bash
kubectl get pods -A
```

Review application logs for connection errors.

---

## Escalation

Escalate if:

- Database is unavailable
- Data corruption is suspected
- Data loss is suspected
- Storage is critically low
- Recovery exceeds agreed downtime

| Role | Contact |
|------|---------|
| DevOps Team | Current On-Call DevOps Engineer |
| Backend Team | Backend Team Lead |

---

## Related Runbooks

- `applications/parent-set.md`
- `dependencies/external-secrets.md`
- `infrastructure/kubernetes.md`
- `incidents/service-outage.md`
- `incidents/service-slowdown.md`

---

**Last Updated:** 2026-06-09