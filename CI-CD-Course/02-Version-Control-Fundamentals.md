# 📖 Module 2: Version Control Fundamentals

> Mastering Git and branching strategies for effective CI/CD

---

## 🎯 Learning Objectives

- Understand why version control is essential for CI/CD
- Use essential Git commands confidently
- Choose appropriate branching strategies
- Write meaningful commit messages

---

## 2.1 Why Version Control Matters

Version control is the **foundation** of CI/CD:

| Without VC | With VC |
|------------|---------|
| No history | Complete change history |
| No collaboration | Safe parallel development |
| No automation triggers | Automatic pipeline triggers |
| No rollback | Easy rollback to any point |

---

## 2.2 Essential Git Commands

### Repository Setup

```bash
git init                                    # Initialize new repo
git clone https://github.com/user/repo.git # Clone existing
git remote add origin <url>                 # Set up remote
```

### Daily Workflow

```bash
git status                    # Check current status
git diff                      # View changes
git add .                     # Stage all files
git add filename.js           # Stage specific file
git commit -m "Add feature"   # Commit changes
```

### Syncing with Remote

```bash
git push origin main          # Push changes
git pull origin main          # Pull latest
git fetch origin              # Fetch without merge
```

### Branching Operations

```bash
git branch                    # List branches
git checkout -b feature/new   # Create and switch
git switch -c feature/new     # Modern way
git merge feature/new         # Merge branch
git branch -d feature/new     # Delete branch
```

---

## 2.3 Branching Strategies

### Git Flow

```
main ──────●─────────────────────●────→
            \                   /
develop ─────●──●──●──●──●──●──●────→
                 \      /
feature ──────────●──●─┘
```

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready code |
| `develop` | Integration branch |
| `feature/*` | New features |
| `hotfix/*` | Emergency fixes |
| `release/*` | Preparing releases |

### GitHub Flow (Simpler)

```
main ──────●────────●────────●────→
            \      /          \      
feature ─────●──●─┘            ●──→
```

| Branch | Purpose |
|--------|---------|
| `main` | Always deployable |
| `feature/*` | All development work |

### Trunk-Based Development

```
main ──●──●──●──●──●──●──●──●──→
       ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑
     (Very short-lived branches)
```

Best for experienced teams with strong CI/CD.

---

## 2.4 Commit Message Conventions

### Format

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
| `style` | Formatting |
| `refactor` | Code restructuring |
| `test` | Adding tests |
| `chore` | Maintenance |

### Examples

```bash
# Good ✅
git commit -m "feat(auth): add password reset functionality"
git commit -m "fix(cart): resolve quantity update bug"

# Bad ❌
git commit -m "fixed stuff"
git commit -m "WIP"
```

---

## 2.5 Git Configuration

```bash
# Identity
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# Default branch
git config --global init.defaultBranch main

# Useful aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
```

### .gitignore

```gitignore
node_modules/
dist/
.env
.DS_Store
*.log
```

---

## 📝 Module Summary

- Version control enables CI/CD automation
- Master essential Git commands
- Choose branching strategy for your team
- Write clear, conventional commit messages

---

**Next:** [Module 3: Your First CI/CD Pipeline](./03-Your-First-Pipeline.md)
