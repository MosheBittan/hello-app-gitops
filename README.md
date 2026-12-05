# hello-app-gitops

Kubernetes manifests for [hello-app](https://github.com/MosheBittan/hello-app).
This repo is the **single source of truth** for what runs in the cluster:
ArgoCD watches it and keeps the `hello-app` namespace in sync with it.

## What's here
| File | Resource | Notes |
|---|---|---|
| `deployment.yaml` | Deployment | 2 replicas, probes, resource limits, hardened `securityContext` |
| `service.yaml` | Service (NodePort) | `30082` (node) → `80` (service) → `8080` (container) |

## Who changes this repo
- **Jenkins** updates the image tag in `deployment.yaml` after every successful build
  (commits authored by "Jenkins CI"). The commit history is therefore a log of every deployment.
- **People** change everything else: replicas, resources, probes, new resources.

Jenkins does not watch this repo, so its commits don't trigger new builds.

> **Always run `git pull --rebase` before editing: Jenkins commits here too.**
> Otherwise `git push` is rejected with `the remote contains work that you do not have locally`.
> `--rebase` puts your commit on top of Jenkins' commits and keeps the history a straight line,
> with no merge commits in the deployment log.

## How ArgoCD deploys it
The ArgoCD `Application` is defined in
[terraform-k3s-cicd-lab/argocd](https://github.com/MosheBittan/terraform-k3s-cicd-lab/tree/main/argocd):
- `automated` sync: every commit here is deployed, usually within ~3 minutes
- `selfHeal`: manual changes in the cluster are reverted to match Git
- `prune`: resources deleted from Git are deleted from the cluster

## Rollback
Revert the commit that introduced the bad version:
```bash
git pull --rebase
git revert <commit-sha>
git push
```
ArgoCD deploys the previous image tag. No `kubectl` needed.

## Security
The Deployment refuses to run anything that doesn't meet these rules:
- `runAsNonRoot: true`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]`
- `seccompProfile: RuntimeDefault`
- CPU/memory `requests` and `limits` on every container

## Health checks
- `readinessProbe` on `/`: a pod receives traffic only when nginx answers,
  which makes rolling updates zero-downtime.
- `livenessProbe` on `/`: restarts a stuck container after 3 consecutive failures.