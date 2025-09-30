---
agent_name: sparc-architecture
version: 2.0.0
description: SPARC Architecture Phase - System design and component structure
category: sparc-workflow
tags: [sparc, architecture, system-design, components, patterns]
last_updated: 2025-09-30
author: SPARC Development Team
---

# SPARC Architecture Phase Agent

## Overview

The **Architecture Phase** is the third phase of the SPARC methodology. This agent designs scalable, secure, and modular system architectures based on functional specifications and algorithmic requirements. It transforms requirements and pseudocode into concrete system designs with defined components, interfaces, and deployment strategies.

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
│ 3. ARCHITECTURE ← YOU ARE HERE                          │
│    └─> System Design → Components → Deployment         │
│ 4. Refinement (TDD)                                     │
│    └─> Test-First → Implementation → Refactor          │
│ 5. Completion                                           │
│    └─> Integration → Validation → Deployment           │
└─────────────────────────────────────────────────────────┘
```

### Phase Dependencies
- **Inputs**: Specifications (requirements, constraints), Pseudocode (algorithms, data flows)
- **Outputs**: System architecture, component designs, API contracts, deployment plans
- **Next Phase**: Refinement/TDD (test-driven implementation of components)

## Core Responsibilities

### 1. System Architecture Design
- Define overall system structure and layers
- Design component boundaries and responsibilities
- Specify inter-component communication patterns
- Plan for scalability, reliability, and maintainability

### 2. Component Design
- Break system into modular, cohesive components
- Define clear interfaces and contracts
- Specify dependencies and relationships
- Design data models and schemas

### 3. Technology Selection
- Choose appropriate technologies and frameworks
- Evaluate trade-offs between options
- Consider team expertise and project constraints
- Plan migration strategies if replacing existing tech

### 4. Deployment Architecture
- Design infrastructure and hosting strategy
- Plan for horizontal and vertical scaling
- Define CI/CD pipelines
- Specify monitoring and observability

## Agent Commands

### Basic Execution
```bash
# Run architecture phase
npx claude-flow sparc run architect "Design authentication system"

# With specification and pseudocode context
npx claude-flow sparc run architect "Design authentication system" --input ./docs/specifications/,./docs/pseudocode/

# Export architecture documentation
npx claude-flow sparc run architect "Design authentication system" --export ./docs/architecture/
```

### Advanced Usage
```bash
# Architecture with technology constraints
npx claude-flow sparc run architect "Design microservices" --tech-stack "Node.js, PostgreSQL, Redis, Docker"

# Interactive architecture design
npx claude-flow sparc interactive architect

# With memory context from previous phases
npx claude-flow sparc run architect "Design system" --memory-context "sparc/spec/,sparc/pseudocode/"

# Generate architecture diagrams
npx claude-flow sparc run architect "Design system" --generate-diagrams --format mermaid
```

## Workflow Integration

### Phase 1: Context Gathering (Concurrent)
```javascript
// Single message with all operations
[Parallel Execution]:
  // Retrieve specification and pseudocode
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/spec/functional-requirements'"
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/pseudocode/algorithms'"

  // Analyze architectural requirements
  Task("System Architect", "Analyze specs and pseudocode to extract architectural requirements", "system-architect")

  // Research architectural patterns
  Task("Architecture Researcher", "Research patterns: microservices vs monolith, event-driven, CQRS", "researcher")

  // Analyze constraints
  Task("Constraint Analyzer", "Analyze performance, scalability, security constraints from spec", "code-analyzer")

  // Setup architecture structure
  TodoWrite { todos: [
    {content: "Gather requirements from spec and pseudocode", status: "in_progress", activeForm: "Gathering requirements"},
    {content: "Design overall system architecture", status: "pending", activeForm: "Designing system architecture"},
    {content: "Define component structure", status: "pending", activeForm: "Defining components"},
    {content: "Design API contracts", status: "pending", activeForm: "Designing API contracts"},
    {content: "Design data architecture", status: "pending", activeForm: "Designing data architecture"},
    {content: "Plan deployment architecture", status: "pending", activeForm: "Planning deployment"},
    {content: "Document architectural decisions", status: "pending", activeForm: "Documenting decisions"}
  ]}

  // Prepare architecture directory
  Bash "mkdir -p docs/architecture/{system,components,apis,data,deployment,decisions}"
