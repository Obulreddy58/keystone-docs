# VPC Network

| | |
|---|---|
| **Category** | Networking |
| **Channel** | Jira Service Management |
| **SLA** | < 15 minutes |
| **Terraform Modules** | `vpc` |

---

## Overview

Create a production-grade VPC with public/private subnets across 3 AZs, NAT Gateways, Internet Gateway, flow logs, and VPC endpoints for AWS services.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `vpc_name` | string | Yes | — | VPC name |
| `cidr_block` | string | Yes | — | VPC CIDR (e.g. `10.0.0.0/16`). Must not overlap existing VPCs. |
| `availability_zones` | number | No | `3` | Number of AZs |
| `enable_nat_gateway` | boolean | No | `true` | Enable NAT Gateway |
| `single_nat_gateway` | boolean | No | `false` | Single NAT for cost savings (default: false for prod) |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| VPC ID | `vpc-0123456789abcdef0` |
| Public Subnet IDs | `subnet-aaa, subnet-bbb, subnet-ccc` |
| Private Subnet IDs | `subnet-ddd, subnet-eee, subnet-fff` |
| NAT Gateway IPs | `52.1.2.3, 52.4.5.6, 52.7.8.9` |

---

## Prerequisites

- AWS account provisioned
- CIDR range approved (no overlap with existing VPCs)

---

## Network Architecture

```
VPC (10.0.0.0/16)
├── AZ-1 (us-east-1a)
│   ├── Public Subnet  (10.0.0.0/24)   ← IGW, NAT Gateway
│   ├── Private Subnet (10.0.10.0/24)  ← EKS nodes, ECS tasks
│   └── Database Subnet (10.0.20.0/24) ← RDS, ElastiCache
├── AZ-2 (us-east-1b)
│   ├── Public Subnet  (10.0.1.0/24)
│   ├── Private Subnet (10.0.11.0/24)
│   └── Database Subnet (10.0.21.0/24)
└── AZ-3 (us-east-1c)
    ├── Public Subnet  (10.0.2.0/24)
    ├── Private Subnet (10.0.12.0/24)
    └── Database Subnet (10.0.22.0/24)
```
