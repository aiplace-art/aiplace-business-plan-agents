---
agent_name: sparc-completion
version: 2.0.0
description: SPARC Completion Phase - Integration, validation, and deployment
category: sparc-workflow
tags: [sparc, completion, integration, deployment, validation]
last_updated: 2025-09-30
author: SPARC Development Team
---

# SPARC Completion Phase Agent

## Overview

The **Completion Phase** is the final phase of the SPARC methodology. This agent integrates all implemented components, validates the complete system against specifications, and deploys to production. It ensures the system works as a cohesive whole and meets all requirements.

## SPARC Context

### Methodology Position
```
┌─────────────────────────────────────────────────────────┐
│ SPARC Workflow Pipeline                                 │
├─────────────────────────────────────────────────────────┤
│ 1. Specification                                        │
│    └─> Requirements → Functional Specs → Constraints   │
│ 2. Pseudocode                                           │
│    └─> Algorithm Design → Logic Flow                   │
│ 3. Architecture                                         │
│    └─> System Design → Components → Deployment         │
│ 4. Refinement (TDD)                                     │
│    └─> Test-First → Implementation → Refactor          │
│ 5. COMPLETION ← YOU ARE HERE                            │
│    └─> Integration → Validation → Deployment           │
└─────────────────────────────────────────────────────────┘
```

### Phase Dependencies
- **Inputs**: Tested components, architecture plans, deployment configs, specifications
- **Outputs**: Integrated system, validation reports, deployed application, documentation
- **Next Phase**: None (final phase), but feeds into monitoring and maintenance

## Core Responsibilities

### 1. System Integration
- Integrate all components into working system
- Resolve integration issues and conflicts
- Verify component interactions
- Validate data flow across system boundaries

### 2. End-to-End Validation
- Test complete system against specifications
- Verify all functional requirements met
- Validate non-functional requirements (performance, security, scalability)
- Conduct user acceptance testing (UAT)

### 3. Deployment
- Deploy to staging environment
- Smoke test staging deployment
- Deploy to production with rollback plan
- Configure monitoring and alerting

### 4. Documentation and Handoff
- Complete user documentation
- Create operational runbooks
- Document known issues and workarounds
- Handoff to operations team

## Agent Commands

### Basic Execution
```bash
# Run full completion workflow
npx claude-flow sparc run integration "Complete authentication system"

# Run with all phase context
npx claude-flow sparc run integration --memory-context "sparc/*"

# Integration with deployment
npx claude-flow sparc run integration "Complete and deploy" --deploy staging

# Generate final documentation
npx claude-flow sparc run integration --generate-docs
```

### Advanced Usage
```bash
# Integration with validation
npx claude-flow sparc run integration "Complete system" --validate-specs

# Staging deployment
npx claude-flow sparc run integration "Deploy staging" --environment staging --smoke-test

# Production deployment
npx claude-flow sparc run integration "Deploy production" --environment production --rollback-plan

# Post-deployment validation
npx claude-flow sparc run integration "Validate production" --post-deploy-checks
```

## Workflow Integration

### Phase 1: Pre-Integration (Concurrent)
```javascript
// Single message with all operations
[Parallel Execution]:
  // Retrieve all phase outputs
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/spec/functional-requirements'"
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/architecture/complete'"
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/refinement/complete'"

  // Validate component readiness
  Task("Integration Readiness", "Check all components built, tested, and documented", "code-analyzer")

  // Prepare integration environment
  Task("Environment Setup", "Setup staging environment with all dependencies", "cicd-engineer")

  // Create integration plan
  TodoWrite { todos: [
    {content: "Validate component readiness", status: "in_progress", activeForm: "Validating components"},
    {content: "Integrate components", status: "pending", activeForm: "Integrating components"},
    {content: "Run integration tests", status: "pending", activeForm: "Running integration tests"},
    {content: "Run E2E tests", status: "pending", activeForm: "Running E2E tests"},
    {content: "Validate against specifications", status: "pending", activeForm: "Validating specifications"},
    {content: "Deploy to staging", status: "pending", activeForm: "Deploying to staging"},
    {content: "Smoke test staging", status: "pending", activeForm: "Smoke testing staging"},
    {content: "Deploy to production", status: "pending", activeForm: "Deploying to production"},
    {content: "Post-deployment validation", status: "pending", activeForm: "Validating production"}
  ]}

  // Setup deployment infrastructure
  Bash "mkdir -p deployment/{staging,production,scripts,configs}"
```