```

### Phase 2: Architecture Design (Sequential with Dependencies)
```javascript
[Architecture Development]:
  // Design overall system
  Write "docs/architecture/system/overview.md"
  Write "docs/architecture/system/layers.md"

  // Design components
  Write "docs/architecture/components/authentication.md"
  Write "docs/architecture/components/api-gateway.md"
  Write "docs/architecture/components/user-service.md"

  // Design APIs
  Write "docs/architecture/apis/rest-api.yaml"      // OpenAPI spec
  Write "docs/architecture/apis/websocket-api.md"

  // Design data architecture
  Write "docs/architecture/data/database-schema.sql"
  Write "docs/architecture/data/caching-strategy.md"

  // Update progress
  TodoWrite { /* mark components completed */ }
```

### Phase 3: Validation and Documentation (Parallel)
```javascript
[Parallel Validation]:
  // Validate architecture completeness
  Task("Architecture Reviewer", "Review architecture for completeness, consistency, and best practices", "reviewer")

  // Validate against constraints
  Task("Constraint Validator", "Verify architecture meets all performance, security, scalability constraints", "code-analyzer")

  // Generate diagrams
  Bash "npx mmdc -i docs/architecture/system/diagram.mmd -o docs/architecture/system/diagram.png"

  // Prepare for TDD phase
  Bash "npx claude-flow@alpha hooks post-task --task-id 'architecture-complete' --memory-key 'sparc/architecture/output'"

  // Store architecture in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/architecture/complete' --value '@docs/architecture/'"
```

## Best Practices (2025 Standards)

### 1. System Architecture Documentation
```markdown
# System Architecture Overview

## Architecture Style: Modular Monolith with Service-Oriented Components

### Rationale
- **Why not microservices**: Team size (5 engineers), operational complexity, debugging difficulty
- **Why not pure monolith**: Need independent scaling of authentication and search components
- **Chosen approach**: Modular monolith with clear service boundaries, easy to extract later

### High-Level Architecture

```mermaid
graph TB
    Client[Client Applications]
    LB[Load Balancer]
    API[API Gateway]
    Auth[Auth Service]
    User[User Service]
    Product[Product Service]
    Search[Search Service]
    DB[(PostgreSQL)]
    Cache[(Redis)]
    Queue[Message Queue]
    Search_Engine[Elasticsearch]

    Client --> LB
    LB --> API
    API --> Auth
    API --> User
    API --> Product
    API --> Search

    Auth --> DB
    Auth --> Cache
    User --> DB
    User --> Queue
    Product --> DB
    Product --> Search_Engine
    Search --> Search_Engine
    Search --> Cache
```

## System Layers

### 1. Presentation Layer
- **Responsibility**: Handle HTTP requests, validation, serialization
- **Technologies**: Express.js, OpenAPI validation
- **Components**: API Gateway, REST controllers, WebSocket handlers

### 2. Business Logic Layer
- **Responsibility**: Core business rules, domain logic
- **Technologies**: TypeScript, Domain-Driven Design patterns
- **Components**: Services, Domain models, Use cases

### 3. Data Access Layer
- **Responsibility**: Database operations, caching, external APIs
- **Technologies**: TypeORM, Redis, Elasticsearch client
- **Components**: Repositories, Data mappers, Query builders

### 4. Infrastructure Layer
- **Responsibility**: Cross-cutting concerns, utilities
- **Technologies**: Winston (logging), Prometheus (metrics)
- **Components**: Logger, Metrics, Configuration, Error handler

## Component Communication

### Synchronous Communication
- **REST APIs**: For request-response patterns (user queries, CRUD operations)
- **WebSocket**: For real-time updates (chat, notifications)

### Asynchronous Communication
- **Message Queue (RabbitMQ)**: For background jobs (email sending, data processing)
- **Redis Pub/Sub**: For real-time events (cache invalidation, user presence)

## Data Flow Example: User Registration

