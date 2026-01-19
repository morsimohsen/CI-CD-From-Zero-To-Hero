# 📖 Module 6: Deployment Strategies

> Mastering different approaches to deploying your applications

---

## 🎯 Learning Objectives

- Understand various deployment strategies
- Implement Blue-Green deployments
- Set up Canary releases
- Use feature flags effectively

---

## 6.1 Overview of Deployment Strategies

| Strategy | Risk | Downtime | Complexity |
|----------|------|----------|------------|
| Big Bang | High | Yes | Low |
| Rolling | Medium | No | Medium |
| Blue-Green | Low | No | Medium |
| Canary | Very Low | No | High |

---

## 6.2 Big Bang Deployment

Replace everything at once.

```
Old Version ──────────●────────── OFF
                      │
New Version ──────────●────────── ON
```

**Pros:** Simple  
**Cons:** Risky, possible downtime

---

## 6.3 Rolling Deployment

Gradually replace instances.

```
Start:  [Old] [Old] [Old] [Old]
           ↓
        [NEW] [Old] [Old] [Old]
           ↓
        [NEW] [NEW] [Old] [Old]
           ↓
        [NEW] [NEW] [NEW] [Old]
           ↓
End:    [NEW] [NEW] [NEW] [NEW]
```

**Pros:** Zero downtime, gradual  
**Cons:** Temporary version mismatch

---

## 6.4 Blue-Green Deployment

Maintain two identical environments.

```
Before:
LIVE ──→ [Blue - v1.0]
         [Green - v2.0] ← Staging

After:
         [Blue - v1.0] ← Standby
LIVE ──→ [Green - v2.0]
```

**Pros:** Instant rollback, safe testing  
**Cons:** Double infrastructure cost

### Implementation

```yaml
name: Blue-Green Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Green
        run: ./deploy.sh green
      
      - name: Run smoke tests
        run: ./smoke-tests.sh https://green.myapp.com
      
      - name: Switch traffic to Green
        run: ./switch-traffic.sh green
      
      - name: Verify
        run: ./verify.sh https://myapp.com
```

---

## 6.5 Canary Deployment

Release to a small percentage first.

```
Start:   100% ──→ [Version 1.0]

Step 1:   90% ──→ [Version 1.0]
          10% ──→ [Version 2.0] Canary

Step 2:   50% ──→ [Version 1.0]
          50% ──→ [Version 2.0]

End:     100% ──→ [Version 2.0]
```

**Pros:** Test with real users, low risk  
**Cons:** Complex to implement

---

## 6.6 Feature Flags

Deploy code but control visibility.

```javascript
// In your application
if (featureFlags.isEnabled('newCheckout', user)) {
  renderNewCheckout();
} else {
  renderOldCheckout();
}
```

### Benefits

| Benefit | Description |
|---------|-------------|
| Decouple deploy/release | Deploy anytime, release when ready |
| Target users | Enable for specific users/groups |
| Kill switch | Disable instantly if issues |
| A/B testing | Test variations |

### Providers

- LaunchDarkly
- Split.io
- Unleash (open source)
- Flagsmith

---

## 6.7 Deploy to Vercel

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

---

## 6.8 Deploy to Netlify

```yaml
name: Deploy to Netlify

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
      
      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v2
        with:
          publish-dir: './dist'
          production-deploy: true
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

---

## 6.9 Deploy to AWS S3 + CloudFront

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
      
      - name: Configure AWS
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

---

## 6.10 GitHub Environments

```yaml
jobs:
  deploy-staging:
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to staging"

  deploy-production:
    environment: production
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to production"
```

### Environment Protection Rules

- Required reviewers
- Wait timer
- Deployment branches

---

## 6.11 Rollback Strategy

Always have a rollback plan:

```yaml
- name: Deploy with rollback capability
  run: |
    # Save current version
    CURRENT=$(./get-current-version.sh)
    echo "ROLLBACK_VERSION=$CURRENT" >> $GITHUB_ENV
    
    # Deploy new version
    ./deploy.sh || ./rollback.sh $ROLLBACK_VERSION
```

---

## 📝 Module Summary

| Strategy | When to Use |
|----------|-------------|
| Rolling | Standard deployments |
| Blue-Green | When instant rollback needed |
| Canary | High-risk changes |
| Feature Flags | Gradual feature rollout |

---

**Next:** [Module 7: Secrets and Environment Variables](./07-Secrets-and-Environment-Variables.md)
