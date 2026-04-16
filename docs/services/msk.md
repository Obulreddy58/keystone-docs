# MSK Kafka Cluster

| | |
|---|---|
| **Category** | Data & Storage |
| **Channel** | Jira Service Management |
| **SLA** | < 60 minutes |
| **Terraform Modules** | `vpc`, `msk` |

---

## Overview

Provision an Amazon MSK (Managed Streaming for Apache Kafka) cluster with multi-AZ brokers, TLS encryption, and configurable EBS storage.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `cluster_name` | string | Yes | — | Kafka cluster name |
| `kafka_version` | string | No | `3.6.0` | Kafka version |
| `broker_instance_type` | string | No | `kafka.m7g.large` | Broker instance type |
| `number_of_broker_nodes` | number | No | `3` | Broker count (must be multiple of AZs) |
| `ebs_volume_size` | number | No | `500` | EBS volume size in GB |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Bootstrap Brokers (TLS) | `b-1.payments-kafka.abc.c2.kafka.us-east-1.amazonaws.com:9094,...` |
| Zookeeper Connect | `z-1.payments-kafka.abc.c2.kafka.us-east-1.amazonaws.com:2181,...` |
| Cluster ARN | `arn:aws:kafka:us-east-1:123456789012:cluster/payments-kafka/...` |

---

## Prerequisites

- AWS account and VPC provisioned with 3 AZs