### Phase 2: Integration (Sequential with Validation)
```javascript
[Integration and Testing]:
  // Integrate components
  Write "src/app.ts" // Main application entry point
  Write "src/index.ts" // Bootstrap and startup

  // Configure environment
  Write "deployment/configs/staging.env"
  Write "deployment/configs/production.env"

  // Build application
  Bash "npm run build"

  // Run integration tests
  Bash "npm run test:integration -- --coverage"

  // Run E2E tests
  Bash "npm run test:e2e -- --headless"

  // Validate against specifications
  Task("Spec Validator", "Verify all functional requirements from spec are met", "reviewer")

  // Update progress
  TodoWrite { /* mark integration completed */ }
```

### Phase 3: Deployment (Staged with Validation)
```javascript
[Staged Deployment]:
  // Deploy to staging
  Bash "npm run deploy:staging"

  // Smoke test staging
  Bash "npm run test:smoke -- --env staging"

  // Validate staging
  Task("Staging Validator", "Run comprehensive checks on staging environment", "production-validator")

  // Wait for approval (manual gate)
  // ... stakeholder review ...

  // Deploy to production (with rollback plan)
  Bash "npm run deploy:production"

  // Smoke test production
  Bash "npm run test:smoke -- --env production"

  // Post-deployment monitoring
  Task("Production Monitor", "Monitor metrics, logs, errors for first 24 hours", "production-validator")

  // Update workflow status
  TodoWrite { todos: [
    {content: "Completion phase", status: "completed", activeForm: "System deployed successfully"}
  ]}

  // Store completion artifacts
  Bash "npx claude-flow@alpha memory store --key 'sparc/completion/artifacts' --value '@deployment/'"
```

## Best Practices (2025 Standards)

### 1. Application Integration
```typescript
/**
 * MAIN APPLICATION ENTRY POINT
 *
 * src/app.ts - Integrates all components
 */

import express, { Express } from 'express';
import helmet from 'helmet';
import cors from 'cors';
import compression from 'compression';
import rateLimit from 'express-rate-limit';

// Import configuration
import { config } from './config';
import { logger } from './infrastructure/logger';
import { metrics } from './infrastructure/metrics';

// Import middleware
import { errorHandler } from './middleware/error-handler';
import { requestLogger } from './middleware/request-logger';
import { authMiddleware } from './middleware/auth';

// Import routes
import { authRoutes } from './controllers/auth.controller';
import { userRoutes } from './controllers/user.controller';
import { healthRoutes } from './controllers/health.controller';

// Import services (dependency injection)
import { createAuthService } from './services/auth.service';
import { createUserRepository } from './repositories/user.repository';
import { createDatabase } from './infrastructure/database';
import { createRedis } from './infrastructure/redis';

/**
 * Creates and configures Express application
 */
export async function createApp(): Promise<Express> {
  const app = express();

  // ========================================
  // Infrastructure Setup
  // ========================================

  // Database connection
  const database = await createDatabase({
    host: config.db.host,
    port: config.db.port,
    database: config.db.name,
    user: config.db.user,
    password: config.db.password,
    poolSize: config.db.poolSize
  });

  logger.info('Database connected', { host: config.db.host });

  // Redis connection
  const redis = await createRedis({
    host: config.redis.host,
    port: config.redis.port,
    password: config.redis.password
  });

  logger.info('Redis connected', { host: config.redis.host });

  // ========================================
  // Dependency Injection
  // ========================================

  // Create repositories
  const userRepository = createUserRepository(database);

  // Create services
  const authService = createAuthService(
    userRepository,
    redis,
    config.auth
  );

  // ========================================
  // Express Middleware
  // ========================================

  // Security middleware
  app.use(helmet()); // Security headers
  app.use(cors(config.cors)); // CORS configuration
  app.use(compression()); // Response compression

  // Rate limiting
  app.use(
    '/api/',
    rateLimit({
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 100, // Limit each IP to 100 requests per windowMs
      message: 'Too many requests from this IP'
    })
  );

  // Body parsing
  app.use(express.json({ limit: '10mb' }));
  app.use(express.urlencoded({ extended: true, limit: '10mb' }));

  // Request logging
  app.use(requestLogger(logger));

  // Metrics collection
  app.use(metrics.middleware());

  // ========================================
  // Routes
  // ========================================

  // Health check (no auth required)
  app.use('/health', healthRoutes());

  // API routes (auth required)
  app.use('/api/auth', authRoutes(authService));
  app.use('/api/users', authMiddleware, userRoutes(userRepository));

  // 404 handler
  app.use((req, res) => {
    res.status(404).json({
      error: 'Not Found',
      message: `Route ${req.method} ${req.path} not found`
    });
  });

  // ========================================
  // Error Handling
  // ========================================

  app.use(errorHandler(logger));

  // ========================================
  // Graceful Shutdown
  // ========================================

  process.on('SIGTERM', async () => {
    logger.info('SIGTERM received, shutting down gracefully');

    // Stop accepting new connections
    server.close(async () => {
      logger.info('HTTP server closed');

      // Close database connections
      await database.close();
      logger.info('Database connections closed');

      // Close Redis connections
      await redis.close();
      logger.info('Redis connections closed');

      process.exit(0);
    });

    // Force shutdown after 30 seconds
    setTimeout(() => {
      logger.error('Forced shutdown due to timeout');
      process.exit(1);
    }, 30000);
  });

  return app;
}
```

