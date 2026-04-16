# Data Access Provisioning

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 10 minutes |
| **Terraform Modules** | `data-access-iam` |

---

## Overview

Provision least-privilege IAM roles and policies for data resource access. Supports S3, RDS, DynamoDB, MSK, DocumentDB, Glue, and Redshift with readonly, readwrite, or admin access levels. Optionally enables cross-account trust relationships for sharing data across AWS accounts.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `access_name` | string | Yes | — | Access provisioning name |
| `target_resource_type` | enum | Yes | — | `s3` \| `rds` \| `dynamodb` \| `msk` \| `documentdb` \| `glue` \| `redshift` |
| `target_resource_arn` | string | Yes | — | ARN of the target resource |
| `principal_arns` | list | Yes | — | IAM ARNs to grant access |
| `access_level` | enum | No | `readonly` | `readonly` \| `readwrite` \| `admin` |
| `enable_cross_account` | boolean | No | `false` | Enable cross-account trust |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Role ARN | `arn:aws:iam::123456789012:role/prod-reader-data-access` |
| Policy ARN | `arn:aws:iam::123456789012:policy/prod-reader-data-access` |
| Access Level | `readonly` |
| Resource Type | `s3` |

---

## Prerequisites

- Target resource must exist
- Principal IAM entities must exist

---

## Security Features

| Feature | Detail |
|---------|--------|
| Least privilege | Per-resource-type permission sets |
| Cross-account | External ID-based trust relationship |
| Session limits | 1-hour max session duration |
| 7 resource types | S3, RDS, DynamoDB, MSK, DocumentDB, Glue, Redshift |
