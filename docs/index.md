---
hide:
  - navigation
  - toc
---

# Keystone Documentation

<div style="text-align: center; padding: 2rem 0;">
  <p style="font-size: 1.3rem; color: #666; max-width: 720px; margin: 0 auto;">
    Self-service AWS infrastructure provisioning, Day-2 operations, and GitOps onboarding — from Jira ticket to deployed resources in minutes.
  </p>
</div>

---

## What is Keystone?

**Keystone** is an internal developer platform (IDP) that lets engineering teams provision and manage AWS infrastructure through a simple Jira ticket or portal form — no Terraform expertise required.

It automates the full lifecycle: **Jira form → Terraform code generation → GitHub PR → security scans → deploy → status callback** — reducing infrastructure lead time from days to minutes.

Beyond Day-1 provisioning, Keystone handles **Day-2 operations**: zero-downtime EKS upgrades, ArgoCD GitOps onboarding with Helm chart scaffolding, and full SRE observability stack setup.

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Getting Started**

    ---

    Set up Keystone locally in 5 minutes with Docker Compose, seed demo data, and explore the portal.

    [:octicons-arrow-right-24: Quick Start](getting-started/quickstart.md)

-   :material-server:{ .lg .middle } **Services**

    ---

    Browse all 15 infrastructure services — from EKS clusters and RDS databases to ArgoCD GitOps onboarding.

    [:octicons-arrow-right-24: Service Catalog](services/index.md)

-   :material-sitemap:{ .lg .middle } **Architecture**

    ---

    Understand the end-to-end pipeline: Jira webhooks, Jinja2 rendering, GitHub PRs, and CI/CD callbacks.

    [:octicons-arrow-right-24: Architecture](architecture/index.md)

-   :material-api:{ .lg .middle } **API Reference**

    ---

    Complete REST API documentation — 28 endpoints across authentication, requests, accounts, upgrades, and GitOps.

    [:octicons-arrow-right-24: API Reference](api/index.md)

</div>

---

## Platform at a Glance

| Metric | Value |
|--------|-------|
| **Infrastructure Services** | 15 request types |
| **Terraform Modules** | 22 production-grade modules |
| **Jinja2 Blueprints** | 15 blueprints (30+ template files) |
| **API Endpoints** | 28 REST endpoints |
| **Portal Views** | 8 interactive views |
| **Provisioning SLA** | < 30 minutes (most services) |

## How It Works

```mermaid
graph LR
    A[Jira Form] -->|Webhook| B[Keystone API]
    B -->|Jinja2| C[Generate Terraform]
    C -->|PyGithub| D[Create PR]
    D -->|Merge| E[GitHub Actions]
    E -->|tfsec + checkov| F{Security Gates}
    F -->|Pass| G[Terraform Apply]
    G -->|Callback| B
    B -->|Update| H[Portal Dashboard]
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.12, FastAPI 0.115, async SQLAlchemy 2.0 |
| **Database** | PostgreSQL 16 (asyncpg) |
| **Auth** | JWT (python-jose), bcrypt (passlib) |
| **Frontend** | Alpine.js 3.x, Tailwind CSS |
| **Templates** | Jinja2 (Terraform/Helm code generation) |
| **GitOps** | ArgoCD ApplicationSets, Helm Charts |
| **IaC** | Terraform >= 1.10, Terragrunt >= 0.55 |
| **CI/CD** | GitHub Actions (OIDC, zero static credentials) |
