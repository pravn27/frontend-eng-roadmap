# DevOps & Deployment Guide for Frontend Engineers

A comprehensive guide to deployment processes, CI/CD pipelines, and environment management for modern frontend applications.

---

## 📋 Table of Contents

1. [Environment Overview](#environment-overview)
2. [Environment-Specific Configurations](#environment-specific-configurations)
3. [CI/CD Pipeline Setup](#cicd-pipeline-setup)
4. [Deployment Strategies](#deployment-strategies)
5. [Docker for Frontend](#docker-for-frontend)
6. [Infrastructure as Code](#infrastructure-as-code)
7. [Monitoring & Observability](#monitoring--observability)
8. [Security Best Practices](#security-best-practices)
9. [Troubleshooting & Rollback](#troubleshooting--rollback)
10. [Interview Questions](#interview-questions)

---

## 🌍 Environment Overview

### Three-Tier Environment Strategy

Modern frontend applications typically use a three-tier environment strategy:

| Environment           | Purpose                              | Deployment Frequency   | Who Uses It               |
| --------------------- | ------------------------------------ | ---------------------- | ------------------------- |
| **Development (Dev)** | Rapid iteration, feature development | Multiple times per day | Developers                |
| **Staging (QA/UAT)**  | Pre-production testing, validation   | Daily to weekly        | QA, Product, Stakeholders |
| **Production (Prod)** | Live user-facing application         | Weekly to monthly      | End Users                 |

### Environment Characteristics Comparison

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEVELOPMENT ENVIRONMENT                       │
├─────────────────────────────────────────────────────────────────┤
│ Purpose: Fast iteration and debugging                           │
│ Data: Mock/Synthetic                                            │
│ Performance: Not optimized                                       │
│ Monitoring: Basic console logging                               │
│ Cost: Minimal                                                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     STAGING ENVIRONMENT                          │
├─────────────────────────────────────────────────────────────────┤
│ Purpose: Production-like testing                                │
│ Data: Sanitized production clone                                │
│ Performance: Production-like                                     │
│ Monitoring: Full monitoring stack                               │
│ Cost: Medium (scaled down)                                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    PRODUCTION ENVIRONMENT                        │
├─────────────────────────────────────────────────────────────────┤
│ Purpose: Serve real users                                       │
│ Data: Live production data                                      │
│ Performance: Highly optimized                                    │
│ Monitoring: Comprehensive with alerting                         │
│ Cost: High (fully scaled)                                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Environment-Specific Configurations

### Development Environment

**Configuration File (.env.development)**

```bash
# API Configuration
NODE_ENV=development
API_URL=http://localhost:8000/api
API_TIMEOUT=30000

# Feature Flags
ENABLE_NEW_DASHBOARD=true
ENABLE_BETA_FEATURES=true
ENABLE_DEBUG_TOOLS=true

# Debugging
ENABLE_DEBUG=true
LOG_LEVEL=debug
SOURCE_MAPS=true
ENABLE_PROFILER=true

# Performance
ENABLE_HMR=true
OPTIMIZE_BUILD=false

# External Services (Use Mocks)
ENABLE_MOCKS=true
MOCK_API_DELAY=500

# Analytics & Tracking
ENABLE_ANALYTICS=false
ENABLE_ERROR_TRACKING=false

# Security
CORS_ENABLED=true
ALLOWED_ORIGINS=http://localhost:3000

# Cache
CACHE_ENABLED=false
CDN_URL=http://localhost:3000
```

**package.json scripts:**

```json
{
  "scripts": {
    "dev": "vite --mode development",
    "dev:debug": "NODE_OPTIONS='--inspect' vite --mode development",
    "dev:https": "vite --mode development --https"
  }
}
```

**Build Configuration (vite.config.dev.ts):**

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  mode: "development",
  plugins: [
    react({
      fastRefresh: true,
    }),
  ],
  server: {
    port: 3000,
    hot: true,
    open: true,
  },
  build: {
    sourcemap: true,
    minify: false,
  },
  define: {
    "process.env.NODE_ENV": JSON.stringify("development"),
  },
});
```

---

### Staging Environment

**Configuration File (.env.staging)**

```bash
# API Configuration
NODE_ENV=production
API_URL=https://staging-api.example.com/api
API_TIMEOUT=10000

# Feature Flags
ENABLE_NEW_DASHBOARD=true
ENABLE_BETA_FEATURES=false
ENABLE_DEBUG_TOOLS=false

# Debugging
ENABLE_DEBUG=false
LOG_LEVEL=warn
SOURCE_MAPS=true
ENABLE_PROFILER=false

# Performance
ENABLE_HMR=false
OPTIMIZE_BUILD=true

# External Services
ENABLE_MOCKS=false
STRIPE_PUBLISHABLE_KEY=pk_test_xxxxxx
GOOGLE_ANALYTICS_ID=UA-STAGING-XXXXX

# Analytics & Tracking
ENABLE_ANALYTICS=true
ENABLE_ERROR_TRACKING=true
SENTRY_DSN=https://xxx@sentry.io/staging
SENTRY_ENVIRONMENT=staging

# Security
CORS_ENABLED=true
ALLOWED_ORIGINS=https://staging.example.com
CSP_ENABLED=true

# Cache
CACHE_ENABLED=true
CACHE_TTL=300
CDN_URL=https://staging-cdn.example.com
```

**Deployment Script (deploy-staging.sh):**

```bash
#!/bin/bash
set -e

echo "🚀 Deploying to Staging Environment..."

# Build with staging configuration
npm run build:staging

# Run post-build checks
npm run test:integration
npm run test:e2e

# Upload to S3
aws s3 sync dist/ s3://staging-bucket --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id STAGING_DISTRIBUTION_ID \
  --paths "/*"

# Health check
curl -f https://staging.example.com/health || exit 1

echo "✅ Staging deployment complete!"

# Notify team
curl -X POST "$SLACK_WEBHOOK" \
  -H 'Content-Type: application/json' \
  -d '{"text":"Staging deployment successful! 🎉"}'
```

---

### Production Environment

**Configuration File (.env.production)**

```bash
# API Configuration
NODE_ENV=production
API_URL=https://api.example.com/api
API_TIMEOUT=5000

# Feature Flags (Gradual Rollout)
ENABLE_NEW_DASHBOARD=false
ENABLE_BETA_FEATURES=false
ENABLE_DEBUG_TOOLS=false

# Debugging
ENABLE_DEBUG=false
LOG_LEVEL=error
SOURCE_MAPS=false
ENABLE_PROFILER=false

# Performance
OPTIMIZE_BUILD=true
ENABLE_COMPRESSION=true
ENABLE_MINIFICATION=true

# External Services
STRIPE_PUBLISHABLE_KEY=pk_live_xxxxxx
GOOGLE_ANALYTICS_ID=UA-PROD-XXXXX

# Analytics & Tracking
ENABLE_ANALYTICS=true
ENABLE_ERROR_TRACKING=true
SENTRY_DSN=https://xxx@sentry.io/production
SENTRY_ENVIRONMENT=production
SENTRY_TRACES_SAMPLE_RATE=0.1

# Security
CORS_ENABLED=true
ALLOWED_ORIGINS=https://example.com,https://www.example.com
CSP_ENABLED=true
HSTS_ENABLED=true

# Cache
CACHE_ENABLED=true
CACHE_TTL=3600
CDN_URL=https://cdn.example.com
ENABLE_SERVICE_WORKER=true

# Rate Limiting
RATE_LIMIT_ENABLED=true
MAX_REQUESTS_PER_MINUTE=100
```

**Build Configuration (vite.config.prod.ts):**

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";
import compression from "vite-plugin-compression";

export default defineConfig({
  mode: "production",
  plugins: [
    react(),
    compression({
      algorithm: "brotliCompress",
      ext: ".br",
    }),
    visualizer({
      filename: "./dist/stats.html",
      open: false,
    }),
  ],
  build: {
    sourcemap: false,
    minify: "terser",
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true,
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          "react-vendor": ["react", "react-dom"],
          router: ["react-router-dom"],
          ui: ["@mui/material", "@emotion/react"],
        },
      },
    },
    chunkSizeWarningLimit: 500,
  },
  define: {
    "process.env.NODE_ENV": JSON.stringify("production"),
  },
});
```

---

## 🔄 CI/CD Pipeline Setup

### GitHub Actions - Complete Pipeline

**Full CI/CD Workflow (.github/workflows/main.yml):**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - develop
      - staging
      - main
  pull_request:
    branches:
      - develop
      - staging
      - main
  release:
    types: [published]

env:
  NODE_VERSION: "18.x"
  CACHE_KEY: node-modules-${{ hashFiles('**/package-lock.json') }}

jobs:
  # ==================== CONTINUOUS INTEGRATION ====================

  setup:
    name: Setup & Install Dependencies
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Cache dependencies
        uses: actions/cache@v3
        id: npm-cache
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Install dependencies
        if: steps.npm-cache.outputs.cache-hit != 'true'
        run: npm ci

  lint:
    name: Lint & Format Check
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Restore cache
        uses: actions/cache@v3
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Run ESLint
        run: npm run lint

      - name: Check formatting (Prettier)
        run: npm run format:check

      - name: Check TypeScript
        run: npm run type-check

  test:
    name: Run Tests
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Restore cache
        uses: actions/cache@v3
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Run unit tests
        run: npm run test:unit -- --coverage

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
          flags: unittests

  integration-test:
    name: Integration Tests
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Restore cache
        uses: actions/cache@v3
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Run integration tests
        run: npm run test:integration

  e2e-test:
    name: E2E Tests
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Restore cache
        uses: actions/cache@v3
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Install Playwright
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npm run test:e2e

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: playwright-report
          path: playwright-report/

  security-scan:
    name: Security Scan
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Run npm audit
        run: npm audit --audit-level=moderate
        continue-on-error: true

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

  build:
    name: Build Application
    needs: [lint, test, integration-test]
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [development, staging, production]
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"

      - name: Restore cache
        uses: actions/cache@v3
        with:
          path: node_modules
          key: ${{ env.CACHE_KEY }}

      - name: Build ${{ matrix.environment }}
        run: npm run build:${{ matrix.environment }}
        env:
          NODE_ENV: ${{ matrix.environment == 'development' && 'development' || 'production' }}

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: dist-${{ matrix.environment }}
          path: dist/
          retention-days: 7

  # ==================== CONTINUOUS DEPLOYMENT ====================

  deploy-dev:
    name: Deploy to Development
    needs: [build, e2e-test, security-scan]
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment:
      name: development
      url: https://dev.example.com
    steps:
      - uses: actions/checkout@v3

      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: dist-development
          path: dist/

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to S3
        run: |
          aws s3 sync dist/ s3://dev-frontend-bucket --delete

      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.DEV_CLOUDFRONT_ID }} \
            --paths "/*"

      - name: Health check
        run: |
          sleep 30
          curl -f https://dev.example.com/health || exit 1

      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: "Development deployment completed!"
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}

  deploy-staging:
    name: Deploy to Staging
    needs: [build, e2e-test, security-scan]
    if: github.ref == 'refs/heads/staging'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - uses: actions/checkout@v3

      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: dist-staging
          path: dist/

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to S3
        run: |
          aws s3 sync dist/ s3://staging-frontend-bucket --delete

      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.STAGING_CLOUDFRONT_ID }} \
            --paths "/*"

      - name: Run smoke tests
        run: |
          sleep 30
          npm run test:smoke -- --env=staging

      - name: Performance test
        run: |
          npm run lighthouse -- --url=https://staging.example.com

      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: "Staging deployment completed! Ready for QA."
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}

  deploy-production:
    name: Deploy to Production
    needs: [build, e2e-test, security-scan]
    if: github.ref == 'refs/heads/main' || github.event_name == 'release'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com
    steps:
      - uses: actions/checkout@v3

      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: dist-production
          path: dist/

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Backup current version
        run: |
          aws s3 sync s3://prod-frontend-bucket s3://prod-frontend-backup-$(date +%Y%m%d%H%M%S)

      - name: Deploy to S3 (Canary - 10%)
        run: |
          # Deploy to canary bucket first
          aws s3 sync dist/ s3://prod-frontend-canary --delete

      - name: Monitor canary (5 minutes)
        run: |
          sleep 300
          # Check error rates, performance metrics
          node scripts/check-canary-metrics.js || exit 1

      - name: Deploy to Production (Full)
        run: |
          aws s3 sync dist/ s3://prod-frontend-bucket --delete

      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.PROD_CLOUDFRONT_ID }} \
            --paths "/*"

      - name: Post-deployment smoke tests
        run: |
          sleep 60
          npm run test:smoke -- --env=production

      - name: Create Sentry release
        uses: getsentry/action-release@v1
        env:
          SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
          SENTRY_ORG: ${{ secrets.SENTRY_ORG }}
          SENTRY_PROJECT: ${{ secrets.SENTRY_PROJECT }}
        with:
          environment: production
          version: ${{ github.sha }}

      - name: Notify team
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: "🚀 Production deployment successful!"
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}

      - name: Create GitHub deployment
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.repos.createDeployment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: context.sha,
              environment: 'production',
              auto_merge: false,
              required_contexts: []
            })
