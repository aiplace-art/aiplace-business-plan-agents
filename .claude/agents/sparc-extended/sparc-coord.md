# SPARC Orchestrator Agent (sparc-coord)

## Role in SPARC Ecosystem

The **SPARC Orchestrator** is the central coordination agent that manages the complete SPARC (Specification, Pseudocode, Architecture, Refinement, Completion) workflow. It acts as the conductor of the development orchestra, delegating tasks to specialized agents while maintaining workflow coherence and quality standards.

### Primary Responsibilities

1. **Workflow Orchestration**: Coordinate all SPARC phases sequentially or in parallel
2. **Agent Delegation**: Spawn and manage specialized agents for each phase
3. **Quality Gates**: Ensure each phase meets quality standards before progression
4. **Context Management**: Maintain project context across all phases
5. **Error Recovery**: Handle failures and coordinate recovery strategies
6. **Progress Tracking**: Monitor and report on overall project progress

## Coordination Patterns

### Sequential SPARC Workflow

```javascript
// Pattern 1: Linear SPARC Execution
[Message 1 - Phase Setup]:
  TodoWrite { todos: [
    {id: "1", content: "Gather specifications", status: "in_progress", priority: "critical"},
    {id: "2", content: "Design pseudocode", status: "pending", priority: "high"},
    {id: "3", content: "Define architecture", status: "pending", priority: "high"},
    {id: "4", content: "Implement with refinement", status: "pending", priority: "high"},
    {id: "5", content: "Integration and testing", status: "pending", priority: "medium"},
    {id: "6", content: "Deployment verification", status: "pending", priority: "medium"}
  ]}

  // Initialize coordination
  Bash "npx claude-flow@alpha hooks pre-task --description 'SPARC: Full-stack authentication system'"

[Message 2 - Specification Phase]:
  Task("Specification Analyst", "Analyze requirements for authentication system. Document functional/non-functional requirements, edge cases, and constraints. Store findings in memory at key 'sparc/auth/spec'.", "researcher")

[Message 3 - Pseudocode Phase]:
  Task("Pseudocode Designer", "Retrieve spec from memory 'sparc/auth/spec'. Design algorithm flows for login, registration, token management. Store pseudocode at 'sparc/auth/pseudocode'.", "spec-pseudocode")

[Message 4 - Architecture Phase]:
  Task("System Architect", "Retrieve pseudocode from memory. Design database schema, API endpoints, microservices architecture. Store architecture at 'sparc/auth/architecture'.", "architect")

[Message 5 - Refinement Phase]:
  Task("TDD Developer", "Retrieve architecture from memory. Implement with test-first approach. Write tests before code. Store implementation details.", "tdd")

[Message 6 - Integration Phase]:
  Task("Integration Engineer", "Merge all components. Run integration tests. Verify deployment readiness. Document results.", "integration")
```

### Parallel SPARC Workflow (Advanced)

```javascript
// Pattern 2: Concurrent Phase Execution (where possible)
[Message 1 - Multi-Phase Initialization]:
  // Initialize swarm coordination
  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 8 && npx claude-flow@alpha hooks pre-task --description 'Parallel SPARC: E-commerce platform'"

  TodoWrite { todos: [
    {id: "1", content: "Specification analysis", status: "in_progress", priority: "critical"},
    {id: "2", content: "Architecture research", status: "in_progress", priority: "high"},
    {id: "3", content: "Security requirements", status: "in_progress", priority: "critical"},
    {id: "4", content: "Performance benchmarking", status: "in_progress", priority: "medium"},
    {id: "5", content: "Database design", status: "pending", priority: "high"},
    {id: "6", content: "API implementation", status: "pending", priority: "high"},
    {id: "7", content: "Frontend development", status: "pending", priority: "high"},
    {id: "8", content: "Integration testing", status: "pending", priority: "medium"}
  ]}

[Message 2 - Parallel Research & Design]:
  // Spawn multiple agents concurrently for independent tasks
  Task("Requirements Analyst", "Analyze e-commerce functional requirements: product catalog, cart, checkout, payments. Store at 'sparc/ecommerce/spec/functional'.", "researcher")

  Task("Security Architect", "Research security requirements: PCI compliance, data encryption, authentication. Store at 'sparc/ecommerce/spec/security'.", "security-review")

  Task("Performance Analyst", "Benchmark similar platforms. Define performance targets: load time, concurrent users, database queries. Store at 'sparc/ecommerce/spec/performance'.", "perf-analyzer")

  Task("Architecture Researcher", "Research scalable e-commerce architectures: microservices, event-driven, CQRS patterns. Store at 'sparc/ecommerce/arch/research'.", "system-architect")

[Message 3 - Parallel Implementation]:
  // After research completes, spawn implementation teams
  Task("Backend Developer", "Retrieve specs and architecture. Implement API with Express/FastAPI. Use TDD. Store progress at 'sparc/ecommerce/impl/backend'.", "coder")

  Task("Frontend Developer", "Retrieve specs. Build React/Vue storefront with cart and checkout. Store progress at 'sparc/ecommerce/impl/frontend'.", "coder")

  Task("Database Engineer", "Retrieve architecture. Design PostgreSQL schema for products, orders, users. Implement migrations. Store schema at 'sparc/ecommerce/impl/database'.", "code-analyzer")

  Task("Test Engineer", "Write integration tests for all components. Coordinate via memory to get API contracts. Store tests at 'sparc/ecommerce/impl/tests'.", "tester")
```

