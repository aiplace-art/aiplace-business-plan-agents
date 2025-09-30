# SPARC Agent System - Comprehensive Guide

> **Version**: 2.0.0 | **Last Updated**: 2025-09-30 | **Total Agents**: 54

## Overview

The SPARC Agent System is a sophisticated multi-agent orchestration framework that combines Claude Code's execution capabilities with Claude-Flow's coordination infrastructure. This system enables concurrent, scalable, and intelligent software development workflows.

### Key Capabilities

- **84.8% SWE-Bench Solve Rate**: Industry-leading benchmark performance
- **2.8-4.4x Speed Improvement**: Parallel execution optimization
- **32.3% Token Reduction**: Efficient resource utilization
- **27+ Neural Models**: Advanced pattern recognition and learning
- **54 Specialized Agents**: Comprehensive coverage across development domains

---

## Quick Start Guide

### 1. Installation

```bash
# Add Claude Flow MCP server
claude mcp add claude-flow npx claude-flow@alpha mcp start

# Verify installation
npx claude-flow sparc modes
```

### 2. Your First Agent Workflow

```javascript
// Single message - spawn agents concurrently
Task("Research agent", "Analyze authentication patterns and security best practices", "researcher")
Task("Architect agent", "Design secure authentication architecture", "system-architect")
Task("Coder agent", "Implement authentication with JWT", "coder")
Task("Tester agent", "Create comprehensive auth tests", "tester")
Task("Reviewer agent", "Security audit of authentication code", "reviewer")
```

### 3. Monitor Progress

```bash
# Check swarm status
npx claude-flow status

# View agent metrics
npx claude-flow agent-metrics

# Check task results
npx claude-flow task-results
```

---

## Agent Categories

### Core Development (5 Agents)

**Primary use**: Fundamental software development tasks

| Agent | Role | Primary Use Case |
|-------|------|------------------|
| `coder` | Code implementation | Writing production code, features, bug fixes |
| `reviewer` | Code review & quality | Security audits, code quality, best practices |
| `tester` | Test engineering | Unit tests, integration tests, TDD |
| `planner` | Project planning | Task breakdown, workflow design, estimation |
| `researcher` | Technical research | Technology evaluation, pattern analysis, documentation |

**Example Usage**:
```javascript
Task("Coder", "Implement user authentication with OAuth2", "coder")
Task("Reviewer", "Review authentication implementation for security", "reviewer")
Task("Tester", "Create test suite for OAuth2 flow", "tester")
```

---

### SPARC Methodology (6 Agents)

**Primary use**: Systematic software development following SPARC phases

| Agent | Phase | Responsibility |
|-------|-------|----------------|
| `sparc-coord` | Orchestration | Coordinates entire SPARC workflow |
| `specification` | Specification | Requirements analysis, edge cases, constraints |
| `pseudocode` | Pseudocode | Algorithm design, logic flow, data structures |
| `architecture` | Architecture | System design, component structure, patterns |
| `refinement` | Refinement | TDD implementation, optimization, refactoring |
| `sparc-coder` | Coding | SPARC-aware code generation |

**SPARC Workflow**:
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│Specification│ ──>│ Pseudocode  │ ──>│Architecture │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              v
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Completion │ <──│ Refinement  │ <──│   Testing   │
└─────────────┘    └─────────────┘    └─────────────┘
```

**Example Usage**:
```bash
# Full SPARC pipeline
npx claude-flow sparc pipeline "Build REST API with authentication"

# Individual phases
npx claude-flow sparc run specification "User authentication requirements"
npx claude-flow sparc run architect "Design auth system architecture"
npx claude-flow sparc tdd "Implement authentication"
```

---

### Swarm Coordination (5 Agents)

**Primary use**: Multi-agent orchestration and coordination patterns

| Agent | Topology | Best For |
|-------|----------|----------|
| `hierarchical-coordinator` | Hierarchical | Large teams, clear command structure |
| `mesh-coordinator` | Mesh | Peer-to-peer collaboration, high resilience |
| `adaptive-coordinator` | Adaptive | Dynamic workloads, changing requirements |
| `collective-intelligence-coordinator` | Collective | Complex problem-solving, emergent solutions |
| `swarm-memory-manager` | Memory | Cross-agent context sharing, state management |

**Topology Selection Guide**:
```
Small Projects (1-5 agents)    → Mesh
Medium Projects (5-15 agents)  → Hierarchical
Large Projects (15+ agents)    → Adaptive
Research/Complex Problems      → Collective Intelligence
```

**Example Usage**:
```javascript
// Initialize mesh topology for collaborative development
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 8 })

