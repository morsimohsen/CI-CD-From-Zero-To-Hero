# 📖 Module 7: Secrets and Environment Variables

> Secure management of sensitive configuration

---

## 🎯 Learning Objectives

- Understand why secret management matters
- Use GitHub Actions secrets properly
- Configure environment variables
- Set up GitHub Environments

---

## 7.1 Never Commit Secrets!

### ❌ NEVER Do This

```javascript
const API_KEY = "sk-1234567890abcdef";
const DATABASE_URL = "postgres://admin:password123@db.example.com";
```

### ✅ Always Use Environment Variables

```javascript
const API_KEY = process.env.API_KEY;
const DATABASE_URL = process.env.DATABASE_URL;
```

### What Are Secrets?

| Secret Type | Examples |
|-------------|----------|
| API Keys | Stripe, SendGrid, AWS |
| Passwords | Database, admin accounts |
| Tokens | GitHub, OAuth, JWT signing |
| Certificates | SSL, signing keys |

---

## 7.2 GitHub Actions Secrets

### Adding Secrets

1. Go to repository **Settings**
2. Click **Secrets and variables** → **Actions**
3. Click **New repository secret**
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

### Secret Masking

Secrets are automatically masked in logs:

```
Running deploy...
Using API_KEY: ***
Connecting to: ***
```

---

## 7.3 Secret Naming Conventions

```yaml
# Environment-specific
PROD_DATABASE_URL
STAGING_DATABASE_URL
DEV_DATABASE_URL

# Service-specific
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
STRIPE_SECRET_KEY
SENDGRID_API_KEY

# Token types
GITHUB_TOKEN
NPM_TOKEN
DOCKER_PASSWORD
```

---

## 7.4 Environment Variables

### In Workflow

```yaml
# Workflow level
env:
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest
    # Job level
    env:
      CI: true
    
    steps:
      - name: Build
        # Step level
        env:
          API_URL: https://api.example.com
        run: npm run build
```

### Accessing Variables

```yaml
steps:
  - name: Print environment
    run: |
      echo "Node env: $NODE_ENV"
      echo "API URL: ${{ env.API_URL }}"
```

---

## 7.5 Environment Files

### Local Development (.env)

```env
# .env (NOT committed to git!)
DATABASE_URL=postgres://localhost:5432/mydb
API_KEY=dev-key-12345
NODE_ENV=development
```

### Template File (.env.example)

```env
# .env.example (committed to repo)
DATABASE_URL=postgresql://user:password@host:5432/database
API_KEY=your-api-key-here
NODE_ENV=development
```

### .gitignore

```gitignore
# Environment files
.env
.env.local
.env.*.local

# But keep the template
!.env.example
```

---

## 7.6 GitHub Environments

### Setting Up Environments

1. Go to repository **Settings**
2. Click **Environments**
3. Click **New environment**
4. Add environment-specific secrets

### Using Environments

```yaml
jobs:
  deploy-staging:
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        env:
          # Uses staging secret
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
        run: ./deploy.sh

  deploy-production:
    environment: production
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        env:
          # Uses production secret
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
        run: ./deploy.sh
```

---

## 7.7 Environment Protection Rules

### Available Rules

| Rule | Description |
|------|-------------|
| Required reviewers | Approval needed before deploy |
| Wait timer | Delay before deployment |
| Deployment branches | Restrict which branches can deploy |

### Configuration

```yaml
jobs:
  deploy:
    environment:
      name: production
      url: https://myapp.com
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

---

## 7.8 Secret Rotation

### Best Practices

1. **Rotate regularly** - Every 90 days minimum
2. **Use temporary credentials** - When possible
3. **Audit access** - Review who has access
4. **Monitor usage** - Alert on unusual activity

### Rotation Workflow

```yaml
name: Rotate Secrets

on:
  schedule:
    - cron: '0 0 1 * *'  # Monthly

jobs:
  rotate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate new key
        id: new-key
        run: |
          NEW_KEY=$(openssl rand -hex 32)
          echo "key=$NEW_KEY" >> $GITHUB_OUTPUT
      
      - name: Update secret
        uses: actions/github-script@v7
        with:
          script: |
            // Update secret via API
```

---

## 7.9 External Secret Managers

### Options

| Provider | Description |
|----------|-------------|
| HashiCorp Vault | Enterprise secret management |
| AWS Secrets Manager | AWS native solution |
| Azure Key Vault | Azure native solution |
| Google Secret Manager | GCP native solution |

### Using AWS Secrets Manager

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Get secret
        run: |
          SECRET=$(aws secretsmanager get-secret-value \
            --secret-id my-api-key \
            --query SecretString \
            --output text)
          echo "::add-mask::$SECRET"
          echo "API_KEY=$SECRET" >> $GITHUB_ENV
```

---

## 7.10 Security Best Practices

```
┌─────────────────────────────────────────────────────────┐
│              SECRET MANAGEMENT CHECKLIST                │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ✓ Never commit secrets to Git                         │
│  ✓ Use environment variables                           │
│  ✓ Rotate secrets regularly                            │
│  ✓ Use least-privilege access                          │
│  ✓ Audit secret access                                 │
│  ✓ Use secret scanning tools                           │
│  ✓ Separate secrets by environment                     │
│  ✓ Use short-lived tokens when possible                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 📝 Module Summary

- Never commit secrets to version control
- Use GitHub Actions secrets for sensitive values
- Use environment variables for configuration
- Set up GitHub Environments for different stages
- Rotate secrets regularly
- Consider external secret managers for enterprise

---

**Next:** [Module 8: Advanced CI/CD Patterns](./08-Advanced-CICD-Patterns.md)
