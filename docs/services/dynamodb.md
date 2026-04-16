# DynamoDB Table

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 10 minutes |
| **Terraform Modules** | `dynamodb` |

---

## Overview

Create a managed DynamoDB table with on-demand or provisioned billing, point-in-time recovery, encryption, and optional Global Secondary Indexes.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `table_name` | string | Yes | — | Table name |
| `billing_mode` | enum | No | `PAY_PER_REQUEST` | `PAY_PER_REQUEST` \| `PROVISIONED` |
| `hash_key` | string | Yes | — | Partition key attribute name |
| `range_key` | string | No | — | Sort key attribute name |
| `enable_point_in_time_recovery` | boolean | No | `true` | Enable PITR |
| `enable_encryption` | boolean | No | `true` | Enable encryption |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Table Name | `user-sessions` |
| Table ARN | `arn:aws:dynamodb:us-east-1:123456789012:table/user-sessions` |
| Stream ARN | `arn:aws:dynamodb:us-east-1:123456789012:table/user-sessions/stream/...` |

---

## Prerequisites

- AWS account provisioned
