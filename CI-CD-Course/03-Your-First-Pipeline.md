# 📖 Module 3: Your First CI/CD Pipeline

> Building your first automated pipeline with GitHub Actions

---

## 🎯 Learning Objectives

- Understand GitHub Actions concepts
- Create your first CI workflow
- Configure triggers, jobs, and steps
- Add status badges to your repository

---

## 3.1 Choosing a CI/CD Tool

| Tool | Best For | Pricing |
|------|----------|---------|
| **GitHub Actions** | GitHub users, beginners | Free tier |
| **GitLab CI** | GitLab users | Free tier |
| **Jenkins** | Self-hosted, customization | Free (OSS) |
| **CircleCI** | Speed, parallelization | Free tier |
| **Azure DevOps** | Microsoft ecosystem | Free tier |

We'll use **GitHub Actions** for this course.

---

## 3.2 GitHub Actions Key Concepts

```yaml
Workflow     → An automated process (.github/workflows/*.yml)
Job          → A set of steps running on same runner
Step         → Individual task (command or action)
Action       → Reusable unit of code
Runner       → Server that runs the workflow
```

### File Structure

```
your-repository/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── src/
└── package.json
```

---

## 3.3 Your First Workflow

Create `.github/workflows/ci.yml`:

```yaml
# Name of the workflow
name: CI Pipeline

# When to run
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

# Jobs to run
jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      # Checkout code
      - name: Checkout code
        uses: actions/checkout@v4

      # Set up Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      # Install dependencies
      - name: Install dependencies
        run: npm ci

      # Run linting
      - name: Run linter
        run: npm run lint

      # Run tests
      - name: Run tests
        run: npm test

      # Build
      - name: Build
        run: npm run build
```

---

## 3.4 Workflow Triggers

### Common Triggers

```yaml
on:
  # On push to specific branches
  push:
    branches: [ main, develop ]
  
  # On pull requests
  pull_request:
    branches: [ main ]
  
  # On schedule (cron)
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight
  
  # Manual trigger
  workflow_dispatch:
  
  # On release
  release:
    types: [published]
```

### Path Filters

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'package.json'
    paths-ignore:
      - '**.md'
      - 'docs/**'
```

---

## 3.5 Understanding Jobs

### Single Job

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

### Multiple Jobs (Parallel)

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
```

### Sequential Jobs

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build

  deploy:
    needs: build  # Runs after build
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

---

## 3.6 Runners

```yaml
# Linux (most common)
runs-on: ubuntu-latest

# Windows
runs-on: windows-latest

# macOS
runs-on: macos-latest
```

---

## 3.7 Steps and Actions

### Running Commands

```yaml
steps:
  - name: Single command
    run: npm install

  - name: Multiple commands
    run: |
      echo "First command"
      echo "Second command"
      npm test
```

### Using Actions

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v4

  - name: Setup Node
    uses: actions/setup-node@v4
    with:
      node-version: '20'
```

---

## 3.8 Environment Variables

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      NODE_ENV: production
    
    steps:
      - name: Print env
        run: echo $NODE_ENV
      
      - name: Step-level env
        run: echo $MY_VAR
        env:
          MY_VAR: hello
```

---

## 3.9 Complete Example

```yaml
name: Node.js CI/CD

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

env:
  NODE_VERSION: '20'

jobs:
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

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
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
```

---

## 3.10 Status Badges

Add to your README:

```markdown
![CI](https://github.com/USERNAME/REPO/actions/workflows/ci.yml/badge.svg)
```

---

## 📝 Module Summary

- GitHub Actions lives in `.github/workflows/`
- Workflows contain jobs, jobs contain steps
- Use `on:` to define triggers
- Use `runs-on:` to specify runner OS
- Use `needs:` for sequential jobs

---

**Next:** [Module 4: Testing in CI/CD](./04-Testing-in-CICD.md)
