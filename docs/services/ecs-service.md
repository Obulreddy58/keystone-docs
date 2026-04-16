# ECS Fargate Service

| | |
|---|---|
| **Category** | Compute |
| **Channel** | Jira Service Management |
| **SLA** | < 30 minutes |
| **Terraform Modules** | `vpc`, `ecs-fargate`, `alb` |

---

## Overview

Deploy a containerized service on ECS Fargate with ALB, auto-scaling, CloudWatch logging. No servers to manage — just provide your container image.

---

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `service_name` | string | Yes | — | Service name (lowercase, 3-40 chars) |
| `container_image` | string | Yes | — | Container image URI |
| `container_port` | number | No | `8080` | Container port |
| `cpu` | number | No | `512` | CPU units (512 = 0.5 vCPU) |
| `memory` | number | No | `1024` | Memory in MB |
| `desired_count` | number | No | `2` | Number of tasks |
| `enable_autoscaling` | boolean | No | `true` | Enable autoscaling |

---

## Deployment Outputs

| Output | Example |
|--------|---------|
| Service ARN | `arn:aws:ecs:us-east-1:123456789012:service/...` |
| ALB DNS | `payments-alb-123456.us-east-1.elb.amazonaws.com` |
| Target Group ARN | `arn:aws:elasticloadbalancing:...` |
| Log Group | `/ecs/payments-api` |

---

## Prerequisites

- AWS account and VPC provisioned
- Container image pushed to ECR