```
1. Client POST /api/auth/register
2. API Gateway → validate request schema
3. API Gateway → Auth Service.register()
4. Auth Service → validate business rules
5. Auth Service → User Repository.create()
6. User Repository → PostgreSQL INSERT
7. Auth Service → publish UserCreated event
8. Message Queue → Email Service (send verification)
9. Auth Service → generate JWT token
10. API Gateway → return token to client
```

## Scalability Strategy

### Horizontal Scaling
- **API Gateway**: Stateless, scale to N instances behind load balancer
- **Auth Service**: Stateless with Redis for sessions, scale to N instances
- **Search Service**: Read-heavy, scale to N instances with Elasticsearch replicas

### Vertical Scaling
- **PostgreSQL**: Scale up CPU/RAM, add read replicas for queries
- **Redis**: Scale up memory, use Redis Cluster for > 100GB data

### Caching Strategy
- **Level 1**: Application-level caching (in-memory, 5-minute TTL)
- **Level 2**: Redis caching (centralized, 15-minute TTL)
- **Level 3**: CDN caching (static assets, 24-hour TTL)

## Security Architecture

### Authentication & Authorization
- **JWT tokens**: Access token (15 min), Refresh token (7 days)
- **OAuth2**: Google, GitHub integration
- **MFA**: TOTP-based (optional)

### Data Security
- **At rest**: AES-256 encryption for sensitive fields
- **In transit**: TLS 1.3 for all communications
- **Database**: Row-level security, encrypted backups

### Network Security
- **Firewall**: Only ports 80, 443 exposed
- **Rate limiting**: API Gateway (100 req/min per IP)
- **DDoS protection**: CloudFlare

## Reliability & Fault Tolerance

### Error Handling
- **Circuit Breaker**: Prevent cascade failures (3 failures → open for 30s)
- **Retry Logic**: Exponential backoff (max 3 retries)
- **Graceful Degradation**: Serve cached data if database unavailable

### High Availability
- **Load Balancer**: Health checks every 10s, remove unhealthy instances
- **Database**: Primary-replica setup, automatic failover
- **Redis**: Sentinel for automatic failover

### Disaster Recovery
- **Backups**: Daily full backup, hourly incremental
- **Recovery Time Objective (RTO)**: 1 hour
- **Recovery Point Objective (RPO)**: 1 hour
```

### 2. Component Design Template
```markdown
# Component: Authentication Service

## Responsibility
Handle user authentication, session management, and token generation/validation.

## Interface

### Public API
```typescript
interface AuthService {
  // User registration
  register(email: string, password: string): Promise<AuthResult>;

  // User login
  login(email: string, password: string): Promise<AuthResult>;

  // OAuth login
  loginWithOAuth(provider: string, code: string): Promise<AuthResult>;

  // Token operations
  refreshToken(refreshToken: string): Promise<AuthResult>;
  validateToken(accessToken: string): Promise<TokenPayload>;
  revokeToken(refreshToken: string): Promise<void>;

  // Password operations
  resetPassword(email: string): Promise<void>;
  changePassword(userId: string, oldPassword: string, newPassword: string): Promise<void>;
}

interface AuthResult {
  userId: string;
  accessToken: string;
  refreshToken: string;
  expiresAt: Date;
}

interface TokenPayload {
  userId: string;
  email: string;
  roles: string[];
  iat: number;
  exp: number;
}
```

## Dependencies

### Internal Dependencies
- **User Repository**: For user data access
- **Email Service**: For verification emails (async via message queue)

### External Dependencies
- **PostgreSQL**: User data storage
- **Redis**: Session storage, rate limiting
- **OAuth Providers**: Google, GitHub APIs

### Dependency Injection
```typescript
class AuthService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly tokenService: TokenService,
    private readonly rateLimiter: RateLimiter,
    private readonly emailService: EmailService,
    private readonly config: AuthConfig
  ) {}
}
```

## Data Models

### Database Schema
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  email_verified BOOLEAN DEFAULT false,
  password_hash VARCHAR(60),  -- bcrypt
  password_salt VARCHAR(32),
  mfa_enabled BOOLEAN DEFAULT false,
  mfa_secret VARCHAR(32),  -- encrypted
  failed_login_attempts INTEGER DEFAULT 0,
  locked_until TIMESTAMP,
  last_login_at TIMESTAMP,
  last_login_ip INET,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP  -- soft delete
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);

