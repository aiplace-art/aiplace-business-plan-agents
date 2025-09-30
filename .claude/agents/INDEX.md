# SPARC Agent System - Quick Reference Index

> Fast navigation and command reference for all 54 agents

## Table of Contents

- [Alphabetical Agent List](#alphabetical-agent-list)
- [Category Navigation](#category-navigation)
- [Command Quick Reference](#command-quick-reference)
- [Use Case Mapping](#use-case-mapping)
- [Topology Selection](#topology-selection)

---

## Alphabetical Agent List

| Agent | Category | Primary Function | Complexity |
|-------|----------|------------------|------------|
| `adaptive-coordinator` | Swarm Coordination | Dynamic workload adaptation | Advanced |
| `api-docs` | Specialized Development | API documentation generation | Basic |
| `backend-dev` | Specialized Development | Backend development | Intermediate |
| `base-template-generator` | Specialized Development | Project scaffolding | Basic |
| `byzantine-coordinator` | Consensus & Distributed | Byzantine fault tolerance | Advanced |
| `cicd-engineer` | Specialized Development | CI/CD pipeline setup | Intermediate |
| `code-analyzer` | Specialized Development | Static code analysis | Intermediate |
| `code-review-swarm` | GitHub & Repository | Multi-reviewer coordination | Advanced |
| `coder` | Core Development | Code implementation | Basic |
| `collective-intelligence-coordinator` | Swarm Coordination | Emergent problem-solving | Advanced |
| `consensus-builder` | Consensus & Distributed | Generic consensus | Advanced |
| `crdt-synchronizer` | Consensus & Distributed | Conflict-free replication | Advanced |
| `gossip-coordinator` | Consensus & Distributed | State propagation | Advanced |
| `github-modes` | GitHub & Repository | GitHub orchestration | Intermediate |
| `hierarchical-coordinator` | Swarm Coordination | Hierarchical management | Intermediate |
| `issue-tracker` | GitHub & Repository | Issue management | Basic |
| `memory-coordinator` | Performance & Optimization | Memory management | Intermediate |
| `mesh-coordinator` | Swarm Coordination | Peer-to-peer coordination | Intermediate |
| `migration-planner` | Migration & Planning | Migration strategy | Advanced |
| `ml-developer` | Specialized Development | Machine learning | Advanced |
| `mobile-dev` | Specialized Development | Mobile development | Intermediate |
| `multi-repo-swarm` | GitHub & Repository | Multi-repo coordination | Advanced |
| `perf-analyzer` | Performance & Optimization | Performance profiling | Intermediate |
| `performance-benchmarker` | Performance & Optimization | Load testing | Intermediate |
| `planner` | Core Development | Project planning | Basic |
| `pr-manager` | GitHub & Repository | Pull request management | Intermediate |
| `production-validator` | Testing & Validation | Production validation | Advanced |
| `project-board-sync` | GitHub & Repository | Project board sync | Basic |
| `pseudocode` | SPARC Methodology | Algorithm design | Intermediate |
| `quorum-manager` | Consensus & Distributed | Quorum management | Advanced |
| `raft-manager` | Consensus & Distributed | Raft consensus | Advanced |
| `refinement` | SPARC Methodology | TDD implementation | Intermediate |
| `release-manager` | GitHub & Repository | Release orchestration | Intermediate |
| `repo-architect` | GitHub & Repository | Repository design | Intermediate |
| `researcher` | Core Development | Technical research | Basic |
| `reviewer` | Core Development | Code review | Basic |
| `security-manager` | Consensus & Distributed | Security protocols | Advanced |
| `smart-agent` | Performance & Optimization | AI-driven optimization | Advanced |
| `sparc-coder` | SPARC Methodology | SPARC-aware coding | Intermediate |
| `sparc-coord` | SPARC Methodology | SPARC orchestration | Advanced |
| `specification` | SPARC Methodology | Requirements analysis | Intermediate |
| `swarm-init` | Migration & Planning | Swarm initialization | Basic |
| `swarm-memory-manager` | Swarm Coordination | State management | Intermediate |
| `system-architect` | Specialized Development | Architecture design | Advanced |
| `task-orchestrator` | Performance & Optimization | Task optimization | Intermediate |
| `tdd-london-swarm` | Testing & Validation | London School TDD | Advanced |
| `tester` | Core Development | Test engineering | Basic |
| `workflow-automation` | GitHub & Repository | CI/CD automation | Intermediate |

---

## Category Navigation

### Core Development (5)
Essential agents for fundamental development tasks

```javascript
coder             → Code implementation
reviewer          → Code review & quality
tester            → Test engineering
planner           → Project planning
researcher        → Technical research
```

**Quick Start**: `Task("Coder", "Build feature", "coder")`

---

### SPARC Methodology (6)
Systematic development following SPARC phases

```javascript
sparc-coord       → SPARC orchestration
specification     → Requirements analysis
pseudocode        → Algorithm design
architecture      → System design (use 'system-architect' agent)
refinement        → TDD implementation
sparc-coder       → SPARC-aware coding
```

**Quick Start**: `npx claude-flow sparc pipeline "Build API"`

---

### Swarm Coordination (5)
Multi-agent orchestration patterns

```javascript
hierarchical-coordinator             → Leader-based coordination
mesh-coordinator                     → Peer-to-peer coordination
adaptive-coordinator                 → Dynamic adaptation
collective-intelligence-coordinator  → Emergent solutions
swarm-memory-manager                → State management
```

**Quick Start**: `mcp__claude-flow__swarm_init({ topology: "mesh" })`

---

### Consensus & Distributed (7)
Fault tolerance and distributed systems

```javascript
byzantine-coordinator  → Byzantine fault tolerance
raft-manager          → Raft consensus protocol
gossip-coordinator    → Gossip protocol
consensus-builder     → Generic consensus
crdt-synchronizer     → CRDTs
quorum-manager        → Quorum systems
security-manager      → Security protocols
```

**Quick Start**: `Task("Security Manager", "Secure deployment", "security-manager")`

---

### Performance & Optimization (5)
Performance analysis and optimization

```javascript
perf-analyzer              → Performance profiling
performance-benchmarker    → Load testing
task-orchestrator         → Task optimization
memory-coordinator        → Memory management
smart-agent               → AI optimization
```

**Quick Start**: `Task("Perf Analyzer", "Profile API", "perf-analyzer")`

---

### GitHub & Repository (9)
GitHub integration and repository management

```javascript
github-modes          → GitHub orchestration
pr-manager           → Pull request management
code-review-swarm    → Multi-reviewer coordination
issue-tracker        → Issue management
release-manager      → Release orchestration
workflow-automation  → CI/CD automation
project-board-sync   → Project board sync
repo-architect       → Repository design
multi-repo-swarm     → Multi-repo coordination
```

**Quick Start**: `Task("PR Manager", "Create PR", "pr-manager")`

---

### Specialized Development (8)
Domain-specific development

```javascript
backend-dev              → Backend development
mobile-dev               → Mobile development
ml-developer             → Machine learning
cicd-engineer           → CI/CD pipelines
api-docs                → API documentation
system-architect        → System architecture
code-analyzer           → Static analysis
base-template-generator → Project templates
```

**Quick Start**: `Task("Backend Dev", "Build REST API", "backend-dev")`

---

### Testing & Validation (2)
Testing methodologies and validation

```javascript
tdd-london-swarm       → London School TDD
production-validator   → Production validation
```

**Quick Start**: `Task("TDD London Swarm", "TDD feature", "tdd-london-swarm")`

---

### Migration & Planning (2)
Migrations and infrastructure

```javascript
migration-planner  → Migration strategy
swarm-init        → Swarm initialization
```

**Quick Start**: `Task("Migration Planner", "Plan DB migration", "migration-planner")`

---

## Command Quick Reference

### Agent Spawning

```javascript
// Single agent
Task("Agent Name", "Task description", "agent-type")

// Multiple agents (concurrent)
Task("Researcher", "Research patterns", "researcher")
Task("Coder", "Implement feature", "coder")
Task("Tester", "Create tests", "tester")
```

### SPARC Commands

```bash
# List modes
npx claude-flow sparc modes

# Run specific mode
npx claude-flow sparc run <mode> "<task>"

# TDD workflow
npx claude-flow sparc tdd "<feature>"

# Parallel execution
npx claude-flow sparc batch <modes> "<task>"

# Full pipeline
npx claude-flow sparc pipeline "<task>"
```

### Coordination Setup

```javascript
// Initialize swarm
mcp__claude-flow__swarm_init({
  topology: "mesh|hierarchical|adaptive",
  maxAgents: 10
})

// Spawn agent types for coordination
mcp__claude-flow__agent_spawn({ type: "researcher" })
```

### Monitoring

```bash
# Status
npx claude-flow status
npx claude-flow agent-list
npx claude-flow agent-metrics

# Tasks
npx claude-flow task-status
npx claude-flow task-results

# Memory
npx claude-flow memory-usage
```

### Hooks

```bash
# Pre-task
npx claude-flow hooks pre-task --description "Task"

# Post-edit
npx claude-flow hooks post-edit --file "file.js"

# Post-task
npx claude-flow hooks post-task --task-id "task-123"

# Session management
npx claude-flow hooks session-restore --session-id "swarm-xyz"
npx claude-flow hooks session-end --export-metrics true
```

---

## Use Case Mapping

### I want to... → Use these agents

#### Build a Full-Stack Application
```javascript
Task("System Architect", "Design architecture", "system-architect")
Task("Backend Dev", "Build REST API", "backend-dev")
Task("Coder", "Create frontend", "coder")
Task("Database Dev", "Design schema", "code-analyzer")
Task("Tester", "Create test suite", "tester")
Task("Reviewer", "Review code", "reviewer")
```

#### Implement a Feature with TDD
```javascript
Task("Specification", "Define requirements", "specification")
Task("TDD London Swarm", "Implement with TDD", "tdd-london-swarm")
Task("Reviewer", "Review implementation", "reviewer")
```

#### Optimize Performance
```javascript
Task("Perf Analyzer", "Profile bottlenecks", "perf-analyzer")
Task("Performance Benchmarker", "Run load tests", "performance-benchmarker")
Task("Smart Agent", "Learn optimization patterns", "smart-agent")
Task("Coder", "Apply optimizations", "coder")
```

#### Secure a System
```javascript
Task("Security Manager", "Implement security", "security-manager")
Task("Code Analyzer", "Security scan", "code-analyzer")
Task("Reviewer", "Security audit", "reviewer")
Task("Byzantine Coordinator", "Setup BFT", "byzantine-coordinator")
```

#### Create a CI/CD Pipeline
```javascript
Task("CICD Engineer", "Setup pipeline", "cicd-engineer")
Task("Workflow Automation", "Configure automation", "workflow-automation")
Task("Production Validator", "Setup validation", "production-validator")
Task("Code Analyzer", "Add quality gates", "code-analyzer")
```

#### Manage GitHub Workflow
```javascript
Task("PR Manager", "Create PRs", "pr-manager")
Task("Code Review Swarm", "Coordinate reviews", "code-review-swarm")
Task("Issue Tracker", "Manage issues", "issue-tracker")
Task("Release Manager", "Handle releases", "release-manager")
```

#### Design System Architecture
```javascript
Task("Researcher", "Research patterns", "researcher")
Task("System Architect", "Design architecture", "system-architect")
Task("Specification", "Document requirements", "specification")
Task("Reviewer", "Architecture review", "reviewer")
```

#### Migrate Systems
```javascript
Task("Migration Planner", "Plan migration", "migration-planner")
Task("Backend Dev", "Implement migration", "backend-dev")
Task("Tester", "Test migration", "tester")
Task("Production Validator", "Validate in prod", "production-validator")
```

#### Build Mobile Apps
```javascript
Task("Mobile Dev", "Build mobile app", "mobile-dev")
Task("API Docs", "Document API", "api-docs")
Task("Tester", "Mobile testing", "tester")
Task("Reviewer", "Code review", "reviewer")
```

#### Develop ML Solutions
```javascript
Task("Researcher", "Research ML approaches", "researcher")
Task("ML Developer", "Implement ML model", "ml-developer")
Task("Performance Benchmarker", "Benchmark model", "performance-benchmarker")
Task("Coder", "Integrate ML pipeline", "coder")
```

#### Create Project Template
```javascript
Task("Base Template Generator", "Generate template", "base-template-generator")
Task("Repo Architect", "Define structure", "repo-architect")
Task("CICD Engineer", "Setup CI/CD", "cicd-engineer")
Task("Code Analyzer", "Add quality checks", "code-analyzer")
```

---

## Topology Selection

### Quick Decision Tree

```
How many agents?
  ├─ 1-5 agents      → mesh
  ├─ 5-15 agents     → hierarchical
  └─ 15+ agents      → adaptive

What's the workload?
  ├─ Stable          → hierarchical
  ├─ Dynamic         → adaptive
  └─ Collaborative   → mesh

What's the priority?
  ├─ Speed           → mesh
  ├─ Scalability     → hierarchical
  ├─ Resilience      → adaptive
  └─ Innovation      → collective-intelligence
```

### Topology Comparison

| Topology | Agents | Coordination Overhead | Best For |
|----------|--------|----------------------|----------|
| **Mesh** | 1-8 | Low | Small teams, rapid iteration |
| **Hierarchical** | 5-20 | Medium | Clear structure, task delegation |
| **Adaptive** | 10-50+ | High | Dynamic workloads, scaling |
| **Collective Intelligence** | 5-15 | Medium-High | Complex problems, research |

### Topology Commands

```javascript
// Mesh - peer-to-peer
mcp__claude-flow__swarm_init({ topology: "mesh", maxAgents: 6 })

// Hierarchical - leader-based
mcp__claude-flow__swarm_init({ topology: "hierarchical", maxAgents: 15 })

// Adaptive - dynamic
mcp__claude-flow__swarm_init({ topology: "adaptive", maxAgents: 30 })

// Collective Intelligence - emergent
mcp__claude-flow__swarm_init({ topology: "collective", maxAgents: 10 })
```

---

## Agent Complexity Levels

### Basic (14 agents)
Easy to use, minimal configuration

```
coder, reviewer, tester, planner, researcher
issue-tracker, project-board-sync, api-docs
base-template-generator, swarm-init
```

### Intermediate (20 agents)
Moderate complexity, domain knowledge helpful

```
backend-dev, mobile-dev, cicd-engineer, code-analyzer
pr-manager, release-manager, repo-architect, github-modes
workflow-automation, mesh-coordinator, hierarchical-coordinator
memory-coordinator, task-orchestrator, perf-analyzer
performance-benchmarker, specification, pseudocode
refinement, sparc-coder, swarm-memory-manager
```

### Advanced (20 agents)
Complex coordination, specialized knowledge required

```
system-architect, ml-developer, migration-planner
adaptive-coordinator, collective-intelligence-coordinator
byzantine-coordinator, raft-manager, gossip-coordinator
consensus-builder, crdt-synchronizer, quorum-manager
security-manager, smart-agent, sparc-coord
code-review-swarm, multi-repo-swarm, tdd-london-swarm
production-validator
```

---

## Common Patterns

### Pattern 1: Core Development Team
```javascript
Task("Researcher", "Research approach", "researcher")
Task("Planner", "Break down tasks", "planner")
Task("Coder", "Implement features", "coder")
Task("Tester", "Create tests", "tester")
Task("Reviewer", "Review code", "reviewer")
```

### Pattern 2: SPARC Workflow
```bash
npx claude-flow sparc run specification "Requirements"
npx claude-flow sparc run pseudocode "Algorithm"
npx claude-flow sparc run architect "Architecture"
npx claude-flow sparc tdd "Implementation"
npx claude-flow sparc run integration "Integration"
```

### Pattern 3: Full-Stack with Specialists
```javascript
Task("System Architect", "Design system", "system-architect")
Task("Backend Dev", "Build API", "backend-dev")
Task("Mobile Dev", "Build mobile app", "mobile-dev")
Task("CICD Engineer", "Setup pipeline", "cicd-engineer")
Task("Security Manager", "Implement security", "security-manager")
```

### Pattern 4: Performance Optimization
```javascript
Task("Perf Analyzer", "Profile code", "perf-analyzer")
Task("Performance Benchmarker", "Benchmark", "performance-benchmarker")
Task("Smart Agent", "Learn patterns", "smart-agent")
Task("Coder", "Apply fixes", "coder")
Task("Tester", "Verify improvements", "tester")
```

### Pattern 5: GitHub Automation
```javascript
Task("Issue Tracker", "Triage issues", "issue-tracker")
Task("Planner", "Plan sprint", "planner")
Task("Coder", "Implement features", "coder")
Task("PR Manager", "Create PRs", "pr-manager")
Task("Code Review Swarm", "Review code", "code-review-swarm")
Task("Workflow Automation", "Run CI/CD", "workflow-automation")
```

---

## Performance Tips

### Optimize Token Usage (32.3% reduction)
- Use specific agent instructions
- Batch operations in single messages
- Leverage memory for context sharing
- Use smart-agent for pattern learning

### Maximize Speed (2.8-4.4x faster)
- Spawn agents concurrently
- Use mesh topology for small teams
- Enable hooks for automation
- Cache common operations

### Improve Quality (84.8% solve rate)
- Always include tester agent
- Use reviewer for critical code
- Run code-analyzer for security
- Follow SPARC methodology

---

## Navigation

- **[README.md](./README.md)** - Comprehensive guide with examples
- **[BEST-PRACTICES.md](./BEST-PRACTICES.md)** - Detailed patterns and workflows
- **[CLAUDE.md](../../CLAUDE.md)** - Project configuration

---

**Quick Help**: Use `npx claude-flow sparc modes` to list all available modes