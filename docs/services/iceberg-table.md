# Iceberg Data Lake

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 15 minutes |
| **Terraform Modules** | `glue-iceberg`, `s3-datalake` |

---

## Overview

Create Apache Iceberg tables on AWS Glue Data Catalog with S3 storage. Supports Parquet, ORC, and Avro file formats with configurable compression. Includes KMS encryption, Glue IAM role, and S3 lifecycle policies for cost optimization.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `database_name` | string | Yes | — | Glue database name |
| `table_name` | string | Yes | — | Iceberg table name |
| `s3_bucket_name` | string | No | — | Existing S3 bucket (auto-created if empty) |
| `file_format` | enum | No | `parquet` | `parquet` \| `orc` \| `avro` |
| `compression` | enum | No | `snappy` | `snappy` \| `gzip` \| `zstd` \| `lz4` |
| `partition_columns` | list | No | `[]` | Partition column names |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Database ARN | `arn:aws:glue:us-east-1:123456789012:database/data_lake` |
| Table ARN | `arn:aws:glue:us-east-1:123456789012:table/data_lake/events_raw` |
| S3 Bucket | `prod-data-lake-iceberg-123456789012` |
| S3 Location | `s3://prod-data-lake-iceberg-123456789012/data_lake/events_raw/` |

---

## Prerequisites

- AWS account must be provisioned

---

## Security Features

| Feature | Detail |
|---------|--------|
| Encryption at rest | KMS-managed keys for S3 + bucket key |
| S3 public access | Blocked (all four settings) |
| Versioning | Enabled on S3 bucket |
| Lifecycle | Intelligent-Tiering after 90 days |
| IAM | Dedicated Glue service role with least-privilege |
| Table format | Iceberg v2 with ACID transactions |
