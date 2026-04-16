# EKS Kubernetes Cluster

| | |
|---|---|
| **Category** | Compute |
| **Channel** | Jira Service Management |
| **SLA** | < 45 minutes |
| **Terraform Modules** | `vpc`, `eks`, `eks-addons` |

---

## Overview

Provision a production-ready EKS cluster with VPC, managed node groups, and add-ons (ArgoCD, ALB Controller, External Secrets, Cert Manager). Supports Karpenter for scale-to-zero.

The blueprint creates three resources in order:

1. **VPC** — 3-AZ VPC with public/private/database subnets, NAT Gateways, flow logs
2. **EKS** — Kubernetes cluster with managed node group, KMS encryption, IRSA
3. **EKS Addons** — CoreDNS, VPC-CNI, Karpenter, External DNS, Cert Manager, ALB Controller

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `account_id` | string | Yes | — | AWS account ID (12 digits) |
| `environment` | enum | Yes | — | `dev` \| `staging` \| `prod` |
| `cluster_name` | string | Yes | — | Cluster name (lowercase, 3-40 chars) |
| `cluster_version` | string | No | `1.31` | Kubernetes version |
| `vpc_cidr` | string | No | `10.0.0.0/16` | VPC CIDR block |
| `node_instance_type` | string | No | `m6i.xlarge` | EC2 instance type |
| `node_min_size` | number | No | `2` | Minimum nodes |
| `node_max_size` | number | No | `10` | Maximum nodes |
| `node_desired_size` | number | No | `3` | Desired node count |
| `enable_karpenter` | boolean | No | `true` | Enable Karpenter autoscaler |
| `private_cluster` | boolean | No | `true` | Private API server endpoint |
| `enable_argocd` | boolean | No | `true` | Install ArgoCD |
| `enable_alb_controller` | boolean | No | `true` | AWS ALB Ingress Controller |
| `enable_external_secrets` | boolean | No | `true` | External Secrets Operator |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Cluster Endpoint | `https://ABCD.gr7.us-east-1.eks.amazonaws.com` |
| Cluster ARN | `arn:aws:eks:us-east-1:123456789012:cluster/payments-prod` |
| OIDC Issuer | `https://oidc.eks.us-east-1.amazonaws.com/id/...` |
| Node Group ARN | `arn:aws:eks:us-east-1:123456789012:nodegroup/...` |

---

## Prerequisites

- AWS account must be provisioned and active
- VPC CIDR must not overlap with existing VPCs

---

## Related Services

- [EKS Cluster Upgrade](eks-upgrade.md) — Upgrade this cluster's Kubernetes version
- [ArgoCD GitOps Onboarding](argocd-onboarding.md) — Set up GitOps on this cluster
- [SRE Onboarding](sre-onboarding.md) — Add observability stack to this cluster