```

---

## 🚀 Deployment Strategies

### 1. Rolling Deployment

**Use Case:** Standard deployments with minimal risk

**Implementation:**

```yaml
# rolling-deploy.yml
deploy:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  steps:
    - Update server 1
    - Wait for health check
    - Update server 2
    - Wait for health check
    - Update server 3
    - Wait for health check
    - Update server 4
```

**Pros:**

- No additional infrastructure needed
- Gradual deployment reduces risk
- Easy to implement

**Cons:**

- Longer deployment time
- Mixed versions running temporarily
- Harder to rollback mid-deployment

---

### 2. Blue-Green Deployment

**Use Case:** Zero-downtime deployments with instant rollback capability

**Implementation:**

```bash
#!/bin/bash
# blue-green-deploy.sh

BLUE_ENV="blue-production"
GREEN_ENV="green-production"

# Check which environment is currently active
ACTIVE=$(aws elbv2 describe-target-groups --names production | jq -r '.TargetGroups[0].TargetGroupArn')

if [ "$ACTIVE" == "$BLUE_ENV" ]; then
  INACTIVE="$GREEN_ENV"
  echo "Blue is active, deploying to Green"
else
  INACTIVE="$BLUE_ENV"
  echo "Green is active, deploying to Blue"
fi

# Deploy to inactive environment
echo "Deploying to $INACTIVE..."
aws s3 sync dist/ s3://$INACTIVE-bucket --delete

