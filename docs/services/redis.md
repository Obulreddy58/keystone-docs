# ElastiCache Redis

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 20 minutes |
| **Terraform Modules** | `elasticache` |

---

## Overview

Provision a managed Redis cluster on ElastiCache with replication, automatic failover, and encryption. Ideal for caching, session stores, and real-time leaderboards.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `cluster_id` | string | Yes | — | Cluster identifier |
| `node_type` | string | No | `cache.r7g.large` | Node type |
| `num_cache_nodes` | number | No | `3` | Number of nodes |
| `engine_version` | string | No | `7.1` | Redis version |
| `automatic_failover` | boolean | No | `true` | Enable automatic failover |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Primary Endpoint | `payments-redis.abcdef.ng.0001.use1.cache.amazonaws.com:6379` |
| Configuration Endpoint | `payments-redis.abcdef.clustercfg.use1.cache.amazonaws.com:6379` |
| ARN | `arn:aws:elasticache:us-east-1:123456789012:replicationgroup:payments-redis` |

---

## Prerequisites

- AWS account and VPC provisioned