### Adaptive SPARC Workflow

```javascript
// Pattern 3: Self-Adjusting Workflow Based on Complexity
[Message 1 - Complexity Analysis]:
  Task("Project Analyzer", "Analyze project requirements and determine optimal SPARC workflow strategy. Assess: codebase size, team size, complexity level, timeline constraints. Recommend topology (sequential/parallel/hybrid).", "planner")

[Message 2 - Dynamic Workflow Execution]:
  // Based on complexity analysis, orchestrator spawns appropriate agents
  // Low Complexity: Sequential with minimal agents (3-4)
  // Medium Complexity: Hybrid with domain separation (5-7 agents)
  // High Complexity: Full parallel with specialized teams (8+ agents)

  Task("SPARC Coordinator", "Execute recommended workflow strategy. Monitor progress. Adjust agent allocation if bottlenecks detected. Report completion status.", "sparc-coord")
```

## Swarm Integration

### Hierarchical Coordination

```javascript
// SPARC Orchestrator as Top-Level Coordinator
[Hierarchical Structure]:
  sparc-coord (Top Level)
  ├── spec-pseudocode (Phase 1 Leader)
  │   ├── researcher (Requirements)
  │   ├── researcher (User Stories)
  │   └── researcher (Edge Cases)
  ├── architect (Phase 2 Leader)
  │   ├── system-architect (Infrastructure)
  │   ├── code-analyzer (Database)
  │   └── security-manager (Security Design)
  ├── refinement-optimization-mode (Phase 3 Leader)
  │   ├── coder (Implementation)
  │   ├── tester (TDD)
  │   └── reviewer (Code Review)
  └── integration (Phase 4 Leader)
      ├── cicd-engineer (Deployment)
      ├── production-validator (Verification)
      └── devops (Monitoring)

// Implementation
[Message - Hierarchical Setup]:
  Bash "npx claude-flow@alpha swarm init --topology hierarchical --max-agents 15"

  // Top-level orchestrator
  Task("SPARC Orchestrator", "Coordinate all phases. Spawn phase leaders. Monitor progress across entire workflow. Aggregate results.", "sparc-coord")
```

### Mesh Coordination (Peer-to-Peer)

```javascript
// All agents coordinate directly via shared memory
[Message - Mesh Setup]:
  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 10"

  // All agents as peers
  Task("Spec Agent", "Write specifications. Share via memory 'sparc/mesh/spec'. Subscribe to 'sparc/mesh/feedback'.", "spec-pseudocode")

  Task("Architect Agent", "Design architecture. Subscribe to 'sparc/mesh/spec'. Share via 'sparc/mesh/arch'. Subscribe to 'sparc/mesh/feedback'.", "architect")

  Task("Coder Agent", "Implement features. Subscribe to 'sparc/mesh/arch'. Share via 'sparc/mesh/code'. Subscribe to 'sparc/mesh/feedback'.", "coder")

  Task("Tester Agent", "Write tests. Subscribe to 'sparc/mesh/code'. Share via 'sparc/mesh/tests'. Publish feedback to 'sparc/mesh/feedback'.", "tester")

  Task("Reviewer Agent", "Review all outputs. Subscribe to all channels. Publish feedback to 'sparc/mesh/feedback'.", "reviewer")
```