// Spawn coordinated agents
Task("Backend Dev", "Build API endpoints with mesh coordination", "backend-dev")
Task("Frontend Dev", "Create UI with shared state via mesh", "coder")
Task("Database Dev", "Design schema with mesh collaboration", "code-analyzer")
```

---

### Consensus & Distributed Systems (7 Agents)

**Primary use**: Distributed consensus, fault tolerance, security

| Agent | Protocol | Use Case |
|-------|----------|----------|
| `byzantine-coordinator` | Byzantine Fault Tolerance | High-security environments, untrusted nodes |
| `raft-manager` | Raft Consensus | Leader election, log replication |
| `gossip-coordinator` | Gossip Protocol | Large-scale state propagation |
| `consensus-builder` | Multi-Protocol | Generic consensus building |
| `crdt-synchronizer` | CRDTs | Conflict-free replicated data |
| `quorum-manager` | Quorum Systems | Distributed decision making |
| `security-manager` | Security Protocols | Authentication, authorization, encryption |

**Example Usage**:
```javascript
// High-security deployment with Byzantine fault tolerance
Task("Security Manager", "Implement authentication with BFT validation", "security-manager")
Task("Byzantine Coordinator", "Coordinate secure deployment across nodes", "byzantine-coordinator")
Task("Consensus Builder", "Ensure all nodes agree on deployment state", "consensus-builder")
```

---

### Performance & Optimization (5 Agents)

**Primary use**: Performance analysis, optimization, resource management

| Agent | Focus | Metrics |
|-------|-------|---------|
| `perf-analyzer` | Performance profiling | CPU, memory, I/O bottlenecks |
| `performance-benchmarker` | Benchmarking | Load testing, stress testing, comparisons |
| `task-orchestrator` | Task optimization | Parallel execution, scheduling |
| `memory-coordinator` | Memory management | Caching, state optimization |
| `smart-agent` | AI-driven optimization | Pattern learning, predictive optimization |

**Example Usage**:
```javascript
// Performance optimization workflow
Task("Perf Analyzer", "Profile API endpoint performance", "perf-analyzer")
Task("Performance Benchmarker", "Run load tests on optimized code", "performance-benchmarker")
Task("Smart Agent", "Learn optimization patterns from results", "smart-agent")
```

---

### GitHub & Repository Management (9 Agents)

**Primary use**: GitHub integration, PR management, CI/CD

| Agent | Focus | GitHub Integration |
|-------|-------|-------------------|
| `github-modes` | GitHub orchestration | Multi-mode GitHub operations |
| `pr-manager` | Pull requests | PR creation, review, merge |
| `code-review-swarm` | Collaborative reviews | Multi-reviewer coordination |
| `issue-tracker` | Issue management | Triaging, assignment, tracking |
| `release-manager` | Release orchestration | Version management, changelogs |
| `workflow-automation` | CI/CD automation | GitHub Actions, workflows |
| `project-board-sync` | Project management | Board sync, sprint tracking |
| `repo-architect` | Repository design | Structure, conventions, templates |
| `multi-repo-swarm` | Multi-repo coordination | Monorepo or multi-repo workflows |

**Example Usage**:
```bash
# Automated PR workflow
npx claude-flow github-swarm pr-create \
  --title "Add authentication" \
  --description "Implements OAuth2 authentication" \
  --reviewers "team-security"

# Multi-reviewer code review
Task("Code Review Swarm", "Coordinate security and architecture reviews", "code-review-swarm")
```

---

### Specialized Development (8 Agents)

**Primary use**: Domain-specific development tasks

| Agent | Specialization | Technologies |
|-------|----------------|--------------|
| `backend-dev` | Backend development | Node.js, Python, Java, Go, databases |
| `mobile-dev` | Mobile development | React Native, Flutter, iOS, Android |
| `ml-developer` | Machine learning | TensorFlow, PyTorch, scikit-learn |
| `cicd-engineer` | CI/CD pipelines | Jenkins, GitHub Actions, GitLab CI |
| `api-docs` | API documentation | OpenAPI, Swagger, API design |
| `system-architect` | System architecture | Microservices, cloud architecture |
| `code-analyzer` | Static analysis | Code quality, security scanning |
| `base-template-generator` | Project templates | Boilerplates, scaffolding |

**Example Usage**:
```javascript
// Full-stack development with specialists
Task("Backend Dev", "Build REST API with Express and PostgreSQL", "backend-dev")
Task("API Docs", "Generate OpenAPI documentation", "api-docs")
Task("CICD Engineer", "Setup GitHub Actions pipeline", "cicd-engineer")
Task("Code Analyzer", "Run security and quality scans", "code-analyzer")
```

---

### Testing & Validation (2 Agents)

**Primary use**: Test-driven development and production validation

| Agent | Approach | Coverage |
|-------|----------|----------|
| `tdd-london-swarm` | London School TDD | Mock-heavy, outside-in testing |
| `production-validator` | Production testing | Smoke tests, health checks, monitoring |

**TDD Workflow**:
```javascript
// London School TDD
Task("TDD London Swarm", "Implement feature with TDD (mocks first)", "tdd-london-swarm")

