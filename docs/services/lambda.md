# Lambda Function

| | |
|---|---|
| **Category** | Compute |
| **Channel** | Jira Service Management |
| **SLA** | < 10 minutes |
| **Terraform Modules** | `lambda` |

---

## Overview

Deploy a serverless Lambda function with optional API Gateway integration, CloudWatch logging, and IAM role. Supports Python, Node.js, Go, and Java runtimes.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `function_name` | string | Yes | — | Function name |
| `runtime` | enum | No | `python3.12` | `python3.12` \| `nodejs20.x` \| `go1.x` \| `java21` |
| `memory_size` | number | No | `256` | Memory in MB (max: 10240) |
| `timeout` | number | No | `30` | Timeout in seconds (max: 900) |
| `enable_api_gateway` | boolean | No | `false` | Create API Gateway endpoint |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Function ARN | `arn:aws:lambda:us-east-1:123456789012:function:process-events` |
| API Endpoint | `https://abc123.execute-api.us-east-1.amazonaws.com/prod` |
| Log Group | `/aws/lambda/process-events` |

---

## Prerequisites

- AWS account provisioned