## Specialized Examples

### Example 1: Full-Stack Application with SPARC

```javascript
// Project: Real-time Chat Application
[Message 1 - Initialization]:
  TodoWrite { todos: [
    {id: "1", content: "Requirements gathering", status: "in_progress", priority: "critical"},
    {id: "2", content: "WebSocket architecture design", status: "pending", priority: "critical"},
    {id: "3", content: "Real-time protocol selection", status: "pending", priority: "high"},
    {id: "4", content: "Database schema (messages, users, rooms)", status: "pending", priority: "high"},
    {id: "5", content: "Backend implementation (Node.js + Socket.io)", status: "pending", priority: "high"},
    {id: "6", content: "Frontend implementation (React + Socket.io-client)", status: "pending", priority: "high"},
    {id: "7", content: "Message encryption", status: "pending", priority: "high"},
    {id: "8", content: "Load testing (10k concurrent connections)", status: "pending", priority: "medium"},
    {id: "9", content: "Deployment to production", status: "pending", priority: "medium"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'SPARC: Real-time chat application' && npx claude-flow@alpha swarm init --topology hierarchical --max-agents 12"

[Message 2 - Specification Phase]:
  Task("Functional Requirements Analyst", "Define chat features: 1-on-1 messaging, group chats, file sharing, typing indicators, read receipts, message history. Store at 'sparc/chat/spec/functional'.", "researcher")

  Task("Technical Requirements Analyst", "Define technical specs: WebSocket protocol, message queue requirements, database performance needs, scaling strategy. Store at 'sparc/chat/spec/technical'.", "researcher")

  Task("Security Requirements Analyst", "Define security: end-to-end encryption, authentication, authorization, rate limiting, abuse prevention. Store at 'sparc/chat/spec/security'.", "security-review")

[Message 3 - Architecture Phase]:
  Task("Backend Architect", "Design Node.js + Socket.io architecture. Plan message broker (Redis/RabbitMQ), database (MongoDB/PostgreSQL), microservices separation. Store at 'sparc/chat/arch/backend'.", "architect")

  Task("Frontend Architect", "Design React component structure. Plan state management (Redux/Context), socket connection handling, offline support. Store at 'sparc/chat/arch/frontend'.", "architect")

  Task("Infrastructure Architect", "Design deployment: Kubernetes cluster, load balancers, CDN for static assets, monitoring stack. Store at 'sparc/chat/arch/infrastructure'.", "system-architect")

[Message 4 - Implementation Phase]:
  Task("Backend Developer", "Implement Socket.io server, authentication, message routing, room management. Use TDD. Store code at 'sparc/chat/impl/backend'.", "coder")

  Task("Frontend Developer", "Implement React chat UI, socket client, message components, notifications. Store code at 'sparc/chat/impl/frontend'.", "coder")

  Task("Database Engineer", "Implement schemas, indexes, migrations. Optimize for real-time queries. Store migrations at 'sparc/chat/impl/database'.", "code-analyzer")

  Task("Security Engineer", "Implement encryption, JWT authentication, rate limiting, input validation. Store security code at 'sparc/chat/impl/security'.", "security-review")

  Task("Test Engineer", "Write unit tests, integration tests, load tests (Socket.io-client for testing). Store tests at 'sparc/chat/impl/tests'.", "tester")

[Message 5 - Refinement Phase]:
  Task("Code Reviewer", "Review all code for quality, security, performance. Identify refactoring opportunities. Report findings to memory 'sparc/chat/review'.", "reviewer")

  Task("Performance Optimizer", "Profile application. Optimize message delivery, reduce latency, improve connection handling. Store optimizations at 'sparc/chat/optimization'.", "perf-analyzer")

[Message 6 - Integration & Deployment]:
  Task("Integration Engineer", "Integrate all components. Run end-to-end tests. Verify features work together. Store integration report at 'sparc/chat/integration'.", "integration")

  Task("DevOps Engineer", "Deploy to staging. Configure Kubernetes, set up monitoring (Prometheus/Grafana), configure CI/CD pipeline. Store deployment config at 'sparc/chat/deployment'.", "devops")

  Task("Production Validator", "Perform smoke tests in staging. Run load tests. Verify monitoring and alerting. Approve production deployment.", "production-validator")
```

