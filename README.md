# hello-app-gitops

The **desired state** for the apps of the [terraform-k3s-cicd-lab](https://github.com/MosheBittan/terraform-k3s-cicd-lab) project. Argo CD watches this repo and keeps the cluster in sync with it.

---

## Structure

```
hello-app-gitops/
├── charts/
│   └── web-app/                  # one generic chart, shared by all apps
│       ├── Chart.yaml
│       ├── values.yaml           # defaults
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── apps/
    └── hello-app/
        └── values.yaml           # only what is specific to hello-app
```

**One generic chart, one values file per app.** Every web app needs the same Deployment + Service, probes, and security settings. What differs — image, replicas, ports, probe path — lives in `apps/<name>/values.yaml`, which overrides the chart defaults.

---

## How Argo CD uses it

```yaml
source:
  path: charts/web-app                  # contains Chart.yaml → Argo CD switches to Helm mode
  helm:
    releaseName: hello-app              # becomes {{ .Release.Name }}: names and labels
    valueFiles:
      - ../../apps/hello-app/values.yaml  # relative to `path`, must stay inside the repo
```

Argo CD renders the chart with `helm template` and applies the result itself. There is **no Helm release**, so `helm ls -n hello-app` is empty. Changes go through Git only; `selfHeal` reverts manual changes.

---

## Chart Design

| Decision | Why |
|---|---|
| `image.repository` and `image.tag` default to `null` + `required` in the template | Rendering fails with a clear message instead of producing `image: ":"` |
| `service.type` defaults to `ClusterIP` | Internal by default — exposing an app is an explicit choice |
| `resources` has default requests and limits | No pod ever runs without a memory ceiling |
| `securityContext` is fixed in the template, not in values | Secure by default: an app cannot weaken it (non-root, no privilege escalation, drop ALL, seccomp RuntimeDefault) |
| `nodePort` rendered only when `type: NodePort` and a port is set | Kubernetes rejects a `nodePort` on a ClusterIP Service |
| Ports referenced by name (`http`) | One source of truth: change `containerPort`, and the Service and probes follow |
| `toYaml .Values.resources \| nindent 12` | The whole block passes through; apps can add fields without changing the template |

---

## Image Tag Updates

Jenkins updates **only** the tag of its own app:

```yaml
image:
  repository: docker.io/moshebittan/hello-app
  tag: "9876fca"      # quoted: a SHA like 1234567 or 12e4567 would otherwise be parsed as a number
```

Jenkins commits to this repo, so always pull before pushing:

```bash
git pull --rebase
git push
```

**Rollback:** `git revert` the Jenkins commit — Git stays the source of truth.

---

## Adding a New App

1. Create `apps/<new-app>/values.yaml` with its image, tag, and anything else that differs.
2. Create an Argo CD Application in the Terraform repo: copy `argocd/hello-app-application.yaml` and change `name`, `releaseName`, and `valueFiles`.
3. In the new app's repo, copy the `Jenkinsfile` and set `APP_NAME`.

The chart itself does not change.

---

## Testing Locally

```bash
# Static checks
helm lint charts/web-app -f apps/hello-app/values.yaml

# Render the exact YAML Argo CD will apply (nothing is deployed)
helm template hello-app charts/web-app -f apps/hello-app/values.yaml

# Experiments with --set (the file is not changed)
helm template hello-app charts/web-app -f apps/hello-app/values.yaml --set image.tag=null              # fails: required
helm template hello-app charts/web-app -f apps/hello-app/values.yaml --set service.type=ClusterIP     # no nodePort line
helm template api-app   charts/web-app -f apps/hello-app/values.yaml                                 # all names follow the release
```

### Things to know

- **`null` in an app values file deletes the key** from the chart defaults — it does not mean "use the default".
- **`toYaml` sorts keys alphabetically** (`limits` before `requests`) — a cosmetic difference only.
- **End files with a newline.** Without it, `cat` of several files glues lines together.