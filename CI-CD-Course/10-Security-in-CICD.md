# 📖 Module 10: Security in CI/CD

> Protecting your pipeline and applications

---

## 🎯 Learning Objectives

- Implement dependency scanning
- Set up code security analysis
- Scan container images
- Prevent secret leaks
- Apply security best practices

---

## 10.1 Security in CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY CHECKPOINTS                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Code → [Secret Scan] → [SAST] → Build → [Container Scan]  │
│           ↓              ↓                    ↓             │
│    Detect leaked    Find code          Find image          │
│    credentials      vulnerabilities    vulnerabilities     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 10.2 Dependency Scanning

### NPM Audit

```yaml
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run npm audit
        run: npm audit --audit-level=high
```

### Snyk

```yaml
jobs:
  snyk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

### Dependabot

Enable in `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

---

## 10.3 Static Application Security Testing (SAST)

### CodeQL (GitHub Native)

```yaml
name: CodeQL Analysis

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: javascript
      
      - name: Perform analysis
        uses: github/codeql-action/analyze@v3
```

### SonarCloud

```yaml
jobs:
  sonar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

---

## 10.4 Container Scanning

### Trivy

```yaml
jobs:
  container-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
      
      - name: Upload results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

### Grype

```yaml
- name: Scan with Grype
  uses: anchore/scan-action@v3
  with:
    image: "myapp:${{ github.sha }}"
    fail-build: true
    severity-cutoff: high
```

---

## 10.5 Secret Scanning

### Gitleaks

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

### Pre-commit Hook

`.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### GitHub Secret Scanning

Enable in repository settings:
- Settings → Code security and analysis
- Enable "Secret scanning"
- Enable "Push protection"

---

## 10.6 Security Headers

### Check Security Headers

```yaml
- name: Check security headers
  run: |
    HEADERS=$(curl -sI https://myapp.com)
    
    echo "$HEADERS" | grep -i "strict-transport-security" || \
      echo "⚠️ Missing HSTS header"
    
    echo "$HEADERS" | grep -i "x-content-type-options" || \
      echo "⚠️ Missing X-Content-Type-Options"
    
    echo "$HEADERS" | grep -i "x-frame-options" || \
      echo "⚠️ Missing X-Frame-Options"
```

---

## 10.7 Signed Commits

### Require Signed Commits

```yaml
jobs:
  verify-signatures:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Verify commit signatures
        run: |
          git log --format='%H %G?' HEAD~5..HEAD | while read hash status; do
            if [ "$status" != "G" ]; then
              echo "❌ Unsigned commit: $hash"
              exit 1
            fi
          done
          echo "✅ All commits signed"
```

---

## 10.8 Minimal Permissions

### Workflow Permissions

```yaml
permissions:
  contents: read
  pull-requests: write

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
```

### Principle of Least Privilege

| Permission | When to Use |
|------------|-------------|
| `contents: read` | Checkout code |
| `contents: write` | Push commits |
| `pull-requests: write` | Comment on PRs |
| `packages: write` | Push to registry |
| `security-events: write` | Upload SARIF |

---

## 10.9 Complete Security Pipeline

```yaml
name: Security Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'

permissions:
  contents: read
  security-events: write

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  dependency-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm audit --audit-level=high

  code-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript
      - uses: github/codeql-action/analyze@v3

  container-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t app:test .
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'app:test'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
```

---

## 10.10 Security Checklist

```
┌─────────────────────────────────────────────────────────────┐
│                   SECURITY CHECKLIST                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✓ Secret scanning enabled                                 │
│  ✓ Dependency scanning automated                           │
│  ✓ Static code analysis (SAST)                             │
│  ✓ Container image scanning                                │
│  ✓ Minimal workflow permissions                            │
│  ✓ Signed commits required                                 │
│  ✓ Branch protection enabled                               │
│  ✓ Required reviews for PRs                                │
│  ✓ Security headers verified                               │
│  ✓ Regular security audits                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Module Summary

| Type | Tool |
|------|------|
| Dependency | npm audit, Snyk, Dependabot |
| Code (SAST) | CodeQL, SonarCloud |
| Container | Trivy, Grype |
| Secrets | Gitleaks, GitHub Secret Scanning |

---

**Next:** [Module 11: Best Practices](./11-Best-Practices.md)
