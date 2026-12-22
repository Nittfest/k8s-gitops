# Kubernetes GitOps

GitOps repository for managing Kubernetes infrastructure, platform components, and application deployments using **ArgoCD**.

Git serves as the single source of truth for the desired state of the cluster. ArgoCD continuously monitors the repository, detects configuration changes, and reconciles the Kubernetes cluster with the declared state.

## Architecture

- **ArgoCD:** Continuous delivery and GitOps reconciliation.
- **Helm:** Installation and configuration of third-party components.
- **Kustomize:** Application manifest organization and environment-specific customization.
- **Kubernetes YAML:** Application and cluster resource definitions.

## Repository Structure

```text
k8s-gitops/
│
├── apps/
│   ├── nf-auth/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   └── kustomization.yaml
│   │
│   ├── nf-app/
│   └── nf-admin/
│
├── platform/
│   ├── gateway/
│   │   └── kong/
│   ├── ci-cd/
│   │   └── jenkins/
│   ├── operators/
│   │   └── postgres-operator/
│   ├── databases/
│   │   ├── postgresql/
│   │   └── redis/
│   ├── security/
│   │   ├── cert-manager/
│   │   └── external-secrets/
│   ├── monitoring/
│   │   ├── prometheus/
│   │   ├── grafana/
│   │   └── alertmanager/
│   └── logging/
│       └── loki/
│
├── cluster/
│   ├── namespaces/
│   ├── network-policies/
│   ├── resource-quotas/
│   └── storage/
│
├── argocd/
│   ├── bootstrap/
│   ├── projects/
│   └── applications/
│
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
│
└── README.md
```

## Directory Overview

| Directory | Responsibility |
|---|---|
| `apps/` | Application deployments, services, ConfigMaps and Ingress resources. |
| `platform/` | Third-party infrastructure and platform components. |
| `cluster/` | Cluster-level configurations and policies. |
| `argocd/` | ArgoCD bootstrap, projects and Application definitions. |
| `environments/` | Environment-specific configurations and overrides. |

## Deployment Strategy

### 1. Applications

Application workloads are maintained using native Kubernetes manifests and Kustomize.

Each application maintains its own:
- Deployment
- Service
- Ingress
- Kustomization configuration

### 2. Platform Components

Third-party components are installed using their respective Helm charts.

Helm values are maintained in the repository to ensure reproducible deployments and version-controlled configurations.

Examples:
- Kong
- Jenkins
- PostgreSQL Operator
- cert-manager
- Prometheus
- Grafana
- Loki

### 3. Database Management

Database operators and database clusters are managed independently.

- Operators are installed first.
- Database clusters are created using the operator's Custom Resources.
- Backup and recovery configurations are maintained alongside database definitions.

### 4. ArgoCD

ArgoCD follows the App-of-Apps pattern.

- Bootstrap ArgoCD on the Kubernetes cluster.
- Deploy a root Application pointing to `argocd/applications/`.
- The root Application discovers and manages child Applications.
- Each child Application monitors its respective Git repository path.
- Automated synchronization keeps the cluster aligned with Git.

## GitOps Workflow

```text
          Git Repository
                |
                v
          ArgoCD Root App
                |
                v
        Child Applications
                |
        +-------+-------+
        |               |
        v               v
   Platform Apps    Application Apps
        |               |
        +-------+-------+
                |
                v
        Kubernetes Cluster
                |
                v
       Continuous Reconciliation
```

### Reconciliation

ArgoCD compares the desired state in Git with the actual state in Kubernetes.

- **Synced:** Live state matches the desired state.
- **OutOfSync:** Differences exist between Git and the cluster.
- **Auto Sync:** Automatically applies changes from Git.
- **Self Heal:** Corrects supported manual changes made directly in the cluster.
- **Prune:** Removes resources that were deleted from Git, when pruning is enabled.

## Configuration Conventions

1. **Helm:** Use upstream Helm charts for third-party components and maintain custom values files.
2. **Kustomize:** Use Kustomize for application manifests and environment-specific overrides.
3. **Secrets:** Never commit plaintext credentials. Use External Secrets or Vault.
4. **Database Operators:** Install operators separately from database clusters.
5. **Environment Management:** Use Kustomize overlays or environment-specific Helm values instead of separate Git branches.
6. **Dependencies:** Use ArgoCD sync waves or other dependency management mechanisms to ensure operators and CRDs are ready before dependent resources are applied.

## Initial Setup

### Prerequisites

- Kubernetes cluster
- `kubectl`
- Helm
- Git
- ArgoCD CLI (optional)

### Bootstrap ArgoCD

Install ArgoCD on the cluster using the bootstrap manifests:

```bash
kubectl create namespace argocd

kubectl apply -n argocd \
  -f argocd/bootstrap/install.yaml
```

Deploy the root Application:

```bash
kubectl apply -f argocd/bootstrap/root-app.yaml
```

ArgoCD will then discover and manage the child Applications defined in the repository.

## Source of Truth

Git is the source of truth for the desired Kubernetes state.

Changes to infrastructure and application configurations should be made through Git and deployed through ArgoCD rather than manually modifying Kubernetes resources.

---

**GitOps: Declarative Infrastructure. Version-Controlled Configuration. Continuous Reconciliation.**