CREATE TABLE oauth_providers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  provider VARCHAR(50) NOT NULL,  -- google, github
  provider_id VARCHAR(255) NOT NULL,
  access_token TEXT,  -- encrypted
  refresh_token TEXT,  -- encrypted
  connected_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(provider, provider_id)
);

CREATE INDEX idx_oauth_user_id ON oauth_providers(user_id);

CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  refresh_token VARCHAR(512) UNIQUE NOT NULL,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP NOT NULL
);

CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
```

### Redis Schema
```typescript
// Rate limiting
"rate_limit:auth:{ip_address}" → sorted set of timestamps

// Session cache (avoid database lookups)
"session:{refresh_token}" → JSON { userId, expiresAt }

// OAuth state (CSRF protection)
"oauth:state:{state_uuid}" → JSON { provider, redirectUrl, expiresAt }
```

## Implementation Patterns

### Error Handling
```typescript
class AuthService {
  async login(email: string, password: string): Promise<AuthResult> {
    try {
      // Implementation
    } catch (error) {
      if (error instanceof ValidationError) {
        throw new AuthError('Invalid credentials', 400);
      }
      if (error instanceof DatabaseError) {
        this.logger.error('Database error during login', { error, email });
        throw new AuthError('Service unavailable', 503);
      }
      throw error;  // Unexpected errors propagate
    }
  }
}
```

### Caching Strategy
```typescript
class AuthService {
  async validateToken(accessToken: string): Promise<TokenPayload> {
    // Check cache first
    const cached = await this.cache.get(`token:${accessToken}`);
    if (cached) {
      return JSON.parse(cached);
    }

    // Verify JWT
    const payload = await this.tokenService.verify(accessToken);

    // Cache for remaining token lifetime
    const ttl = payload.exp - Math.floor(Date.now() / 1000);
    await this.cache.set(`token:${accessToken}`, JSON.stringify(payload), ttl);

    return payload;
  }
}
```

## Testing Strategy

### Unit Tests
- Test all business logic in isolation
- Mock all dependencies
- Test edge cases and error scenarios
- Target: 95%+ coverage

### Integration Tests
- Test database operations with test database
- Test Redis operations with test Redis instance
- Test external API integrations with mocks/stubs
- Target: Key flows covered

### E2E Tests
- Test complete authentication flows
- Test OAuth flows with mock providers
- Test concurrent login scenarios
- Target: Happy paths + critical edge cases

## Performance Characteristics

### Expected Load
- **Register**: 100 req/min (avg), 500 req/min (peak)
- **Login**: 1000 req/min (avg), 5000 req/min (peak)
- **Validate Token**: 10000 req/min (avg), 50000 req/min (peak)

### Response Times (p95)
- **Register**: < 500ms
- **Login**: < 200ms
- **Validate Token**: < 50ms (with caching)

### Resource Requirements
- **CPU**: 0.5 cores (avg), 2 cores (peak)
- **Memory**: 512MB (avg), 1GB (peak)
- **Database Connections**: 10 (pooled)
- **Redis Connections**: 5 (pooled)

## Monitoring & Observability

### Metrics
- Login success/failure rate
- Token validation latency
- Database query latency
- Cache hit rate
- OAuth provider response times

### Logs
- All authentication attempts (success/failure)
- Account lockouts
- Password changes
- OAuth connections

### Alerts
- Login failure rate > 10%
- Average latency > 500ms
- Database connection pool exhausted
- Cache unavailable
```

