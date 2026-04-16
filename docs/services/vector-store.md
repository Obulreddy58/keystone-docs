# Vector Store

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 30 minutes |
| **Terraform Modules** | `vector-store` |

---

## Overview

Provision a vector database for AI/ML embeddings. Choose between pgvector (RDS PostgreSQL with the vector extension) or OpenSearch Serverless for vector search. Includes KMS encryption, Secrets Manager integration, and configurable distance metrics.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `store_name` | string | Yes | — | Vector store name |
| `engine` | enum | No | `pgvector` | `pgvector` \| `opensearch-serverless` |
| `dimensions` | number | No | `1536` | Embedding dimensions (1–16,000) |
| `distance_metric` | enum | No | `cosine` | `cosine` \| `euclidean` \| `inner_product` |
| `instance_class` | string | No | `db.r6g.large` | Instance class (pgvector only) |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Endpoint | `prod-store-pgvector.abcdef.us-east-1.rds.amazonaws.com` |
| Store ARN | `arn:aws:rds:us-east-1:123456789012:db:prod-store-pgvector` |
| Secret ARN | `arn:aws:secretsmanager:us-east-1:123456789012:secret:prod-store-credentials-AbCdEf` |
| Security Group ID | `sg-0123456789abcdef0` |

---

## Prerequisites

- AWS account must be provisioned
- VPC must exist (pgvector engine)

---

## Security Features

| Feature | Detail |
|---------|--------|
| Encryption at rest | KMS-managed keys |
| Encryption in transit | SSL/TLS enforced (`rds.force_ssl = 1`) |
| Secret management | Password stored in AWS Secrets Manager |
| Deletion protection | Enabled by default |
| Multi-AZ | Enabled for prod (pgvector) |
| Performance Insights | 731-day retention (pgvector) |
| Network isolation | OpenSearch Serverless private access only |
