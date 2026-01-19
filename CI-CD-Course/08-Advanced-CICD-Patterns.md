# 📖 Module 8: Advanced CI/CD Patterns

> Power user techniques for sophisticated pipelines

---

## 🎯 Learning Objectives

- Implement matrix builds
- Optimize with caching
- Create reusable workflows
- Handle monorepo pipelines

---

## 8.1 Matrix Builds

Test across multiple versions/platforms simultaneously.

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

### Matrix with Exclusions

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
    exclude:
      - os: windows-latest
        node: 18
```

### Matrix with Inclusions

```yaml
strategy:
  matrix:
    os: [ubuntu-latest]
    node: [20]
    include:
      - os: windows-latest
        node: 20
        experimental: true
```

---

## 8.2 Caching Dependencies

### NPM Cache

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

### Custom Cache

```yaml
- name: Cache node modules
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

### Python Cache

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'
```

### Cache Strategies

| Strategy | Key Pattern |
|----------|-------------|
| Exact match | `${{ hashFiles('lock-file') }}` |
| OS-specific | `${{ runner.os }}-...` |
| Branch-specific | `${{ github.ref }}-...` |

---

## 8.3 Conditional Jobs

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to staging"

  deploy-production:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to production"
```

### Common Conditions

```yaml
# On main branch
if: github.ref == 'refs/heads/main'

# On push (not PR)
if: github.event_name == 'push'

# Previous job succeeded
if: success()

# Previous job failed
if: failure()

# Always run
if: always()

# Contains string
if: contains(github.event.head_commit.message, '[skip ci]')
```

---

## 8.4 Reusable Workflows

### Creating Reusable Workflow

`.github/workflows/reusable-deploy.yml`:

```yaml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      url:
        required: true
        type: string
    secrets:
      DEPLOY_TOKEN:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: 
      name: ${{ inputs.environment }}
      url: ${{ inputs.url }}
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: ./deploy.sh
        env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

### Using Reusable Workflow

```yaml
name: Production Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
      url: https://myapp.com
    secrets:
      DEPLOY_TOKEN: ${{ secrets.PROD_DEPLOY_TOKEN }}
```

---

## 8.5 Job Outputs

### Passing Data Between Jobs

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.version.outputs.version }}
    steps:
      - id: version
        run: echo "version=$(cat package.json | jq -r .version)" >> $GITHUB_OUTPUT

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying version ${{ needs.build.outputs.version }}"
```

---

## 8.6 Monorepo Strategies

### Path Filters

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
      - run: npm run build:frontend

  build-backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: npm run build:backend
```

---

## 8.7 Parallel and Sequential Patterns

### Fan-Out Pattern

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  unit-test:
    runs-on: ubuntu-latest
    steps: [...]

  integration-test:
    runs-on: ubuntu-latest
    steps: [...]
```

### Fan-In Pattern

```yaml
jobs:
  test-1:
    runs-on: ubuntu-latest
  test-2:
    runs-on: ubuntu-latest
  test-3:
    runs-on: ubuntu-latest

  deploy:
    needs: [test-1, test-2, test-3]
    runs-on: ubuntu-latest
```

### Diamond Pattern

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

  test-unit:
    needs: build
    runs-on: ubuntu-latest

  test-e2e:
    needs: build
    runs-on: ubuntu-latest

  deploy:
    needs: [test-unit, test-e2e]
    runs-on: ubuntu-latest
```

---

## 8.8 Composite Actions

Create reusable action in `.github/actions/setup-project/action.yml`:

```yaml
name: 'Setup Project'
description: 'Setup Node and install dependencies'

runs:
  using: 'composite'
  steps:
    - uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'npm'
    
    - run: npm ci
      shell: bash
```

### Using Composite Action

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-project
      - run: npm run build
```

---

## 8.9 Workflow Dispatch with Inputs

```yaml
name: Manual Deploy

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      version:
        description: 'Version to deploy'
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Deploying ${{ inputs.version }}"
          echo "To ${{ inputs.environment }}"
```

---

## 8.10 Concurrency Control

### Prevent Duplicate Runs

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### Queue Deployments

```yaml
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false
```

---

## 📝 Module Summary

| Pattern | Use Case |
|---------|----------|
| Matrix | Test multiple versions |
| Caching | Speed up builds |
| Reusable workflows | Share across repos |
| Path filters | Monorepo efficiency |
| Concurrency | Prevent race conditions |

---

**Next:** [Module 9: Monitoring and Notifications](./09-Monitoring-and-Notifications.md)
