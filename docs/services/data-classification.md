# Data Classification

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 20 minutes |
| **Terraform Modules** | `macie-classification` |

---

## Overview

Classify and tag data sensitivity using Amazon Macie. Automated PII detection (SSN, credit cards, emails, addresses), scheduled scanning on a configurable cadence, SNS notifications for findings, and automatic sensitivity tagging on S3 buckets. Integrates with EventBridge for real-time finding routing.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `classification_name` | string | Yes | — | Classification job name |
| `target_bucket_arns` | list | Yes | — | S3 bucket ARNs to classify |
| `sensitivity_level` | enum | No | `confidential` | `public` \| `internal` \| `confidential` \| `restricted` |
| `enable_pii_detection` | boolean | No | `true` | Enable PII detection |
| `schedule_frequency` | enum | No | `weekly` | `daily` \| `weekly` \| `monthly` |
| `notification_email` | string | No | — | Email for findings notifications |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Job ID | `mcj-prod-pii-scanner-a1b2c3d4` |
| SNS Topic ARN | `arn:aws:sns:us-east-1:123456789012:prod-scanner-findings` |
| Sensitivity Level | `confidential` |
| Schedule | `weekly` |

---

## Prerequisites

- AWS account must be provisioned
- Target S3 buckets must exist

---

## Security Features

| Feature | Detail |
|---------|--------|
| PII detection | SSN, credit cards, emails, addresses, etc. |
| Scheduled scanning | Daily, weekly, or monthly cadence |
| Notifications | SNS topic with email subscription |
| EventBridge | Real-time Macie finding routing |
| Sensitivity tagging | Automatic `DataClassification` tag on buckets |
| SNS policy | Scoped to Macie service with account condition |
