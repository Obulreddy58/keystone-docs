# Quick Start

Get Keystone running locally in under 5 minutes.

## Prerequisites

| Requirement | Version |
|-------------|---------|
| Docker Desktop | Latest |
| Docker Compose | v2+ (bundled with Desktop) |

## 1. Start the Stack

```bash
cd infra/self-service
docker compose up --build -d
```

This starts two containers:

| Container | Image | Port |
|-----------|-------|------|
| `app` | Python 3.12-slim (FastAPI + Uvicorn) | `8080` |
| `db` | PostgreSQL 16-alpine | `5432` |

## 2. Seed Demo Data

```bash
curl -X POST http://localhost:8080/api/seed
```

This creates:

- **1 admin user** — `admin@keystone.io` / `admin123`
- **4 team accounts** — Payments Platform, Data Engineering, ML Platform, Mobile Backend
- **18 infrastructure requests** — across all request types with realistic data
- **83 timeline events** — deployment logs, status changes, approvals

## 3. Open the Portal

Navigate to [http://localhost:8080](http://localhost:8080) and log in:

| Field | Value |
|-------|-------|
| Email | `admin@keystone.io` |
| Password | `admin123` |

## 4. Explore

After login, you'll land on the **Dashboard** with live stats. Use the sidebar to navigate:

| View | What You'll See |
|------|----------------|
| **Dashboard** | Stats cards, request breakdown charts, recent activity |
| **Requests** | 18 demo requests with various statuses — click any to see detail |
| **SRE Onboarding** | Onboarded teams with observability stack status |
| **Cluster Upgrades** | EKS clusters with version info and upgrade eligibility |
| **GitOps Onboarding** | ArgoCD projects and onboarded services |
| **Service Catalog** | Interactive docs for all 15 services |
| **Team Accounts** | 4 team accounts with approval workflow |

!!! tip "Command Palette"
    Press **Ctrl+K** to open the command palette for quick navigation to any view.

## 5. Start the Docs Site (Optional)

```bash
cd infra/keystone-docs
docker compose up --build -d
```

The documentation site will be available at [http://localhost:8001](http://localhost:8001).

## What's Next?

- Browse the [Service Catalog](../services/index.md) to see all 15 available services
- Read the [Architecture](../architecture/index.md) to understand the end-to-end pipeline
- Check the [API Reference](../api/index.md) for endpoint documentation