// Production validation
Task("Production Validator", "Validate deployment health", "production-validator")
```

---

### Migration & Planning (2 Agents)

**Primary use**: System migrations and infrastructure planning

| Agent | Focus | Use Case |
|-------|-------|----------|
| `migration-planner` | Migration strategy | Database migrations, platform migrations |
| `swarm-init` | Swarm initialization | Bootstrap coordination infrastructure |

---

## Integration Examples

### Example 1: Full-Stack Feature Development

```javascript
// Step 1: Initialize coordination
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 10 })

// Step 2: Spawn agents concurrently (single message)
Task("Researcher", "Research best practices for real-time notifications", "researcher")
Task("Architect", "Design notification system architecture", "system-architect")
Task("Backend Dev", "Implement WebSocket notification service", "backend-dev")
Task("Frontend Dev", "Create notification UI components", "coder")
Task("Database Dev", "Design notification storage schema", "code-analyzer")
Task("Tester", "Create comprehensive test suite", "tester")
Task("Reviewer", "Review code quality and security", "reviewer")
Task("API Docs", "Generate API documentation", "api-docs")
Task("CICD Engineer", "Setup deployment pipeline", "cicd-engineer")
Task("Performance Benchmarker", "Run load tests", "performance-benchmarker")

// Step 3: All agents use hooks for coordination
// Each agent automatically runs:
// - npx claude-flow hooks pre-task
// - npx claude-flow hooks post-edit
// - npx claude-flow hooks post-task
```

### Example 2: Security-Critical Deployment

```javascript
// Byzantine fault-tolerant deployment
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 6 })

Task("Security Manager", "Implement authentication and authorization", "security-manager")
Task("Byzantine Coordinator", "Setup BFT consensus for deployments", "byzantine-coordinator")
Task("Code Analyzer", "Run security scans and vulnerability checks", "code-analyzer")
Task("Reviewer", "Conduct security audit", "reviewer")
Task("Consensus Builder", "Ensure all security checks pass", "consensus-builder")
Task("CICD Engineer", "Deploy with security validation", "cicd-engineer")
```

### Example 3: SPARC-Driven Development

```bash
# Complete SPARC workflow with TDD
npx claude-flow sparc pipeline "Build user authentication system"

# This automatically:
# 1. Specification: Analyzes requirements
# 2. Pseudocode: Designs algorithms
# 3. Architecture: Creates system design
# 4. Refinement: Implements with TDD
# 5. Completion: Integrates and validates
```

### Example 4: GitHub-Integrated Workflow

```javascript
// Automated PR creation and review
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 5 })

Task("Coder", "Implement feature in new branch", "coder")
Task("Tester", "Create comprehensive test suite", "tester")
Task("PR Manager", "Create PR with detailed description", "pr-manager")
Task("Code Review Swarm", "Coordinate multi-reviewer code review", "code-review-swarm")
Task("Workflow Automation", "Trigger CI/CD checks", "workflow-automation")
```

---

## Troubleshooting Index

### Common Issues

#### 1. Agents Not Coordinating

**Symptoms**: Agents work independently, no state sharing

**Solution**:
```bash
# Verify swarm initialization
npx claude-flow status

# Check memory usage
npx claude-flow memory-usage

# Ensure hooks are running
npx claude-flow agent-metrics
```

#### 2. Performance Degradation

**Symptoms**: Slow execution, high token usage

**Solution**:
```javascript
// Use performance agents
Task("Perf Analyzer", "Profile slow operations", "perf-analyzer")
Task("Smart Agent", "Optimize workflow patterns", "smart-agent")

// Reduce agent count or use hierarchical topology
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 5 })
```

#### 3. Hook Failures

**Symptoms**: `pre-task` or `post-task` errors

**Solution**:
```bash
# Verify Claude Flow installation
npx claude-flow@alpha --version

# Reinstall if needed
npm install -g claude-flow@alpha

# Check hook configuration
npx claude-flow hooks validate
```

#### 4. Memory/State Issues

**Symptoms**: Agents lose context, duplicate work

**Solution**:
```bash
# Check memory status
npx claude-flow memory-usage

# Clear corrupted state
npx claude-flow memory-clear --session-id "swarm-xyz"

# Use memory coordinator
Task("Memory Coordinator", "Manage agent state coordination", "memory-coordinator")
```

#### 5. GitHub Integration Issues

**Symptoms**: PR creation fails, workflow automation errors

**Solution**:
```bash
# Verify GitHub token
echo $GITHUB_TOKEN

# Test GitHub connection
npx claude-flow github-test

