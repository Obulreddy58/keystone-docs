# API Reference

Complete REST API documentation for the Keystone Portal backend. Base URL: `http://localhost:8080`

All endpoints except `/api/auth/login`, `/api/auth/register`, `/healthz`, `/readyz`, and `/api/seed` require a valid JWT token in the `Authorization: Bearer <token>` header.

---

## Authentication

### POST `/api/auth/login`

Authenticate with email and password. Returns a JWT token.

**Request:**
```json
{
  "email": "admin@keystone.io",
  "password": "admin123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

---

### POST `/api/auth/register`

Register a new user. The first user created becomes admin.

**Request:**
```json
{
  "email": "user@company.com",
  "password": "securepassword",
  "full_name": "Jane Smith"
}
```

---

### GET `/api/auth/me`

Validate the current JWT token and return user info.

**Response:**
```json
{
  "email": "admin@keystone.io",
  "full_name": "Admin User",
  "is_admin": true
}
```

---

## Infrastructure Requests

### POST `/api/webhooks/jira`

Jira webhook receiver. Validates the payload, renders Terraform templates, and creates a GitHub PR.

**Request:** Jira webhook payload with custom fields mapping to one of the 15 request types.

---

### GET `/api/requests`

List all infrastructure requests with optional filters.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status (`pending`, `awaiting_approval`, `provisioning`, `deployed`, `failed`) |
| `request_type` | string | Filter by type (e.g. `eks-cluster`, `rds-database`) |
| `team` | string | Filter by team slug |
| `environment` | string | Filter by environment (`dev`, `staging`, `prod`) |
| `search` | string | Free-text search |
| `limit` | int | Results per page (default: 50) |
| `offset` | int | Pagination offset |

**Response:**
```json
{
  "requests": [
    {
      "jira_key": "INFRA-2001",
      "request_type": "eks-cluster",
      "team": "payments-platform",
      "environment": "prod",
      "status": "deployed",
      "created_at": "2026-03-15T10:30:00Z",
      "config": { ... },
      "outputs": { ... }
    }
  ],
  "total": 18
}
```

---

### GET `/api/requests/{jira_key}`

Get full details for a single request including configuration, outputs, generated files, and timeline events.

---

### GET `/api/requests/{jira_key}/events`

Get the timeline of events for a specific request.

**Response:**
```json
{
  "events": [
    {
      "event_type": "created",
      "message": "Request created from Jira form",
      "timestamp": "2026-03-15T10:30:00Z"
    },
    {
      "event_type": "status_change",
      "message": "Status changed to provisioning",
      "timestamp": "2026-03-15T10:31:00Z"
    }
  ]
}
```

---

### POST `/api/requests/{jira_key}/status`

CI/CD callback endpoint. Updates the request status and stores deployment outputs.

**Request:**
```json
{
  "status": "deployed",
  "outputs": {
    "cluster_endpoint": "https://ABCD.gr7.us-east-1.eks.amazonaws.com",
    "cluster_arn": "arn:aws:eks:us-east-1:123456789012:cluster/payments-prod"
  }
}
```

---

### GET `/api/stats`

Aggregated dashboard statistics — request counts by status, type, team, and environment.

---

## Team Accounts

### GET `/api/accounts`

List all registered team accounts.

---

### GET `/api/accounts/stats`

Account statistics — total accounts, active count, pending count.

---

### GET `/api/accounts/{team}`

Full detail for a team account including AWS account ID, OIDC role, state bucket, GitHub repo, and provisioning status.

---

### POST `/api/accounts`

Register a new team account request. Requires admin approval.

**Request:**
```json
{
  "team_name": "payments-team",
  "team_display_name": "Payments Platform",
  "product_owner_email": "po@company.com",
  "business_unit": "Financial Services",
  "github_group": "org"
}
```

---

### POST `/api/accounts/{team}/approve`

Admin approve or reject a pending account request.

**Request:**
```json
{
  "action": "approve"
}
```

---

### POST `/api/accounts/{team}/status`

Provisioning callback — updates account status after AWS Organizations creates the account.

---

### GET `/api/accounts/lookup/{team}`

Quick lookup returning account_id and GitHub info for a team.

---

## EKS Cluster Upgrades

### GET `/api/upgrades/clusters`

List all deployed EKS clusters with upgrade eligibility information — current version, latest available, and whether an upgrade is available.

---

### GET `/api/upgrades`

List all upgrade operations with their current stage progress.

---

### GET `/api/upgrades/{jira_key}`

Full upgrade detail including 5-stage breakdown (Pre-Checks → Control Plane → Addons → Node Groups → Post-Checks), timeline events, and error messages.

---

### POST `/api/upgrades/initiate`

Initiate an EKS cluster upgrade. Validates N→N+1 rule and cluster health.

**Request:**
```json
{
  "source_cluster_key": "INFRA-2001",
  "target_version": "1.31",
  "upgrade_strategy": "rolling",
  "node_max_unavailable": 1,
  "drain_timeout_seconds": 300
}
```

---

### GET `/api/upgrades/versions/latest`

Returns the latest supported EKS version and the addon compatibility matrix.

---

## ArgoCD GitOps Onboarding

### GET `/api/argocd/clusters`

List deployed EKS clusters eligible for ArgoCD GitOps onboarding.

---

### GET `/api/argocd`

List all ArgoCD onboarding requests.

---

### POST `/api/argocd/onboard`

Initiate ArgoCD GitOps onboarding for a deployed cluster.

**Request:**
```json
{
  "source_cluster_key": "INFRA-2001",
  "project_name": "payments-gitops",
  "namespace": "payments",
  "services": ["payment-api", "payment-worker", "payment-gateway"],
  "environments": ["dev", "staging", "prod"],
  "image_registry": "123456789012.dkr.ecr.us-east-1.amazonaws.com"
}
```

**Response:**
```json
{
  "jira_key": "ARGO-0003",
  "status": "pending",
  "project_name": "payments-gitops",
  "total_applications": 9,
  "total_files": 35
}
```

---

## System

### GET `/healthz`

Liveness probe. Returns `200 OK` if the application is running.

---

### GET `/readyz`

Readiness probe. Returns `200 OK` if the database connection is healthy.

---

### POST `/api/seed`

Populate the database with demo data: 1 admin user, 4 team accounts, 18 infrastructure requests, and 83 timeline events. Idempotent — clears existing data before seeding.