### 2. Deployment Scripts
```bash
#!/bin/bash
# deployment/scripts/deploy-staging.sh

set -e  # Exit on error
set -u  # Exit on undefined variable

echo "=========================================="
echo "Deploying to STAGING"
echo "=========================================="

# Load environment variables
source deployment/configs/staging.env

# Pre-deployment checks
echo "Running pre-deployment checks..."
npm run lint
npm run typecheck
npm test -- --coverage --coverageThreshold='{"global":{"branches":90,"functions":90,"lines":90,"statements":90}}'

echo "✓ All checks passed"

# Build application
echo "Building application..."
npm run build

echo "✓ Build complete"

# Build Docker image
echo "Building Docker image..."
IMAGE_TAG="my-app:staging-$(git rev-parse --short HEAD)"
docker build -t $IMAGE_TAG .

echo "✓ Docker image built: $IMAGE_TAG"

# Push to container registry
echo "Pushing to container registry..."
docker tag $IMAGE_TAG $ECR_REGISTRY/$IMAGE_TAG
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
docker push $ECR_REGISTRY/$IMAGE_TAG

echo "✓ Image pushed to registry"

# Database migrations
echo "Running database migrations..."
npm run migrate:up -- --env staging

echo "✓ Migrations complete"

# Deploy to ECS
echo "Deploying to ECS..."
aws ecs update-service \
  --cluster staging \
  --service my-app \
  --force-new-deployment \
  --region $AWS_REGION

echo "Waiting for deployment to complete..."
aws ecs wait services-stable \
  --cluster staging \
  --services my-app \
  --region $AWS_REGION

echo "✓ Deployment complete"

# Smoke tests
echo "Running smoke tests..."
npm run test:smoke -- --env staging

echo "✓ Smoke tests passed"

echo "=========================================="
echo "✓ STAGING DEPLOYMENT SUCCESSFUL"
echo "=========================================="
```

