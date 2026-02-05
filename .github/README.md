# GitHub Actions CI/CD Pipeline

This directory contains the CI/CD pipeline configuration for the event-driven microservices stack.

## 📁 Directory Structure

```
.github/
├── workflows/
│   ├── ci.yml                      # Main CI pipeline
│   ├── issue-to-plan.yml           # Generate implementation plans
│   ├── issue-to-pr-direct.yml      # Auto-implement simple issues
│   ├── deploy-staging.yml          # Staging deployment
│   ├── deploy-production.yml       # Production deployment
│   └── reusable/
│       ├── build-go.yml            # Go build & test
│       ├── build-python.yml        # Python build & test
│       ├── build-node.yml          # Node.js build & test
│       ├── build-java.yml          # Java build & test
│       ├── build-rust.yml          # Rust build & test
│       └── docker-build-push.yml   # Docker image build
├── actions/
│   └── detect-changes/
│       └── action.yml              # Service change detection
└── docs/
    ├── PIPELINE_DESIGN.md          # Architecture & design
    ├── USAGE_GUIDE.md              # How to use the pipeline
    └── FUTURE_ROADMAP.md           # Planned enhancements
```

## 🚀 Quick Start

### For Developers

**Making changes to a service:**

1. Create a feature branch
2. Make your changes
3. Push and create a PR
4. CI automatically runs build & test
5. After merge, Docker image is built and pushed

**Deploying to staging:**

```bash
gh workflow run deploy-staging.yml \
  -f services="order-service" \
  -f image-tag="latest"
```

**Deploying to production:**

```bash
gh workflow run deploy-production.yml \
  -f services="order-service" \
  -f image-tag="main-abc123" \
  -f deployment-strategy="rolling"
```

### For DevOps/SRE

**View workflow runs:**
```bash
gh run list --workflow=ci.yml
gh run view <run-id>
```

**Monitor deployments:**
```bash
kubectl get deployments -n production
kubectl rollout status deployment/order-service -n production
```

## 🔄 Workflows

### 1. CI Pipeline (`ci.yml`)

**Purpose**: Build, test, and publish Docker images

**Triggers**:
- Pull requests to `main`/`develop`
- Pushes to `main`
- Manual trigger

**Process**:
1. Detect changed services
2. Build & test in parallel (by language)
3. Build & push Docker images (main branch only)

**Supported Languages**:
- Go (1.23)
- Python (3.11)
- Node.js/TypeScript (20)
- Java (21)
- Rust (stable)

### 2. Issue to Implementation Plan (`issue-to-plan.yml`)

**Purpose**: Generate detailed implementation plans from GitHub issues

**Trigger**: Label `auggieImplementPlan` added to issue

**Process**:
1. Analyze issue requirements
2. Review codebase patterns
3. Generate comprehensive implementation plan
4. Post plan as issue comment
5. Add `plan-ready` label

**Use Cases**:
- Complex features requiring multiple services
- Architecture changes
- Multi-phase implementations
- Changes requiring design review

### 3. Direct Issue to PR (`issue-to-pr-direct.yml`)

**Purpose**: Automatically implement simple changes and create PR

**Trigger**: Label `auggieImplementDirect` added to issue

**Process**:
1. Analyze issue requirements
2. Generate code changes
3. Create feature branch
4. Commit changes
5. Create pull request
6. Link PR to issue

**Use Cases**:
- Bug fixes with clear reproduction
- Adding validation/error handling
- Single-file changes
- Documentation updates
- Simple refactoring

### 4. Staging Deployment (`deploy-staging.yml`)

**Purpose**: Deploy to staging environment

**Trigger**: Manual only

**Features**:
- Deploy specific services or all
- Specify image tag
- Automatic rollout verification

### 5. Production Deployment (`deploy-production.yml`)

**Purpose**: Deploy to production environment

**Trigger**: Manual with approval

**Features**:
- Requires specific image tag (no `latest`)
- Multiple deployment strategies
- Automatic rollback on failure
- Deployment backup

## 🏷️ Issue Automation Labels

### Label Taxonomy

| Label | Purpose | Workflow | Output |
|-------|---------|----------|--------|
| `auggieImplementPlan` | Generate implementation plan | `issue-to-plan.yml` | Detailed plan in issue comments |
| `auggieImplementDirect` | Auto-implement simple changes | `issue-to-pr-direct.yml` | Pull request with code changes |
| `auggie-in-progress` | Workflow is running | Auto-added | Status indicator |
| `plan-ready` | Plan generated, ready to implement | Auto-added | Indicates plan completion |
| `pr-created` | PR created from issue | Auto-added | Links issue to PR |

### When to Use Each Label