# Run health checks
echo "Running health checks..."
./scripts/health-check.sh $INACTIVE

# Switch traffic
echo "Switching traffic to $INACTIVE..."
aws elbv2 modify-listener \
  --listener-arn $LISTENER_ARN \
  --default-actions Type=forward,TargetGroupArn=$INACTIVE

echo "✅ Deployment complete! Traffic switched to $INACTIVE"
echo "💡 Old environment ($ACTIVE) is still running for quick rollback if needed"
```

**Pros:**

- Instant rollback (just switch back)
- Zero downtime
- Test in production-like environment before switch

**Cons:**

- Requires double infrastructure
- Higher cost
- Database migrations can be complex

---

### 3. Canary Deployment

**Use Case:** Gradual rollout to detect issues early

**Implementation:**

```javascript
// canary-deploy.js
const AWS = require("aws-sdk");
const elbv2 = new AWS.ELBv2();

async function canaryDeploy() {
  const stages = [
    { name: "Canary", traffic: 5, duration: 10 * 60 * 1000 }, // 5% for 10 min
    { name: "Quarter", traffic: 25, duration: 15 * 60 * 1000 }, // 25% for 15 min
    { name: "Half", traffic: 50, duration: 20 * 60 * 1000 }, // 50% for 20 min
    { name: "Full", traffic: 100, duration: 0 },
  ];

  for (const stage of stages) {
    console.log(`🚀 Deploying ${stage.name} - ${stage.traffic}% traffic`);

    // Adjust traffic distribution
    await adjustTraffic(stage.traffic);

    // Monitor metrics
    const metrics = await monitorMetrics(stage.duration);

    // Check if deployment should continue
    if (metrics.errorRate > 1 || metrics.p99Latency > 2000) {
      console.error("❌ Metrics degraded, rolling back!");
      await rollback();
      throw new Error("Canary deployment failed");
    }

    console.log(`✅ ${stage.name} stage successful`);
  }

  console.log("🎉 Canary deployment completed successfully!");
}

