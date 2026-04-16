# Portal Guide

The Keystone Portal is a single-page application built with Alpine.js and Tailwind CSS. It provides a unified interface for infrastructure provisioning, Day-2 operations, and team management.

## Login

Navigate to `http://localhost:8080`. Enter your credentials and click **Sign In**.

Default admin credentials (from seed data):

- **Email:** `admin@keystone.io`
- **Password:** `admin123`

Authentication uses JWT tokens stored in the browser. Tokens expire after 24 hours.

## Dashboard

The landing page after login. Shows:

- **Stats cards** — total requests, deployed count, pending count, team count
- **Request breakdown** — by type, status, team, and environment
- **Recent activity** — latest timeline events across all requests

## Requests

Filterable table of all infrastructure requests.

**Filters available:**

| Filter | Options |
|--------|---------|
| Status | All, Pending, Awaiting Approval, Provisioning, Deployed, Failed |
| Type | All 15 request types |
| Team | All registered teams |
| Environment | dev, staging, prod |
| Search | Free-text search across request keys and descriptions |

Click any request row to open the **Request Detail** view.

## Request Detail

Full view of a single infrastructure request:

- **Configuration** — all input parameters submitted via Jira
- **Deployment Outputs** — ARNs, endpoints, security groups (populated after deployment)
- **Generated Files** — list of Terraform/Terragrunt files created in the PR
- **Error Messages** — displayed for failed requests
- **Timeline** — chronological events with colored status dots (created → provisioning → deployed)

## SRE Onboarding

View teams that have been onboarded to the SRE observability stack:

- Prometheus agent status
- Grafana dashboard links
- OpenTelemetry Collector status
- PagerDuty/Opsgenie integration
- SLO targets and burn rate alerts
- On-call schedule

## Cluster Upgrades

Manage EKS cluster version upgrades:

- **Cluster list** — all deployed EKS clusters with current version, latest available version, and upgrade eligibility
- **Initiate upgrade** — select a cluster and target version (N+1 only)
- **Progress tracking** — 5-stage pipeline visualization (Pre-Checks → Control Plane → Addons → Node Groups → Post-Checks)
- **Addon compatibility** — matrix showing compatible addon versions for each EKS release

## GitOps Onboarding

Set up ArgoCD GitOps for services on deployed EKS clusters:

- **Cluster selector** — choose from deployed EKS clusters with ArgoCD installed
- **Service form** — add up to 20 services with names, select target environments
- **Generated output** — ArgoCD AppProject, ApplicationSet, Helm charts per service, per-env value overrides

## Service Catalog

Interactive documentation for all 15 Keystone services:

- **Search** — filter services by name
- **Category filter** — Compute, Data & Storage, Networking, Onboarding, Operations
- **Expandable cards** — click any service to see fields, outputs, prerequisites, and Terraform modules
- **How It Works** — 4-step flow showing the request lifecycle

## Team Accounts

Manage AWS team accounts:

- **Account list** — all registered teams with status badges
- **Approve/Reject** — admin workflow for pending account requests
- **Account detail** — AWS account ID, OIDC role ARN, state bucket, GitHub repo, provisioning status

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Open command palette |
| Type to search | Filter commands in palette |
| `Enter` | Navigate to selected view |
| `Esc` | Close palette / modals |
