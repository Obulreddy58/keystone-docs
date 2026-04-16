# IaC Pipeline

Keystone uses a **Jinja2 blueprint engine** to generate production-grade Terraform/Terragrunt code, then creates a GitHub PR with the rendered files.

## Blueprint Engine

Each request type maps to a **blueprint** — a list of template directories to render:

```python
BLUEPRINTS = {
    "eks-cluster":       ["vpc", "eks", "eks-addons"],
    "rds-database":      ["rds"],
    "s3-bucket":         ["s3"],
    "ecs-service":       ["vpc", "ecs-fargate", "alb"],
    "redis":             ["elasticache"],
    "lambda":            ["lambda"],
    "dynamodb":          ["dynamodb"],
    "msk":               ["vpc", "msk"],
    "route53":           ["route53"],
    "vpc":               ["vpc"],
    "xcr-onboarding":    ["xcr-onboarding"],
    "sre-onboarding":    ["vpc-peering", "observability-stack"],
    "eks-upgrade":       ["control-plane", "addons", "node-groups"],
    "aws-account":       ["account-factory", "account-baseline"],
    "argocd-onboarding": ["argocd-project", "argocd-applicationset",
                          "helm-charts", "env-values"],
}
```

## Template Structure

Each blueprint directory contains `.j2` (Jinja2) template files:

```
app/templates/
├── eks-cluster/
│   ├── vpc/terragrunt.hcl.j2
│   ├── eks/terragrunt.hcl.j2
│   └── eks-addons/terragrunt.hcl.j2
├── argocd-onboarding/
│   ├── argocd-project/project.yaml.j2
│   ├── argocd-applicationset/applicationset.yaml.j2
│   ├── helm-charts/
│   │   ├── Chart.yaml.j2
│   │   ├── values.yaml.j2
│   │   └── templates/
│   │       ├── deployment.yaml.j2
│   │       ├── service.yaml.j2
│   │       ├── ingress.yaml.j2
│   │       ├── hpa.yaml.j2
│   │       ├── pdb.yaml.j2
│   │       ├── serviceaccount.yaml.j2
│   │       └── _helpers.tpl.j2
│   └── env-values/values.yaml.j2
└── ...
```

## Rendering Flow

```mermaid
graph LR
    A[Jira Payload] --> B[Pydantic Validation]
    B --> C[Lookup Blueprint]
    C --> D[Load Templates]
    D --> E[Render with Jinja2]
    E --> F[File Path Generation]
    F --> G[PyGithub: Create PR]
```

1. **Jira payload** arrives via webhook with request type and parameters
2. **Pydantic model** validates all fields (15 request type models)
3. **Blueprint lookup** determines which template directories to render
4. **Jinja2** renders each `.j2` file with the validated parameters
5. **File paths** are generated based on team, environment, and resource name
6. **PyGithub** creates a branch, commits all files, and opens a PR

## CI/CD Pipeline

Once the PR is created, GitHub Actions takes over:

### Pull Request → Plan

```mermaid
graph LR
    A[PR Opened] --> B[terraform fmt]
    B --> C[terraform validate]
    C --> D[tfsec]
    D --> E[checkov]
    E --> F[terragrunt plan]
    F --> G[Post Plan as PR Comment]
```

### Merge → Apply

```mermaid
graph LR
    A[PR Merged] --> B[Security Gates]
    B --> C[Dev: terragrunt apply]
    C --> D[Prod: terragrunt apply]
    D --> E[POST /api/requests/KEY/status]
```

### Callback

After `terragrunt apply` completes, CI/CD posts deployment outputs back to Keystone:

```json
{
  "status": "deployed",
  "outputs": {
    "cluster_endpoint": "https://ABCD.gr7.us-east-1.eks.amazonaws.com",
    "cluster_arn": "arn:aws:eks:us-east-1:123456789012:cluster/payments-prod",
    "node_group_arn": "arn:aws:eks:...",
    "oidc_issuer": "https://oidc.eks.us-east-1.amazonaws.com/id/..."
  }
}
```

## Module Versioning

Generated Terraform code references modules via Git with version pinning:

```hcl
terraform {
  source = "git::https://github.com/org/infra.git//modules/eks?ref=v1.0.0"
}
```

This ensures reproducible deployments — each team's infra repo pins to a specific module version.
