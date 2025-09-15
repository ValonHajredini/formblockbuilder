# Deployment Architecture

Define deployment strategy and infrastructure configuration for production-ready FormBlockBuilder deployment on AWS with containerized applications.

## Deployment Strategy

**Frontend Deployment:**
- **Platform:** AWS CloudFront + S3
- **Build Command:** `nx build web --configuration=production`
- **Output Directory:** `dist/apps/web`
- **CDN/Edge:** CloudFront global edge locations with S3 origin

**Backend Deployment:**
- **Platform:** AWS ECS Fargate with Application Load Balancer
- **Build Command:** `nx build api --configuration=production && docker build`
- **Deployment Method:** Blue-green deployment with health checks

## CI/CD Pipeline

```yaml
name: Deploy FormBlockBuilder

on:
  push:
    branches: [main, staging]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test

      - name: Build applications
        run: |
          nx build web --configuration=production
          nx build api --configuration=production

  deploy-production:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production

    steps:
      - uses: actions/checkout@v4
      - name: Deploy to production
        run: |
          # Production deployment steps
          echo "Production deployment"
```

## Environments

| Environment | Frontend URL | Backend URL | Purpose |
|-------------|--------------|-------------|---------|
| Development | http://localhost:4200 | http://localhost:3000 | Local development |
| Staging | https://staging.formblockbuilder.com | https://api-staging.formblockbuilder.com | Pre-production testing |
| Production | https://formblockbuilder.com | https://api.formblockbuilder.com | Live environment |
