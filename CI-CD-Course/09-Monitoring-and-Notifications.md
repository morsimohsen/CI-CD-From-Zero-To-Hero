# 📖 Module 9: Monitoring and Notifications

> Keeping track of your pipeline and staying informed

---

## 🎯 Learning Objectives

- Set up pipeline notifications
- Track deployments
- Understand DORA metrics
- Monitor pipeline health

---

## 9.1 Why Monitoring Matters

```
Without Monitoring:
"Did the deploy work?" 🤔
"Is production healthy?" 😰
"When did this break?" 😱

With Monitoring:
"Deploy succeeded at 3:42 PM" ✅
"All health checks passing" 💚
"Issue introduced in commit abc123" 🔍
```

---

## 9.2 Slack Notifications

### Basic Setup

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: ./deploy.sh

      - name: Notify Slack - Success
        if: success()
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "✅ Deploy succeeded for ${{ github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}

      - name: Notify Slack - Failure
        if: failure()
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "❌ Deploy failed for ${{ github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Rich Notifications

```yaml
- name: Rich Slack notification
  uses: slackapi/slack-github-action@v1.24.0
  with:
    payload: |
      {
        "blocks": [
          {
            "type": "header",
            "text": {
              "type": "plain_text",
              "text": "🚀 Deployment Complete"
            }
          },
          {
            "type": "section",
            "fields": [
              {
                "type": "mrkdwn",
                "text": "*Repository:*\n${{ github.repository }}"
              },
              {
                "type": "mrkdwn",
                "text": "*Branch:*\n${{ github.ref_name }}"
              }
            ]
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## 9.3 Discord Notifications

```yaml
- name: Discord notification
  uses: sarisia/actions-status-discord@v1
  if: always()
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    title: "Deployment Status"
    description: "Build and deploy completed"
    color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

---

## 9.4 Email Notifications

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
    body: |
      Build ${{ github.run_id }} failed.
      
      Commit: ${{ github.sha }}
      Author: ${{ github.actor }}
      
      View: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
    to: team@example.com
    from: ci@example.com
```

---

## 9.5 GitHub Status Checks

### Creating Status

```yaml
- name: Create pending status
  uses: actions/github-script@v7
  with:
    script: |
      await github.rest.repos.createCommitStatus({
        owner: context.repo.owner,
        repo: context.repo.repo,
        sha: context.sha,
        state: 'pending',
        context: 'E2E Tests',
        description: 'Running end-to-end tests...'
      });
```

### Updating Status

```yaml
- name: Update status
  if: always()
  uses: actions/github-script@v7
  with:
    script: |
      await github.rest.repos.createCommitStatus({
        owner: context.repo.owner,
        repo: context.repo.repo,
        sha: context.sha,
        state: '${{ job.status }}',
        context: 'E2E Tests',
        description: 'E2E tests ${{ job.status }}'
      });
```

---

## 9.6 Deployment Tracking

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

---

## 9.7 DORA Metrics

### The Four Key Metrics

| Metric | Description | Elite Target |
|--------|-------------|--------------|
| **Deployment Frequency** | How often you deploy | Multiple/day |
| **Lead Time** | Commit to production | < 1 hour |
| **MTTR** | Time to recover | < 1 hour |
| **Change Failure Rate** | % causing failures | < 15% |

### Performance Levels

```
┌──────────────────────────────────────────────────────────────┐
│                    DORA PERFORMANCE LEVELS                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ELITE:     Multiple deploys/day, <1hr lead time            │
│             <1hr MTTR, 0-15% failure rate                    │
│                                                              │
│  HIGH:      Weekly deploys, <1 week lead time                │
│             <1 day MTTR, 16-30% failure rate                 │
│                                                              │
│  MEDIUM:    Monthly deploys, <1 month lead time              │
│             <1 week MTTR, 16-30% failure rate                │
│                                                              │
│  LOW:       Yearly deploys, >6 months lead time              │
│             >1 month MTTR, 46-60% failure rate               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 9.8 Pipeline Analytics

### Tracking Build Time

```yaml
- name: Record build metrics
  run: |
    echo "BUILD_DURATION=$SECONDS" >> $GITHUB_ENV
    echo "Build took $SECONDS seconds"
```

### Collecting Metrics

```yaml
- name: Send metrics
  run: |
    curl -X POST https://metrics.example.com/api/v1/metrics \
      -H "Content-Type: application/json" \
      -d '{
        "metric": "build_duration",
        "value": ${{ env.BUILD_DURATION }},
        "tags": {
          "repo": "${{ github.repository }}",
          "branch": "${{ github.ref_name }}"
        }
      }'
```

---

## 9.9 Health Checks

### Post-Deploy Verification

```yaml
- name: Health check
  run: |
    for i in {1..10}; do
      STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://myapp.com/health)
      if [ "$STATUS" = "200" ]; then
        echo "✅ Health check passed"
        exit 0
      fi
      echo "Waiting... (attempt $i)"
      sleep 10
    done
    echo "❌ Health check failed"
    exit 1
```

### Smoke Tests

```yaml
- name: Smoke tests
  run: |
    # Test homepage
    curl -f https://myapp.com/
    
    # Test API
    curl -f https://myapp.com/api/health
    
    # Test authentication
    curl -f https://myapp.com/login
```

---

## 9.10 Notification Best Practices

| Do ✅ | Don't ❌ |
|-------|---------|
| Notify on failures | Notify on every commit |
| Include actionable info | Send vague messages |
| Use appropriate channels | Spam the team |
| Include links to logs | Require manual lookup |
| Notify at deploy completion | Notify only at start |

---

## 📝 Module Summary

- Set up notifications for important events
- Track deployments with GitHub Deployments API
- Measure DORA metrics for team performance
- Implement health checks after deploys
- Focus on actionable notifications

---

**Next:** [Module 10: Security in CI/CD](./10-Security-in-CICD.md)