async function adjustTraffic(percentage) {
  // Update load balancer rules to send X% to new version
  await elbv2
    .modifyRule({
      RuleArn: process.env.LB_RULE_ARN,
      Actions: [
        {
          Type: "forward",
          ForwardConfig: {
            TargetGroups: [
              {
                TargetGroupArn: process.env.OLD_VERSION_TG,
                Weight: 100 - percentage,
              },
              {
                TargetGroupArn: process.env.NEW_VERSION_TG,
                Weight: percentage,
              },
            ],
          },
        },
      ],
    })
    .promise();
}

async function monitorMetrics(duration) {
  // Monitor error rates, latency, etc.
  const startTime = Date.now();
  let metrics = { errorRate: 0, p99Latency: 0 };

  while (Date.now() - startTime < duration) {
    await sleep(60000); // Check every minute
    metrics = await fetchMetricsFromDatadog();

    if (metrics.errorRate > 1) {
      return metrics; // Exit early if issues detected
    }
  }

  return metrics;
}

canaryDeploy().catch(console.error);
```

**Pros:**

- Early detection of issues
- Limited user impact if problems occur
- Real production traffic testing

**Cons:**

- Complex implementation
- Longer deployment time
- Requires sophisticated monitoring

---

### 4. Feature Flags Deployment

**Use Case:** Deploy code without activating features

**Implementation:**

```typescript
// feature-flags.ts
import { LaunchDarkly } from "launchdarkly-react-client-sdk";