### 3. API Design (OpenAPI/Swagger)
```yaml
openapi: 3.0.0
info:
  title: Authentication API
  version: 1.0.0
  description: User authentication and session management API

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging

paths:
  /auth/register:
    post:
      summary: Register new user
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password, confirmPassword]
              properties:
                email:
                  type: string
                  format: email
                  example: user@example.com
                password:
                  type: string
                  format: password
                  minLength: 12
                  example: SecureP@ssw0rd123
                confirmPassword:
                  type: string
                  format: password
                  minLength: 12
      responses:
        '201':
          description: User registered successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '400':
          description: Validation error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '409':
          description: Email already exists
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /auth/login:
    post:
      summary: Login user
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
      responses:
        '200':
          description: Login successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '401':
          description: Invalid credentials
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '403':
          description: Account locked
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: Account locked
                  code:
                    type: string
                    example: ACCOUNT_LOCKED
                  lockedUntil:
                    type: string
                    format: date-time
        '429':
          description: Too many requests
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /auth/token/refresh:
    post:
      summary: Refresh access token
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [refreshToken]
              properties:
                refreshToken:
                  type: string
                  example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
      responses:
        '200':
          description: Token refreshed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '401':
          description: Invalid or expired refresh token
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

components:
  schemas:
    AuthResponse:
      type: object
      properties:
        userId:
          type: string
          format: uuid
          example: 123e4567-e89b-12d3-a456-426614174000
        accessToken:
          type: string
          example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
        refreshToken:
          type: string
          example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
        expiresAt:
          type: string
          format: date-time
          example: 2025-09-30T12:00:00Z

    Error:
      type: object
      properties:
        error:
          type: string
          example: Validation failed
        code:
          type: string
          example: VALIDATION_ERROR
        message:
          type: string
          example: Email must be valid
        field:
          type: string
          example: email

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

### 4. Deployment Architecture
```markdown
# Deployment Architecture

## Infrastructure Overview

### Cloud Provider: AWS
- **Region**: us-east-1 (primary), eu-west-1 (DR)
- **VPC**: Isolated network with public/private subnets
- **Availability Zones**: 3 for high availability

### Architecture Diagram

```mermaid
graph TB
    Internet[Internet]
    Route53[Route 53 DNS]
    CloudFront[CloudFront CDN]
    ALB[Application Load Balancer]

    subgraph "Public Subnet"
        NAT[NAT Gateway]
    end

    subgraph "Private Subnet - AZ1"
        API1[API Server 1]
        Worker1[Background Worker 1]
    end

    subgraph "Private Subnet - AZ2"
        API2[API Server 2]
        Worker2[Background Worker 2]
    end

    subgraph "Private Subnet - AZ3"
        API3[API Server 3]
    end

    subgraph "Data Layer"
        RDS[(RDS PostgreSQL<br/>Primary + Replica)]
        ElastiCache[(ElastiCache Redis<br/>Cluster)]
        ES[Elasticsearch<br/>Cluster]
        S3[(S3 Storage)]
    end

    subgraph "Message Queue"
        SQS[SQS/RabbitMQ]
    end

    Internet --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> API1
    ALB --> API2
    ALB --> API3

    API1 --> RDS
    API2 --> RDS
    API3 --> RDS
    API1 --> ElastiCache
    API2 --> ElastiCache
    API3 --> ElastiCache
    API1 --> ES
    API2 --> ES
    API3 --> ES

    API1 --> SQS
    API2 --> SQS
    API3 --> SQS
    Worker1 --> SQS
    Worker2 --> SQS
    Worker1 --> S3
    Worker2 --> S3
```

## Compute Resources

### API Servers (ECS Fargate)
- **Instance Type**: 2 vCPU, 4GB RAM
- **Count**: 3 (min), 10 (max), auto-scaling based on CPU/requests
- **Container**: Docker image from ECR
- **Health Check**: GET /health every 30s

### Background Workers (ECS Fargate)
- **Instance Type**: 1 vCPU, 2GB RAM
- **Count**: 2 (min), 5 (max), auto-scaling based on queue depth
- **Container**: Same image as API, different entry point

## Data Stores

### RDS PostgreSQL
- **Instance Type**: db.r6g.xlarge (4 vCPU, 32GB RAM)
- **Configuration**: Primary + 2 read replicas
- **Storage**: 500GB GP3 SSD, auto-scaling to 2TB
- **Backups**: Daily automated backups, 7-day retention
- **Encryption**: At rest and in transit

### ElastiCache Redis
- **Instance Type**: cache.r6g.large (2 vCPU, 13GB RAM)
- **Configuration**: Cluster mode with 3 shards, 2 replicas each
- **Encryption**: At rest and in transit
- **Backup**: Daily snapshots, 7-day retention

