# Architecture

Keystone is composed of two main applications: the **self-service API** (FastAPI) that handles infrastructure provisioning and Day-2 operations, and a **documentation site** (MkDocs) that serves as the service catalog reference.

## System Overview

```mermaid
graph TB
    subgraph "User Interfaces"
        JIRA[Jira Service Management]
        PORTAL[Keystone Portal<br/>Alpine.js + Tailwind]
        DOCS[Keystone Docs<br/>MkDocs Material]
    end

    subgraph "Keystone API — FastAPI"
        WEBHOOK[Webhook Router]
        API[Request API]
        AUTH[Auth — JWT]
        UPGRADES[Upgrades Router]
        ARGOCD[ArgoCD Router]
        ACCOUNTS[Accounts Router]
        RENDERER[Jinja2 Renderer<br/>15 Blueprints]
        GHPR[GitHub PR Service]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL 16)]
    end

    subgraph "External Services"
        GH[GitHub Repos]
        GHCI[GitHub Actions CI/CD]
        AWS[AWS — Terraform Apply]
    end

    JIRA -->|Webhook POST| WEBHOOK
    PORTAL -->|REST API| API
    PORTAL -->|REST API| UPGRADES
    PORTAL -->|REST API| ARGOCD
    PORTAL -->|REST API| ACCOUNTS

    WEBHOOK --> AUTH
    API --> AUTH
    WEBHOOK --> RENDERER
    ARGOCD --> RENDERER
    RENDERER --> GHPR
    GHPR --> GH

    API --> PG
    ACCOUNTS --> PG
    UPGRADES --> PG
    ARGOCD --> PG

    GH -->|Merge| GHCI
    GHCI -->|Apply| AWS
    GHCI -->|Callback| API
```

## Request Lifecycle

Every infrastructure request follows this flow:

```mermaid
sequenceDiagram
    participant User
    participant Jira
    participant Keystone
    participant GitHub
    participant CI/CD
    participant AWS

    User->>Jira: Submit form (EKS, RDS, etc.)
    Jira->>Keystone: POST /api/webhooks/jira
    Keystone->>Keystone: Validate request (Pydantic)
    Keystone->>Keystone: Render templates (Jinja2)
    Keystone->>GitHub: Create branch + PR (PyGithub)
    Keystone->>Keystone: Save record (status: pending)
    GitHub->>CI/CD: PR trigger
    CI/CD->>CI/CD: tfsec → checkov → plan
    Note over CI/CD: Plan posted as PR comment
    User->>GitHub: Approve & merge PR
    GitHub->>CI/CD: Merge trigger
    CI/CD->>AWS: terragrunt apply
    CI/CD->>Keystone: POST /api/requests/{key}/status
    Keystone->>Keystone: Store outputs (ARNs, endpoints)
    Keystone->>Jira: Post comment with results
```

## Component Breakdown

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **API Server** | FastAPI 0.115 + Uvicorn | REST API, webhook handling, template rendering |
| **Database** | PostgreSQL 16 (asyncpg) | Request records, events, accounts, users |
| **ORM** | SQLAlchemy 2.0 (async) | Database models and queries |
| **Validation** | Pydantic 2.x | Request type validation (15 models) |
| **Auth** | python-jose + passlib | JWT tokens, bcrypt password hashing |
| **Templates** | Jinja2 | IaC code generation (30+ template files) |
| **PR Service** | PyGithub | Branch creation, file commits, PR opening |
| **Frontend** | Alpine.js 3.x + Tailwind CSS | Single-page portal application |
| **Docs** | MkDocs Material | Documentation website |

## Directory Layout

```
infra/
├── modules/                    # 22 Terraform modules (VPC, EKS, RDS, etc.)
├── environments/               # Terragrunt wrappers (dev, prod, bootstrap)
├── .github/workflows/          # CI/CD pipelines (plan, apply, destroy)
├── self-service/               # Keystone Portal (FastAPI application)
│   ├── app/
│   │   ├── routers/            # 8 routers (webhooks, api, auth, accounts,
│   │   │                       #   upgrades, argocd, seed, health)
│   │   ├── models/             # DB models + 15 Pydantic request types
│   │   ├── services/           # Renderer (15 blueprints) + GitHub PR
│   │   ├── templates/          # Jinja2 templates (30+ files, 15 dirs)
│   │   └── static/index.html   # SPA frontend
│   ├── Dockerfile
│   └── docker-compose.yaml
└── keystone-docs/              # Documentation website (MkDocs)
    ├── docs/                   # Markdown source files
    ├── mkdocs.yml              # Site configuration
    ├── Dockerfile
    └── docker-compose.yaml
```
