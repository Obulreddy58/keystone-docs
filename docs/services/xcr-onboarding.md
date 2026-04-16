# XCR Onboarding

| | |
|---|---|
| **Category** | Onboarding |
| **Channel** | Jira Service Management |
| **SLA** | < 20 minutes |
| **Terraform Modules** | `xcr-onboarding` |

---

## Overview

Cross-account resource onboarding — sets up IAM roles, resource policies, and networking for teams that need to access shared resources across AWS accounts.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `source_account_id` | string | Yes | — | Source AWS account requesting access |
| `target_account_id` | string | Yes | — | Target AWS account with shared resource |
| `resource_type` | string | Yes | — | Type of shared resource |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Cross-Account Role ARN | `arn:aws:iam::529104738261:role/xcr-payments-access` |
| Resource Policy | Attached to target resource |

---

## Prerequisites

- Both accounts must be provisioned and active