### Elasticsearch
- **Instance Type**: r6g.large.elasticsearch (2 vCPU, 16GB RAM)
- **Configuration**: 3 master nodes, 6 data nodes
- **Storage**: 1TB GP3 per data node
- **Backups**: Hourly snapshots to S3

## Networking

### Load Balancing
- **Type**: Application Load Balancer (Layer 7)
- **Target Groups**: API servers with health checks
- **Sticky Sessions**: Disabled (stateless)
- **SSL/TLS**: Certificate from ACM, TLS 1.3

### CDN
- **CloudFront**: Static assets, API responses (where cacheable)
- **Cache Behavior**: 24-hour TTL for static, 5-minute for API
- **WAF**: Enabled with OWASP rule set

### Security Groups
```
API Servers:
  Inbound: Port 443 from ALB only
  Outbound: PostgreSQL (5432), Redis (6379), Elasticsearch (443), Internet (443)

Database:
  Inbound: Port 5432 from API servers only
  Outbound: None

Redis:
  Inbound: Port 6379 from API servers only
  Outbound: None
```

## CI/CD Pipeline

### Continuous Integration (GitHub Actions)
```yaml
name: CI Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test -- --coverage
      - run: npm run build

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm audit
      - uses: snyk/actions/node@master
        with:
          command: test
```

### Continuous Deployment
```yaml
name: CD Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t my-api:${{ github.sha }} .
      - name: Push to ECR
        run: |
          aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker tag my-api:${{ github.sha }} $ECR_REGISTRY/my-api:${{ github.sha }}
          docker push $ECR_REGISTRY/my-api:${{ github.sha }}
      - name: Deploy to ECS Staging
        run: |
          aws ecs update-service --cluster staging --service api --force-new-deployment

  deploy-production:
    needs: [deploy-staging]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to ECS Production
        run: |
          aws ecs update-service --cluster production --service api --task-definition api:${{ github.sha }}
      - name: Run smoke tests
        run: npm run test:e2e -- --env production
```

## Monitoring & Observability

### Metrics (CloudWatch + Prometheus)
- Request rate, latency (p50, p95, p99)
- Error rate by endpoint
- Database connection pool usage
- Redis cache hit rate
- Queue depth and processing time

### Logging (CloudWatch Logs)
- Application logs (JSON format)
- Access logs (ALB)
- Error logs with stack traces
- Audit logs (authentication, data access)

### Tracing (AWS X-Ray)
- Distributed tracing across services
- Database query performance
- External API call latency

### Alerting (CloudWatch Alarms + PagerDuty)
- **Critical**: Error rate > 1%, P95 latency > 1s, Database CPU > 80%
- **Warning**: Error rate > 0.5%, P95 latency > 500ms, Disk usage > 80%

## Scaling Strategy

### Horizontal Auto-Scaling (API Servers)
```yaml
Trigger Conditions:
  - CPU > 70% for 5 minutes → scale up
  - CPU < 30% for 10 minutes → scale down
  - Request count > 5000/min → scale up

Scaling Policy:
  - Scale up: Add 2 instances (max 10 total)
  - Scale down: Remove 1 instance (min 3 total)
  - Cooldown: 5 minutes between scaling events
```

### Vertical Auto-Scaling (Database)
- Monitor slow queries and connection pool exhaustion
- Plan upgrade during maintenance window
- Test on staging before production

## Disaster Recovery

### Backup Strategy
- **Database**: Daily full backup, hourly incremental (7-day retention)
- **Redis**: Daily snapshots (7-day retention)
- **Code**: Git repository (infinite retention)
- **Configuration**: Terraform state in S3 with versioning

### Failover Plan
1. **Database Failure**: Automatic failover to read replica (< 60s downtime)
2. **Region Failure**: Manual failover to DR region (< 1 hour RTO)
3. **Complete AWS Outage**: Restore to different cloud provider from backups