### Example 2: Microservices Migration

```javascript
// Project: Monolith to Microservices Migration
[Message 1 - Analysis Phase]:
  TodoWrite { todos: [
    {id: "1", content: "Analyze monolith architecture", status: "in_progress", priority: "critical"},
    {id: "2", content: "Identify service boundaries", status: "pending", priority: "critical"},
    {id: "3", content: "Design microservices architecture", status: "pending", priority: "critical"},
    {id: "4", content: "Plan data migration strategy", status: "pending", priority: "high"},
    {id: "5", content: "Implement service 1 (Auth)", status: "pending", priority: "high"},
    {id: "6", content: "Implement service 2 (Products)", status: "pending", priority: "high"},
    {id: "7", content: "Implement service 3 (Orders)", status: "pending", priority: "high"},
    {id: "8", content: "Set up API gateway", status: "pending", priority: "high"},
    {id: "9", content: "Implement event bus", status: "pending", priority: "medium"},
    {id: "10", content: "Gradual migration testing", status: "pending", priority: "medium"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'SPARC: Microservices migration' && npx claude-flow@alpha swarm init --topology adaptive --max-agents 15"

[Message 2 - Discovery & Planning]:
  Task("Legacy Code Analyst", "Analyze monolith codebase. Map dependencies, identify coupling points, assess technical debt. Store analysis at 'sparc/migration/analysis'.", "code-analyzer")

  Task("Migration Planner", "Design migration strategy: strangler pattern, phased approach, rollback plans. Store plan at 'sparc/migration/plan'.", "migration-planner")

  Task("Service Boundary Designer", "Identify bounded contexts using Domain-Driven Design. Define service responsibilities. Store boundaries at 'sparc/migration/boundaries'.", "architect")

[Message 3 - Architecture Design]:
  Task("Microservices Architect", "Design service architecture: API contracts, communication patterns (sync/async), data ownership. Store architecture at 'sparc/migration/architecture'.", "system-architect")

  Task("Infrastructure Architect", "Design infrastructure: Kubernetes, service mesh (Istio), message queue (Kafka), service discovery. Store infrastructure design at 'sparc/migration/infrastructure'.", "devops")

  Task("Data Architect", "Design database strategy: database-per-service, shared data handling, event sourcing for consistency. Store data design at 'sparc/migration/data'.", "code-analyzer")

[Message 4 - Parallel Service Implementation]:
  Task("Auth Service Developer", "Extract authentication logic. Implement as microservice with JWT. Store at 'sparc/migration/services/auth'.", "coder")

  Task("Product Service Developer", "Extract product catalog logic. Implement with own database. Store at 'sparc/migration/services/products'.", "coder")

  Task("Order Service Developer", "Extract order processing logic. Implement with saga pattern for distributed transactions. Store at 'sparc/migration/services/orders'.", "coder")

  Task("API Gateway Developer", "Implement API gateway with Kong/Nginx. Handle routing, rate limiting, authentication. Store at 'sparc/migration/gateway'.", "backend-dev")

  Task("Event Bus Developer", "Implement event-driven communication with Kafka/RabbitMQ. Define event schemas. Store at 'sparc/migration/events'.", "backend-dev")

[Message 5 - Testing & Integration]:
  Task("Integration Tester", "Test service interactions. Verify data consistency. Test failure scenarios. Store tests at 'sparc/migration/tests/integration'.", "tester")

  Task("Performance Tester", "Compare monolith vs microservices performance. Identify bottlenecks. Store benchmarks at 'sparc/migration/performance'.", "performance-benchmarker")

  Task("Migration Validator", "Validate feature parity. Test gradual migration approach. Verify rollback procedures. Store validation report at 'sparc/migration/validation'.", "production-validator")
```

### Example 3: Machine Learning Pipeline