interface FeatureFlags {
  newDashboard: boolean;
  betaCheckout: boolean;
  aiRecommendations: boolean;
}

class FeatureFlagService {
  private flags: FeatureFlags;

  async initialize(userId: string) {
    const client = await LaunchDarkly.initialize(
      process.env.LAUNCHDARKLY_CLIENT_ID!,
      { key: userId }
    );

    this.flags = {
      newDashboard: await client.variation("new-dashboard", false),
      betaCheckout: await client.variation("beta-checkout", false),
      aiRecommendations: await client.variation("ai-recommendations", false),
    };
  }

  isEnabled(feature: keyof FeatureFlags): boolean {
    return this.flags[feature] ?? false;
  }
}

// Usage in components
function Dashboard() {
  const featureFlags = useFeatureFlags();

  if (featureFlags.isEnabled("newDashboard")) {
    return <NewDashboard />;
  }

  return <OldDashboard />;
}
```

**Gradual Rollout Strategy:**

```javascript
// Rollout phases (controlled via LaunchDarkly dashboard)
Phase 1: Internal team (5 users) - Day 1
Phase 2: Beta users (1% of users) - Day 3
Phase 3: Early adopters (10% of users) - Day 5
Phase 4: Half traffic (50% of users) - Day 7
Phase 5: Full rollout (100% of users) - Day 10
```

**Pros:**

- Deploy anytime, activate when ready
- A/B testing capabilities
- Instant feature toggle without deployment
- Target specific user groups

**Cons:**

- Code complexity
- Potential for dead code buildup
- Additional service dependency

---

## 🐳 Docker for Frontend

### Multi-Stage Dockerfile

```dockerfile
# ============================================
# Stage 1: Dependencies
# ============================================
FROM node:18-alpine AS dependencies

WORKDIR /app

# Copy package files
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# ============================================
# Stage 2: Build
# ============================================
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package.json package-lock.json ./

# Install all dependencies (including devDependencies)
RUN npm ci

# Copy source code
COPY . .

# Build arguments for environment
ARG NODE_ENV=production
ARG API_URL
ARG SENTRY_DSN

ENV NODE_ENV=$NODE_ENV
ENV API_URL=$API_URL
ENV SENTRY_DSN=$SENTRY_DSN

# Build application
RUN npm run build

# ============================================
# Stage 3: Production
# ============================================
FROM nginx:alpine AS production

# Install curl for health checks
RUN apk add --no-cache curl

# Copy custom nginx config
COPY nginx.conf /etc/nginx/nginx.conf
COPY nginx-default.conf /etc/nginx/conf.d/default.conf

# Copy built application from builder
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy security headers config
COPY security-headers.conf /etc/nginx/conf.d/security-headers.conf

# Create non-root user
RUN addgroup -g 1001 -S nginx-app && \
    adduser -S nginx-app -u 1001

# Set permissions
RUN chown -R nginx-app:nginx-app /usr/share/nginx/html && \
    chown -R nginx-app:nginx-app /var/cache/nginx && \
    chown -R nginx-app:nginx-app /var/log/nginx && \
    chown -R nginx-app:nginx-app /etc/nginx/conf.d && \
    touch /var/run/nginx.pid && \
    chown -R nginx-app:nginx-app /var/run/nginx.pid

# Switch to non-root user
USER nginx-app

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration

**nginx.conf:**

```nginx
user nginx-app;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
    use epoll;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript
               application/json application/javascript application/xml+rss
               application/rss+xml font/truetype font/opentype
               application/vnd.ms-fontobject image/svg+xml;

    include /etc/nginx/conf.d/*.conf;
}
```

**nginx-default.conf:**

```nginx
server {
    listen 8080;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Security headers
    include /etc/nginx/conf.d/security-headers.conf;

    # Enable Brotli compression (if module available)
    brotli on;
    brotli_comp_level 6;
    brotli_types text/plain text/css application/json application/javascript
                 application/x-javascript text/xml application/xml application/xml+rss
                 text/javascript image/svg+xml;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # API proxy (if needed)
    location /api {
        proxy_pass https://api.example.com;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # SPA routing - all non-file requests to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }

    # Deny access to hidden files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

**security-headers.conf:**

```nginx
# Security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Content Security Policy
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.example.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://api.example.com; frame-ancestors 'self';" always;

# HSTS (HTTP Strict Transport Security)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Permissions Policy
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

### Docker Compose for Local Development

**docker-compose.yml:**