# Use GitHub agent for debugging
Task("GitHub Modes", "Debug GitHub integration issues", "github-modes")
```

---

## Best Practices Summary

### 1. Concurrent Execution
- **Always spawn agents in parallel** (single message)
- **Batch all operations** (TodoWrite, file ops, bash commands)
- **Use appropriate topology** (mesh for small, hierarchical for large)

### 2. Agent Selection
- **Start with core agents** (coder, tester, reviewer)
- **Add specialists** as needed (backend-dev, security-manager)
- **Use coordinators** for 5+ agents

### 3. Coordination
- **Initialize swarm** before spawning multiple agents
- **Use hooks** for state management
- **Monitor progress** with status commands

### 4. Performance
- **Limit agent count** (5-10 for most tasks)
- **Use smart-agent** for learning optimization patterns
- **Profile with perf-analyzer** for bottlenecks

### 5. Quality
- **Always include tester** in workflows
- **Add reviewer** for critical code
- **Use code-analyzer** for security scans

---

## Advanced Features

### Neural Training

```bash
# Train patterns from successful workflows
npx claude-flow neural-train --session-id "swarm-xyz"

# Check neural model status
npx claude-flow neural-status

# View learned patterns
npx claude-flow neural-patterns
```

### Cross-Session Memory

```bash
# Export session state
npx claude-flow hooks session-end --export-metrics true

# Restore previous session
npx claude-flow hooks session-restore --session-id "swarm-xyz"
```

### Self-Healing Workflows

```bash
# Enable auto-recovery
npx claude-flow config set auto-heal true

# Monitor self-healing events
npx claude-flow monitor --watch-healing
```

---

## Command Reference

### SPARC Commands
```bash
npx claude-flow sparc modes                    # List all modes
npx claude-flow sparc run <mode> "<task>"      # Run specific mode
npx claude-flow sparc tdd "<feature>"          # TDD workflow
npx claude-flow sparc batch <modes> "<task>"   # Parallel execution
npx claude-flow sparc pipeline "<task>"        # Full pipeline
```

### Monitoring Commands
```bash
npx claude-flow status                # Swarm status
npx claude-flow agent-list            # List active agents
npx claude-flow agent-metrics         # Performance metrics
npx claude-flow task-status           # Task progress
npx claude-flow task-results          # Completed tasks
```

### Memory Commands
```bash
npx claude-flow memory-usage          # Memory statistics
npx claude-flow memory-clear          # Clear session memory
npx claude-flow memory-export         # Export memory state
```

### GitHub Commands
```bash
npx claude-flow github-swarm          # GitHub operations
npx claude-flow repo-analyze          # Analyze repository
npx claude-flow pr-enhance            # Enhance PR description
npx claude-flow issue-triage          # Triage issues
npx claude-flow code-review           # Automated review
```

---

## Quick Reference Cards

### Core Development Team
```javascript
Task("Researcher", "Research technical approaches", "researcher")
Task("Planner", "Break down requirements", "planner")
Task("Coder", "Implement features", "coder")
Task("Tester", "Create test suite", "tester")
Task("Reviewer", "Review code quality", "reviewer")
```

### Backend Development
```javascript
Task("Backend Dev", "Build REST API", "backend-dev")
Task("Database Dev", "Design database schema", "code-analyzer")
Task("API Docs", "Generate API documentation", "api-docs")
Task("Security Manager", "Implement authentication", "security-manager")
```

### Frontend Development
```javascript
Task("Frontend Dev", "Create UI components", "coder")
Task("Mobile Dev", "Build mobile apps", "mobile-dev")
Task("Reviewer", "Review UI/UX code", "reviewer")
Task("Tester", "Create E2E tests", "tester")
```

### DevOps Pipeline
```javascript
Task("CICD Engineer", "Setup CI/CD pipeline", "cicd-engineer")
Task("Code Analyzer", "Run security scans", "code-analyzer")
Task("Production Validator", "Validate deployment", "production-validator")
Task("Performance Benchmarker", "Run load tests", "performance-benchmarker")
```

---

## Next Steps

1. **Read**: [INDEX.md](./INDEX.md) - Quick reference and navigation
2. **Study**: [BEST-PRACTICES.md](./BEST-PRACTICES.md) - Detailed patterns and workflows
3. **Practice**: Start with simple 2-3 agent workflows
4. **Scale**: Gradually add more agents and coordination
5. **Optimize**: Use neural training and performance analysis

---

## Support & Resources

- **Documentation**: https://github.com/ruvnet/claude-flow
- **Issues**: https://github.com/ruvnet/claude-flow/issues
- **Community**: Join our Discord for real-time support
- **Examples**: Browse `/examples` directory for more workflows

---

**Remember**: Claude Flow coordinates, Claude Code creates!