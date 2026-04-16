# DocumentDB (MongoDB-Compatible)

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 30 minutes |
| **Terraform Modules** | `documentdb` |

---

## Overview

Provision a managed Amazon DocumentDB cluster (MongoDB-compatible) with TLS enforcement, audit logging, automated backups, deletion protection, and encryption at rest. Includes cluster parameter group, security group, and Secrets Manager integration.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `cluster_name` | string | Yes | — | Cluster identifier (lowercase, hyphens) |
| `engine_version` | enum | No | `5.0` | `4.0` \| `5.0` \| `6.0` |
| `instance_class` | string | No | `db.r6g.large` | Instance class |
| `num_instances` | number | No | `3` | Number of instances (1–16) |
| `master_username` | string | No | `docdbadmin` | Master username |
| `deletion_protection` | boolean | No | `true` | Prevent accidental deletion |
| `backup_retention_days` | number | No | `7` | Backup retention in days |
| `existing_vpc_id` | string | No | — | Use existing VPC instead of provisioning new |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Cluster Endpoint | `data-eng-docdb.cluster-abcdef.us-east-1.docdb.amazonaws.com:27017` |
| Reader Endpoint | `data-eng-docdb.cluster-ro-abcdef.us-east-1.docdb.amazonaws.com:27017` |
| Secret ARN | `arn:aws:secretsmanager:us-east-1:123456789012:secret:data-eng-docdb-credentials-AbCdEf` |
| Security Group ID | `sg-0123456789abcdef0` |

---

## Prerequisites

- AWS account must be provisioned
- VPC must exist in the target account (or provide `existing_vpc_id`)

---

## Security Features

| Feature | Detail |
|---------|--------|
| Encryption at rest | KMS-managed keys |
| Encryption in transit | TLS enforced via cluster parameter group |
| Secret management | Password stored in AWS Secrets Manager |
| Deletion protection | Enabled by default |
| Automated backups | 7-day retention (configurable) |
| Audit logging | Enabled — exported to CloudWatch Logs |
| Profiler | Enabled — logs queries slower than 100 ms |
| CloudWatch Alarms | CPU > 80 %, free memory < 1 GB, connections > 500 |