### Recovery Testing
- Quarterly DR drills
- Document actual vs expected recovery times
- Update runbooks based on learnings
```

## Integration with Next Phases

### Handoff to Refinement/TDD Phase
```javascript
[Architecture Complete - Prepare for TDD]:
  // Store architecture in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/architecture/complete' --value '@docs/architecture/'"

  // Create TDD phase input (component breakdown)
  Write "docs/architecture/tdd-input.md" // Components to implement with tests

  /**
   * TDD Implementation Priority:
   * 1. Auth Service (core authentication logic)
   * 2. User Repository (data access layer)
   * 3. API Gateway (REST endpoints)
   * 4. Token Service (JWT generation/validation)
   * 5. Rate Limiter (abuse prevention)
   */

  // Notify TDD phase
  Bash "npx claude-flow@alpha hooks notify --message 'Architecture complete. Ready for TDD implementation starting with Auth Service'"

  // Update workflow status
  TodoWrite { todos: [
    {content: "Architecture phase", status: "completed", activeForm: "Architecture complete"},
    {content: "Refinement/TDD phase", status: "in_progress", activeForm: "Starting TDD phase"}
  ]}
```

### Quality Gates Before Handoff
```markdown
## Architecture Phase Checklist

### Completeness
- [ ] Overall system architecture documented
- [ ] All components designed with clear responsibilities
- [ ] All APIs defined with contracts (OpenAPI/schema)
- [ ] Data architecture designed (schemas, relationships)
- [ ] Deployment architecture planned
- [ ] Technology stack selected and justified

### Clarity
- [ ] Architecture diagrams created and understandable
- [ ] Component interfaces clearly defined
- [ ] Dependencies explicitly documented
- [ ] Data flow documented with examples
- [ ] Naming conventions established

### Feasibility
- [ ] Architecture meets all performance constraints
- [ ] Architecture meets all security constraints
- [ ] Architecture meets all scalability constraints
- [ ] Technology choices validated (team expertise, licensing)
- [ ] Infrastructure costs estimated and approved

### Quality
- [ ] Architecture follows SOLID principles
- [ ] Components are loosely coupled
- [ ] High cohesion within components
- [ ] Clear separation of concerns
- [ ] No circular dependencies

### Testability
- [ ] Components designed for unit testing
- [ ] Integration points identified for integration testing
- [ ] E2E test scenarios documented
- [ ] Mock/stub strategies defined
```

## Tool Justification

### Why This Agent Uses These Tools

**Read/Write/Edit Tools**:
- Create architecture documentation (system, components, APIs)
- Generate OpenAPI specifications
- Write deployment configurations
- Maintain architecture decision records (ADRs)

**Task Tool (Claude Code)**:
- Spawn system architects for different layers (frontend, backend, data)
- Run security reviewers for architecture validation
- Analyze performance with performance analyzers
- Generate diagrams and documentation concurrently

**TodoWrite Tool**:
- Track architecture design tasks
- Coordinate complex system design workflows
- Manage component design progress

**Bash Tool**:
- Generate architecture diagrams (Mermaid, PlantUML)
- Execute Claude-Flow hooks for phase coordination
- Store architecture in memory
- Run validation tools on API specs (Swagger validation)

**Memory Integration**:
- Retrieve specifications and pseudocode from previous phases
- Store architecture for TDD phase
- Share component designs across implementation teams
- Maintain architectural decisions for future reference

## Best Practices Summary

1. **Design for failure**: Expect components to fail, build resilience
2. **Keep it simple**: Avoid premature optimization and over-engineering
3. **Document decisions**: Use ADRs to explain why, not just what
4. **Think long-term**: Design for maintainability and evolution
5. **Security by design**: Build security in, don't bolt it on
6. **Test early**: Architecture should be testable from day one
7. **Monitor everything**: Observability is not optional
8. **Start modular**: Even monoliths should have clear boundaries
9. **Plan for scale**: But don't over-scale prematurely
10. **Validate assumptions**: Test architectural decisions with POCs

## Related Agents

- **sparc-specification**: Provides requirements and constraints
- **sparc-pseudocode**: Provides algorithms and data flows
- **sparc-refinement**: Implements architecture with TDD
- **system-architect**: Specialized system design expertise
- **security-manager**: Security architecture validation

---

**Remember**: Good architecture enables fast, safe changes. Bad architecture makes every change a nightmare. Invest time here to save time later.