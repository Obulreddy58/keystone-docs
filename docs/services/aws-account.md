# AWS Account Vending

| | |
|---|---|
| **Category** | Onboarding |
| **Channel** | Jira Service Management + Keystone Portal |
| **SLA** | < 30 minutes |
| **Terraform Modules** | `account-factory`, `account-baseline` |

---

## Overview

Request a dedicated AWS account for your team. The platform creates the account in AWS Organizations, applies a security baseline (OIDC role, state bucket, GuardDuty, CloudTrail), and scaffolds your team's infra repo.

!!! info "Admin Approval Required"
    Account requests require admin approval before provisioning begins.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `team_name` | string | Yes | — | Team slug (lowercase, hyphens). e.g. `payments-team` |
| `team_display_name` | string | Yes | — | Human-readable team name |
| `product_owner_email` | email | Yes | — | Product owner email — becomes account admin |
| `business_unit` | string | No | — | Business unit / segment |
| `cost_center` | string | No | — | Cost center for billing |
| `ou_path` | string | No | `Workloads` | Organizational Unit path |
| `github_group` | string | Yes | — | GitHub org where infra repo will live |
| `enable_vpc` | boolean | No | `true` | Create a default VPC in the account |
| `enable_guardduty` | boolean | No | `true` | Enable security monitoring |
| `enable_cloudtrail` | boolean | No | `true` | Enable audit logging |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Account ID | `381492057329` |
| OIDC Role ARN | `arn:aws:iam::381492057329:role/infra-deploy` |
| State Bucket | `payments-team-tfstate-us-east-1` |
| GitHub Repo URL | `https://github.com/org/payments-team-infra` |

---

## Prerequisites

- Admin approval required before provisioning

---

## What Gets Created

```mermaid
graph TB
    A[Account Request Approved] --> B[AWS Organizations]
    B --> C[New AWS Account]
    C --> D[OIDC Provider]
    C --> E[IAM Deploy Role]
    C --> F[S3 State Bucket]
    C --> G[CloudTrail]
    C --> H[GuardDuty]
    C --> I[GitHub Infra Repo]
```

After provisioning, the team is registered in Keystone's database. All subsequent resource requests (EKS, RDS, S3, etc.) will automatically look up the team's account ID.
