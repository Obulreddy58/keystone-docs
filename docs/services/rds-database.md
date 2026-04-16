# RDS Database

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 30 minutes |
| **Terraform Modules** | `rds` |

---

## Overview

Provision a managed RDS database (PostgreSQL or MySQL) with Multi-AZ, automated backups, deletion protection, and encryption at rest. Includes parameter group and security group.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `db_name` | string | Yes | — | Database name (lowercase, underscores) |
| `engine` | enum | No | `postgres` | `postgres` \| `mysql` |
| `engine_version` | string | No | `16.4` | Engine version |
| `instance_class` | string | No | `db.r6g.large` | Instance class |
| `allocated_storage` | number | No | `100` | Storage in GB (max: 65536) |
| `multi_az` | boolean | No | `true` | Multi-AZ deployment |
| `deletion_protection` | boolean | No | `true` | Prevent accidental deletion |
| `backup_retention_days` | number | No | `30` | Backup retention in days |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Endpoint | `payments-db.abcdef.us-east-1.rds.amazonaws.com:5432` |
| ARN | `arn:aws:rds:us-east-1:123456789012:db:payments-db` |
| Security Group ID | `sg-0123456789abcdef0` |

---

## Prerequisites

- AWS account must be provisioned
- VPC must exist in the target account

---

## Security Features

| Feature | Detail |
|---------|--------|
| Encryption at rest | KMS-managed keys |
| Encryption in transit | `rds.force_ssl = 1` |
| Secret management | Password stored in AWS Secrets Manager |
| Deletion protection | Enabled by default |
| Automated backups | 30-day retention (configurable) |
| Performance Insights | 731-day retention |
| Enhanced Monitoring | 60-second interval |
