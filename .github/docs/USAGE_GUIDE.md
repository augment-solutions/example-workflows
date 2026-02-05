# CI/CD Pipeline Usage Guide

## Overview

This guide explains how to use the CI/CD pipeline for the event-driven microservices stack.

## Table of Contents

1. [Workflows](#workflows)
2. [Issue Automation](#issue-automation)
3. [Common Scenarios](#common-scenarios)
4. [Troubleshooting](#troubleshooting)

## Workflows

### 1. CI Pipeline (`ci.yml`)

**Triggers:**
- Pull requests to `main` or `develop`
- Pushes to `main` branch
- Manual trigger via workflow_dispatch

**What it does:**
1. Detects which services changed
2. Builds and tests only changed services (parallel execution)
3. On `main` branch: builds and pushes Docker images

**Example: Making a change**

```bash
# Make changes to a service
cd services/order-service
# ... make your changes ...

# Commit and push
git add .
git commit -m "feat: add new order validation"
git push origin feature/order-validation

# Create PR - CI will automatically run
gh pr create --title "Add order validation" --body "Implements new validation logic"
```

**What happens:**
- ✅ Change detection identifies `order-service` (Go)
- ✅ Runs Go build & test workflow
- ✅ Reports results in PR
- ✅ On merge to main: builds and pushes Docker image

### 2. Issue to Implementation Plan (`issue-to-plan.yml`)

**Trigger:** Label `auggieImplementPlan` added to issue

**What it does:**
1. Analyzes issue requirements
2. Reviews codebase patterns
3. Generates comprehensive implementation plan
4. Posts plan as issue comment
5. Adds `plan-ready` label

**Example: Complex feature**

```bash
# Create issue via GitHub UI or CLI
gh issue create \
  --title "Add real-time order tracking notifications" \
  --body "Users should receive push notifications when order status changes..."

# Add the label to trigger workflow
gh issue edit 123 --add-label "auggieImplementPlan"

# Wait for workflow to complete
# Review the generated plan in issue comments
# Implement based on the plan
```

**When to use:**
- ✅ New features spanning multiple services
- ✅ Architecture changes
- ✅ Complex implementations requiring design review
- ✅ Multi-phase projects

### 3. Direct Issue to PR (`issue-to-pr-direct.yml`)

**Trigger:** Label `auggieImplementDirect` added to issue

**What it does:**
1. Analyzes issue requirements
2. Generates code changes
3. Creates feature branch
4. Commits changes
5. Creates pull request
6. Links PR to issue

**Example: Simple bug fix**

```bash
# Create issue for a simple fix
gh issue create \
  --title "Add tracking number validation" \
  --body "The TrackingService should validate tracking numbers before storing them..."

# Add the label to trigger workflow
gh issue edit 124 --add-label "auggieImplementDirect"

# Wait for workflow to complete
# Review the auto-generated PR
# Merge if tests pass
```

**When to use:**
- ✅ Bug fixes with clear reproduction steps
- ✅ Adding validation or error handling
- ✅ Single-file changes
- ✅ Documentation updates
- ✅ Simple refactoring

### 4. Deploy to Staging (`deploy-staging.yml`)

**Trigger:** Manual only (workflow_dispatch)

**Usage:**

```bash
# Via GitHub CLI
gh workflow run deploy-staging.yml \
  -f services="order-service,payment-service" \
  -f image-tag="main-abc123"

# Or deploy all services
gh workflow run deploy-staging.yml \
  -f services="all" \
  -f image-tag="latest"
```

**Via GitHub UI:**
1. Go to Actions tab
2. Select "Deploy to Staging"
3. Click "Run workflow"
4. Fill in inputs:
   - Services: `all` or `order-service,payment-service`
   - Image tag: `latest` or specific tag like `main-abc123`

### 3. Deploy to Production (`deploy-production.yml`)

**Trigger:** Manual only with approval required

**Usage:**

```bash
# Via GitHub CLI (requires specific tag, NOT "latest")
gh workflow run deploy-production.yml \
  -f services="order-service" \
  -f image-tag="main-abc123" \
  -f deployment-strategy="rolling"
```

**Important:**
- ❌ Cannot use `latest` tag in production
- ✅ Must use specific commit-based tag (e.g., `main-abc123`)
- ⚠️  Requires manual approval in GitHub UI

**Deployment Strategies:**
- `rolling`: Standard rolling update (default)
- `blue-green`: Future - full blue-green deployment
- `canary`: Future - gradual canary rollout

## Service Change Detection

The pipeline automatically detects which services changed based on:

1. **File paths**: Changes in `services/<service-name>/`
2. **Language detection**: Automatically identifies language from project files
3. **Parallel builds**: Only builds changed services

**Supported languages:**
- Go (detected by `go.mod`)
- Python (detected by `requirements.txt` or `pyproject.toml`)
- Node.js (detected by `package.json`)
- Next.js (detected by `package.json` with `next` dependency)
- Java (detected by `pom.xml`)
- Rust (detected by `Cargo.toml`)

## Docker Image Tags

Images are tagged with multiple tags:

```
us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack/order-service:
  - main-abc123      # Commit SHA on main branch
  - latest           # Latest build from main
  - pr-42            # PR number (for PR builds)
```

**Best practices:**
- Use commit-based tags for production deployments
- Use `latest` for staging/development
- Never use `latest` in production

## Issue Automation

### Overview

The pipeline includes automated workflows that can generate implementation plans or create PRs directly from GitHub issues using labels.

### Label-Based Workflows

| Label | Workflow | Output | Best For |
|-------|----------|--------|----------|
| `auggieImplementPlan` | Generate plan | Implementation plan in comments | Complex features, architecture changes |
| `auggieImplementDirect` | Create PR | Pull request with code | Simple fixes, single-file changes |

### Workflow: Generate Implementation Plan

**Step 1: Create Issue**
```bash
gh issue create \
  --title "Add caching layer to product service" \
  --body "Implement Redis caching for frequently accessed products to reduce database load..."
```

**Step 2: Add Label**
```bash
gh issue edit 125 --add-label "auggieImplementPlan"
```

**Step 3: Review Plan**
- Workflow analyzes the codebase
- Generates detailed implementation plan
- Posts plan as issue comment
- Adds `plan-ready` label

**Step 4: Implement**
- Review the plan
- Break into smaller PRs if needed
- Implement manually or in phases

### Workflow: Direct Implementation

**Step 1: Create Issue**
```bash
gh issue create \
  --title "Fix: Validate email format in user registration" \
  --body "Add email validation to prevent invalid emails from being stored..."
```

**Step 2: Add Label**
```bash
gh issue edit 126 --add-label "auggieImplementDirect"
```

**Step 3: Review PR**
- Workflow generates code changes
- Creates feature branch
- Opens pull request
- Links PR to issue

**Step 4: Merge**
- Review the auto-generated code
- Ensure tests pass
- Merge when ready

### Decision Guide: Which Label to Use?

**Use `auggieImplementPlan` when:**
- 🔴 Changes affect multiple services
- 🔴 Requires architecture decisions
- 🔴 Needs team discussion
- 🔴 Complex business logic
- 🔴 Database schema changes
- 🔴 Breaking changes

**Use `auggieImplementDirect` when:**
- 🟢 Single file change
- 🟢 Clear requirements
- 🟢 Bug fix with reproduction steps
- 🟢 Adding validation/error handling
- 🟢 Documentation update
- 🟢 Configuration change

### Status Labels

The workflows automatically add status labels:

- `auggie-in-progress`: Workflow is currently running
- `plan-ready`: Implementation plan has been generated
- `pr-created`: Pull request has been created from issue

## Common Workflows

### Scenario 1: Fix a bug in one service

```bash
# 1. Create feature branch
git checkout -b fix/order-bug

# 2. Make changes
cd services/order-service
# ... fix the bug ...

# 3. Commit and push
git add .
git commit -m "fix: resolve order calculation bug"
git push origin fix/order-bug

# 4. Create PR
gh pr create

# 5. CI runs automatically
# - Detects order-service changed
# - Runs Go build & test
# - Reports results

# 6. After approval, merge PR
# - CI runs again on main
# - Builds Docker image
# - Pushes to registry

# 7. Deploy to staging
gh workflow run deploy-staging.yml \
  -f services="order-service" \
  -f image-tag="main-abc123"

# 8. Test in staging, then deploy to production
gh workflow run deploy-production.yml \
  -f services="order-service" \
  -f image-tag="main-abc123" \
  -f deployment-strategy="rolling"
```

### Scenario 2: Deploy multiple services

```bash
# Deploy multiple services to staging
gh workflow run deploy-staging.yml \
  -f services="order-service,payment-service,inventory-service" \
  -f image-tag="latest"

# Deploy to production (after testing)
gh workflow run deploy-production.yml \
  -f services="order-service,payment-service,inventory-service" \
  -f image-tag="main-abc123" \
  -f deployment-strategy="rolling"
```

### Scenario 3: Emergency hotfix

```bash
# 1. Create hotfix branch from main
git checkout -b hotfix/critical-fix main

# 2. Make minimal fix
# ... fix ...

# 3. Fast-track PR
git add .
git commit -m "hotfix: critical security fix"
git push origin hotfix/critical-fix
gh pr create --title "HOTFIX: Critical security fix"

# 4. After CI passes and approval, merge immediately

# 5. Deploy directly to production
gh workflow run deploy-production.yml \
  -f services="affected-service" \
  -f image-tag="main-xyz789" \
  -f deployment-strategy="rolling"
```

## Monitoring Deployments

### Check deployment status

```bash
# Via kubectl (requires GKE access)
kubectl get deployments -n production
kubectl get pods -n production
kubectl rollout status deployment/order-service -n production
```

### View logs

```bash
# Get recent logs
kubectl logs -l app=order-service -n production --tail=100

# Follow logs
kubectl logs -l app=order-service -n production -f
```

## Troubleshooting

### CI fails on a service

1. Check the GitHub Actions logs
2. Run tests locally:
   ```bash
   cd services/order-service
   go test ./...  # or npm test, pytest, etc.
   ```
3. Fix issues and push again

### Deployment fails

1. Check rollout status:
   ```bash
   kubectl rollout status deployment/order-service -n production
   ```
2. Check pod logs:
   ```bash
   kubectl logs -l app=order-service -n production
   ```
3. Rollback if needed:
   ```bash
   kubectl rollout undo deployment/order-service -n production
   ```

### Image not found

1. Verify image exists:
   ```bash
   gcloud artifacts docker images list \
     us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack
   ```
2. Check image tag is correct
3. Ensure CI completed successfully

## Next Steps

- See [PIPELINE_DESIGN.md](./PIPELINE_DESIGN.md) for architecture details
- See [FUTURE_ROADMAP.md](./FUTURE_ROADMAP.md) for planned enhancements

