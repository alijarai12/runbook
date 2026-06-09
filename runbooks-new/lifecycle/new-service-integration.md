# Lifecycle Runbook: New Service Integration

## Purpose

Standard procedure for onboarding a new application/service onto the Agentcis GitOps platform (Argo CD + Helm + `gitops-agentcisapp-deployments`).

---

## Prerequisites

* Source repo builds and pushes a container image to the registry (ECR) via CI.
* You know the service type: frontend (SPA), backend/API (HTTP or gRPC), or consumer (worker).
* You know the dependencies: Database/MongoDB, Dragonfly, LavinMQ, Gateway, External Secrets.

---

## Chart Selection

| Service type        | Chart                                  |
| ------------------- | -------------------------------------- |
| Frontend / SPA      | `helm-charts/self-managed/frontend`    |
| Backend / API / gRPC| `helm-charts/self-managed/backend`     |
| Queue worker        | `helm-charts/self-managed/consumer`    |

---

## Integration Steps

1. **Create the Helm values file** in the GitOps repo:
   `gitops-values/<env>/apps/<group>/<service>.yml` (set image repo/tag, env, resources, probes, ingress/route).

2. **Create the Argo CD Application manifest** in the GitOps repo under
   `apps/<env>/application/services/<service>.yml`. Use the multi-source pattern (values from the GitOps repo, chart from `GH-infra-and-k8s-charts-central`). Pattern reference:

   ```yaml
   spec:
     sources:
       - repoURL: https://github.com/GlobalyHub/gitops-agentcisapp-deployments.git
         targetRevision: "<env>"
         ref: values
       - repoURL: https://github.com/GlobalyHub/GH-infra-and-k8s-charts-central.git
         path: helm-charts/self-managed/backend
         targetRevision: "<env>"
         helm:
           valueFiles:
             - $values/gitops-values/<env>/apps/<group>/<service>.yml
     destination:
       namespace: <namespace>
     syncPolicy:
       automated: { prune: true, selfHeal: true }
       syncOptions: [ CreateNamespace=true ]
   ```

3. **Persistent storage** (if needed): add a `pv-*` manifest under `apps/<env>/application/persistent-volume/`.

4. **Public traffic** (if needed): add a Gateway/HTTPRoute under `apps/<env>/public-traffic/` (see `infrastructure/ingress-gateway.md`).

5. **Commit and push** to the environment branch (`staging` first). The application root (`apps/<env>/application`) recurses directories, so Argo CD picks it up automatically.

6. **Update the inventory**: add the service to `inventory/service-inventory.md` and create an application runbook from `templates/service-template.md`.

---

## Verification

```bash
argocd app list | grep <service>
argocd app get <argocd-app-name>
kubectl get pods -n <namespace>
```

Confirm the app is `Synced` and `Healthy` and pods are `Running`.

---

## Rollback

```bash
git revert <commit-id>
git push origin <branch>
```

Remove or revert the new manifest/values; Argo CD prunes the resources.

---

## Escalation

Escalate if the new service breaks shared namespaces, gateways, or dependencies.

---

**Last Updated:** 2026-06-09
