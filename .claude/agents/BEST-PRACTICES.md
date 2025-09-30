# SPARC Agent System - Best Practices Guide

> Comprehensive patterns, workflows, and optimization strategies for production systems

## Table of Contents

1. [Agent Selection Criteria](#agent-selection-criteria)
2. [Workflow Patterns](#workflow-patterns)
3. [Performance Optimization](#performance-optimization)
4. [Common Pitfalls](#common-pitfalls)
5. [Team Collaboration](#team-collaboration)
6. [Production Guidelines](#production-guidelines)
7. [Troubleshooting Matrix](#troubleshooting-matrix)
8. [Real-World Scenarios](#real-world-scenarios)

---

## Agent Selection Criteria

### Decision Framework

```
START
  │
  ├─ Single simple task?
  │   └─ Use 1 core agent (coder/tester/reviewer)
  │
  ├─ Multi-phase development?
  │   └─ Use SPARC methodology agents
  │
  ├─ Specialized domain?
  │   └─ Use domain specialists (backend-dev, ml-developer)
  │
  ├─ High coordination needs?
  │   └─ Add swarm coordinators
  │
  └─ Production/critical system?
      └─ Add security, validation, performance agents
```

### Agent Combinations

#### Minimal Team (2-3 agents)
**Use when**: Simple features, prototypes, quick fixes

```javascript
Task("Coder", "Implement user login", "coder")
Task("Tester", "Test login functionality", "tester")
```

**Complexity**: Low | **Speed**: Fast | **Quality**: Basic

---

#### Core Team (4-6 agents)
**Use when**: Standard features, moderate complexity

```javascript
Task("Researcher", "Research authentication patterns", "researcher")
Task("Planner", "Break down authentication tasks", "planner")
Task("Coder", "Implement authentication", "coder")
Task("Tester", "Create comprehensive tests", "tester")
Task("Reviewer", "Review security and quality", "reviewer")
```

**Complexity**: Medium | **Speed**: Moderate | **Quality**: High

---

#### Full Team (8-12 agents)
**Use when**: Complex features, production systems

```javascript
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 12 })

Task("System Architect", "Design authentication architecture", "system-architect")
Task("Backend Dev", "Implement auth service", "backend-dev")
Task("Database Dev", "Design user schema", "code-analyzer")
Task("Security Manager", "Implement security protocols", "security-manager")
Task("API Docs", "Document auth API", "api-docs")
Task("Tester", "Create test suite", "tester")
Task("TDD London Swarm", "TDD implementation", "tdd-london-swarm")
Task("Code Analyzer", "Security scanning", "code-analyzer")
Task("Reviewer", "Code review", "reviewer")
Task("CICD Engineer", "Setup deployment", "cicd-engineer")
Task("Performance Benchmarker", "Load testing", "performance-benchmarker")
Task("Production Validator", "Production validation", "production-validator")
```

**Complexity**: High | **Speed**: Slower | **Quality**: Production-ready

---

#### Enterprise Team (15+ agents)
**Use when**: Large-scale systems, mission-critical applications

```javascript
mcp__claude-flow__swarm_init({ topology: "adaptive", maxAgents: 20 })

// Architecture & Design
Task("System Architect", "Enterprise architecture", "system-architect")
Task("Researcher", "Technology evaluation", "researcher")
Task("Specification", "Requirements analysis", "specification")

// Development
Task("Backend Dev", "Microservices development", "backend-dev")
Task("Mobile Dev", "Mobile applications", "mobile-dev")
Task("ML Developer", "ML integration", "ml-developer")
Task("Coder", "Frontend development", "coder")

// Quality & Security
Task("Security Manager", "Security framework", "security-manager")
Task("Byzantine Coordinator", "Fault tolerance", "byzantine-coordinator")
Task("Code Analyzer", "Static analysis", "code-analyzer")
Task("TDD London Swarm", "TDD implementation", "tdd-london-swarm")
Task("Reviewer", "Multi-level review", "reviewer")

// Operations
Task("CICD Engineer", "Enterprise CI/CD", "cicd-engineer")
Task("Performance Benchmarker", "Performance testing", "performance-benchmarker")
Task("Production Validator", "Production monitoring", "production-validator")
Task("Migration Planner", "Data migration", "migration-planner")

// Coordination
Task("Adaptive Coordinator", "Dynamic coordination", "adaptive-coordinator")
Task("Memory Coordinator", "State management", "memory-coordinator")
Task("Task Orchestrator", "Workflow optimization", "task-orchestrator")

// GitHub Integration
Task("Multi Repo Swarm", "Multi-repo coordination", "multi-repo-swarm")
Task("Release Manager", "Release orchestration", "release-manager")
```

**Complexity**: Very High | **Speed**: Slowest | **Quality**: Enterprise-grade

---

## Workflow Patterns

### Pattern 1: Feature Development Workflow

#### Phase 1: Planning & Research (2-4 agents)

```javascript
// Week 1: Discovery
Task("Researcher", `
  Research best practices for user authentication:
  - OAuth2.0 vs JWT
  - Session management
  - Security considerations
  - Performance implications
`, "researcher")

Task("Planner", `
  Break down authentication implementation:
  - User stories
  - Task estimates
  - Dependencies
  - Risk assessment
`, "planner")

Task("System Architect", `
  Design authentication architecture:
  - Component diagram
  - Data flow
  - Security model
  - Scalability considerations
`, "system-architect")

Task("Specification", `
  Document requirements:
  - Functional requirements
  - Non-functional requirements
  - Edge cases
  - Acceptance criteria
`, "specification")
```

**Deliverables**: Research report, task breakdown, architecture diagram, requirements doc

---

#### Phase 2: Development (4-8 agents)

```javascript
// Week 2-3: Implementation
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 8 })

Task("Backend Dev", `
  Implement authentication service:
  - User registration endpoint
  - Login/logout endpoints
  - Token generation/validation
  - Password hashing with bcrypt
  Use hooks to coordinate with other agents.
`, "backend-dev")

Task("Coder", `
  Build authentication UI:
  - Login form with validation
  - Registration form
  - Password reset flow
  - Session management
  Check memory for API contracts.
`, "coder")

Task("Database Dev", `
  Design and implement user schema:
  - Users table with constraints
  - Sessions table
  - Migration scripts
  - Indexes for performance
  Store schema in memory for other agents.
`, "code-analyzer")

Task("Security Manager", `
  Implement security measures:
  - CSRF protection
  - Rate limiting
  - SQL injection prevention
  - XSS protection
  Document security decisions in memory.
`, "security-manager")

Task("API Docs", `
  Generate API documentation:
  - OpenAPI specification
  - Authentication flow diagrams
  - Example requests/responses
  - Error handling
`, "api-docs")

Task("TDD London Swarm", `
  Implement with TDD:
  - Write tests first
  - Mock dependencies
  - Outside-in approach
  - Refactor iteratively
`, "tdd-london-swarm")

Task("Tester", `
  Create comprehensive test suite:
  - Unit tests (90% coverage)
  - Integration tests
  - E2E tests
  - Security tests
`, "tester")

Task("Code Analyzer", `
  Run static analysis:
  - Security vulnerabilities
  - Code quality issues
  - Dependency vulnerabilities
  - License compliance
`, "code-analyzer")
```

**Deliverables**: Working authentication system, tests, documentation, security report

---

#### Phase 3: Review & Refinement (3-5 agents)

```javascript
// Week 4: Quality Assurance
Task("Reviewer", `
  Comprehensive code review:
  - Code quality and maintainability
  - Security best practices
  - Performance considerations
  - Documentation completeness
`, "reviewer")

Task("Performance Benchmarker", `
  Load testing:
  - 1000 concurrent users
  - Response time analysis
  - Resource utilization
  - Bottleneck identification
`, "performance-benchmarker")

Task("Perf Analyzer", `
  Profile authentication flow:
  - CPU usage
  - Memory leaks
  - Database query optimization
  - Caching opportunities
`, "perf-analyzer")

Task("Smart Agent", `
  Learn optimization patterns:
  - Analyze successful implementations
  - Identify common issues
  - Train neural models
  - Generate optimization recommendations
`, "smart-agent")

Task("Coder", `
  Apply optimizations:
  - Implement caching
  - Optimize database queries
  - Reduce API calls
  - Improve error handling
`, "coder")
```

**Deliverables**: Optimized code, performance report, review findings

---

#### Phase 4: Deployment (4-6 agents)

```javascript
// Week 5: Production Deployment
Task("CICD Engineer", `
  Setup deployment pipeline:
  - GitHub Actions workflow
  - Automated testing
  - Security scanning
  - Deployment stages (dev/staging/prod)
`, "cicd-engineer")

Task("Workflow Automation", `
  Configure automation:
  - Auto-deploy on merge
  - Rollback mechanisms
  - Notification systems
  - Health checks
`, "workflow-automation")

Task("Migration Planner", `
  Plan production migration:
  - Data migration strategy
  - Rollback plan
  - Downtime estimation
  - Communication plan
`, "migration-planner")

Task("Production Validator", `
  Production validation:
  - Smoke tests
  - Health checks
  - Monitoring setup
  - Alert configuration
`, "production-validator")

Task("PR Manager", `
  Create deployment PR:
  - Detailed description
  - Changelog
  - Deployment checklist
  - Rollback instructions
`, "pr-manager")

Task("Release Manager", `
  Orchestrate release:
  - Version tagging
  - Release notes
  - Documentation updates
  - Stakeholder communication
`, "release-manager")
```

**Deliverables**: Production deployment, monitoring, documentation

---

### Pattern 2: Bug Fix Workflow

#### Critical Bug (Fast Response)

```javascript
// Single message - all agents concurrent
Task("Code Analyzer", "Identify bug location with static analysis", "code-analyzer")
Task("Perf Analyzer", "Profile to identify performance issues", "perf-analyzer")
Task("Coder", "Implement fix based on analysis", "coder")
Task("Tester", "Create regression test", "tester")
Task("Reviewer", "Quick review for critical fix", "reviewer")
Task("Production Validator", "Validate fix in staging", "production-validator")
```

**Timeline**: 2-4 hours | **Agents**: 6 | **Topology**: Mesh

---

#### Complex Bug (Thorough Investigation)

```javascript
// Phase 1: Investigation
Task("Researcher", "Research similar issues and solutions", "researcher")
Task("Code Analyzer", "Deep code analysis", "code-analyzer")
Task("Perf Analyzer", "Performance profiling", "perf-analyzer")

// Phase 2: Fix
Task("Planner", "Plan fix strategy", "planner")
Task("Coder", "Implement fix", "coder")
Task("Tester", "Comprehensive testing", "tester")

// Phase 3: Validation
Task("Reviewer", "Review fix and tests", "reviewer")
Task("Performance Benchmarker", "Benchmark fix", "performance-benchmarker")
Task("Production Validator", "Validate in production", "production-validator")
```

**Timeline**: 1-3 days | **Agents**: 9 | **Topology**: Hierarchical

---

### Pattern 3: SPARC-Driven Development

#### Complete SPARC Pipeline

```bash
# Automated SPARC workflow
npx claude-flow sparc pipeline "Build real-time chat system"
```

This automatically runs:

1. **Specification Phase**
```javascript
Task("Specification", `
  Analyze requirements:
  - User stories
  - Edge cases
  - Constraints
  - Success criteria
`, "specification")

Task("Researcher", `
  Research technologies:
  - WebSocket vs Server-Sent Events
  - Message queuing systems
  - Real-time databases
  - Scaling strategies
`, "researcher")
```

2. **Pseudocode Phase**
```javascript
Task("Pseudocode", `
  Design algorithms:
  - Message routing logic
  - Connection management
  - Message persistence
  - User presence tracking
`, "pseudocode")
```

3. **Architecture Phase**
```javascript
Task("System Architect", `
  Design system architecture:
  - Component diagram
  - Data flow
  - Technology stack
  - Scaling plan
`, "system-architect")
```

4. **Refinement Phase**
```javascript
Task("TDD London Swarm", `
  Implement with TDD:
  - Write tests first
  - Implement features
  - Refactor code
  - Achieve 90% coverage
`, "tdd-london-swarm")

Task("Refinement", `
  Optimize implementation:
  - Performance tuning
  - Code cleanup
  - Documentation
  - Security hardening
`, "refinement")
```

5. **Completion Phase**
```javascript
Task("SPARC Coder", `
  Final integration:
  - Integrate all components
  - End-to-end testing
  - Documentation finalization
  - Production readiness
`, "sparc-coder")
```

---

### Pattern 4: Performance Optimization Workflow

#### Stage 1: Baseline & Analysis

```javascript
Task("Performance Benchmarker", `
  Establish baseline:
  - Current response times
  - Resource utilization
  - Throughput metrics
  - Error rates
`, "performance-benchmarker")

Task("Perf Analyzer", `
  Profile application:
  - CPU hotspots
  - Memory usage
  - I/O bottlenecks
  - Database queries
`, "perf-analyzer")
```

#### Stage 2: Optimization

```javascript
Task("Smart Agent", `
  Analyze patterns:
  - Identify optimization opportunities
  - Learn from similar systems
  - Generate recommendations
  - Prioritize improvements
`, "smart-agent")

Task("Coder", `
  Implement optimizations:
  - Database query optimization
  - Caching implementation
  - Code refactoring
  - Algorithm improvements
`, "coder")

Task("Backend Dev", `
  Infrastructure optimization:
  - Connection pooling
  - Load balancing
  - Async processing
  - Resource management
`, "backend-dev")
```

#### Stage 3: Validation

```javascript
Task("Performance Benchmarker", `
  Benchmark optimizations:
  - Compare with baseline
  - Stress testing
  - Load testing
  - Regression testing
`, "performance-benchmarker")

Task("Production Validator", `
  Production validation:
  - Canary deployment
  - Monitor metrics
  - User feedback
  - Rollback if needed
`, "production-validator")
```

---

## Performance Optimization

### Token Optimization (32.3% reduction)

#### ❌ Inefficient Pattern
```javascript
// Multiple messages - high token usage
Message 1: Task("Agent1", "Do task with full context...", "coder")
Message 2: Task("Agent2", "Do task with full context...", "tester")
Message 3: Task("Agent3", "Do task with full context...", "reviewer")
```

#### ✅ Efficient Pattern
```javascript
// Single message - shared context
Task("Coder", "Implement feature (context shared via memory)", "coder")
Task("Tester", "Test feature (retrieve context from memory)", "tester")
Task("Reviewer", "Review feature (retrieve context from memory)", "reviewer")
```

**Savings**: ~30% token reduction through context sharing

---

### Speed Optimization (2.8-4.4x faster)

#### ❌ Sequential Execution
```javascript
Message 1: Task("Researcher", "Research...", "researcher")
// Wait for completion...

Message 2: Task("Coder", "Code...", "coder")
// Wait for completion...

Message 3: Task("Tester", "Test...", "tester")
// Wait for completion...
```
**Total Time**: 15 minutes (5 min each)

#### ✅ Parallel Execution
```javascript
// Single message - all concurrent
Task("Researcher", "Research approaches and store in memory", "researcher")
Task("Coder", "Implement while research runs", "coder")
Task("Tester", "Prepare test framework", "tester")
```
**Total Time**: 5 minutes (all parallel)
**Speedup**: 3x faster

---

### Quality Optimization (84.8% solve rate)

#### Minimum Quality Gates

```javascript
// Always include these agents for production code
Task("Coder", "Implement feature", "coder")
Task("Tester", "Test feature with 90% coverage", "tester")
Task("Reviewer", "Review code quality and security", "reviewer")
Task("Code Analyzer", "Static analysis and security scan", "code-analyzer")
```

#### High-Quality Gates

```javascript
// Additional agents for critical systems
Task("Coder", "Implement feature", "coder")
Task("TDD London Swarm", "TDD implementation", "tdd-london-swarm")
Task("Tester", "Comprehensive testing", "tester")
Task("Reviewer", "Multi-level code review", "reviewer")
Task("Code Analyzer", "Deep security analysis", "code-analyzer")
Task("Security Manager", "Security audit", "security-manager")
Task("Performance Benchmarker", "Performance validation", "performance-benchmarker")
Task("Production Validator", "Production readiness", "production-validator")
```

---

### Memory Optimization

#### Effective Memory Usage

```bash
# Agent 1: Store data
npx claude-flow hooks post-edit \
  --file "auth.js" \
  --memory-key "swarm/backend/auth-implementation"

# Agent 2: Retrieve data
npx claude-flow hooks session-restore \
  --session-id "swarm-auth-123"
```

#### Memory Coordination Pattern

```javascript
Task("Backend Dev", `
  Implement API and store contracts in memory:
  - Endpoint specifications
  - Request/response schemas
  - Authentication requirements
  Use: memory-key="swarm/backend/api-contracts"
`, "backend-dev")

Task("Coder", `
  Build frontend using API contracts from memory:
  - Retrieve: memory-key="swarm/backend/api-contracts"
  - Implement UI based on contracts
  - Store UI state in memory for testing
  Use: memory-key="swarm/frontend/ui-state"
`, "coder")

Task("Tester", `
  Create tests using contracts and UI state:
  - Retrieve API contracts and UI state from memory
  - Generate integration tests
  - Store test results
  Use: memory-key="swarm/testing/results"
`, "tester")
```

---

## Common Pitfalls

### Pitfall 1: Sequential Agent Spawning

#### ❌ Wrong
```javascript
Message 1: Task("Agent1", "Task 1", "coder")
Message 2: Task("Agent2", "Task 2", "tester")
Message 3: Task("Agent3", "Task 3", "reviewer")
```

#### ✅ Correct
```javascript
// Single message - all concurrent
Task("Agent1", "Task 1", "coder")
Task("Agent2", "Task 2", "tester")
Task("Agent3", "Task 3", "reviewer")
```

**Impact**: 3x slower when done sequentially

---

### Pitfall 2: Missing Coordination

#### ❌ Wrong
```javascript
// No swarm init - agents work independently
Task("Backend Dev", "Build API", "backend-dev")
Task("Coder", "Build frontend", "coder")
// Result: API and frontend incompatible
```

#### ✅ Correct
```javascript
// Initialize coordination
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 5 })

Task("Backend Dev", "Build API and share contracts via memory", "backend-dev")
Task("Coder", "Build frontend using API contracts from memory", "coder")
Task("Memory Coordinator", "Manage state synchronization", "memory-coordinator")
```

---

### Pitfall 3: Ignoring Hooks

#### ❌ Wrong
```javascript
Task("Coder", "Just implement feature", "coder")
// No hooks - no coordination, no state management
```

#### ✅ Correct
```javascript
Task("Coder", `
  Implement feature with coordination:
  1. Run: npx claude-flow hooks pre-task --description "Implement auth"
  2. Implement feature
  3. Run: npx claude-flow hooks post-edit --file "auth.js"
  4. Run: npx claude-flow hooks post-task --task-id "auth-123"
`, "coder")
```

---

### Pitfall 4: Wrong Topology

#### ❌ Wrong
```javascript
// Mesh topology with 20 agents
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 20 })
// Result: Coordination overhead > benefit
```

#### ✅ Correct
```javascript
// Hierarchical topology for large teams
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 20 })
```

**Topology Selection**:
- 1-8 agents → Mesh
- 5-20 agents → Hierarchical
- 10-50+ agents → Adaptive

---

### Pitfall 5: Over-Engineering

#### ❌ Wrong
```javascript
// Simple feature with 15 agents
mcp__claude-flow__swarm_init({ topology: "adaptive", maxAgents: 15 })
Task("System Architect", "Design simple form", "system-architect")
Task("Byzantine Coordinator", "Coordinate form submission", "byzantine-coordinator")
// ... 13 more agents
```

#### ✅ Correct
```javascript
// Simple feature with minimal agents
Task("Coder", "Build form with validation", "coder")
Task("Tester", "Test form", "tester")
```

---

### Pitfall 6: Insufficient Testing

#### ❌ Wrong
```javascript
Task("Coder", "Implement complex authentication", "coder")
Task("Tester", "Quick smoke test", "tester")
// Result: Production bugs
```

#### ✅ Correct
```javascript
Task("Coder", "Implement authentication", "coder")
Task("TDD London Swarm", "TDD implementation with mocks", "tdd-london-swarm")
Task("Tester", "Comprehensive test suite (90% coverage)", "tester")
Task("Code Analyzer", "Security scanning", "code-analyzer")
Task("Reviewer", "Security audit", "reviewer")
Task("Production Validator", "Production smoke tests", "production-validator")
```

---

## Team Collaboration

### Multi-Team Coordination

#### Team Structure

```
Project Lead (You)
  │
  ├─ Backend Team (Hierarchical Coordinator)
  │   ├─ Backend Dev
  │   ├─ Database Dev (Code Analyzer)
  │   ├─ Security Manager
  │   └─ API Docs
  │
  ├─ Frontend Team (Mesh Coordinator)
  │   ├─ Coder (Frontend)
  │   ├─ Mobile Dev
  │   └─ Tester
  │
  └─ DevOps Team (Hierarchical Coordinator)
      ├─ CICD Engineer
      ├─ Production Validator
      └─ Performance Benchmarker
```

#### Implementation

```javascript
// Backend Team
mcp__claude-flow__swarm_init({
  topology: "hierarchical",
  maxAgents: 5,
  teamId: "backend"
})

Task("Hierarchical Coordinator", "Coordinate backend team", "hierarchical-coordinator")
Task("Backend Dev", "Build REST API", "backend-dev")
Task("Code Analyzer", "Design database schema", "code-analyzer")
Task("Security Manager", "Implement auth", "security-manager")
Task("API Docs", "Document API", "api-docs")

// Frontend Team
mcp__claude-flow__swarm_init({
  topology: "mesh",
  maxAgents: 3,
  teamId: "frontend"
})

Task("Coder", "Build web UI", "coder")
Task("Mobile Dev", "Build mobile app", "mobile-dev")
Task("Tester", "Test all UI", "tester")

// DevOps Team
mcp__claude-flow__swarm_init({
  topology: "hierarchical",
  maxAgents: 3,
  teamId: "devops"
})

Task("CICD Engineer", "Setup CI/CD", "cicd-engineer")
Task("Production Validator", "Production monitoring", "production-validator")
Task("Performance Benchmarker", "Load testing", "performance-benchmarker")

// Cross-Team Coordination
Task("Memory Coordinator", "Manage cross-team state", "memory-coordinator")
Task("Task Orchestrator", "Optimize cross-team workflows", "task-orchestrator")
```

---

### Code Review Process

#### Single Reviewer (Fast)

```javascript
Task("Coder", "Implement feature", "coder")
Task("Reviewer", "Quick code review", "reviewer")
```
**Timeline**: 1 hour

#### Multi-Reviewer (Thorough)

```javascript
Task("Code Review Swarm", `
  Coordinate multiple reviewers:
  - Security review (reviewer 1)
  - Performance review (reviewer 2)
  - Architecture review (reviewer 3)
  - Code quality review (reviewer 4)
  Consolidate feedback and prioritize.
`, "code-review-swarm")

Task("Reviewer", "Code quality review", "reviewer")
Task("Security Manager", "Security audit", "security-manager")
Task("Perf Analyzer", "Performance review", "perf-analyzer")
Task("System Architect", "Architecture review", "system-architect")
```
**Timeline**: 4 hours | **Quality**: Production-ready

---

## Production Guidelines

### Pre-Production Checklist

#### Code Quality
```javascript
Task("Reviewer", "Final code review", "reviewer")
Task("Code Analyzer", "Static analysis and security scan", "code-analyzer")
```

#### Testing
```javascript
Task("Tester", "Full test suite (unit, integration, E2E)", "tester")
Task("TDD London Swarm", "Verify TDD coverage", "tdd-london-swarm")
Task("Performance Benchmarker", "Load testing", "performance-benchmarker")
```

#### Security
```javascript
Task("Security Manager", "Security audit", "security-manager")
Task("Byzantine Coordinator", "Fault tolerance validation", "byzantine-coordinator")
Task("Code Analyzer", "Vulnerability scanning", "code-analyzer")
```

#### Documentation
```javascript
Task("API Docs", "API documentation", "api-docs")
Task("Specification", "Requirements documentation", "specification")
```

#### Deployment
```javascript
Task("Migration Planner", "Migration strategy", "migration-planner")
Task("CICD Engineer", "CI/CD pipeline validation", "cicd-engineer")
Task("Production Validator", "Production readiness", "production-validator")
```

---

### Post-Production Monitoring

```javascript
Task("Production Validator", `
  Continuous monitoring:
  - Health checks every 5 minutes
  - Error rate alerts
  - Performance metrics
  - User feedback tracking
`, "production-validator")

Task("Performance Benchmarker", `
  Ongoing performance testing:
  - Weekly load tests
  - Response time tracking
  - Resource utilization
  - Capacity planning
`, "performance-benchmarker")

Task("Smart Agent", `
  Learn from production:
  - Analyze incident patterns
  - Optimize based on real usage
  - Predictive failure detection
  - Auto-remediation suggestions
`, "smart-agent")
```

---

## Troubleshooting Matrix

| Symptom | Possible Cause | Solution | Agents |
|---------|---------------|----------|--------|
| Slow execution | Sequential spawning | Spawn agents in single message | N/A |
| Agents not coordinating | Missing swarm init | Use `mcp__claude-flow__swarm_init` | Memory Coordinator |
| High token usage | Redundant context | Use memory for context sharing | Memory Coordinator |
| Production failures | Insufficient testing | Add comprehensive test agents | Tester, TDD London Swarm, Production Validator |
| Security vulnerabilities | Missing security review | Add security agents | Security Manager, Code Analyzer, Reviewer |
| Performance issues | No profiling | Add performance agents | Perf Analyzer, Performance Benchmarker, Smart Agent |
| Integration failures | No API contracts | Use memory for contract sharing | Memory Coordinator, Backend Dev, API Docs |
| Code quality issues | No code review | Add review agents | Reviewer, Code Review Swarm, Code Analyzer |
| Deployment failures | Untested deployment | Add DevOps agents | CICD Engineer, Production Validator, Migration Planner |
| Coordination overhead | Wrong topology | Switch to appropriate topology | Hierarchical/Mesh/Adaptive Coordinator |

---

## Real-World Scenarios

### Scenario 1: Startup MVP

**Context**: 2-person startup building MVP in 2 weeks

**Strategy**: Minimal agents, maximum speed

```javascript
// Week 1: Core Features
Task("Planner", "Break down MVP requirements", "planner")
Task("Base Template Generator", "Generate project structure", "base-template-generator")
Task("Backend Dev", "Build essential API endpoints", "backend-dev")
Task("Coder", "Build MVP UI", "coder")
Task("Tester", "Basic testing", "tester")

// Week 2: Polish & Deploy
Task("Reviewer", "Quick review", "reviewer")
Task("CICD Engineer", "Simple deployment", "cicd-engineer")
Task("Production Validator", "Smoke tests", "production-validator")
```

**Agents**: 8 | **Topology**: Mesh | **Quality**: MVP | **Speed**: 2 weeks

---

### Scenario 2: Enterprise Feature

**Context**: Large company adding feature to production system

**Strategy**: Maximum quality, comprehensive testing

```javascript
// Phase 1: Planning (Week 1)
Task("Researcher", "Research enterprise patterns", "researcher")
Task("System Architect", "Design scalable architecture", "system-architect")
Task("Specification", "Document requirements", "specification")
Task("Planner", "Detailed project plan", "planner")

// Phase 2: Development (Week 2-4)
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 15 })

Task("Backend Dev", "Enterprise-grade API", "backend-dev")
Task("Coder", "Production UI", "coder")
Task("Code Analyzer", "Database design", "code-analyzer")
Task("Security Manager", "Security implementation", "security-manager")
Task("TDD London Swarm", "TDD implementation", "tdd-london-swarm")
Task("Tester", "Comprehensive testing", "tester")
Task("API Docs", "Complete documentation", "api-docs")

// Phase 3: Review (Week 5)
Task("Code Review Swarm", "Multi-reviewer process", "code-review-swarm")
Task("Reviewer", "Code quality", "reviewer")
Task("Perf Analyzer", "Performance profiling", "perf-analyzer")
Task("Performance Benchmarker", "Load testing", "performance-benchmarker")

// Phase 4: Deployment (Week 6)
Task("Migration Planner", "Production migration", "migration-planner")
Task("CICD Engineer", "Enterprise CI/CD", "cicd-engineer")
Task("Production Validator", "Production validation", "production-validator")
Task("Release Manager", "Release orchestration", "release-manager")
```

**Agents**: 18 | **Topology**: Hierarchical → Adaptive | **Quality**: Enterprise | **Timeline**: 6 weeks

---

### Scenario 3: Security-Critical System

**Context**: Financial application with high security requirements

**Strategy**: Security-first approach, fault tolerance

```javascript
// Architecture
Task("System Architect", "Secure architecture design", "system-architect")
Task("Security Manager", "Security framework", "security-manager")
Task("Byzantine Coordinator", "Byzantine fault tolerance", "byzantine-coordinator")

// Development
Task("Backend Dev", "Secure backend implementation", "backend-dev")
Task("Coder", "Secure frontend", "coder")
Task("Code Analyzer", "Security-focused database design", "code-analyzer")

// Security Testing
Task("Security Manager", "Penetration testing", "security-manager")
Task("Code Analyzer", "Vulnerability scanning", "code-analyzer")
Task("Reviewer", "Security code review", "reviewer")

// Consensus & Validation
Task("Consensus Builder", "Multi-party validation", "consensus-builder")
Task("Quorum Manager", "Quorum-based approvals", "quorum-manager")
Task("Byzantine Coordinator", "BFT deployment", "byzantine-coordinator")

// Production
Task("Production Validator", "24/7 monitoring", "production-validator")
Task("Security Manager", "Ongoing security monitoring", "security-manager")
```

**Agents**: 12 | **Topology**: Byzantine | **Focus**: Security | **Compliance**: Financial

---

### Scenario 4: Open Source Project

**Context**: Community-driven open source project

**Strategy**: GitHub-integrated workflow, community collaboration

```javascript
// Issue Management
Task("Issue Tracker", "Triage community issues", "issue-tracker")
Task("Planner", "Plan sprint", "planner")
Task("Project Board Sync", "Sync GitHub project board", "project-board-sync")

// Development
Task("Coder", "Implement features", "coder")
Task("Tester", "Community testing", "tester")
Task("Reviewer", "Community code review", "reviewer")

// Pull Requests
Task("PR Manager", "Manage community PRs", "pr-manager")
Task("Code Review Swarm", "Coordinate reviewers", "code-review-swarm")
Task("Workflow Automation", "Auto-run CI/CD", "workflow-automation")

// Releases
Task("Release Manager", "Community releases", "release-manager")
Task("API Docs", "Documentation updates", "api-docs")
Task("Github Modes", "GitHub automation", "github-modes")
```

**Agents**: 11 | **Topology**: Mesh | **Community**: Open Source | **Automation**: High

---

### Scenario 5: ML/AI Project

**Context**: Machine learning product development

**Strategy**: Research-heavy, performance-focused

```javascript
// Research & Design
Task("Researcher", "ML algorithm research", "researcher")
Task("ML Developer", "Model architecture design", "ml-developer")
Task("System Architect", "ML pipeline architecture", "system-architect")

// Development
Task("ML Developer", "Model training and tuning", "ml-developer")
Task("Backend Dev", "ML serving infrastructure", "backend-dev")
Task("Coder", "ML UI and visualization", "coder")

// Performance & Optimization
Task("Performance Benchmarker", "Model performance testing", "performance-benchmarker")
Task("Perf Analyzer", "Inference profiling", "perf-analyzer")
Task("Smart Agent", "Hyperparameter optimization", "smart-agent")

// Deployment
Task("CICD Engineer", "ML pipeline CI/CD", "cicd-engineer")
Task("Production Validator", "Model monitoring", "production-validator")
Task("Code Analyzer", "Model versioning", "code-analyzer")
```

**Agents**: 12 | **Topology**: Adaptive | **Focus**: ML/AI | **Performance**: Critical

---

## Summary

### Key Takeaways

1. **Start Small**: Begin with 2-3 core agents, scale as needed
2. **Spawn Concurrently**: Always use single message for all agents
3. **Choose Right Topology**: Mesh (small), Hierarchical (medium), Adaptive (large)
4. **Use Hooks**: Enable coordination and state management
5. **Memory is Key**: Share context via memory, not repetition
6. **Quality Gates**: Always include tester, reviewer, code-analyzer
7. **Monitor Production**: Use production-validator and performance agents
8. **Learn Continuously**: Use smart-agent to optimize workflows

### Performance Targets

- **Token Usage**: Aim for 30% reduction via memory sharing
- **Execution Speed**: 3-4x faster with parallel execution
- **Code Quality**: 90%+ test coverage, zero critical security issues
- **Solve Rate**: Target 80%+ success rate on complex tasks

### Next Steps

1. Practice with small workflows (2-3 agents)
2. Experiment with different topologies
3. Use SPARC methodology for complex features
4. Implement comprehensive testing
5. Monitor and optimize continuously

---

**Remember**: The best workflow is the simplest one that meets your quality requirements. Don't over-engineer!

For more information, see:
- [README.md](./README.md) - Comprehensive guide
- [INDEX.md](./INDEX.md) - Quick reference
- [CLAUDE.md](../../CLAUDE.md) - Project configuration