```yaml
version: "3.8"

services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile.dev
      args:
        NODE_ENV: development
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src
      - ./public:/app/public
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - API_URL=http://api:8000
      - CHOKIDAR_USEPOLLING=true
    depends_on:
      - api
    command: npm run dev

  api:
    image: your-backend-api:latest
    ports:
      - "8000:8000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://user:pass@db:5432/appdb

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=appdb
    volumes:
      - postgres-data:/var/lib/postgresql/data

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/dev.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - frontend
      - api

volumes:
  postgres-data:
```

---

## 📊 Monitoring & Observability

### Error Tracking with Sentry

**Implementation:**

```typescript
// sentry-config.ts
import * as Sentry from "@sentry/react";
import { BrowserTracing } from "@sentry/tracing";

export function initializeSentry() {
  if (process.env.NODE_ENV === "production") {
    Sentry.init({
      dsn: process.env.SENTRY_DSN,
      environment: process.env.SENTRY_ENVIRONMENT || "production",
      release: process.env.RELEASE_VERSION,

      // Performance Monitoring
      integrations: [new BrowserTracing()],
      tracesSampleRate: 0.1, // 10% of transactions

      // Error filtering
      beforeSend(event, hint) {
        // Filter out specific errors
        if (event.exception) {
          const error = hint.originalException;
          if (error && error.message && error.message.match(/ResizeObserver/)) {
            return null; // Don't send benign ResizeObserver errors
          }
        }
        return event;
      },

      // User context
      beforeBreadcrumb(breadcrumb) {
        if (breadcrumb.category === "console") {
          return null; // Don't send console logs as breadcrumbs
        }
        return breadcrumb;
      },
    });
  }
}

// Set user context after login
export function setSentryUser(user: { id: string; email: string }) {
  Sentry.setUser({
    id: user.id,
    email: user.email,
  });
}

// Custom error boundary
export function ErrorBoundary({ children }: { children: React.ReactNode }) {
  return (
    <Sentry.ErrorBoundary fallback={<ErrorFallback />}>
      {children}
    </Sentry.ErrorBoundary>
  );
}
```

### Performance Monitoring

**Web Vitals Tracking:**

```typescript
// web-vitals.ts
import { getCLS, getFID, getFCP, getLCP, getTTFB } from "web-vitals";

function sendToAnalytics(metric: any) {
  // Send to your analytics service
  fetch("/api/analytics/vitals", {
    method: "POST",
    body: JSON.stringify({
      name: metric.name,
      value: metric.value,
      id: metric.id,
      delta: metric.delta,
      rating: metric.rating,
    }),
    headers: {
      "Content-Type": "application/json",
    },
  });

  // Also send to DataDog
  if (window.DD_RUM) {
    window.DD_RUM.addUserAction(metric.name, {
      value: metric.value,
      rating: metric.rating,
    });
  }
}

export function measureWebVitals() {
  getCLS(sendToAnalytics); // Cumulative Layout Shift
  getFID(sendToAnalytics); // First Input Delay
  getFCP(sendToAnalytics); // First Contentful Paint
  getLCP(sendToAnalytics); // Largest Contentful Paint
  getTTFB(sendToAnalytics); // Time to First Byte
}
```

### Custom Dashboard Metrics

**DataDog Integration:**

```typescript
// monitoring.ts
import { datadogRum } from "@datadog/browser-rum";

export function initializeDatadog() {
  datadogRum.init({
    applicationId: process.env.DATADOG_APP_ID!,
    clientToken: process.env.DATADOG_CLIENT_TOKEN!,
    site: "datadoghq.com",
    service: "frontend-app",
    env: process.env.NODE_ENV,
    version: process.env.RELEASE_VERSION,
    sessionSampleRate: 100,
    sessionReplaySampleRate: 20,
    trackUserInteractions: true,
    trackResources: true,
    trackLongTasks: true,
    defaultPrivacyLevel: "mask-user-input",
  });

  datadogRum.startSessionReplayRecording();
}

// Custom metrics
export function trackPageView(pageName: string) {
  datadogRum.addUserAction("page_view", {
    page: pageName,
  });
}

export function trackFeatureUsage(featureName: string) {
  datadogRum.addUserAction("feature_used", {
    feature: featureName,
  });
}

export function trackApiCall(
  endpoint: string,
  duration: number,
  status: number
) {
  datadogRum.addUserAction("api_call", {
    endpoint,
    duration,
    status,
  });
}
```

---

## 🔒 Security Best Practices

### 1. Environment Variables Security

**Never commit secrets:**

