# S3 Bucket

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 10 minutes |
| **Terraform Modules** | `s3` |

---

## Overview

Create a managed S3 bucket with versioning, lifecycle policies (IA transition, Glacier archival), optional CloudFront distribution, and CORS configuration.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `bucket_name` | string | Yes | — | Bucket name (globally unique, lowercase) |
| `versioning` | boolean | No | `true` | Enable versioning |
| `enable_lifecycle` | boolean | No | `true` | Enable lifecycle rules |
| `lifecycle_ia_days` | number | No | `90` | Days before IA transition |
| `lifecycle_glacier_days` | number | No | `365` | Days before Glacier archival |
| `enable_cloudfront` | boolean | No | `false` | Enable CloudFront CDN |
| `cors_allowed_origins` | list | No | none | CORS allowed origins |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Bucket Name | `payments-data-prod-us-east-1` |
| Bucket ARN | `arn:aws:s3:::payments-data-prod-us-east-1` |
| Bucket Region | `us-east-1` |

---

## Prerequisites

- AWS account must be provisioned