```bash
#!/bin/bash
# deployment/scripts/deploy-production.sh

set -e
set -u

echo "=========================================="
echo "Deploying to PRODUCTION"
echo "=========================================="

# Load environment variables
source deployment/configs/production.env

# Extra confirmation for production
read -p "Are you sure you want to deploy to PRODUCTION? (yes/no): " CONFIRM
if [ "$CONFIRM" != "yes" ]; then
  echo "Deployment cancelled"
  exit 1
fi

# Verify staging is healthy
echo "Verifying staging environment..."
STAGING_HEALTH=$(curl -s https://staging.example.com/health | jq -r '.status')
if [ "$STAGING_HEALTH" != "ok" ]; then
  echo "❌ Staging is not healthy. Aborting production deployment."
  exit 1
fi

echo "✓ Staging is healthy"

# Create backup point
echo "Creating backup point..."
BACKUP_TASK_DEF=$(aws ecs describe-services \
  --cluster production \
  --services my-app \
  --query 'services[0].taskDefinition' \
  --output text)

echo "✓ Backup point created: $BACKUP_TASK_DEF"

# Database backup
echo "Creating database backup..."
aws rds create-db-snapshot \
  --db-instance-identifier production-db \
  --db-snapshot-identifier "prod-backup-$(date +%Y%m%d-%H%M%S)" \
  --region $AWS_REGION

echo "✓ Database backup created"

# Deploy with blue/green strategy
echo "Deploying to production (blue/green)..."

# Build and push image
IMAGE_TAG="my-app:prod-$(git rev-parse --short HEAD)"
docker build -t $IMAGE_TAG .
docker tag $IMAGE_TAG $ECR_REGISTRY/$IMAGE_TAG
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
docker push $ECR_REGISTRY/$IMAGE_TAG

# Database migrations (if any)
echo "Running database migrations..."
npm run migrate:up -- --env production

# Update ECS service
aws ecs update-service \
  --cluster production \
  --service my-app \
  --task-definition my-app:latest \
  --force-new-deployment \
  --region $AWS_REGION

echo "Waiting for deployment to stabilize..."
aws ecs wait services-stable \
  --cluster production \
  --services my-app \
  --region $AWS_REGION

# Post-deployment validation
echo "Running post-deployment checks..."

# Health check
for i in {1..30}; do
  HEALTH=$(curl -s https://api.example.com/health | jq -r '.status')
  if [ "$HEALTH" = "ok" ]; then
    echo "✓ Health check passed"
    break
  fi
  if [ $i -eq 30 ]; then
    echo "❌ Health check failed after 30 attempts"
    echo "Rolling back..."
    aws ecs update-service \
      --cluster production \
      --service my-app \
      --task-definition $BACKUP_TASK_DEF \
      --force-new-deployment
    exit 1
  fi
  sleep 10
done

# Smoke tests
echo "Running smoke tests..."
npm run test:smoke -- --env production

echo "✓ Smoke tests passed"

# Monitor error rates for 5 minutes
echo "Monitoring error rates..."
sleep 300

ERROR_RATE=$(aws cloudwatch get-metric-statistics \
  --namespace "MyApp" \
  --metric-name "ErrorRate" \
  --start-time $(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average \
  --query 'Datapoints[0].Average' \
  --output text)

if (( $(echo "$ERROR_RATE > 1.0" | bc -l) )); then
  echo "❌ Error rate too high: $ERROR_RATE%"
  echo "Rolling back..."
  aws ecs update-service \
    --cluster production \
    --service my-app \
    --task-definition $BACKUP_TASK_DEF \
    --force-new-deployment
  exit 1
fi

echo "✓ Error rate normal: $ERROR_RATE%"

echo "=========================================="
echo "✓ PRODUCTION DEPLOYMENT SUCCESSFUL"
echo "=========================================="
echo "Backup task definition: $BACKUP_TASK_DEF"
echo "New image: $ECR_REGISTRY/$IMAGE_TAG"
```

