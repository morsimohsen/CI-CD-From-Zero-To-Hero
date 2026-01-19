# 🚀 CI/CD Mastery: From Zero to Hero

> A Comprehensive Beginner's Guide to Continuous Integration and Continuous Deployment

---

## 📚 Course Overview

Welcome to the ultimate CI/CD course for beginners! This course will take you from having zero knowledge about CI/CD to becoming confident in implementing professional-grade pipelines.

### What You'll Learn
- ✅ Core concepts of CI/CD
- ✅ Version control with Git
- ✅ Building your first pipeline
- ✅ Testing automation
- ✅ Deployment strategies
- ✅ Popular CI/CD tools (GitHub Actions, GitLab CI, Jenkins)
- ✅ Best practices and real-world scenarios

### Prerequisites
- Basic programming knowledge (any language)
- Familiarity with command line
- A GitHub account (free)

### Course Duration
**Estimated Time:** 8-10 hours of learning + practice

---

# 📖 Module 1: Introduction to CI/CD

## 1.1 What is CI/CD?

**CI/CD** stands for **Continuous Integration** and **Continuous Delivery/Deployment**. It's a set of practices that enable development teams to deliver code changes more frequently and reliably.

### The Traditional Problem

Before CI/CD, software development looked like this:

```
Developer A works on Feature X for 2 weeks
                    ↓
Developer B works on Feature Y for 3 weeks
                    ↓
Both try to merge their code → 💥 CONFLICTS!
                    ↓
Days of painful integration
                    ↓
Manual testing (error-prone)
                    ↓
Manual deployment (scary!)
```

### The CI/CD Solution

With CI/CD, the process becomes:

```
Developer A makes small change → Commits → Auto-tests → Auto-deploys ✅
Developer B makes small change → Commits → Auto-tests → Auto-deploys ✅
Changes merge smoothly, issues caught early!
```

## 1.2 Breaking Down CI/CD

### Continuous Integration (CI)

> **Definition:** The practice of frequently merging code changes into a shared repository, with each change automatically verified by builds and tests.

**Key Principles:**
1. **Frequent commits** - Multiple times per day
2. **Automated builds** - Code compiles automatically
3. **Automated tests** - Tests run on every commit
4. **Fast feedback** - Know within minutes if something broke

### Continuous Delivery (CD)

> **Definition:** The practice of keeping code in a deployable state at all times, with automated preparation for release.

**Key Principles:**
1. Every change is **potentially releasable**
2. Deployment requires **manual approval**
3. Automated staging environments

### Continuous Deployment (CD)

> **Definition:** Taking Continuous Delivery one step further - every change that passes all tests is automatically deployed to production.

**Key Principles:**
1. **Fully automated** pipeline
2. No human intervention for deployment
3. Requires robust testing and monitoring

## 1.3 Benefits of CI/CD

| Benefit | Description |
|---------|-------------|
| 🐛 **Fewer Bugs** | Issues caught early through automated testing |
| ⚡ **Faster Releases** | Deploy features in hours, not months |
| 😊 **Happier Developers** | Less time on integration, more on coding |
| 👥 **Better Collaboration** | Small, frequent changes = fewer conflicts |
| 📊 **Reliable Deployments** | Automated = consistent and repeatable |
| 💰 **Cost Savings** | Less manual work, fewer production issues |

## 1.4 CI/CD Pipeline Stages

A typical CI/CD pipeline has these stages:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CI/CD PIPELINE                              │
├──────────┬──────────┬──────────┬──────────┬──────────┬─────────────┤
│  SOURCE  │  BUILD   │   TEST   │  STAGE   │ APPROVE  │   DEPLOY    │
│          │          │          │          │          │             │
│ Git Push │ Compile  │ Unit     │ Deploy   │ Manual   │ Production  │
│ Trigger  │ Package  │ Integr.  │ Preview  │ Review   │ Release     │
│          │ Deps     │ E2E      │          │          │             │
└──────────┴──────────┴──────────┴──────────┴──────────┴─────────────┘
```

---

# 📖 Module 2: Version Control Fundamentals

## 2.1 Why Version Control Matters

Version control is the **foundation** of CI/CD. Without it, you can't:
- Track changes
- Collaborate effectively
- Trigger automated pipelines
- Roll back when things go wrong

## 2.2 Git Basics Review

### Essential Git Commands

```bash
# Initialize a repository
git init