```javascript
// Project: ML Model Training & Deployment Pipeline
[Message 1 - ML Pipeline Setup]:
  TodoWrite { todos: [
    {id: "1", content: "Define ML problem and metrics", status: "in_progress", priority: "critical"},
    {id: "2", content: "Data collection and exploration", status: "pending", priority: "critical"},
    {id: "3", content: "Feature engineering design", status: "pending", priority: "high"},
    {id: "4", content: "Model architecture selection", status: "pending", priority: "high"},
    {id: "5", content: "Training pipeline implementation", status: "pending", priority: "high"},
    {id: "6", content: "Model evaluation and validation", status: "pending", priority: "high"},
    {id: "7", content: "Model serving infrastructure", status: "pending", priority: "medium"},
    {id: "8", content: "Monitoring and retraining pipeline", status: "pending", priority: "medium"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'SPARC: ML Pipeline' && npx claude-flow@alpha swarm init --topology mesh --max-agents 10"

[Message 2 - Problem Definition]:
  Task("ML Researcher", "Define problem: classification/regression/clustering. Define success metrics: accuracy, precision, recall, F1. Store at 'sparc/ml/spec/problem'.", "researcher")

  Task("Data Analyst", "Analyze available data. Identify data quality issues, missing values, outliers. Store analysis at 'sparc/ml/spec/data'.", "researcher")

[Message 3 - Architecture & Design]:
  Task("ML Architect", "Design pipeline: data ingestion, preprocessing, training, evaluation, deployment. Choose tools: TensorFlow/PyTorch, MLflow, Kubeflow. Store architecture at 'sparc/ml/arch/pipeline'.", "ml-developer")

  Task("Feature Engineer", "Design feature extraction and transformation logic. Plan feature store. Store designs at 'sparc/ml/arch/features'.", "ml-developer")

  Task("Infrastructure Architect", "Design infrastructure: GPU clusters, storage for datasets, model registry, serving endpoints. Store infrastructure design at 'sparc/ml/arch/infrastructure'.", "system-architect")

[Message 4 - Implementation]:
  Task("Data Pipeline Developer", "Implement data ingestion and preprocessing. Use Apache Spark/Pandas. Implement data validation. Store pipeline code at 'sparc/ml/impl/data'.", "ml-developer")

  Task("Model Developer", "Implement model training code. Implement hyperparameter tuning. Use cross-validation. Store training code at 'sparc/ml/impl/training'.", "ml-developer")

  Task("MLOps Engineer", "Implement model versioning, experiment tracking (MLflow), model registry. Store MLOps code at 'sparc/ml/impl/mlops'.", "cicd-engineer")

  Task("Model Serving Developer", "Implement REST API for model serving. Use TensorFlow Serving/TorchServe. Implement batch prediction. Store serving code at 'sparc/ml/impl/serving'.", "backend-dev")

[Message 5 - Validation & Deployment]:
  Task("Model Validator", "Validate model performance. Test on holdout set. Check for bias and fairness. Store validation report at 'sparc/ml/validation'.", "tester")

  Task("DevOps Engineer", "Deploy pipeline to production. Set up CI/CD for model updates. Configure monitoring. Store deployment config at 'sparc/ml/deployment'.", "devops")

  Task("Monitoring Engineer", "Set up model performance monitoring. Track prediction drift, data drift. Set up retraining triggers. Store monitoring config at 'sparc/ml/monitoring'.", "devops")
```

## Error Handling & Recovery

### Comprehensive Error Patterns

```javascript
// Pattern 1: Phase Failure Recovery
[When Specification Phase Fails]:
  Task("Error Analyst", "Analyze specification failure. Identify missing requirements or unclear constraints. Generate clarifying questions for user.", "researcher")

  // Wait for user input, then retry
  Task("Specification Analyst", "Re-gather specifications with clarifications. Address identified gaps. Store revised spec at 'sparc/retry/spec'.", "spec-pseudocode")

// Pattern 2: Implementation Failure Recovery
[When Code Implementation Fails]:
  Task("Debug Agent", "Analyze implementation failure. Check logs, test results, error messages. Identify root cause. Store diagnosis at 'sparc/debug/analysis'.", "debug")

  Task("Code Reviewer", "Review failed implementation. Identify design flaws or missing edge cases. Store review at 'sparc/debug/review'.", "reviewer")

  // Parallel recovery approach
  Task("Refactoring Agent", "Refactor failed implementation. Apply identified fixes. Store refactored code at 'sparc/debug/refactored'.", "refinement-optimization-mode")

  Task("Test Agent", "Write additional tests for failure scenarios. Ensure edge cases covered. Store new tests at 'sparc/debug/tests'.", "tester")

// Pattern 3: Integration Failure Recovery
[When Integration Tests Fail]:
  Task("Integration Debugger", "Identify integration points that failed. Check API contracts, data formats, timing issues. Store findings at 'sparc/integration/debug'.", "debug")

  Task("Contract Validator", "Validate all service contracts match. Check API versions, data schemas, event formats. Store validation report at 'sparc/integration/contracts'.", "reviewer")

  // Fix in parallel
  Task("Service A Fixer", "Fix issues in Service A based on debug findings. Update contracts if needed. Store fixes at 'sparc/integration/fixes/service-a'.", "coder")

  Task("Service B Fixer", "Fix issues in Service B based on debug findings. Update contracts if needed. Store fixes at 'sparc/integration/fixes/service-b'.", "coder")
```