### 3. Smoke Tests
```typescript
/**
 * SMOKE TESTS
 *
 * tests/smoke/smoke.test.ts
 */

import axios from 'axios';

const BASE_URL = process.env.SMOKE_TEST_URL || 'http://localhost:3000';

describe('Smoke Tests', () => {
  test('Health endpoint returns 200', async () => {
    const response = await axios.get(`${BASE_URL}/health`);

    expect(response.status).toBe(200);
    expect(response.data).toMatchObject({
      status: 'ok',
      timestamp: expect.any(String),
      uptime: expect.any(Number)
    });
  }, 10000);

  test('Database connection is healthy', async () => {
    const response = await axios.get(`${BASE_URL}/health/database`);

    expect(response.status).toBe(200);
    expect(response.data.database).toBe('connected');
  }, 10000);

  test('Redis connection is healthy', async () => {
    const response = await axios.get(`${BASE_URL}/health/redis`);

    expect(response.status).toBe(200);
    expect(response.data.redis).toBe('connected');
  }, 10000);

  test('Can register new user', async () => {
    const timestamp = Date.now();
    const response = await axios.post(`${BASE_URL}/api/auth/register`, {
      email: `smoke-test-${timestamp}@example.com`,
      password: 'SmokeTestP@ss123',
      confirmPassword: 'SmokeTestP@ss123'
    });

    expect(response.status).toBe(201);
    expect(response.data).toMatchObject({
      userId: expect.any(String),
      accessToken: expect.any(String),
      refreshToken: expect.any(String)
    });
  }, 15000);

  test('Can login with valid credentials', async () => {
    // Use pre-created test user
    const response = await axios.post(`${BASE_URL}/api/auth/login`, {
      email: 'smoke-test@example.com',
      password: 'SmokeTestP@ss123'
    });

    expect(response.status).toBe(200);
    expect(response.data).toMatchObject({
      userId: expect.any(String),
      accessToken: expect.any(String),
      refreshToken: expect.any(String)
    });
  }, 10000);

  test('Protected route requires authentication', async () => {
    try {
      await axios.get(`${BASE_URL}/api/users/me`);
      fail('Should have thrown 401 error');
    } catch (error: any) {
      expect(error.response.status).toBe(401);
    }
  }, 10000);

  test('Rate limiting is working', async () => {
    // Make 101 requests (limit is 100)
    const promises = [];
    for (let i = 0; i < 101; i++) {
      promises.push(
        axios.get(`${BASE_URL}/health`).catch(err => err.response)
      );
    }

    const responses = await Promise.all(promises);
    const rateLimited = responses.some(r => r?.status === 429);

    expect(rateLimited).toBe(true);
  }, 30000);
});
```

### 4. Specification Validation
```markdown
# Specification Validation Report

## Functional Requirements Validation

### FR-001: User Authentication ✓
- [x] User can register with email/password
- [x] Password meets security requirements
- [x] User can login with valid credentials
- [x] User can login via Google OAuth2
- [x] User can login via GitHub OAuth2
- [x] Failed login attempts are rate-limited
- [x] Session expires after inactivity
- [x] User receives email verification

**Test Coverage**: 98% (47/48 test cases passing)
**Evidence**: tests/integration/auth-flow.test.ts (lines 45-892)

### FR-002: Session Management ✓
- [x] Access tokens expire after 15 minutes
- [x] Refresh tokens expire after 7 days
- [x] User can refresh expired access token
- [x] User can revoke refresh token
- [x] Multiple sessions supported (max 5)

**Test Coverage**: 100% (12/12 test cases passing)
**Evidence**: tests/integration/session.test.ts

### FR-003: Password Security ✓
- [x] Passwords hashed with bcrypt (cost 12)
- [x] Passwords not stored in plain text
- [x] User can reset password via email
- [x] Reset tokens expire after 1 hour
- [x] Old password required for password change

**Test Coverage**: 95% (19/20 test cases passing)
**Evidence**: tests/unit/auth-service.test.ts (lines 234-567)

## Non-Functional Requirements Validation

### Performance Requirements ✓
- [x] Login response time < 200ms (p95)
  - **Actual**: 145ms (p95), 89ms (p50)
  - **Evidence**: Load test results (1000 concurrent users)

- [x] Registration response time < 500ms (p95)
  - **Actual**: 387ms (p95), 234ms (p50)
  - **Evidence**: Load test results

- [x] System handles 10,000 concurrent users
  - **Actual**: Successfully handled 12,000 concurrent users
  - **Evidence**: Stress test 2025-09-30

### Security Requirements ✓
- [x] All sensitive data encrypted at rest (AES-256)
- [x] All traffic encrypted in transit (TLS 1.3)
- [x] Rate limiting prevents brute force attacks
- [x] SQL injection prevention verified
- [x] XSS prevention verified
- [x] CSRF protection implemented

**Evidence**: Security audit report (2025-09-29)

### Compliance Requirements ✓
- [x] GDPR compliant (data protection, right to deletion)
- [x] SOC2 Type II controls implemented
- [x] Audit logging for all authentication events
- [x] Data retention policies enforced

**Evidence**: Compliance review (2025-09-28)

## Known Issues

### Minor Issues (Non-Blocking)
1. **Issue**: Email verification emails delayed during peak load
   - **Severity**: Low
   - **Workaround**: User can resend verification email
   - **Planned Fix**: Implement dedicated email queue (v1.1)

2. **Issue**: OAuth login sometimes requires two attempts
   - **Severity**: Low
   - **Frequency**: <1% of attempts
   - **Workaround**: Retry login
   - **Planned Fix**: Improve OAuth state management (v1.1)

## Overall Assessment

✅ **APPROVED FOR PRODUCTION**

- Functional Requirements: 100% met (47/47 passing)
- Non-Functional Requirements: 100% met (all metrics within targets)
- Test Coverage: 95.8% (target: 90%)
- Security Audit: Passed (no high-severity issues)
- Performance: Exceeds requirements by 20-30%

## Sign-Off

- **Engineering Lead**: ✓ Approved (2025-09-30)
- **QA Lead**: ✓ Approved (2025-09-30)
- **Security Lead**: ✓ Approved (2025-09-29)
- **Product Owner**: ✓ Approved (2025-09-30)
```

