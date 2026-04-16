# Route53 DNS Zone

| | |
|---|---|
| **Category** | Networking |
| **Channel** | Jira Service Management |
| **SLA** | < 10 minutes |
| **Terraform Modules** | `route53` |

---

## Overview

Create a Route53 hosted zone for your domain with optional health checks and DNS records. Supports both public and private zones.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `domain_name` | string | Yes | — | Domain name (e.g. `api.myteam.company.com`) |
| `zone_type` | enum | No | `public` | `public` \| `private` |
| `enable_dnssec` | boolean | No | `false` | Enable DNSSEC signing |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Hosted Zone ID | `Z0123456789ABCDEFGHIJ` |
| Nameservers | `ns-123.awsdns-45.com, ns-678.awsdns-90.net, ...` |
| Domain Name | `api.payments.company.com` |

---

## Prerequisites

- AWS account provisioned
