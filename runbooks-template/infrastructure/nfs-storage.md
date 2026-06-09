# Infrastructure Runbook: NFS Storage

## 1. Purpose

Troubleshoot the shared NFS storage used by Agentcis for `ReadWriteMany` log/file volumes. Use when pods are stuck `ContainerCreating` on mount, logs stop being written, or NFS is full/unreachable.

## 2. Scope

- **Applies to:** NFS-backed PersistentVolumes/PVCs (e.g. `pvc-agentcisapp-web-server`, `pvc-agentcisapp-queue-consumer`) and log storage mounts.
- **Out of scope:** app-level log content issues (`incidents/app-errors.md`).

## 3. How NFS Is Used

- Most services mount a `logs-storage` volume at `/home/agentcis/storage/logs/` with a per-service `subPath` (set in `volumes.defaultpvc` of the values file).
- PV/PVC definitions: `gitops-values/<env>/persistent-volume/<namespace>.yml` (fields: `storage.size`, `accessModes: ReadWriteMany`, `nfs.host`, `nfs.path`).
- Staging NFS host: `nfs.agentcis-staging.internal`, paths like `/nfs-staging/pods-storage/<service>`.
- Cronjobs manage NFS dirs/rotation: `apps/<env>/application/cron-jobs/1-nfs-directory-create.yml`, `1.1-nfs-log-rotate.yml`.
- Optional `nfs-provisioner` chart: `helm-charts/public/nfs-provisioner` (app under `apps/staging/disabled/`).

## 4. Repo Mapping

| Concern | Path |
|---|---|
| PV/PVC values (host/path/size) | `gitops-values/<env>/persistent-volume/<namespace>.yml` |
| Per-service mount config | service values `volumes.defaultpvc` |
| Dir create / log rotate cronjobs | `apps/<env>/application/cron-jobs/1-nfs-*.yml` |
| PV chart | `helm-charts/self-managed/persistent-volume` |

## 5. Detection

- Pods stuck `ContainerCreating` with mount errors
- App logs not appearing on NFS / monitoring gap
- NFS server full / `No space left on device`

## 6. Diagnosis

```bash
kubectl get pvc -n <namespace>
kubectl get pv | grep <namespace>
kubectl describe pod <pod> -n <namespace>     # look for FailedMount / mount timeout events
kubectl get events -n <namespace> --sort-by=.lastTimestamp | grep -i mount

# From a running pod that mounts NFS
kubectl exec -it <pod> -n <namespace> -- df -h /home/agentcis/storage/logs/
kubectl exec -it <pod> -n <namespace> -- ls -la /home/agentcis/storage/logs/
```

| Symptom | Likely cause | Action |
|---|---|---|
| `FailedMount` / timeout | NFS host unreachable / wrong path | verify `nfs.host`/`nfs.path`; network to NFS server |
| `No space left` | NFS volume full | free space / log rotation / grow volume |
| `Permission denied` | uid/gid/`fsGroup` mismatch | check `securityContext`, dir ownership |
| Logs missing | rotation/dir-create cronjob failed | check cronjob runs |
| `ReadOnly` errors | export options / mount RO | NFS export config (escalate) |

## 7. Resolution

1. **Host/path wrong:** correct `nfs.host`/`nfs.path` in the persistent-volume values; commit; sync; recreate the pod.
2. **Volume full:** trigger/verify log rotation cronjob; clear old logs on the NFS server (with owner); increase `storage.size` if needed.
3. **Mount stuck after fix:** delete the pod so the controller recreates it and remounts.
   ```bash
   kubectl delete pod <pod> -n <namespace>
   ```
4. **NFS server down:** escalate to platform/cloud owner; mounts recover once the server is back.

## 8. Rollback

Revert the PV/PVC values commit if a storage change caused mount failures (`templates/rollback-template.md`). Note: changing a PV's NFS path does not migrate existing data.

## 9. Verification

- [ ] PVC `Bound`; PV healthy
- [ ] Pods `Running`/`Ready` (no FailedMount events)
- [ ] `df -h` shows free space on the mount
- [ ] New log lines appear on NFS / in monitoring

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | mount/space triage |
| L2 | Platform lead | NFS server config/exports, capacity |
| L3 | Cloud/storage owner | NFS host outage / hardware |

---

**Last updated:** 2026-06-09