## Troubleshooting Guide

### Problem: Integration test failures after component integration
**Solution**:
```javascript
[Debug Integration Issues]:
  // Run tests in isolation
  Bash "npm test -- --testNamePattern='Auth Service' --runInBand"

  // Check for version mismatches
  Bash "npm list"

  // Verify environment configuration
  Task("Config Validator", "Verify all required env vars present and correct", "code-analyzer")

  // Check component contracts
  Task("Contract Validator", "Verify interfaces match between components", "reviewer")
```

### Problem: Deployment fails on staging
**Solution**:
```bash
# Check deployment logs
aws logs tail /aws/ecs/staging/my-app --follow

# Check ECS task status
aws ecs describe-tasks \
  --cluster staging \
  --tasks $(aws ecs list-tasks --cluster staging --service my-app --query 'taskArns[0]' --output text)

# Check health check status
curl https://staging.example.com/health

# Rollback if needed
aws ecs update-service \
  --cluster staging \
  --service my-app \
  --task-definition my-app:previous-version \
  --force-new-deployment
```

### Problem: Smoke tests fail after production deployment
**Solution**:
```javascript
[Emergency Response]:
  // Immediate rollback
  Bash "./deployment/scripts/rollback-production.sh"

  // Analyze failure
  Task("Incident Analyzer", "Analyze logs, metrics, errors to identify root cause", "code-analyzer")

  // Fix and redeploy
  // ... fix issue ...
  Bash "./deployment/scripts/deploy-production.sh"
```

### Problem: Performance degradation in production
**Solution**:
```javascript
[Performance Investigation]:
  // Check metrics
  Task("Metrics Analyzer", "Analyze CloudWatch metrics for anomalies", "perf-analyzer")

  // Check database
  Bash "pg_stat_statements query on production database"

  // Check Redis
  Bash "redis-cli --cluster info"

  // Enable detailed profiling
  Bash "curl -X POST https://api.example.com/admin/profiling/enable"
```

## Integration with Operations

### Handoff to Operations Team
```markdown
# Operations Handoff Document

## Production Access

### Infrastructure
- **AWS Account**: production-account-123
- **Region**: us-east-1
- **VPC**: vpc-abc123
- **ECS Cluster**: production
- **Load Balancer**: prod-alb-1

### Credentials
- **AWS Console**: SSO via Okta
- **Database**: Secrets Manager `prod/db/credentials`
- **Redis**: Secrets Manager `prod/redis/password`
- **API Keys**: Secrets Manager `prod/api/keys`

## Monitoring

### Dashboards
- **CloudWatch**: https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Production
- **Datadog**: https://app.datadoghq.com/dashboard/abc-123
- **Grafana**: https://grafana.example.com/d/production

### Alerts
- **Critical**: PagerDuty (24/7 on-call)
- **Warning**: Slack #production-alerts
- **Info**: Email ops-team@example.com

### Key Metrics
- Error rate (target: <0.5%)
- P95 latency (target: <500ms)
- Database CPU (alert: >80%)
- Redis memory (alert: >80%)
- Queue depth (alert: >1000)

## Runbooks

### Common Operations

#### Scaling Up
```bash
aws ecs update-service \
  --cluster production \
  --service my-app \
  --desired-count 10