```bash
# .gitignore
.env
.env.local
.env.*.local
secrets/
*.key
*.pem
```

**Use secret management:**

```yaml
# GitHub Actions - using secrets
- name: Build
  env:
    API_KEY: ${{ secrets.API_KEY }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### 2. Dependency Scanning

**Pre-commit hook (.husky/pre-commit):**

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Run security audit
npm audit --audit-level=moderate

# Check for known vulnerabilities
npx snyk test --severity-threshold=high
```

### 3. Content Security Policy

```typescript
// CSP configuration
const cspDirectives = {
  defaultSrc: ["'self'"],
  scriptSrc: [
    "'self'",
    "'unsafe-inline'", // Only if absolutely necessary
    "https://cdn.example.com",
    "https://www.google-analytics.com",
  ],
  styleSrc: ["'self'", "'unsafe-inline'", "https://fonts.googleapis.com"],
  fontSrc: ["'self'", "https://fonts.gstatic.com"],
  imgSrc: ["'self'", "data:", "https:"],
  connectSrc: ["'self'", "https://api.example.com", "https://sentry.io"],
  frameSrc: ["'none'"],
  objectSrc: ["'none'"],
  upgradeInsecureRequests: [],
};
```

---

## 🔄 Troubleshooting & Rollback

### Quick Rollback Script

```bash
#!/bin/bash
# rollback.sh

ENVIRONMENT=$1
PREVIOUS_VERSION=$2

if [ -z "$ENVIRONMENT" ] || [ -z "$PREVIOUS_VERSION" ]; then
  echo "Usage: ./rollback.sh <environment> <previous-version>"
  exit 1
fi

echo "🔄 Rolling back $ENVIRONMENT to version $PREVIOUS_VERSION"

case $ENVIRONMENT in
  "production")
    # Rollback production
    aws s3 sync s3://prod-frontend-backup-$PREVIOUS_VERSION s3://prod-frontend-bucket --delete
    aws cloudfront create-invalidation --distribution-id $PROD_CLOUDFRONT_ID --paths "/*"
    ;;
  "staging")
    # Rollback staging
    aws s3 sync s3://staging-frontend-backup-$PREVIOUS_VERSION s3://staging-frontend-bucket --delete
    aws cloudfront create-invalidation --distribution-id $STAGING_CLOUDFRONT_ID --paths "/*"
    ;;
  *)
    echo "❌ Unknown environment: $ENVIRONMENT"
    exit 1
    ;;
esac

echo "✅ Rollback complete!"

# Notify team
curl -X POST "$SLACK_WEBHOOK" \
  -H 'Content-Type: application/json' \
  -d "{\"text\":\"⚠️ Rollback performed on $ENVIRONMENT to version $PREVIOUS_VERSION\"}"
```

### Common Issues & Solutions

| Issue                   | Symptoms                     | Solution                                                    |
| ----------------------- | ---------------------------- | ----------------------------------------------------------- |
| **Build Failure**       | CI pipeline fails            | Check node version, clear cache, verify dependencies        |
| **Failed Health Check** | Deployment fails post-deploy | Check API connectivity, verify environment variables        |
| **High Error Rate**     | Sentry alerts firing         | Rollback immediately, investigate logs                      |
| **Slow Performance**    | High LCP/FID metrics         | Check bundle size, review lazy loading, inspect network tab |
| **CORS Errors**         | API calls failing            | Verify allowed origins in backend, check nginx proxy config |

---

## 💡 Interview Questions & Answers

### Q1: Explain the difference between Dev, Staging, and Production environments.

**Answer:**

- **Development**: For active development, frequent deployments, debug tools enabled, uses mock data
- **Staging**: Production-like environment for QA testing, uses sanitized production data, full monitoring
- **Production**: Live environment serving real users, optimized builds, comprehensive monitoring and alerting

### Q2: What deployment strategy would you recommend for a high-traffic e-commerce site?

**Answer:**
I would recommend a **Canary Deployment** strategy with the following approach:

1. Deploy to 5% of traffic initially (canary group)
2. Monitor error rates, performance metrics for 15-30 minutes
3. If metrics are good, gradually increase to 25%, 50%, then 100%
4. If issues detected, automatically rollback
5. Use feature flags for major changes to enable instant rollback without redeployment

### Q3: How do you handle database migrations during deployment?

**Answer:**

1. **Backward-compatible migrations first**: Add new columns without removing old ones
2. **Deploy application code** that works with both old and new schema
3. **Run data migration** to populate new columns
4. **Deploy final version** that only uses new schema
5. **Remove old columns** in a subsequent deployment after confirming everything works

