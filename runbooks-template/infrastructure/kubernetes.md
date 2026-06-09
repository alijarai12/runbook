# Infrastructure Runbook: Kubernetes (Cluster & Workloads)

## 1. Purpose

Troubleshoot cluster- and node-level problems affecting Agentcis workloads: nodes `NotReady`, pods `Pending`/`Evicted`, resource pressure, DNS, and namespace-wide failures.

## 2. Scope

- **Applies to:** the self-managed Kubernetes cluster running Agentcis (`staging`/`production`).
- **Out of scope:** single-service app bugs (`incidents/app-errors.md`), GitOps delivery (`infrastructure/argocd.md`).

## 3. Cluster Context

- Self-managed cluster; nodes labelled by `type` (e.g. `default-server-worker`) used by `nodeSelector`/affinity in values.
- All Agentcis services run in dedicated namespaces (see `architecture/repository-map.md`).
- Recovery cronjob exists: `apps/<env>/application/cron-jobs/0-k8s-reovery-cronjob.yml`.

## 4. Repo Mapping

| Concern | Path |
|---|---|
| Cluster/server provisioning | `GH-infra-and-k8s-charts-central/ansible-config-mgmt/`, `terraform-iaac/` |
| Node selectors / affinity / resources | per-service GitOps values (`nodeSelector`, `affinity`, `resources`) |
| Recovery cronjob | `gitops-agentcisapp-deployments/apps/<env>/application/cron-jobs/` |

## 5. Detection

- Node `NotReady`; multiple namespaces unhealthy at once
- Pods `Pending` / `Evicted` / `OOMKilled`
- `kubectl` timeouts; DNS resolution failures

## 6. Diagnosis

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl describe node <node>                 # Conditions, pressure, taints
kubectl top nodes
kubectl get pods -A -o wide | grep -vE "Running|Completed"
kubectl get events -A --sort-by=.lastTimestamp | tail -40
```

| Symptom | Likely cause | Action |
|---|---|---|
| Node `NotReady` | kubelet/network/disk pressure | `describe node`; check disk/memory; cordon+drain if bad |
| Pods `Pending` | insufficient resources / nodeSelector unmatched | check requests vs capacity; node labels |
| `Evicted` | node disk/memory pressure | free space; reschedule; right-size requests |
| `OOMKilled` | container over memory limit | raise `resources.limits.memory` in values |
| `ContainerCreating` stuck | volume/NFS or CNI issue | `infrastructure/nfs-storage.md`; CNI pods |
| DNS failures | CoreDNS issue | check CoreDNS pods in `kube-system` |

## 7. Resolution

```bash
# Drain a bad node (workloads reschedule elsewhere)
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
# After fixing the node
kubectl uncordon <node>

# Reschedule stuck pods
kubectl delete pod <pod> -n <namespace>      # recreated by controller

# CoreDNS restart (if DNS broken)
kubectl -n kube-system rollout restart deployment/coredns
```

- Resource pressure that is config-driven (requests/limits/replicas) → fix in **GitOps values**, let Argo CD sync.
- Node/infra provisioning issues → `ansible-config-mgmt` / `terraform-iaac` (escalate to platform).

## 8. Rollback

For node changes, `kubectl uncordon` to restore scheduling. For workload resource changes, revert the GitOps values commit (`templates/rollback-template.md`).

## 9. Verification

- [ ] All nodes `Ready`; no resource pressure conditions
- [ ] No pods stuck in non-Running across namespaces
- [ ] DNS resolves (`kubectl run` + `nslookup` test)
- [ ] Affected services healthy in Argo CD

## 10. Escalation

| Level | Who | When |
|---|---|---|
| L1 | On-call DevOps | pod/node triage |
| L2 | Platform lead | node replacement, CNI/DNS, capacity |
| L3 | Cloud/infra owner | control-plane / Terraform-level changes |

---

**Last updated:** 2026-06-09