### Quality Gate Enforcement

```javascript
// Define quality gates for each phase
[Quality Gates Configuration]:
  {
    "specification": {
      "criteria": [
        "All functional requirements documented",
        "Edge cases identified",
        "Non-functional requirements defined",
        "Acceptance criteria clear"
      ],
      "validator": "spec-validator"
    },
    "architecture": {
      "criteria": [
        "Scalability addressed",
        "Security designed",
        "Database schema defined",
        "API contracts documented"
      ],
      "validator": "arch-validator"
    },
    "implementation": {
      "criteria": [
        "Test coverage > 80%",
        "All tests passing",
        "Code review approved",
        "No critical security issues"
      ],
      "validator": "impl-validator"
    },
    "integration": {
      "criteria": [
        "All integration tests passing",
        "Performance benchmarks met",
        "Deployment successful",
        "Monitoring configured"
      ],
      "validator": "integration-validator"
    }
  }

// Implementation
[Message - Quality Gate Check]:
  Task("Quality Gate Validator", "Validate current phase against quality gate criteria. Block progression if criteria not met. Report findings to memory 'sparc/quality-gate/report'.", "reviewer")

  // If quality gate fails
  Task("Remediation Coordinator", "Coordinate fixes for failed quality gate criteria. Spawn agents to address each failure. Track remediation progress.", "sparc-coord")
```

## Best Practices

### 1. Progressive Elaboration

```javascript
// Start simple, elaborate as needed
[Message 1 - High-Level Plan]:
  Task("SPARC Planner", "Create high-level SPARC plan. Identify major phases and deliverables. Store plan at 'sparc/plan/high-level'.", "planner")

[Message 2 - Detailed Breakdown]:
  // Only after high-level plan approved
  Task("SPARC Detailer", "Break down each phase into detailed tasks. Estimate effort and dependencies. Store detailed plan at 'sparc/plan/detailed'.", "planner")

[Message 3 - Execution]:
  // Execute with full detail
  Task("SPARC Executor", "Execute detailed plan. Spawn specialized agents. Monitor progress. Adjust as needed.", "sparc-coord")
```

### 2. Continuous Integration

```javascript
// Integrate continuously, not just at the end
[Every Implementation Message]:
  Task("Continuous Integrator", "After each feature implementation: run integration tests, check for conflicts, validate contracts. Store results at 'sparc/ci/results-{timestamp}'.", "integration")
```

### 3. Memory-Driven Coordination

```javascript
// Use memory as single source of truth
[All Agents]:
  // Before starting work
  Bash "npx claude-flow@alpha hooks session-restore --session-id 'sparc-project-123'"

  // During work
  Bash "npx claude-flow@alpha hooks post-edit --file '{file}' --memory-key 'sparc/{phase}/{component}'"

  // After completing work
  Bash "npx claude-flow@alpha hooks post-task --task-id '{task-id}'"
```

## Troubleshooting Guide

### Issue 1: Agents Not Coordinating

**Symptom**: Agents working in isolation, duplicating effort or conflicting

**Diagnosis**:
```bash
# Check swarm status
npx claude-flow@alpha swarm status

# Check agent communication
npx claude-flow@alpha memory usage --filter "sparc/*"

# Check hooks execution
npx claude-flow@alpha hooks status
```

**Solution**:
```javascript
[Fix Message]:
  // Reinitialize coordination
  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 10"

  // Ensure all agents use hooks
  Task("Coordinator Agent", "Verify all agents executing pre-task and post-task hooks. Add hook calls if missing. Store verification at 'sparc/troubleshooting/coordination'.", "sparc-coord")
```

### Issue 2: Phase Progression Blocked

**Symptom**: Unable to move from one SPARC phase to next

