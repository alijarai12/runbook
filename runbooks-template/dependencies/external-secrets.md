# Dependency Runbook: External Secrets (AWS Secrets Manager)

## 1. Purpose

Operate and troubleshoot the External Secrets Operator (ESO), which syncs secrets from **AWS Secrets Manager** into Kubernetes `Secret`s consumed by Agentcis services. Failures usually surface as CrashLooping pods after a restart/deploy, or missing env/credentials.

## 2. Scope

- **Applies to:** ESO + `ClusterSecretStore`/`ExternalSecret` resources for services with `externalSecrets.enabled`.
- **Out of scope:** the secret *values* themselves (owned by app/security team).

## 3. Summary

| Field | Value |
|---|---|
| Component | External Secrets Operator |
| Chart | `external-secrets` (`charts.external-secrets.io`, v`0.10.4`) |
| Namespace | `agentcisapp-self-hosted` |
| Argo CD app | `agentcisapp-external-secrets` |
| Provider | AWS Secrets Manager, region `ap-southeast-2` |
| Auth | IRSA / JWT via ServiceAccount (`secretstore.yml` template) |

## 4. Repo Mapping

| Concern | Path |
|---|---|
| ESO install values | `gitops-values/<env>/apps/third-party-services/aws-external-secrets-values.yml` |
| ESO Argo CD manifest | `apps/<env>/external-service/aws-secret-manager.yml` |
| SecretStore template | `helm-charts/self-managed/backend/templates/secretstore.yml` |
| ExternalSecret template | `helm-charts/self-managed/backend/templates/secretexternal.yaml` |
| Per-service ESO config | service values `backend.externalSecrets.*` (`storeName`, `region`, `secretName`, `awsSecretKey`, `k8sSecretName`, `refreshInterval`) |

## 5. Dependencies

- AWS Secrets Manager (region `ap-southeast-2`)
- IAM role/ServiceAccount with `secretsmanager:GetSecretValue`

## 6. Health Checks

```bash
kubectl get pods -n agentcisapp-self-hosted -l app.kubernetes.io/name=external-secrets
kubectl get clustersecretstore
kubectl get externalsecret -A
kubectl get externalsecret <name> -n <namespace> -o wide   # STATUS should be SecretSynced
```

## 7. Common Failure Scenarios

| Symptom | Likely cause | First check |
|---|---|---|
| Pod CrashLoop after restart | target K8s `Secret` missing/empty | `ExternalSecret` status, ESO logs |
| `SecretSyncedError` | AWS key missing / IAM denied | AWS Secrets Manager key name, IAM role |
| `ClusterSecretStore` not ready | auth/SA/region misconfig | `secretstore` spec, SA annotation |
| Stale values | refresh interval / no resync | `refreshInterval`, force refresh |
| ESO pods down | operator outage | pods in `agentcisapp-self-hosted` |

## 8. Detection

- New/restarted pods CrashLoop with missing-config errors
- `ExternalSecret` STATUS not `SecretSynced`
- Recently rotated secret not reflected in the app

## 9. Diagnosis Commands

```bash
kubectl describe externalsecret <name> -n <namespace>
kubectl describe clustersecretstore <storeName>
kubectl -n agentcisapp-self-hosted logs deploy/external-secrets --tail=150
# Confirm target secret exists (do NOT print values)
kubectl get secret <k8sSecretName> -n <namespace>
# Verify the AWS key exists (no values)
aws secretsmanager describe-secret --secret-id <awsSecretKey> --region ap-southeast-2
```

## 10. Resolution

1. **IAM/auth denied:** fix the IRSA role/policy or SA annotation; ESO retries automatically.
2. **Wrong key name:** correct `awsSecretKey`/`secretName` in the service values; commit; sync.
3. **Stale value:** force a resync:
   ```bash
   kubectl annotate externalsecret <name> -n <namespace> force-sync=$(date +%s) --overwrite
   ```
4. **Pod still broken after secret synced:** restart the workload to pick up the new `Secret`:
   ```bash
   kubectl rollout restart deployment/<deployment> -n <namespace>
   ```
5. **ESO down:** re-sync `agentcisapp-external-secrets` (`infrastructure/argocd.md`).

> Never paste secret values into runbooks, logs, or tickets. Reference keys by name only.

## 11. Rollback

Revert the ESO config/values commit and sync (`templates/rollback-template.md`). For a bad secret value, restore the previous version in AWS Secrets Manager, then force-sync.

## 12. Verification

- [ ] `ExternalSecret` STATUS `SecretSynced`
- [ ] Target K8s `Secret` present with expected keys
- [ ] ESO pods `Running`/`Ready`
- [ ] Dependent pods start cleanly (no missing-config CrashLoop)
- [ ] Argo CD app `Synced` + `Healthy`

## 13. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | sync/refresh/restart |
| L2 | Platform / security | IAM, secret key/values, rotation |
| L3 | Cloud owner | AWS Secrets Manager / IAM outage |

---

**Last updated:** 2026-06-09
