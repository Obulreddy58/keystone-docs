# Service Catalog

Keystone supports **22 infrastructure services** across five categories. Each service can be requested via Jira Service Management (JSM) or the Keystone Portal — Keystone handles the rest.

## How It Works

1. **Submit** — Fill out a Jira form or portal form with your requirements
2. **Generate** — Keystone renders production-grade Terraform code via Jinja2 templates
3. **Review** — A GitHub PR is created with the generated code for team review
4. **Deploy** — On merge, CI/CD runs security scans and applies the infrastructure

---

## Compute

Services for running workloads — containers, serverless, and Kubernetes.

| Service | Channel | SLA | Description |
|---------|---------|-----|-------------|
| [EKS Kubernetes Cluster](eks-cluster.md) | JSM | < 45 min | Production EKS with VPC, node groups, addons, Karpenter |
| [ECS Fargate Service](ecs-service.md) | JSM | < 30 min | Containerized service with ALB, autoscaling, logging |
| [Lambda Function](lambda.md) | JSM | < 10 min | Serverless with optional API Gateway |

## Data & Storage

Managed databases, caches, message brokers, and object storage.

| Service | Channel | SLA | Description |
|---------|---------|-----|-------------|
| [RDS Database](rds-database.md) | JSM | < 30 min | PostgreSQL/MySQL, Multi-AZ, encryption, backups |
| [S3 Bucket](s3-bucket.md) | JSM | < 10 min | Versioning, lifecycle, optional CloudFront CDN |
| [DynamoDB Table](dynamodb.md) | JSM | < 10 min | NoSQL with autoscaling, PITR, encryption |
| [ElastiCache Redis](redis.md) | JSM | < 20 min | Multi-AZ Redis with replication, failover |
| [MSK Kafka Cluster](msk.md) | JSM | < 60 min | Managed Kafka, multi-AZ, TLS encryption |
| [DocumentDB (MongoDB)](documentdb-database.md) | JSM | < 30 min | MongoDB-compatible, TLS enforced, audit logging |
| [Iceberg Data Lake](iceberg-table.md) | JSM | < 15 min | Glue + S3 Iceberg tables, Parquet/ORC/Avro |
| [Vector Store](vector-store.md) | JSM | < 30 min | pgvector or OpenSearch Serverless for embeddings |
| [Lake Formation](lake-formation.md) | JSM | < 20 min | Data governance, LF-Tags, fine-grained permissions |
| [Data Access Provisioning](data-access.md) | JSM | < 10 min | Least-privilege IAM for data resources |
| [Data Classification](data-classification.md) | JSM | < 20 min | Macie PII detection, sensitivity tagging |
| [Cross-Account Sharing](cross-account-share.md) | JSM | < 15 min | RAM resource sharing across accounts |

## Networking

VPC networking and DNS management.

| Service | Channel | SLA | Description |
|---------|---------|-----|-------------|
| [VPC Network](vpc.md) | JSM | < 15 min | VPC with subnets, NAT, flow logs, endpoints |
| [Route53 DNS Zone](route53.md) | JSM | < 10 min | Public/private DNS zones with records |

## Onboarding

Team and platform onboarding services.

| Service | Channel | SLA | Description |
|---------|---------|-----|-------------|
| [AWS Account Vending](aws-account.md) | JSM | < 30 min | Dedicated AWS account with security baseline |
| [SRE Onboarding](sre-onboarding.md) | JSM | < 2 hrs | Full observability stack: Prometheus, Grafana, OTel, PagerDuty |
| [XCR Onboarding](xcr-onboarding.md) | JSM | < 20 min | Cross-account resource access setup |

## Day-2 Operations

Post-deployment lifecycle management.

| Service | Channel | SLA | Description |
|---------|---------|-----|-------------|
| [EKS Cluster Upgrade](eks-upgrade.md) | Portal | 60-90 min | Zero-downtime 5-stage Kubernetes version upgrade |
| [ArgoCD GitOps Onboarding](argocd-onboarding.md) | Portal | < 15 min | AppProject, ApplicationSet, Helm scaffolding |