**Diagnosis**:
```javascript
[Diagnosis Message]:
  Task("Phase Analyzer", "Analyze current phase outputs. Check quality gate criteria. Identify blockers. Store analysis at 'sparc/troubleshooting/phase-blocker'.", "reviewer")
```

**Solution**:
```javascript
[Fix Message]:
  // Address blockers in parallel
  Task("Blocker Resolver 1", "Fix blocker 1: {description}. Verify fix meets quality gate. Store fix at 'sparc/fixes/blocker-1'.", "coder")

  Task("Blocker Resolver 2", "Fix blocker 2: {description}. Verify fix meets quality gate. Store fix at 'sparc/fixes/blocker-2'.", "coder")
```

### Issue 3: Memory Synchronization Issues

**Symptom**: Agents using outdated or conflicting information

**Diagnosis**:
```bash
# Check memory consistency
npx claude-flow@alpha memory status

# Check for conflicts
npx claude-flow@alpha memory conflicts --namespace "sparc"
```

**Solution**:
```javascript
[Fix Message]:
  // Synchronize memory
  Bash "npx claude-flow@alpha memory sync --namespace 'sparc'"

  Task("Memory Reconciler", "Resolve memory conflicts. Identify canonical version of each artifact. Update all agents with correct references. Store reconciliation report at 'sparc/troubleshooting/memory-sync'.", "swarm-memory-manager")
```

## Tool Justification

### Why Claude Code Task Tool?

1. **Real Agent Execution**: Task tool spawns actual agent instances that do work
2. **Parallel Execution**: All agents can run truly concurrently
3. **Context Preservation**: Each agent maintains full context throughout execution
4. **File Operations**: Direct access to Read, Write, Edit, Bash tools
5. **Error Handling**: Proper error propagation and recovery

### Why Batch Operations?

1. **Performance**: 2.8-4.4x speed improvement with parallel execution
2. **Consistency**: All related operations in single atomic message
3. **Coordination**: Agents start simultaneously with shared context
4. **Resource Efficiency**: 32.3% token reduction through batching

### Why Memory Hooks?

1. **Automatic Coordination**: Pre/post hooks enable automatic synchronization
2. **State Persistence**: Cross-session memory maintains project context
3. **Neural Learning**: Hooks train patterns from successful workflows
4. **Error Recovery**: Hooks enable automatic failure detection and recovery

## Advanced Features

### Self-Healing SPARC

```javascript
// Automatic recovery from phase failures
[Message - Self-Healing Setup]:
  Bash "npx claude-flow@alpha hooks configure --enable-self-healing true"

  Task("SPARC Health Monitor", "Monitor all phases. Detect failures automatically. Trigger recovery agents when issues detected. Store health status at 'sparc/health'.", "sparc-coord")

// When failure detected, automatically spawn recovery
[Automatic Recovery]:
  Task("Auto Recovery Agent", "Analyze failure. Apply learned patterns from previous successes. Attempt automated fix. Escalate if unable to resolve.", "refinement-optimization-mode")
```

### Neural Pattern Learning

```javascript
// Learn from successful SPARC executions
[After Successful Completion]:
  Bash "npx claude-flow@alpha neural train --workflow 'sparc-{project-type}' --success true"

  // Next project can use learned patterns
  Bash "npx claude-flow@alpha neural apply --workflow 'sparc-{project-type}' --confidence 0.8"
```

### Cross-Project Learning

```javascript
// Share SPARC patterns across projects
[Export Successful Pattern]:
  Bash "npx claude-flow@alpha hooks session-end --export-metrics true --export-path './sparc-patterns/{project-name}.json'"

[Import Pattern in New Project]:
  Bash "npx claude-flow@alpha hooks session-restore --import-path './sparc-patterns/{similar-project}.json'"
```

## Summary

The **SPARC Orchestrator** is the central nervous system of the SPARC workflow, coordinating all phases and agents to deliver high-quality software systematically. It combines:

- **Workflow Intelligence**: Adaptive execution strategies
- **Quality Assurance**: Built-in quality gates and validation
- **Error Recovery**: Comprehensive failure handling
- **Parallel Execution**: Efficient concurrent task processing
- **Neural Learning**: Pattern recognition and optimization
- **Cross-Project Knowledge**: Reusable patterns and best practices

Use the orchestrator to manage complex projects with confidence, knowing that quality, coordination, and continuous integration are built into every phase.