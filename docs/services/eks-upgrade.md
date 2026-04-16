# EKS Cluster Upgrade

| | |
|---|---|
| **Category** | Day-2 Operations |
| **Channel** | Keystone Portal |
| **SLA** | 60–90 minutes |
| **Terraform Modules** | `control-plane`, `addons`, `node-groups` |

---

## Overview

Zero-downtime Kubernetes version upgrade through 5 stages: Pre-Checks, Control Plane, Addons (VPC CNI, CoreDNS, kube-proxy, Karpenter), Node Groups (rolling update), Post-Checks (validation + load test). N to N+1 only, no skipping, auto-rollback on failure.

!!! warning "N+1 Only"
    Keystone enforces sequential version upgrades. You cannot skip versions (e.g., 1.29 → 1.31 is rejected). Upgrade to each intermediate version first.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `source_cluster_key` | string | Yes | — | Jira key of the deployed EKS cluster |
| `target_version` | string | Yes | — | Target Kubernetes version (N+1 only) |
| `upgrade_strategy` | enum | No | `rolling` | `rolling` \| `blue-green` |
| `node_max_unavailable` | number | No | `1` | Max nodes unavailable during rolling update |
| `drain_timeout_seconds` | number | No | `300` | Pod drain timeout in seconds |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Previous Version | `1.30` |
| New Version | `1.31` |
| Nodes Upgraded | `6` |
| Total Upgrade Time | `47 minutes` |

---

## Prerequisites

- Cluster must be in `deployed` status
- Lower environment validated for 2+ weeks before prod upgrade
- No active upgrade running on the same cluster

---

## 5-Stage Pipeline

```mermaid
graph LR
    A[Pre-Checks] --> B[Control Plane]
    B --> C[Addons]
    C --> D[Node Groups]
    D --> E[Post-Checks]
```

### Stage 1: Pre-Checks
- Cluster health validation
- Version skew detection
- PDB coverage check
- Subnet IP availability
- Addon compatibility verification

### Stage 2: Control Plane
- Kubernetes API server upgrade
- etcd upgrade
- Controller manager + scheduler upgrade

### Stage 3: Addons
- VPC-CNI upgrade to compatible version
- CoreDNS upgrade
- kube-proxy upgrade
- EBS CSI driver upgrade
- Pod Identity agent upgrade
- Karpenter upgrade (if installed)

### Stage 4: Node Groups
- Rolling replacement of managed node groups
- Respects `node_max_unavailable` setting
- Pod drain with configurable timeout
- Cordons old nodes → launches new → drains → terminates

### Stage 5: Post-Checks
- Kubernetes API health check
- All nodes `Ready` validation
- All system pods `Running`
- Addon health verification
- Optional load test

---

## Addon Compatibility Matrix

| EKS Version | VPC-CNI | CoreDNS | kube-proxy | EBS CSI | Pod Identity |
|-------------|---------|---------|------------|---------|-------------|
| 1.27 | v1.15.x | v1.10.1 | v1.27.x | v1.25.x | v1.0.x |
| 1.28 | v1.16.x | v1.11.1 | v1.28.x | v1.28.x | v1.1.x |
| 1.29 | v1.16.x | v1.11.1 | v1.29.x | v1.28.x | v1.2.x |
| 1.30 | v1.18.x | v1.11.3 | v1.30.x | v1.33.x | v1.3.x |
| 1.31 | v1.19.x | v1.11.4 | v1.31.x | v1.37.x | v1.3.x |
| 1.32 | v1.19.x | v1.12.x | v1.32.x | v1.38.x | v1.4.x |

---

## Auto-Rollback

If any stage fails, Keystone automatically:

1. Halts the pipeline
2. Records the failure in the timeline
3. Reverts the control plane (if Stage 2 failed)
4. Marks the upgrade as `failed` with error details
5. The cluster remains on the previous version