# Clone an existing repository
git clone https://github.com/username/repo.git

# Check status
git status

# Add files to staging
git add .                    # Add all files
git add filename.js          # Add specific file

# Commit changes
git commit -m "Add login feature"

# Push to remote
git push origin main

# Pull latest changes
git pull origin main

# Create a new branch
git checkout -b feature/new-login

# Switch branches
git checkout main

# Merge branches
git merge feature/new-login
```

## 2.3 Branching Strategies

### Git Flow

```
main ──────●──────────────────●──────────────────●────→
            \                /                  /
develop ─────●──●──●──●──●──●──●──●──●──●──●──●────→
                  \      /        \      /
feature ───────────●──●─┘          ●──●─┘
```

**Branches:**
- `main` - Production-ready code
- `develop` - Integration branch
- `feature/*` - New features
- `hotfix/*` - Emergency production fixes
- `release/*` - Preparing releases

### GitHub Flow (Simpler)

```
main ──────●────────●────────●────────●────────●────→
            \      /          \      /          \
feature ─────●──●─┘            ●──●─┘            ●──→
```

**Branches:**
- `main` - Always deployable
- `feature/*` - All work happens here

### Trunk-Based Development

```
main ──●──●──●──●──●──●──●──●──●──●──●──●──→
       ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑
      (Short-lived feature branches merged quickly)
```

**Best for:**
- Experienced teams
- Strong test coverage
- Continuous deployment

## 2.4 Writing Good Commit Messages

### The Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

### Types

| Type | Usage |
|------|-------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Formatting (no code change) |
| `refactor` | Code restructuring |
| `test` | Adding tests |
| `chore` | Maintenance tasks |

### Examples

```bash
# Good ✅
git commit -m "feat(auth): add password reset functionality"
git commit -m "fix(cart): resolve quantity update bug"
git commit -m "docs: update API documentation"

# Bad ❌
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "asdfasdf"
```

---

# 📖 Module 3: Your First CI/CD Pipeline

## 3.1 Choosing a CI/CD Tool

### Popular Options

| Tool | Best For | Pricing |
|------|----------|---------|
| **GitHub Actions** | GitHub users, beginners | Free tier available |
| **GitLab CI** | GitLab users, full DevOps | Free tier available |
| **Jenkins** | Self-hosted, customization | Free (open source) |
| **CircleCI** | Speed, parallelization | Free tier available |
| **Azure DevOps** | Microsoft ecosystem | Free tier available |
| **Travis CI** | Open source projects | Free for open source |

### For This Course

We'll focus on **GitHub Actions** because:
- ✅ Free for public repositories
- ✅ Easy to get started
- ✅ Excellent documentation
- ✅ Growing ecosystem

## 3.2 GitHub Actions Basics

### Key Concepts

```yaml
# Workflow - an automated process (lives in .github/workflows/)
# Job - a set of steps that run on the same runner
# Step - individual task (run command, use action)
# Action - reusable unit of code
# Runner - server that runs the workflow
```

### File Structure

```
your-repository/
├── .github/
│   └── workflows/
│       ├── ci.yml           # Your CI workflow
│       ├── deploy.yml       # Your deployment workflow
│       └── test.yml         # Your test workflow
├── src/
│   └── ...
└── package.json
```

## 3.3 Your First Workflow

### Simple Node.js CI Pipeline

Create `.github/workflows/ci.yml`:

```yaml
# Name of the workflow
name: CI Pipeline

# When to run this workflow
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

# Jobs to run
jobs:
  build-and-test:
    # What OS to run on
    runs-on: ubuntu-latest

    # Steps in this job
    steps:
      # Step 1: Check out the code
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2: Set up Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      # Step 3: Install dependencies
      - name: Install dependencies
        run: npm ci

      # Step 4: Run linting
      - name: Run linter
        run: npm run lint

      # Step 5: Run tests
      - name: Run tests
        run: npm test

      # Step 6: Build the project
      - name: Build
        run: npm run build
```

### Understanding Each Part

#### Triggers (`on:`)

```yaml
on:
  # Run on push to these branches
  push:
    branches: [ main, develop ]
  
  # Run on pull requests targeting these branches
  pull_request:
    branches: [ main ]
  
  # Run on a schedule (cron syntax)
  schedule:
    - cron: '0 0 * * *'  # Every day at midnight
  
  # Allow manual trigger
  workflow_dispatch:
```

#### Runners (`runs-on:`)

```yaml
runs-on: ubuntu-latest    # Linux (most common)
runs-on: windows-latest   # Windows
runs-on: macos-latest     # macOS
```

#### Steps

```yaml
steps:
  # Using a pre-built action
  - name: Checkout
    uses: actions/checkout@v4
  
  # Running a shell command
  - name: Install
    run: npm install
  
  # Multiple commands
  - name: Multiple commands
    run: |
      echo "First command"
      echo "Second command"
      npm test
```

## 3.4 Adding Status Badges

Show your pipeline status in your README:

```markdown
![CI Status](https://github.com/USERNAME/REPO/actions/workflows/ci.yml/badge.svg)
```

Result: A badge that shows ✅ Passing or ❌ Failing

---

# 📖 Module 4: Testing in CI/CD

## 4.1 The Testing Pyramid

```
                    /\
                   /  \
                  / E2E\        ← Few, slow, expensive
                 /──────\
                /        \
               / Integra- \     ← Some, medium speed
              /   tion     \
             /──────────────\
            /                \
           /    Unit Tests    \  ← Many, fast, cheap
          /────────────────────\
```

## 4.2 Types of Tests

### Unit Tests

Test individual functions or components in isolation.

```javascript
// calculator.js
function add(a, b) {
  return a + b;
}

// calculator.test.js
describe('Calculator', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });

  test('adds negative numbers', () => {
    expect(add(-1, -1)).toBe(-2);
  });
});
```

### Integration Tests

Test how multiple units work together.

```javascript
// userService.test.js
describe('User Service', () => {
  test('creates user and sends welcome email', async () => {
    const user = await userService.create({
      email: 'test@example.com',
      name: 'Test User'
    });
    
    expect(user.id).toBeDefined();
    expect(emailService.sent).toContainEqual({
      to: 'test@example.com',
      subject: 'Welcome!'
    });
  });
});
```

### End-to-End (E2E) Tests

Test the entire application from user perspective.

```javascript
// login.e2e.test.js (using Playwright)
test('user can log in', async ({ page }) => {
  await page.goto('https://myapp.com/login');
  
  await page.fill('[name="email"]', 'user@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('h1')).toHaveText('Welcome back!');
});
```

## 4.3 Test Pipeline Configuration

### Complete Testing Workflow

```yaml
name: Test Suite

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:unit
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests  # Only run if unit tests pass
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgresql://postgres:testpass@localhost:5432/test

  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests  # Only run if integration tests pass
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 4.4 Code Coverage

### What is Code Coverage?

Code coverage measures how much of your code is tested.

**Coverage Types:**
- **Line coverage** - % of lines executed
- **Branch coverage** - % of if/else branches tested
- **Function coverage** - % of functions called

### Setting Coverage Thresholds

```yaml
# In your test workflow
- name: Run tests with coverage
  run: npm run test -- --coverage

- name: Check coverage threshold
  run: |
    COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "Coverage is below 80%!"
      exit 1
    fi
```

### Jest Configuration

```javascript
// jest.config.js
module.exports = {
  collectCoverage: true,
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

---

# 📖 Module 5: Building and Artifacts

## 5.1 Build Process

### What Happens During a Build?

```
Source Code
     ↓
┌─────────────────────┐
│  Compile/Transpile  │  (TypeScript → JavaScript)
└─────────────────────┘
     ↓
┌─────────────────────┐
│  Bundle/Package     │  (Combine files, tree-shake)
└─────────────────────┘
     ↓
┌─────────────────────┐
│  Optimize           │  (Minify, compress)
└─────────────────────┘
     ↓
Build Artifacts (ready to deploy)
```

## 5.2 Build Artifacts

Artifacts are the output of your build process:

| Project Type | Artifacts |
|--------------|-----------|
| Web App | HTML, CSS, JS bundles |
| Node.js API | node_modules + source |
| Docker | Container image |
| Mobile App | APK, IPA files |
| Library | NPM package, JAR file |

### Saving Artifacts in GitHub Actions

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build project
        run: npm run build
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
          retention-days: 30

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v4
        with:
          name: production-build
          path: dist/
      
      - name: Deploy to server
        run: ./deploy.sh
```

## 5.3 Docker in CI/CD

### Why Docker?

- 📦 **Consistent environments** - Same container everywhere
- 🚀 **Fast deployments** - Just pull and run
- 📐 **Isolation** - Dependencies don't conflict

### Building Docker Images in CI

```yaml
name: Build and Push Docker

on:
  push:
    branches: [main]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            myapp:latest
            myapp:${{ github.sha }}
```

### Sample Dockerfile

```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

---

# 📖 Module 6: Deployment Strategies

## 6.1 Overview of Deployment Strategies

### 1. Big Bang Deployment

```
Old Version ──────────●────────── OFF
                      │
New Version ──────────●────────── ON
```

**Pros:** Simple
**Cons:** Risky, downtime possible

### 2. Rolling Deployment

```
Servers:    [Old] [Old] [Old] [Old]
                   ↓
            [NEW] [Old] [Old] [Old]
                   ↓
            [NEW] [NEW] [Old] [Old]
                   ↓
            [NEW] [NEW] [NEW] [Old]
                   ↓
            [NEW] [NEW] [NEW] [NEW]
```

**Pros:** Zero downtime, gradual
**Cons:** Temporary version mismatch

### 3. Blue-Green Deployment

```
LIVE ──→ [Blue Environment - v1.0]
         
         [Green Environment - v2.0] ←── Staging

After testing:

         [Blue Environment - v1.0] ←── Standby

LIVE ──→ [Green Environment - v2.0]
```

**Pros:** Instant rollback, safe
**Cons:** Double infrastructure cost

### 4. Canary Deployment

```
Traffic: 100% ──→ [Version 1.0]

Traffic:  90% ──→ [Version 1.0]
          10% ──→ [Version 2.0] Canary

Traffic:  50% ──→ [Version 1.0]
          50% ──→ [Version 2.0]

Traffic: 100% ──→ [Version 2.0]
```

**Pros:** Test with real users, low risk
**Cons:** Complex to implement

### 5. Feature Flags

```javascript
if (featureFlags.isEnabled('newCheckout')) {
  renderNewCheckout();
} else {
  renderOldCheckout();
}
```

**Pros:** Deploy != Release, target users
**Cons:** Code complexity, technical debt

## 6.2 Deployment to Common Platforms

### Deploy to Vercel

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

### Deploy to AWS S3 + CloudFront

```yaml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build
        run: npm run build
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Sync to S3
        run: aws s3 sync dist/ s3://my-bucket --delete
      
      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} \
            --paths "/*"
```

### Deploy Docker to Container Service

```yaml
name: Deploy to ECS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
      
      - name: Build and push image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/my-app:$IMAGE_TAG .
          docker push $ECR_REGISTRY/my-app:$IMAGE_TAG
      
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster my-cluster \
            --service my-service \
            --force-new-deployment
```

---

# 📖 Module 7: Secrets and Environment Variables

## 7.1 Never Commit Secrets!

### What NOT to do ❌

```javascript
// ❌ NEVER DO THIS
const API_KEY = "sk-1234567890abcdef";
const DATABASE_URL = "postgres://admin:password123@db.example.com";
```

### What TO do ✅

```javascript
// ✅ Use environment variables
const API_KEY = process.env.API_KEY;
const DATABASE_URL = process.env.DATABASE_URL;
```

## 7.2 Managing Secrets in GitHub Actions

### Adding Secrets

1. Go to repository Settings
2. Click "Secrets and variables" → "Actions"
3. Click "New repository secret"
4. Add name and value

### Using Secrets in Workflows

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        env:
          API_KEY: ${{ secrets.API_KEY }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
        run: npm run deploy
```

### Secret Naming Conventions

```yaml
# Environment-specific secrets
secrets.PROD_DATABASE_URL
secrets.STAGING_DATABASE_URL

# Service-specific secrets
secrets.AWS_ACCESS_KEY_ID
secrets.STRIPE_SECRET_KEY
secrets.SENDGRID_API_KEY
```

## 7.3 Environment Files

### Local Development

Create `.env` file (add to `.gitignore`!):

```env
# .env (NOT committed)
DATABASE_URL=postgres://localhost:5432/mydb
API_KEY=dev-key-12345
NODE_ENV=development
```

### Environment Template

Create `.env.example` (committed):

```env
# .env.example (committed to repo)
DATABASE_URL=postgresql://user:password@host:5432/database
API_KEY=your-api-key-here
NODE_ENV=development
```

## 7.4 GitHub Environments

### Setting Up Environments

Environments let you manage deployment-specific secrets and rules.

```yaml
jobs:
  deploy-staging:
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to staging"
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}  # staging DB

  deploy-production:
    environment: production
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to production"
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}  # production DB
```

### Environment Protection Rules

- ✅ Required reviewers
- ✅ Wait timer
- ✅ Deployment branches
- ✅ Secret scoping

---

# 📖 Module 8: Advanced CI/CD Patterns

## 8.1 Matrix Builds

Test across multiple versions/platforms simultaneously:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
```

This creates **9 parallel jobs** (3 OS × 3 Node versions)!

## 8.2 Caching Dependencies

Speed up builds by caching:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Cache node modules
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      
      - run: npm ci
      - run: npm test
```

## 8.3 Conditional Jobs

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy-staging:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to staging"

  deploy-production:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to production"
```

## 8.4 Reusable Workflows

### Creating a Reusable Workflow

```yaml
# .github/workflows/reusable-deploy.yml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
    secrets:
      DEPLOY_TOKEN:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: ./deploy.sh
        env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

### Using a Reusable Workflow

```yaml
# .github/workflows/production.yml
name: Production Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
    secrets:
      DEPLOY_TOKEN: ${{ secrets.PROD_DEPLOY_TOKEN }}
```

## 8.5 Monorepo Strategies

### Path Filters

Only run jobs when specific files change:

```yaml
on:
  push:
    paths:
      - 'packages/frontend/**'
      - 'package.json'

jobs:
  build-frontend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building frontend only"
```

### Detecting Changes

```yaml
jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      frontend: ${{ steps.filter.outputs.frontend }}
      backend: ${{ steps.filter.outputs.backend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            frontend:
              - 'packages/frontend/**'
            backend:
              - 'packages/backend/**'

  build-frontend:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building frontend"

  build-backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building backend"
```

---

# 📖 Module 9: Monitoring and Notifications

## 9.1 Pipeline Notifications

### Slack Notifications

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build
        run: npm run build
      
      - name: Notify Slack on Success
        if: success()
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "✅ Build succeeded for ${{ github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
      
      - name: Notify Slack on Failure
        if: failure()
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "❌ Build failed for ${{ github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Email Notifications

```yaml
- name: Send email on failure
  if: failure()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 587
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: "CI Failed: ${{ github.repository }}"
    body: "Build ${{ github.run_id }} failed. Check details at ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    to: team@example.com
```

## 9.2 Deployment Tracking

### GitHub Deployments API

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Create deployment
        id: deployment
        uses: actions/github-script@v7
        with:
          script: |
            const deployment = await github.rest.repos.createDeployment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: context.sha,
              environment: 'production',
              auto_merge: false,
              required_contexts: []
            });
            return deployment.data.id;

      - name: Deploy
        run: ./deploy.sh

      - name: Update deployment status
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.repos.createDeploymentStatus({
              owner: context.repo.owner,
              repo: context.repo.repo,
              deployment_id: ${{ steps.deployment.outputs.result }},
              state: 'success',
              environment_url: 'https://myapp.com'
            });
```

## 9.3 Monitoring Dashboards

### Key Metrics to Track

| Metric | Description | Target |
|--------|-------------|--------|
| **Lead Time** | Time from commit to production | < 1 hour |
| **Deployment Frequency** | How often you deploy | Multiple/day |
| **MTTR** | Mean time to recovery | < 1 hour |
| **Change Failure Rate** | % of deployments causing issues | < 15% |

These are the **DORA metrics** (DevOps Research and Assessment).

---

# 📖 Module 10: Security in CI/CD

## 10.1 Security Scanning

### Dependency Scanning

```yaml
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run npm audit
        run: npm audit --audit-level=high
      
      - name: Snyk vulnerability scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### Code Scanning (SAST)

```yaml
jobs:
  codeql:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: javascript
      
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

### Container Scanning

```yaml
jobs:
  scan-container:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

## 10.2 Secret Scanning

### Preventing Secret Commits

Use pre-commit hooks:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### Scanning in CI

```yaml
jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## 10.3 Signed Commits and Artifacts

### Requiring Signed Commits

```yaml
jobs:
  verify-signature:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Verify commit signatures
        run: |
          for commit in $(git rev-list HEAD~5..HEAD); do
            if ! git verify-commit $commit 2>/dev/null; then
              echo "Unsigned commit: $commit"
              exit 1
            fi
          done
```

### Signing Artifacts

```yaml
jobs:
  build-signed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      
      - name: Sign artifacts
        uses: sigstore/cosign-installer@v3.1.1
      
      - name: Sign with Cosign
        run: cosign sign-blob --yes dist/bundle.js
```

---

# 📖 Module 11: CI/CD Best Practices

## 11.1 Pipeline Best Practices

### ✅ DO

| Practice | Reason |
|----------|--------|
| Keep pipelines fast (< 10 min) | Fast feedback = productive developers |
| Fail fast | Put quick checks first |
| Use caching | Don't re-download dependencies |
| Parallelize where possible | Independent jobs should run simultaneously |
| Make builds deterministic | Same input = same output |
| Keep configuration in code | Version control your pipelines |

### ❌ DON'T

| Anti-pattern | Problem |
|--------------|---------|
| Skip tests to deploy faster | Technical debt, bugs in production |
| Manual deployment steps | Human error, inconsistency |
| Long-running pipelines | Slow feedback, context switching |
| Flaky tests | Erode trust in pipeline |
| Secrets in code | Security vulnerability |

## 11.2 Testing Best Practices

```
┌─────────────────────────────────────────────────┐
│              Testing Best Practices             │
├─────────────────────────────────────────────────┤
│ • Write tests BEFORE fixing bugs               │
│ • Keep tests independent                        │
│ • Use meaningful test names                     │
│ • Don't test implementation, test behavior     │
│ • Mock external dependencies                    │
│ • Maintain test coverage above 80%             │
│ • Fix flaky tests immediately                  │
└─────────────────────────────────────────────────┘
```

## 11.3 Deployment Best Practices

```
1. 🏷️  Tag releases with semantic versioning
2. 📝  Maintain a CHANGELOG
3. 🔄  Always have a rollback plan
4. 📊  Monitor after every deployment
5. 🚦  Use feature flags for risky changes
6. ⏰  Avoid Friday deployments
7. 📢  Communicate deployments to the team
```

## 11.4 Sample Production-Ready Workflow

```yaml
name: Production CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  # Stage 1: Quick Checks
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check

  # Stage 2: Unit Tests (parallel with lint)
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v3

  # Stage 3: Security Scan
  security:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4
      - run: npm audit --audit-level=high

  # Stage 4: Build
  build:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/

  # Stage 5: Deploy to Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: [security, build]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: build
          path: dist/
      - name: Deploy to Staging
        run: echo "Deploying to staging..."

  # Stage 6: E2E Tests on Staging
  e2e:
    runs-on: ubuntu-latest
    needs: deploy-staging
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
        env:
          BASE_URL: https://staging.example.com

  # Stage 7: Deploy to Production
  deploy-production:
    runs-on: ubuntu-latest
    needs: e2e
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: build
          path: dist/
      - name: Deploy to Production
        run: echo "Deploying to production..."
      - name: Notify team
        run: echo "Deployment complete!"
```

---

# 📖 Module 12: Hands-On Projects

## Project 1: Simple Web App Pipeline

### Goal
Create a complete CI/CD pipeline for a simple web application.

### Requirements
- Node.js web application
- Unit tests with Jest
- Deploy to GitHub Pages

### Step-by-Step

1. **Create the project structure:**

```
my-web-app/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── src/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── tests/
│   └── app.test.js
├── package.json
└── README.md
```

2. **Create the workflow (`.github/workflows/ci-cd.yml`):**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test

  deploy:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: 'src/'
      - id: deployment
        uses: actions/deploy-pages@v4
```

---

## Project 2: API with Database Integration Tests

### Goal
Build a CI pipeline for an API with database integration tests.

### The Workflow

```yaml
name: API CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: testdb
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - run: npm ci
      
      - name: Run migrations
        run: npm run db:migrate
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb
      
      - name: Run tests
        run: npm test
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb
```

---

## Project 3: Docker Multi-Stage Build & Deploy

### Goal
Create a Docker-based CI/CD pipeline with multi-stage builds.

### Dockerfile

```dockerfile
# Stage 1: Install dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Stage 3: Production
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

COPY --from=builder /app/dist ./dist
COPY --from=deps /app/node_modules ./node_modules

USER nextjs
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Workflow

```yaml
name: Docker CI/CD

on:
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha
            type=raw,value=latest
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

---

# 📖 Appendix

## A. Glossary

| Term | Definition |
|------|------------|
| **Artifact** | Output of a build process (binaries, packages, etc.) |
| **Blue-Green** | Deployment strategy using two identical environments |
| **Canary** | Deployment strategy releasing to a small user subset first |
| **CI** | Continuous Integration - frequent code merging with automated testing |
| **CD** | Continuous Delivery/Deployment - automated release process |
| **Container** | Lightweight, isolated runtime environment |
| **DORA** | DevOps Research and Assessment - key performance metrics |
| **E2E** | End-to-End testing - testing complete user flows |
| **Feature Flag** | Toggle to enable/disable features without deployment |
| **GitOps** | Using Git as single source of truth for infrastructure |
| **Pipeline** | Automated sequence of stages for building/testing/deploying |
| **Rollback** | Reverting to a previous version |
| **Runner** | Machine that executes pipeline jobs |
| **SAST** | Static Application Security Testing |
| **Workflow** | Automated process defined in CI/CD configuration |

## B. Quick Reference Commands

### GitHub CLI

```bash
# Trigger workflow manually
gh workflow run ci.yml

# View workflow runs
gh run list

# View specific run
gh run view <run-id>

# Download artifacts
gh run download <run-id>

# Watch run in real-time
gh run watch <run-id>
```

### Docker Commands

```bash
# Build image
docker build -t myapp:latest .

# Run container
docker run -p 3000:3000 myapp:latest

# Push to registry
docker push myapp:latest

# View logs
docker logs <container-id>
```

## C. Useful Resources

### Official Documentation
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [GitLab CI Docs](https://docs.gitlab.com/ee/ci/)
- [Jenkins Docs](https://www.jenkins.io/doc/)

### Learning Platforms
- GitHub Skills (free interactive courses)
- Docker Getting Started Guide
- AWS CodePipeline Tutorials

### Community
- DevOps Stack Exchange
- r/devops subreddit
- CNCF Slack channels

---

## 🎓 Congratulations!

You've completed the **CI/CD: Zero to Hero** course!

### What You've Learned:
- ✅ Core CI/CD concepts and terminology
- ✅ Git workflows and branching strategies
- ✅ Building pipelines with GitHub Actions
- ✅ Automated testing strategies
- ✅ Deployment strategies and patterns
- ✅ Security scanning and secrets management
- ✅ Advanced patterns and best practices

### Next Steps:
1. 🔨 Build a CI/CD pipeline for your own project
2. 📚 Explore other CI/CD tools (GitLab CI, Jenkins)
3. 🐳 Master Docker and containerization
4. ☁️ Learn cloud deployment (AWS, GCP, Azure)
5. 📊 Study observability and monitoring

---

> *"The best way to learn CI/CD is to implement it. Start small, iterate, and improve!"*

**Happy Deploying! 🚀**