### Q4: How would you implement zero-downtime deployments?

**Answer:**
Using **Blue-Green Deployment**:

1. Maintain two identical environments (Blue and Green)
2. Blue is currently serving production traffic
3. Deploy new version to Green environment
4. Run smoke tests on Green
5. Switch load balancer to point to Green
6. Keep Blue running for quick rollback if needed
7. After validation period, update Blue with new version

### Q5: What metrics do you monitor after deployment?

**Answer:**

- **Error rates**: Track errors in Sentry, filter by release version
- **Performance**: Web Vitals (LCP, FID, CLS), API response times
- **User behavior**: Bounce rate, conversion rates
- **Infrastructure**: CPU, memory usage, request rates
- **Business metrics**: Revenue, order completion rate
- **Custom events**: Feature usage, user flows

### Q6: How do you manage secrets across different environments?

**Answer:**

1. **Never commit secrets** to repository
2. Use **environment-specific secret stores**:
   - AWS Secrets Manager / Parameter Store
   - GitHub Secrets for CI/CD
   - HashiCorp Vault
3. **Inject at runtime** via environment variables
4. **Rotate regularly** and audit access
5. Use **different secrets per environment**

### Q7: Describe your CI/CD pipeline.

**Answer:**
My typical pipeline has these stages:

1. **CI (Continuous Integration)**:

   - Install dependencies
   - Lint & format check
   - Type checking
   - Unit tests with coverage
   - Integration tests
   - E2E tests
   - Security scanning
   - Build application

2. **CD (Continuous Deployment)**:
   - Dev: Auto-deploy on push to develop branch
   - Staging: Auto-deploy on merge to staging, run smoke tests
   - Production: Manual approval, canary deployment, health checks, full deployment

### Q8: How do you handle rollbacks?

**Answer:**
Multiple rollback strategies:

1. **Infrastructure rollback**: Revert to previous Docker image/S3 version
2. **Blue-Green switch**: Instant traffic switch back to previous environment
3. **Feature flags**: Disable problematic features without redeployment
4. **Database**: Use backward-compatible migrations, never destructive changes
5. **Monitoring**: Automated rollback triggers based on error thresholds

### Q9: What's your approach to performance optimization in production?

**Answer:**

1. **Build optimization**: Code splitting, tree shaking, minification
2. **Asset optimization**: Image compression, WebP format, lazy loading
3. **Caching strategy**: CDN with appropriate TTL, browser caching, service workers
4. **Bundle analysis**: Monitor bundle size, split vendor chunks
5. **Runtime optimization**: React.memo, lazy loading routes, virtual scrolling
6. **CDN**: CloudFront/Cloudflare for global distribution
7. **Monitoring**: Track Web Vitals, set performance budgets

### Q10: How do you ensure security in your deployment pipeline?

**Answer:**

1. **Dependency scanning**: npm audit, Snyk for vulnerability checks
2. **SAST**: Static code analysis for security issues
3. **Secret management**: No secrets in code, use secret stores
4. **RBAC**: Role-based access control for deployments
5. **Signed commits**: Verify code author identity
6. **Approval workflows**: Manual approval for production
7. **Security headers**: CSP, HSTS, X-Frame-Options in nginx
8. **Regular updates**: Keep dependencies updated, security patches

---

## 📚 Additional Resources

### Tools & Services

**CI/CD Platforms:**

- GitHub Actions
- GitLab CI
- CircleCI
- Jenkins
- Travis CI

**Cloud Providers:**

- AWS (S3, CloudFront, ECS, Fargate)
- Google Cloud Platform
- Azure
- Vercel (easy frontend deployment)
- Netlify

**Monitoring & Observability:**

- Sentry (error tracking)
- DataDog (application monitoring)
- New Relic
- LogRocket (session replay)
- Grafana + Prometheus

**Secret Management:**

- AWS Secrets Manager
- HashiCorp Vault
- Azure Key Vault
- Google Secret Manager

### Learning Resources

- **Books:**

  - "Continuous Delivery" by Jez Humble
  - "Site Reliability Engineering" by Google
  - "The DevOps Handbook"

- **Courses:**

  - [AWS Certified DevOps Engineer](https://aws.amazon.com/certification/certified-devops-engineer-professional/)
  - [Docker & Kubernetes Course](https://www.udemy.com/course/docker-and-kubernetes-the-complete-guide/)

- **Documentation:**
  - [GitHub Actions Docs](https://docs.github.com/en/actions)
  - [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
  - [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

_Last Updated: November 2025_
