# ArgoCD GitOps Onboarding

| | |
|---|---|
| **Category** | Day-2 Operations |
| **Channel** | Keystone Portal |
| **SLA** | < 15 minutes |
| **Terraform Modules** | `argocd-project`, `argocd-applicationset`, `helm-charts`, `env-values` |

---

## Overview

Set up ArgoCD GitOps for your services on a deployed EKS cluster. Generates AppProject with team RBAC, ApplicationSet with matrix generator (envs × services), Helm chart scaffolding per service, and per-environment value overrides. Auto-sync with self-heal and prune enabled.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `source_cluster_key` | string | Yes | — | Jira key of the deployed EKS cluster |
| `project_name` | string | Yes | — | ArgoCD project name (e.g. `payments-gitops`) |
| `namespace` | string | Yes | — | Base K8s namespace (apps deploy to `namespace-env`) |
| `services` | list | Yes | — | Service names to onboard (max 20) |
| `environments` | list | No | `[dev, staging, prod]` | Target environments |
| `image_registry` | string | No | auto-detected | Container registry URL |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| ArgoCD Project | `payments-gitops` |
| ApplicationSet | `payments-gitops-apps` |
| Total Applications | `9` (3 services × 3 environments) |
| Sync Status | `OutOfSync → Synced` |

---

## Prerequisites

- EKS cluster must be deployed
- ArgoCD installed on the cluster

---

## What Gets Generated

### ArgoCD AppProject

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: payments-gitops
  namespace: argocd
spec:
  description: "GitOps project for payments-gitops"
  sourceRepos:
    - "https://github.com/org/payments-team-infra.git"
  destinations:
    - namespace: "payments-*"
      server: "https://kubernetes.default.svc"
  roles:
    - name: admin
      policies:
        - "p, proj:payments-gitops:admin, *, *, payments-gitops/*, allow"
```

### ApplicationSet (Matrix Generator)

Generates one Application per service × environment combination:

```yaml
generators:
  - matrix:
      generators:
        - list:
            elements:
              - env: dev
              - env: staging
              - env: prod
        - list:
            elements:
              - service: payment-api
              - service: payment-worker
              - service: payment-gateway
```

This produces 9 applications: `payment-api-dev`, `payment-api-staging`, `payment-api-prod`, etc.

### Helm Charts Per Service

Each service gets a full Helm chart scaffold:

```
helm-charts/
├── payment-api/
│   ├── Chart.yaml
│   ├── values.yaml          # Defaults
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       ├── hpa.yaml
│       ├── pdb.yaml
│       ├── serviceaccount.yaml
│       └── _helpers.tpl
├── payment-worker/
│   └── ...
└── payment-gateway/
    └── ...
```

### Per-Environment Overrides

```
env-values/
├── dev/
│   └── values.yaml       # replicas: 1, resources: small
├── staging/
│   └── values.yaml       # replicas: 2, resources: medium
└── prod/
    └── values.yaml        # replicas: 3, resources: large, PDB enabled
```

---

## Sync Policy

All generated ApplicationSets include:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

- **Auto-sync** — changes in Git are automatically applied
- **Self-heal** — manual cluster changes are reverted to match Git
- **Prune** — resources removed from Git are deleted from the cluster
