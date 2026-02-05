# CI/CD Pipeline - Quick Start Guide

Get started with the CI/CD pipeline in 5 minutes.

## Prerequisites

1. **GitHub CLI** (optional but recommended):
   ```bash
   brew install gh  # macOS
   # or download from https://cli.github.com/
   ```

2. **kubectl** (for deployment verification):
   ```bash
   brew install kubectl  # macOS
   ```

3. **GCP credentials** configured (for deployments)

## Step 1: Make a Code Change

```bash
# Clone the repository
git clone git@github.com:augment-solutions/ecomm-stack.git
cd ecomm-stack

# Create a feature branch
git checkout -b feature/my-change

# Make changes to a service
cd services/order-service
# ... edit files ...

# Commit and push
git add .
git commit -m "feat: add new feature"
git push origin feature/my-change
```

## Step 2: Create a Pull Request

```bash
# Using GitHub CLI
gh pr create --title "Add new feature" --body "Description of changes"

# Or use GitHub web UI
# https://github.com/augment-solutions/ecomm-stack/compare
```

**What happens automatically:**
- ✅ CI detects which services changed
- ✅ Builds and tests only those services
- ✅ Reports results in the PR
- ✅ Shows build status and test coverage

## Step 3: Review and Merge

1. Wait for CI to pass (green checkmark)
2. Request code review
3. Address feedback
4. Merge the PR

**After merge to main:**
- ✅ CI runs again
- ✅ Builds Docker images
- ✅ Pushes to Google Artifact Registry
- ✅ Images tagged with commit SHA

## Step 4: Deploy to Staging

```bash
# Get the commit SHA from the merged PR
COMMIT_SHA=$(git rev-parse --short HEAD)

# Deploy to staging
gh workflow run deploy-staging.yml \
  -f services="order-service" \
  -f image-tag="main-${COMMIT_SHA}"

# Or deploy all services
gh workflow run deploy-staging.yml \
  -f services="all" \
  -f image-tag="latest"
```

**Via GitHub UI:**
1. Go to Actions tab
2. Select "Deploy to Staging"
3. Click "Run workflow"
4. Fill in:
   - Services: `order-service` or `all`
   - Image tag: `main-abc123` or `latest`
5. Click "Run workflow"

## Step 5: Verify Staging Deployment

```bash
# Check deployment status
kubectl get deployments -n staging

# Check pods
kubectl get pods -n staging -l app=order-service

# View logs
kubectl logs -l app=order-service -n staging --tail=50

# Test the service
curl https://staging.ecomm-stack.example.com/api/orders
```

## Step 6: Deploy to Production

```bash
# Deploy to production (requires approval)
gh workflow run deploy-production.yml \
  -f services="order-service" \
  -f image-tag="main-${COMMIT_SHA}" \
  -f deployment-strategy="rolling"
```

**Important:**
- ⚠️  Must use specific commit SHA (not `latest`)
- ⚠️  Requires manual approval in GitHub UI
- ⚠️  Monitor deployment carefully

**Via GitHub UI:**
1. Go to Actions tab
2. Select "Deploy to Production"
3. Click "Run workflow"
4. Fill in:
   - Services: `order-service`
   - Image tag: `main-abc123` (specific tag!)
   - Strategy: `rolling`
5. Click "Run workflow"
6. **Approve the deployment** when prompted

## Step 7: Verify Production Deployment

```bash
# Check deployment status
kubectl get deployments -n production

# Monitor rollout
kubectl rollout status deployment/order-service -n production

# Check pods
kubectl get pods -n production -l app=order-service

# View logs
kubectl logs -l app=order-service -n production --tail=50

# Test the service
curl https://ecomm-stack.example.com/api/orders
```

## Common Commands

### View Workflow Runs

```bash
# List recent runs
gh run list --workflow=ci.yml --limit=10

# View specific run
gh run view <run-id>

# Watch a running workflow
gh run watch
```

### Check Image Tags

```bash
# List images in registry
gcloud artifacts docker images list \
  us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack/order-service

# View specific image tags
gcloud artifacts docker tags list \
  us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack/order-service
```

### Rollback a Deployment

```bash
# Rollback to previous version
kubectl rollout undo deployment/order-service -n production

# Rollback to specific revision
kubectl rollout undo deployment/order-service -n production --to-revision=2

# Check rollout history
kubectl rollout history deployment/order-service -n production
```

## Troubleshooting

### CI Fails

1. **Check the logs**:
   ```bash
   gh run view <run-id> --log
   ```

2. **Run tests locally**:
   ```bash
   cd services/order-service
   go test ./...  # or npm test, pytest, etc.
   ```

3. **Fix and push again**

### Deployment Fails

1. **Check pod status**:
   ```bash
   kubectl describe pod <pod-name> -n production
   ```

2. **View logs**:
   ```bash
   kubectl logs <pod-name> -n production
   ```

3. **Rollback if needed**:
   ```bash
   kubectl rollout undo deployment/order-service -n production
   ```

### Image Not Found

1. **Verify image exists**:
   ```bash
   gcloud artifacts docker images list \
     us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack
   ```

2. **Check CI completed successfully**

3. **Verify tag is correct**

## Next Steps

- 📖 Read [USAGE_GUIDE.md](./USAGE_GUIDE.md) for detailed usage
- 🏗️ Review [PIPELINE_DESIGN.md](./PIPELINE_DESIGN.md) for architecture
- 🔮 Check [FUTURE_ROADMAP.md](./FUTURE_ROADMAP.md) for upcoming features

## Tips

- **Use specific tags for production**: Always use commit-based tags like `main-abc123`
- **Test in staging first**: Always deploy to staging before production
- **Monitor deployments**: Watch logs and metrics during rollout
- **Keep PRs small**: Smaller changes are easier to review and deploy
- **Write tests**: CI runs tests automatically, so write good tests!

## Getting Help

- Check workflow logs in GitHub Actions
- Review documentation in `.github/docs/`
- Open an issue with the `ci-cd` label
- Ask in the team Slack channel

