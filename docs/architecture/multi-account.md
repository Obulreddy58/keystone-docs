# Multi-Account Strategy

Keystone supports a multi-account AWS architecture where each team gets a dedicated AWS account with its own infrastructure, security boundaries, and billing.

## Account Lifecycle

```mermaid
graph TB
    A[Team requests account via Jira] --> B[Admin reviews in Portal]
    B -->|Approve| C[Account Factory]
    C --> D[AWS Organizations: Create Account]
    D --> E[Account Baseline]
    E --> F[OIDC Provider + Deploy Role]
    E --> G[S3 State Bucket]
    E --> H[CloudTrail + GuardDuty]
    E --> I[GitHub Infra Repo]
    F --> J[Team Ready — Self-Service Enabled]
    G --> J
    H --> J
    I --> J
```

## What Gets Created

When an account is approved, Keystone provisions:

| Resource | Purpose |
|----------|---------|
| **AWS Account** | Dedicated account in AWS Organizations |
| **OIDC Provider** | GitHub Actions OIDC trust (no static credentials) |
| **IAM Deploy Role** | Terraform execution role (scoped permissions) |
| **S3 State Bucket** | Terraform state storage (versioned, encrypted) |
| **CloudTrail** | API audit logging |
| **GuardDuty** | Threat detection |
| **GitHub Repo** | Team's infrastructure-as-code repository |

## Team Registry

After provisioning, the team is registered in Keystone's database. Subsequent resource requests (EKS, RDS, etc.) automatically look up the team's account ID, ensuring resources land in the correct account.

## Security Model

```
┌─────────────────────────────────────────────┐
│              Management Account              │
│  AWS Organizations · SSO · Billing           │
└──────────────────┬──────────────────────────┘
                   │
       ┌───────────┼───────────┐
       │           │           │
┌──────▼──┐  ┌────▼────┐  ┌───▼──────┐
│ Payments │  │  Data   │  │    ML    │
│ Account  │  │ Account │  │ Account  │
│          │  │         │  │          │
│ OIDC     │  │ OIDC    │  │ OIDC     │
│ State    │  │ State   │  │ State    │
│ Trail    │  │ Trail   │  │ Trail    │
└──────────┘  └─────────┘  └──────────┘
```

- **No static credentials** — all CI/CD uses OIDC federation
- **Scoped IAM roles** — each team can only deploy to their own account
- **Audit trail** — CloudTrail in every account + Keystone timeline events
- **Blast radius** — account-level isolation prevents cross-team impact
