# Cross-Account Data Sharing

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 15 minutes |
| **Terraform Modules** | `ram-share` |

---

## Overview

Share data resources across AWS accounts via AWS RAM (Resource Access Manager). Supports KMS key grants for encrypted resources, readonly or readwrite permissions, and optional sharing outside the Organization. Enables teams to access shared Glue databases, S3 buckets, and other data resources across account boundaries.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `share_name` | string | Yes | — | Resource share name |
| `resource_arns` | list | Yes | — | ARNs of resources to share |
| `target_account_ids` | list | Yes | — | Target AWS account IDs |
| `permission_type` | enum | No | `readonly` | `readonly` \| `readwrite` |
| `enable_external_sharing` | boolean | No | `false` | Allow sharing outside Organization |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Share ARN | `arn:aws:ram:us-east-1:123456789012:resource-share/rs-share` |
| Share ID | `rs-prod-datalake-share` |
| Resource Count | `2` |
| Target Accounts | `["381492057329"]` |

---

## Prerequisites

- Resources must exist in the source account
- Target accounts must be in the Organization (unless external sharing enabled)

---

## Security Features

| Feature | Detail |
|---------|--------|
| Organization scoping | External sharing disabled by default |
| KMS key grants | Automatic decrypt/encrypt grants for target accounts |
| Permission levels | Readonly or readwrite — no admin sharing |
| RAM managed | AWS-native resource sharing with audit trail |
