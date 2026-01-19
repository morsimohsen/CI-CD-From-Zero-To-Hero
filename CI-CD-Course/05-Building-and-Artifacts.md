# 📖 Module 5: Building and Artifacts

> Understanding build processes and artifact management

---

## 🎯 Learning Objectives

- Understand the build process
- Create and manage build artifacts
- Implement Docker builds in CI
- Use multi-stage Docker builds

---

## 5.1 What is a Build?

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
Build Artifacts
```

---

## 5.2 Types of Artifacts

| Project Type | Artifacts |
|--------------|-----------|
| Web App | HTML, CSS, JS bundles |
| Node.js API | node_modules + source |
| Docker | Container image |
| Mobile App | APK, IPA files |
| Library | NPM package, JAR file |

---

## 5.3 Saving Artifacts

### Upload Artifacts

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
          retention-days: 30
```

### Download Artifacts

```yaml
jobs:
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download artifacts
        uses: actions/download-artifact@v4
        with:
          name: production-build
          path: dist/
      
      - run: ./deploy.sh
```

---

## 5.4 Docker in CI/CD

### Why Docker?

| Benefit | Description |
|---------|-------------|
| 📦 Consistent | Same container everywhere |
| 🚀 Fast | Just pull and run |
| 📐 Isolated | Dependencies don't conflict |

### Simple Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```

---

## 5.5 Multi-Stage Builds

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS production
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup -g 1001 nodejs
RUN adduser -S appuser -u 1001

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

USER appuser
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Benefits

- Smaller final image
- No build tools in production
- Better security

---

## 5.6 Docker Build Workflow

```yaml
name: Docker Build

on:
  push:
    branches: [main]

jobs:
  build:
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
            myuser/myapp:latest
            myuser/myapp:${{ github.sha }}
```

---

## 5.7 GitHub Container Registry

```yaml
name: GHCR Build

on:
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Login to GHCR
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
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
```

---

## 5.8 Build Caching

### NPM Cache

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

### Docker Layer Cache

```yaml
- name: Build with cache
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: myapp:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

---

## 5.9 Complete Build Pipeline

```yaml
name: Build Pipeline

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
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  docker:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: myapp:${{ github.sha }}
```

---

## 📝 Module Summary

- Build process transforms source to deployable artifacts
- Use `upload-artifact` and `download-artifact` actions
- Docker provides consistent environments
- Multi-stage builds create smaller images
- Caching speeds up builds significantly

---

**Next:** [Module 6: Deployment Strategies](./06-Deployment-Strategies.md)
