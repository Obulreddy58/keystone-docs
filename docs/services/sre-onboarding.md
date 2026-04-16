# SRE Onboarding

| | |
|---|---|
| **Category** | Onboarding |
| **Channel** | Jira Service Management |
| **SLA** | < 2 hours |
| **Terraform Modules** | `vpc-peering`, `observability-stack` |

---

## Overview

Full SRE stack for your EKS cluster: VPC peering to central monitoring, Prometheus agent, kube-state-metrics, node-exporter, OpenTelemetry Collector, Grafana dashboards, SLO burn alerts, PagerDuty/Opsgenie integration, on-call rotations, and auto-generated runbooks.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `cluster_name` | string | Yes | — | Target EKS cluster name |
| `prometheus_remote_write_url` | string | Yes | — | AMP remote write endpoint |
| `enable_otel_collector` | boolean | No | `true` | Deploy OTel Collector |
| `enable_tracing` | boolean | No | — | Enable distributed tracing |
| `enable_logging` | boolean | No | — | Enable centralized logging |
| `scrape_interval` | string | No | `30s` | Metrics scrape interval |
| `slo_availability_target` | number | No | `99.95` | SLO availability target % |
| `slo_latency_p99_ms` | number | No | `250` | P99 latency target in ms |
| `incident_tool` | enum | Yes | — | `pagerduty` \| `opsgenie` |
| `oncall_primary_email` | email | Yes | — | Primary on-call engineer |
| `notification_slack_channel` | string | No | — | Slack channel for alerts |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| VPC Peering ID | `pcx-0123456789abcdef0` |
| Grafana Dashboard URL | `https://grafana.internal/d/payments-overview` |
| SLO Dashboard URL | `https://grafana.internal/d/payments-slo` |
| PagerDuty Service URL | `https://company.pagerduty.com/service-directory/P123ABC` |
| On-Call Schedule URL | `https://company.pagerduty.com/schedules/PABC123` |
| Runbook URL | `https://wiki.internal/runbooks/payments` |

---

## Prerequisites

- EKS cluster must be deployed
- Central monitoring account peering approved

---

## What Gets Deployed

```mermaid
graph TB
    subgraph "Application VPC"
        PROM[Prometheus Agent]
        KSM[kube-state-metrics]
        NE[node-exporter]
        OTEL[OTel Collector]
    end

    subgraph "Monitoring VPC"
        AMP[Amazon Managed Prometheus]
        GRAF[Grafana]
        AM[AlertManager]
    end

    subgraph "Incident Management"
        PD[PagerDuty / Opsgenie]
        SLACK[Slack Alerts]
        OC[On-Call Schedule]
    end

    PROM -->|VPC Peering| AMP
    KSM --> PROM
    NE --> PROM
    OTEL -->|Traces| AMP
    AMP --> GRAF
    AMP --> AM
    AM --> PD
    AM --> SLACK
    PD --> OC
```
