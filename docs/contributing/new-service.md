# Adding a New Service

This guide walks through adding a new infrastructure service to Keystone. There are **6 files to touch** and **1 documentation page to create**.

---

## Checklist

- [ ] 1. Create Pydantic request model
- [ ] 2. Register in request type map
- [ ] 3. Create Jinja2 templates
- [ ] 4. Add blueprint to renderer
- [ ] 5. Add seed data
- [ ] 6. Add to portal Service Catalog
- [ ] 7. Create documentation page

---

## Step 1: Create Pydantic Request Model

Add a new request model in `app/models/requests.py`:

```python
class MyNewServiceRequest(BaseModel):
    """Pydantic model for my-new-service requests."""
    service_name: str = Field(..., min_length=3, max_length=40,
                              pattern=r'^[a-z][a-z0-9-]*$')
    environment: Literal["dev", "staging", "prod"]
    # Add all fields your service needs
    instance_size: str = Field(default="medium")
    enable_ha: bool = Field(default=True)
```

Then register it in the `REQUEST_TYPE_MAP` at the bottom of the file:

```python
REQUEST_TYPE_MAP = {
    # ... existing types ...
    "my-new-service": MyNewServiceRequest,
}
```

---

## Step 2: Create Jinja2 Templates

Create a directory under `app/templates/` for your service:

```
app/templates/my-new-service/
├── my-component/
│   └── terragrunt.hcl.j2
└── my-other-component/
    └── terragrunt.hcl.j2
```

Each `.j2` file receives the validated request data as template variables:

```hcl
# terragrunt.hcl.j2
terraform {
  source = "git::https://github.com/org/infra.git//modules/my-module?ref=v1.0.0"
}

inputs = {
  service_name = "{{ service_name }}"
  environment  = "{{ environment }}"
  instance_size = "{{ instance_size }}"
  enable_ha     = {{ enable_ha | lower }}
}
```

---

## Step 3: Add Blueprint to Renderer

In `app/services/renderer.py`, add an entry to the `BLUEPRINTS` dict:

```python
BLUEPRINTS = {
    # ... existing blueprints ...
    "my-new-service": ["my-component", "my-other-component"],
}
```

The blueprint value is a list of subdirectory names under your template directory. Each subdirectory is rendered independently.

---

## Step 4: Add Seed Data (Optional)

In `app/routers/seed.py`, add sample requests for demo purposes:

```python
# Add to the seed data list
InfraRequestRecord(
    jira_key="INFRA-2050",
    request_type="my-new-service",
    team="payments-platform",
    environment="prod",
    status="deployed",
    config={
        "service_name": "payment-cache",
        "instance_size": "large",
        "enable_ha": True,
    },
    outputs={
        "endpoint": "payment-cache.example.com",
        "arn": "arn:aws:...",
    },
    files_generated=["my-component/terragrunt.hcl"],
    created_at=datetime.utcnow(),
),
```

---

## Step 5: Add to Portal Service Catalog

In `app/static/index.html`, add an entry to the `catalog` array in the Alpine.js data:

```javascript
{
  id: 'my-new-service',
  category: 'compute',  // compute | data | networking | onboarding | operations
  name: 'My New Service',
  icon: '🔧',
  color: 'blue',
  channel: 'JSM',
  sla: '< 15 minutes',
  summary: 'Description of what this service does.',
  fields: [
    { name: 'service_name', description: 'Service name (lowercase)' },
    { name: 'environment', description: 'dev | staging | prod' },
    // ... all fields
  ],
  outputs: ['Endpoint', 'ARN'],
  prereqs: ['AWS account provisioned'],
  modules: ['my-module'],
}
```

---

## Step 6: Create Documentation Page

Create a new file in the docs site at `keystone-docs/docs/services/my-new-service.md`:

```markdown
# My New Service

| | |
|---|---|
| **Category** | Compute |
| **Channel** | Jira Service Management |
| **SLA** | < 15 minutes |
| **Terraform Modules** | `my-module` |

---

## Overview

Description of the service.

## Request Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| ... | ... | ... | ... | ... |

## Deployment Outputs

| Output | Example |
|--------|---------|
| ... | ... |

## Prerequisites

- ...
```

Then add it to the navigation in `keystone-docs/mkdocs.yml`:

```yaml
nav:
  - Services:
    - services/index.md
    - Compute:
      - My New Service: services/my-new-service.md
```

---

## Step 7: Update Service Catalog Index

Add the new service to the table in `keystone-docs/docs/services/index.md` under the appropriate category.

---

## Testing

After making all changes:

```bash
# Rebuild the portal
cd self-service
docker compose up --build -d
curl -X POST http://localhost:8080/api/seed

# Rebuild the docs
cd keystone-docs
docker compose up --build -d
```

Then verify:

1. ✅ New service appears in the portal Service Catalog
2. ✅ Seed data shows correctly in the Requests view
3. ✅ Documentation page renders correctly at `http://localhost:8001/services/my-new-service/`
