<div align="center">

# argocd-nginx-sample

A GitOps demo project using **ArgoCD** to manage Kubernetes resources across multiple environments.

</div>

---

## Concepts

### What is GitOps?

**GitOps** is an operational framework that uses Git as the single source of truth for declarative infrastructure and application configurations. Changes are made via pull requests, and a reconciliation operator (like ArgoCD) automatically applies those changes to the cluster. This enables version control, audit trails, and rollbacks — the same benefits you get with application code, applied to operations.

### What is ArgoCD?

**ArgoCD** is a declarative, GitOps continuous delivery tool for Kubernetes. It follows the **application-first** model — each Application CR maps a Git repo path to a destination cluster/namespace. ArgoCD continuously monitors running applications, compares live state with desired state in Git, and reports (or auto-corrects) differences. It provides a Web UI, CLI, and supports Kustomize, Helm, and plain YAML out of the box. ArgoCD is a CNCF graduated project.

### Key Concepts

| Concept            | Description                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Application**    | The core CRD — defines source (Git repo, path, revision) and destination (cluster, namespace)                       |
| **ApplicationSet** | Template-based generator that creates multiple Applications from a single definition (e.g. per-cluster, per-branch) |
| **Project**        | Logical grouping of Applications with RBAC, sync policies, and allowed destinations                                 |
| **Sync**           | The process of reconciling live cluster state with desired state in Git                                             |
| **Sync Policy**    | Defines whether sync is manual or automated, with pruning and self-healing options                                  |
| **Health**         | Built-in health checks for standard Kubernetes resources (Deployment, Service, etc.)                                |
| **Repo Server**    | ArgoCD component that caches Git repos and generates manifests (Kustomize/Helm)                                     |
| **Web UI / CLI**   | Two interfaces to manage Applications, view sync status, and rollback                                               |

| ArgoCD Concept     | FluxCD Equivalent                                        |
| ------------------ | -------------------------------------------------------- |
| Application        | Kustomization + Source                                   |
| ApplicationSet     | (no direct equivalent — Flux uses Kustomization per env) |
| Project            | (Flux uses namespaces for isolation)                     |
| Sync (manual/auto) | Reconciliation (always auto)                             |

---

## Table of Contents

- [Concepts](#concepts)
- [Workflow](#workflow)
- [Project Structure](#project-structure)
- [Environments](#environments)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Cleanup](#cleanup)
- [Reference](#reference)

---

## Workflow

```mermaid
graph LR
    A[Developer] -->|git push / PR| B[(Git Repository)]
    B -->|poll / webhook| C[ArgoCD Repo Server]
    C -->|generate manifests| D[ArgoCD Application Controller]
    D -->|sync / apply| E[(Kubernetes Cluster)]
    D -->|notify| F[Web UI / CLI]
```

1. **Developer** pushes changes or merges a PR to the Git repository
2. **ArgoCD Repo Server** polls the repository (or receives a webhook) and generates final manifests (Kustomize/Helm)
3. **ArgoCD Application Controller** compares desired state in Git with live cluster state and syncs the diff
4. **Web UI / CLI** shows sync status, health, diff, and allows manual sync or rollback

---

## Project Structure

```
argocd-nginx
├── apps/
│   └── nginx/
│       ├── deployment.yaml
│       ├── kustomization.yaml
│       └── service.yaml
└── clusters/
    ├── local/
    │   └── application.yaml
    ├── production/
    │   └── application.yaml
    └── staging/
        └── application.yaml
```

| Directory                         | Contains                                                                  |
| --------------------------------- | ------------------------------------------------------------------------- |
| `apps/`                           | Raw Kubernetes manifests for each application                             |
| `clusters/<env>/application.yaml` | ArgoCD Application CR — defines source & destination for that environment |

---

## Environments

| Directory              | Branch       | Purpose                     | Sync Policy        |
| ---------------------- | ------------ | --------------------------- | ------------------ |
| `clusters/local/`      | `main`       | Local development & testing | Auto-sync every 3m |
| `clusters/staging/`    | `staging`    | Pre-production validation   | Auto-sync every 3m |
| `clusters/production/` | `production` | Live production workloads   | Manual sync        |

---

## Prerequisites

- A Kubernetes cluster (local via [Kind](https://kind.sigs.k8s.io/), or remote)
- [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/) installed
- `kubectl` configured

### Installing Kind

**Windows:**

```powershell
winget install Kubernetes.kind
```

**Linux:**

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Installing ArgoCD CLI

**Windows:**

```powershell
winget install ArgoCD.ArgoCD
# or
curl -sSL -o argocd.exe https://github.com/argoproj/argo-cd/releases/latest/download/argocd-windows-amd64.exe
```

**Linux:**

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
```

---

## Getting Started

```bash
# 1. Install ArgoCD into your cluster
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Port-forward ArgoCD API server
kubectl port-forward svc/argocd-server -n argocd 8080:443

# 3. Login (default password is pod name)
argocd login localhost:8080 --insecure
# username: admin
# password: kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d

# 4. Apply the Application manifests
kubectl apply -f clusters/local/application.yaml

# 5. Verify
argocd app list
argocd app get nginx-local

# 6. Access the NGINX service
kubectl port-forward svc/nginx 8081:80 -n test
```

---

## Cleanup

```bash
kubectl delete -f clusters/local/application.yaml
kubectl delete namespace argocd
kind delete cluster --name argocd-cluster
```

---

## Reference

For a complete step-by-step guide covering ArgoCD concepts, project structure, YAML configuration, and advanced usage:

[**ArgoCD Kubernetes Cluster Self-Hosted Deployment Guide**](https://gremoire.marcuwynu.space/article/articles/kubernetes/argocd-kubernetes-cluster-self-hosted-deployment-guide)

## Migration from FluxCD

| FluxCD                                             | ArgoCD                                                           |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| `GitRepository` + `Kustomization` (2 CRDs per env) | `Application` (1 CRD per env)                                    |
| Always-auto reconciliation                         | Manual or auto-sync                                              |
| `source.toolkit.fluxcd.io/v1` API group            | `argoproj.io/v1alpha1` API group                                 |
| Branch-based env separation (`clusters/<env>/`)    | Same pattern with `targetRevision` per env                       |
| `kustomize.yaml` spec: path, prune, sourceRef      | `application.yaml` spec: source.repoURL, source.path, syncPolicy |
| Flux CLI (`flux`)                                  | ArgoCD CLI (`argocd`)                                            |