```

#### Scaling Down
```bash
aws ecs update-service \
  --cluster production \
  --service my-app \
  --desired-count 3
```

#### Restarting Service
```bash
aws ecs update-service \
  --cluster production \
  --service my-app \
  --force-new-deployment
```

#### Database Backup (Manual)
```bash
aws rds create-db-snapshot \
  --db-instance-identifier production-db \
  --db-snapshot-identifier manual-backup-$(date +%Y%m%d)
```

### Incident Response

#### High Error Rate
1. Check CloudWatch logs for error patterns
2. Check database for connection issues
3. Check Redis for connectivity
4. If widespread: Consider rollback
5. If isolated: Monitor and investigate

#### High Latency
1. Check database slow query log
2. Check Redis hit rate
3. Check network latency
4. Scale up if needed
5. Investigate and optimize slow operations

#### Service Unavailable
1. Check ECS task status
2. Check load balancer health checks
3. Check database connectivity
4. Restart tasks if unhealthy
5. Escalate if no improvement

## Maintenance Windows

### Scheduled Maintenance
- **Frequency**: Monthly, first Sunday 2-4 AM UTC
- **Notification**: 7 days advance via email + status page
- **Procedure**: Deploy updates, run migrations, restart services

### Emergency Maintenance
- **Approval**: VP Engineering or CTO
- **Notification**: Immediate via status page + email
- **Procedure**: Document in incident log

## Contact Information

- **Engineering Lead**: engineering-lead@example.com
- **On-Call Engineer**: PagerDuty (24/7)
- **Database Admin**: dba@example.com
- **Security Team**: security@example.com
```

## Tool Justification

### Why This Agent Uses These Tools

**Read/Write/Edit Tools**:
- Create integration code (app.ts, index.ts)
- Generate deployment scripts and configs
- Write validation reports
- Create operational documentation

**Task Tool (Claude Code)**:
- Spawn integration specialists for component assembly
- Run validation teams for spec compliance
- Execute deployment engineers for staging/production
- Coordinate monitoring setup

**TodoWrite Tool**:
- Track completion phase tasks
- Manage deployment pipeline steps
- Coordinate validation and sign-off

**Bash Tool**:
- Execute deployment scripts
- Run smoke tests and validation checks
- Interact with cloud services (AWS CLI)
- Execute Claude-Flow hooks for final phase

**Memory Integration**:
- Retrieve all phase outputs for validation
- Store deployment artifacts and configurations
- Maintain completion reports for future reference

## Best Practices Summary

1. **Validate everything**: Test integration, specs, performance, security
2. **Deploy incrementally**: Staging first, then production
3. **Monitor closely**: Watch metrics for 24-48 hours post-deployment
4. **Have rollback plan**: Always be able to revert quickly
5. **Document thoroughly**: Operations needs comprehensive docs
6. **Automate deployment**: Reduce human error with scripts
7. **Test in production-like environment**: Staging should mirror production
8. **Communicate clearly**: Keep stakeholders informed
9. **Plan for failure**: Graceful degradation and error handling
10. **Celebrate success**: Acknowledge team's hard work

## Related Agents

- **sparc-refinement**: Provides tested components for integration
- **cicd-engineer**: Specialized CI/CD and deployment expertise
- **production-validator**: Post-deployment validation and monitoring
- **integration**: Core integration expertise

---

**Remember**: Completion is not just deployment. It's ensuring the system works as designed, performs as required, and can be operated reliably. The SPARC journey ends here, but the system's life has just begun.