**Use `auggieImplementPlan` for:**
- ✅ New features spanning multiple services
- ✅ Architecture or design changes
- ✅ Complex implementations requiring review
- ✅ Changes affecting multiple teams
- ✅ Anything requiring a detailed plan first

**Use `auggieImplementDirect` for:**
- ✅ Bug fixes with clear reproduction steps
- ✅ Adding validation or error handling
- ✅ Single-file changes
- ✅ Documentation updates
- ✅ Simple refactoring
- ✅ Configuration changes

**Example Workflow:**

```bash
# For a complex feature
1. Create issue with detailed requirements
2. Add label: auggieImplementPlan
3. Review generated plan in comments
4. Implement based on plan (manually or in phases)

# For a simple bug fix
1. Create issue with reproduction steps
2. Add label: auggieImplementDirect
3. Review auto-generated PR
4. Merge if tests pass
```

## 🏗️ Architecture

### Change Detection

The pipeline uses smart change detection to only build/test affected services:

```
services/order-service/main.go changed
  ↓
Detect: order-service (Go)
  ↓
Run: build-go.yml
  ↓
Build Docker image (if main branch)
```

### Parallel Execution

Services are built in parallel based on language:

```
Changed Services: [order-service, user-service, payment-service]
                           ↓
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                  ↓
   build-go.yml    build-python.yml    build-java.yml
   (order-service)  (user-service)   (payment-service)
```

### Docker Image Tagging

Images are tagged with multiple tags for flexibility:

```
us-central1-docker.pkg.dev/sa-sandbox-485100/ecomm-stack/order-service:
  - main-abc123      # Commit SHA (use for production)
  - latest           # Latest from main (use for staging)
  - pr-42            # PR number (for testing)
```

## 🔧 Configuration

### Required Secrets

Set these in GitHub repository settings:

| Secret | Description | Used By |
|--------|-------------|---------|
| `GCP_SA_KEY` | GCP service account JSON | All workflows |

### Environment Variables

Configured in workflow files:

| Variable | Value | Description |
|----------|-------|-------------|
| `GKE_CLUSTER` | `ecomm-cluster` | GKE cluster name |
| `GKE_REGION` | `us-central1` | GKE region |
| `PROJECT_ID` | `sa-sandbox-485100` | GCP project ID |
| `REGISTRY` | `us-central1-docker.pkg.dev` | Container registry |

## 📊 Monitoring

### GitHub Actions UI

- View workflow runs in the Actions tab
- Check job summaries for detailed information
- Download artifacts and logs

### Kubernetes

```bash
# Check deployment status
kubectl get deployments -n production

# View pod logs
kubectl logs -l app=order-service -n production

# Check rollout history
kubectl rollout history deployment/order-service -n production
```

## 🛠️ Customization

### Adding a New Service

1. Create service in `services/<service-name>/`
2. Add Dockerfile
3. CI automatically detects and builds it

### Modifying Build Steps

Edit the appropriate reusable workflow:
- Go: `.github/workflows/reusable/build-go.yml`
- Python: `.github/workflows/reusable/build-python.yml`
- etc.

### Adding New Workflows

1. Create workflow file in `.github/workflows/`
2. Follow existing patterns
3. Test with `workflow_dispatch` trigger
4. Document in this README

## 📚 Documentation

- **[USAGE_GUIDE.md](./docs/USAGE_GUIDE.md)**: Detailed usage instructions and examples
- **[PIPELINE_DESIGN.md](./docs/PIPELINE_DESIGN.md)**: Architecture and design decisions
- **[FUTURE_ROADMAP.md](./docs/FUTURE_ROADMAP.md)**: Planned enhancements and features

## 🔮 Future Enhancements

See [FUTURE_ROADMAP.md](./docs/FUTURE_ROADMAP.md) for planned features:

- **Phase 2**: Security scanning (Trivy, Snyk, SAST)
- **Phase 3**: Advanced testing (E2E, performance, contract)
- **Phase 4**: GitOps with ArgoCD, canary deployments
- **Phase 5**: Infrastructure validation, policy enforcement
- **Phase 6**: Multi-region, chaos engineering, DORA metrics

## 🤝 Contributing

To improve the CI/CD pipeline:

1. Review [FUTURE_ROADMAP.md](./docs/FUTURE_ROADMAP.md)
2. Create an issue for discussion
3. Implement changes in a feature branch
4. Test thoroughly
5. Submit PR with documentation updates

## 📞 Support

For issues or questions:

1. Check [USAGE_GUIDE.md](./docs/USAGE_GUIDE.md)
2. Review workflow logs in GitHub Actions
3. Open an issue with the `ci-cd` label
4. Contact the DevOps team

## 📝 License

Part of the event-driven microservices stack project.

