# Lake Formation

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 20 minutes |
| **Terraform Modules** | `lake-formation` |

---

## Overview

Set up AWS Lake Formation data governance with admin configuration, S3 data lake location registration, LF-Tags for fine-grained column-level security, and database/table permissions. Includes a dedicated Lake Formation service role with least-privilege policies.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `data_lake_name` | string | Yes | — | Data lake identifier |
| `admin_arn` | string | Yes | — | IAM ARN for Lake Formation admin |
| `s3_locations` | list | Yes | — | S3 bucket ARNs to register |
| `lf_tags` | object | No | `{}` | LF-Tags (key → allowed values) |
| `catalog_id` | string | No | — | Glue Catalog ID (defaults to account) |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Settings ID | `123456789012` |
| Service Role ARN | `arn:aws:iam::123456789012:role/prod-lake-lf-role` |
| Catalog ID | `123456789012` |
| Registered Locations | `2` |

---

## Prerequisites

- AWS account must be provisioned
- S3 buckets must exist before registration

---

## Security Features

| Feature | Detail |
|---------|--------|
| Admin access | Configurable IAM admin principal |
| Column-level security | LF-Tags for fine-grained access control |
| Default permissions | ALL permissions granted to admin on new resources |
| Service role | Least-privilege IAM role for Lake Formation |
| Glue integration | Full Glue Catalog access for data governance |
