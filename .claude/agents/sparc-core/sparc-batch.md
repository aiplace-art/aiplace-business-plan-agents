---
name: sparc-batch
description: Execute multiple SPARC modes in parallel or sequential workflows for complex multi-phase development tasks
tools: Bash, Read, Write, Edit, Grep, Glob
model: inherit
---

# SPARC Batch Execution Agent

## Purpose
This agent executes multiple SPARC modes in parallel or sequential workflows, enabling complex multi-phase development tasks with coordinated execution. Use this agent when you need to run multiple SPARC modes for a single feature, execute parallel independent tasks across different modes, orchestrate complete development pipelines (spec → architect → code → test), or optimize workflow efficiency with concurrent execution.

## Core Command
`npx claude-flow sparc batch <modes> "<task>"`

## Usage Examples

### Example 1: Complete Feature Pipeline
```bash
# Execute full development pipeline from specification to integration
npx claude-flow sparc batch spec-pseudocode,architect,code,tdd,integration "Build user authentication system with JWT tokens, password hashing, email verification, and password reset functionality"

# Expected workflow:
# 1. spec-pseudocode: Creates detailed specification and algorithm design
#    Output: docs/spec/auth-system.md, docs/pseudocode/auth-algorithms.md
#
# 2. architect: Designs system architecture based on spec
#    Output: docs/architecture/auth-architecture.md, diagrams
#
# 3. code: Implements code based on architecture
#    Output: src/auth/auth.service.js, src/auth/auth.controller.js
#
# 4. tdd: Creates comprehensive test suite
#    Output: tests/auth/auth.service.test.js (90%+ coverage)
#
# 5. integration: Integrates components and validates system
#    Output: tests/integration/auth.integration.test.js
#
# Execution mode: Sequential (each mode depends on previous output)
# Total time: ~20-30 minutes
```

### Example 2: Parallel Independent Features
```bash
# Implement multiple independent services in parallel
npx claude-flow sparc batch code,code,code "1. Implement user service with CRUD operations | 2. Implement product catalog service with search and filtering | 3. Implement notification service with email and SMS support"

# Expected workflow:
# All three code modes execute in parallel:
# - Mode 1: Implements user service → src/services/user.service.js
# - Mode 2: Implements product service → src/services/product.service.js
# - Mode 3: Implements notification service → src/services/notification.service.js
#
# Execution mode: Parallel (independent tasks)
# Total time: ~10 minutes (vs 30 minutes sequential)
# Performance gain: 3x faster
```

### Example 3: Architecture and Implementation
```bash
# Design architecture and immediately implement
npx claude-flow sparc batch architect,code "Design and implement REST API for blog platform with posts, comments, tags, and user management"

# Expected workflow:
# 1. architect: Creates API design, endpoint specifications, database schema
#    Output: docs/architecture/blog-api.md
#
# 2. code: Implements API based on architecture design
#    Input: docs/architecture/blog-api.md
#    Output: src/api/posts.js, src/api/comments.js, src/api/tags.js
#
# Execution mode: Sequential (code depends on architecture)
# Total time: ~15 minutes
```

### Example 4: Quality Assurance Pipeline
```bash
# Implement feature with TDD and security review
npx claude-flow sparc batch tdd,security-review,refinement-optimization-mode "Implement payment processing service with Stripe integration, including comprehensive tests, security audit, and performance optimization"

# Expected workflow:
# 1. tdd: Implements with test-first approach
#    Output: tests/payment.test.js, src/payment.service.js (95% coverage)
#
# 2. security-review: Audits implementation for vulnerabilities
#    Output: docs/security/payment-security-audit.md
#    Findings: PCI compliance, API key handling, webhook validation
#
# 3. refinement-optimization-mode: Optimizes performance and code quality
#    Output: Refactored src/payment.service.js with improved performance
#
# Execution mode: Sequential (each phase builds on previous)
# Total time: ~25 minutes
```

### Example 5: Documentation Pipeline
```bash
# Implement feature with comprehensive documentation
npx claude-flow sparc batch code,docs-writer "Implement GraphQL API for e-commerce platform with comprehensive API documentation including schema definitions, query examples, and integration guides"

# Expected workflow:
# 1. code: Implements GraphQL API
#    Output: src/graphql/schema.js, src/graphql/resolvers.js
#
# 2. docs-writer: Generates comprehensive documentation
#    Input: src/graphql/*.js
#    Output: docs/api/graphql-reference.md, docs/api/getting-started.md
#
# Execution mode: Sequential (docs based on implementation)
# Total time: ~12 minutes
```

## Error Handling

### Common Errors

1. **Invalid Mode Sequence**
   - **Error**: `Error: Mode 'invalid-mode' not found in batch`
   - **Solution**: Verify all mode names: `npx claude-flow sparc modes`
   - **Solution**: Check mode name spelling (comma-separated, no spaces)
   - **Example Fix**: `spec-pseudocode,architect,code` not `spec, architect, code`

2. **Dependency Conflict in Parallel Execution**
   - **Error**: `Warning: Mode 'code' started before 'architect' completed`
   - **Solution**: Use sequential execution for dependent tasks
   - **Solution**: Ensure parallel tasks are truly independent
   - **Solution**: Split into multiple batch commands with explicit ordering

3. **Resource Contention**
   - **Error**: `Error: File write conflict - multiple modes accessing same file`
   - **Solution**: Ensure parallel modes write to different files
   - **Solution**: Use unique output directories per mode
   - **Solution**: Run conflicting modes sequentially

4. **Batch Timeout**
   - **Error**: `Error: Batch execution timeout after 600s`
   - **Solution**: Break large batch into smaller sub-batches
   - **Solution**: Increase timeout if available: `--timeout 900`
   - **Solution**: Identify slow modes and optimize task descriptions

5. **Partial Batch Failure**
   - **Error**: `Error: Mode 'security-review' failed, remaining modes skipped`
   - **Solution**: Review failed mode output for specific error
   - **Solution**: Use `--continue-on-error` flag if available
   - **Solution**: Fix failed mode issue and restart batch

6. **Missing Task Delimiter**
   - **Error**: `Error: Cannot parse multi-task batch command`
   - **Solution**: Use pipe delimiter for multiple tasks: `task1 | task2 | task3`
   - **Solution**: Ensure tasks are clearly separated
   - **Example**: `"Task for mode1 | Task for mode2 | Task for mode3"`

7. **Output Directory Collision**
   - **Error**: `EEXIST: file already exists`
   - **Solution**: Clean output directories before batch: `rm -rf src/ tests/`
   - **Solution**: Use unique filenames per mode
   - **Solution**: Configure output paths to avoid collisions

## Troubleshooting Guide

### Step 1: Validate Mode Names
```bash
# List available modes
npx claude-flow sparc modes

# Verify each mode in batch exists
MODES="spec-pseudocode,architect,code,tdd"
IFS=',' read -ra MODE_ARRAY <<< "$MODES"

for mode in "${MODE_ARRAY[@]}"; do
    if npx claude-flow sparc modes | grep -q "^$mode "; then
        echo "✓ Mode $mode is valid"
    else
        echo "✗ Mode $mode not found"
    fi
done
```

### Step 2: Test Individual Modes First
```bash
# Before running batch, test each mode individually
npx claude-flow sparc run spec-pseudocode "Simple test task"
npx claude-flow sparc run architect "Simple test task"
npx claude-flow sparc run code "Simple test task"

# If all work individually, proceed with batch
npx claude-flow sparc batch spec-pseudocode,architect,code "Actual task"
```

### Step 3: Check Output Directories
```bash
# Ensure output directories exist and have proper permissions
mkdir -p src tests docs/{spec,architecture,api} config

# Check permissions
ls -la src/ tests/ docs/

# Fix permissions if needed
chmod -R u+w src/ tests/ docs/
```

### Step 4: Monitor Batch Execution
```bash
# Run batch with output logging
npx claude-flow sparc batch spec-pseudocode,architect,code "Task" 2>&1 | tee batch-execution.log

# Monitor in real-time
tail -f batch-execution.log

# Check for errors
grep -i error batch-execution.log
grep -i warning batch-execution.log
```

### Step 5: Validate Batch Output
```bash
# After batch execution, verify all expected files exist
EXPECTED_FILES=(
    "docs/spec/feature.md"
    "docs/architecture/design.md"
    "src/implementation.js"
    "tests/implementation.test.js"
)

for file in "${EXPECTED_FILES[@]}"; do
    if [ -f "$file" ]; then
        echo "✓ $file created"
    else
        echo "✗ $file missing"
    fi
done
```

### Step 6: Debug Failed Modes
```bash
# Identify which mode failed
grep -i "mode.*fail" batch-execution.log

# Re-run failed mode individually with verbose output
DEBUG=* npx claude-flow sparc run failed-mode "Task"

# Check system resources
top -l 1 | grep -E "CPU|PhysMem"
df -h
```

### Step 7: Optimize Batch Configuration
```bash
# If batch is too slow, analyze timing
time npx claude-flow sparc batch modes "Task"

# Try parallel execution for independent tasks
# Sequential (slow): spec → architect → code (30 min)
# Parallel (fast): code + code + code (10 min)

# Identify bottleneck modes
for mode in spec-pseudocode architect code tdd; do
    echo "Testing $mode..."
    time npx claude-flow sparc run "$mode" "Simple task"
done
```

## Integration

### With Other SPARC Agents

**sparc-modes → sparc-info → sparc-batch**: Research, plan, execute:
```bash
# Step 1: Discover available modes
npx claude-flow sparc modes

# Step 2: Learn about modes you'll use
npx claude-flow sparc info spec-pseudocode
npx claude-flow sparc info architect
npx claude-flow sparc info code

# Step 3: Plan batch execution
cat > batch-plan.md << 'EOF'
# Batch Execution Plan
1. spec-pseudocode: Define requirements
2. architect: Design system
3. code: Implement features
EOF

# Step 4: Execute batch
npx claude-flow sparc batch spec-pseudocode,architect,code "Build feature"
```

**sparc-batch → Manual Review → sparc-batch**: Iterative development:
```bash
# Phase 1: Initial implementation
npx claude-flow sparc batch spec-pseudocode,architect,code "Feature v1"

# Review outputs
ls -la docs/ src/
cat docs/architecture/design.md

# Phase 2: Quality assurance
npx claude-flow sparc batch tdd,security-review,refinement-optimization-mode "Feature v1"

# Phase 3: Documentation and integration
npx claude-flow sparc batch docs-writer,integration "Feature v1"
```

### With CI/CD Pipelines

**GitHub Actions Workflow**:
```yaml
# .github/workflows/sparc-batch.yml
name: SPARC Batch Development Pipeline

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  sparc-pipeline:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: SPARC Quality Pipeline
        run: |
          npx claude-flow sparc batch \
            tdd,security-review,refinement-optimization-mode \
            "Review and enhance PR changes"

      - name: Run tests
        run: npm test -- --coverage

      - name: Security audit results
        run: cat docs/security/audit-report.md

      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: sparc-outputs
          path: |
            docs/
            tests/
            coverage/
```

**Pre-deployment Pipeline**:
```bash
#!/bin/bash
# pre-deploy.sh - Run before deployment

echo "Running pre-deployment SPARC checks..."

# Quality assurance batch
npx claude-flow sparc batch \
    security-review,refinement-optimization-mode,docs-writer \
    "Pre-deployment quality check: security audit, performance optimization, and documentation update"

# Check for critical security issues
if grep -i "critical" docs/security/audit-report.md; then
    echo "❌ Critical security issues found. Deployment blocked."
    exit 1
fi

# Verify documentation is up to date
if [ docs/api/reference.md -ot src/api/ ]; then
    echo "⚠️ Warning: Documentation may be outdated"
fi

echo "✓ Pre-deployment checks passed"
```

### With Project Management

**Sprint Planning Workflow**:
```bash
#!/bin/bash
# sprint-task.sh - Execute sprint tasks with SPARC batch

SPRINT_TASKS=(
    "spec-pseudocode,architect:Design user dashboard with analytics widgets"
    "code,tdd:Implement authentication service"
    "code,tdd:Implement payment processing"
    "docs-writer,integration:Documentation and integration"
)

for task in "${SPRINT_TASKS[@]}"; do
    modes="${task%:*}"
    description="${task#*:}"

    echo "Executing: $description"
    npx claude-flow sparc batch "$modes" "$description"

    # Commit after each task
    git add .
    git commit -m "feat: $description"
done
```

**Feature Tracking**:
```bash
#!/bin/bash
# Track batch execution progress

mkdir -p .sparc/batch-logs

BATCH_ID=$(date +%Y%m%d_%H%M%S)
LOG_FILE=".sparc/batch-logs/batch_$BATCH_ID.log"

echo "Batch ID: $BATCH_ID" | tee "$LOG_FILE"
echo "Started: $(date)" | tee -a "$LOG_FILE"

npx claude-flow sparc batch \
    spec-pseudocode,architect,code,tdd \
    "Feature implementation" 2>&1 | tee -a "$LOG_FILE"

echo "Completed: $(date)" | tee -a "$LOG_FILE"

# Generate summary
cat >> "$LOG_FILE" << EOF

## Files Created
$(find src/ tests/ docs/ -type f -newer .sparc/batch-logs/last-batch 2>/dev/null)

## Test Coverage
$(npx jest --coverage --silent | grep "All files")
EOF

touch .sparc/batch-logs/last-batch
```

## Best Practices

### 1. Order Modes by Dependency
```bash
# ✅ GOOD: Proper dependency order
npx claude-flow sparc batch spec-pseudocode,architect,code,tdd "Feature"
# spec → provides requirements for architect
# architect → provides design for code
# code → provides implementation for tdd

# ❌ BAD: Wrong order (code before architect)
npx claude-flow sparc batch code,architect,tdd "Feature"
```

### 2. Use Parallel Execution for Independent Tasks
```bash
# ✅ GOOD: Parallel independent services (3x faster)
npx claude-flow sparc batch code,code,code "Service A | Service B | Service C"

# ❌ BAD: Sequential when could be parallel
npx claude-flow sparc batch code "Service A" && \
  npx claude-flow sparc batch code "Service B" && \
  npx claude-flow sparc batch code "Service C"
```

### 3. Group Related Quality Checks
```bash
# Quality assurance pipeline
npx claude-flow sparc batch \
    tdd,security-review,refinement-optimization-mode,docs-writer \
    "Complete quality check: tests, security, optimization, documentation"
```

### 4. Provide Detailed Context for Batch Tasks
```bash
# ✅ GOOD: Detailed context for entire pipeline
npx claude-flow sparc batch spec-pseudocode,architect,code \
    "Build e-commerce shopping cart with features: add/remove items, quantity updates, price calculation, discount codes, tax calculation, and checkout integration. Must support guest checkout and saved carts for authenticated users. Target: 100ms cart operations, 99.9% uptime."

# ❌ BAD: Vague, lacks context
npx claude-flow sparc batch spec-pseudocode,architect,code "Make shopping cart"
```

### 5. Create Reusable Batch Templates
```bash
# Create batch workflow templates
cat > .sparc/batch-templates/full-feature.sh << 'EOF'
#!/bin/bash
# Full feature development pipeline template

FEATURE_NAME=$1
FEATURE_DESC=$2

npx claude-flow sparc batch \
    spec-pseudocode,architect,code,tdd,integration \
    "$FEATURE_DESC"

# Post-batch validation
npm test
npm run lint
npm run build

# Create feature summary
cat > "docs/features/$FEATURE_NAME.md" << SUMMARY
# Feature: $FEATURE_NAME

## Description
$FEATURE_DESC

## Implementation
- Specification: docs/spec/$FEATURE_NAME.md
- Architecture: docs/architecture/$FEATURE_NAME.md
- Code: src/$FEATURE_NAME/
- Tests: tests/$FEATURE_NAME/

## Coverage
$(npx jest --coverage --silent | grep "All files")

## Status
✓ Completed $(date)
SUMMARY
EOF

# Usage:
# .sparc/batch-templates/full-feature.sh "user-auth" "Authentication system"
```

### 6. Monitor and Log Batch Execution
```bash
# Comprehensive batch logging
mkdir -p .sparc/logs

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE=".sparc/logs/batch_$TIMESTAMP.log"

{
    echo "=== SPARC Batch Execution Log ==="
    echo "Timestamp: $(date)"
    echo "Modes: $MODES"
    echo "Task: $TASK"
    echo "================================"
    echo ""

    npx claude-flow sparc batch "$MODES" "$TASK" 2>&1

    echo ""
    echo "================================"
    echo "Completed: $(date)"
    echo "Exit code: $?"
} | tee "$LOG_FILE"
```

### 7. Validate Outputs After Batch
```bash
#!/bin/bash
# validate-batch-output.sh

echo "Validating batch outputs..."

# Check file creation
[ -d "docs/spec" ] && echo "✓ Spec directory created"
[ -d "docs/architecture" ] && echo "✓ Architecture directory created"
[ -d "src" ] && echo "✓ Source directory created"
[ -d "tests" ] && echo "✓ Tests directory created"

# Run tests
npm test && echo "✓ Tests pass" || echo "✗ Tests fail"

# Check coverage
COVERAGE=$(npx jest --coverage --silent | grep -oP '\d+(?=% Statements)')
if [ "$COVERAGE" -ge 90 ]; then
    echo "✓ Coverage adequate: $COVERAGE%"
else
    echo "✗ Coverage insufficient: $COVERAGE%"
fi

# Validate documentation
if [ -f "docs/api/reference.md" ]; then
    echo "✓ API documentation generated"
fi
```

### 8. Use Version Control Checkpoints
```bash
# Checkpoint before batch
git add .
git commit -m "Pre-batch checkpoint"

# Run batch
npx claude-flow sparc batch spec-pseudocode,architect,code "Feature"

# Review changes
git diff HEAD

# Commit batch results
git add .
git commit -m "feat: SPARC batch implementation - Feature"
```

## Tool Requirements

### Bash
**Required For**: Executing batch commands, managing parallel/sequential execution, and coordinating multiple SPARC modes
**Why**: Batch execution requires running multiple commands, managing process coordination, handling parallel execution, and orchestrating complex workflows. Bash enables process management and command chaining for efficient batch operations.

### Read
**Required For**: Reading specifications, architecture docs, and previous mode outputs to provide context for subsequent modes
**Why**: Batch workflows often have dependencies where later modes need to read outputs from earlier modes (e.g., code mode reading architecture docs). Read enables context propagation through batch pipeline.

### Write
**Required For**: Creating output files from all modes in the batch (specs, architecture, code, tests, docs)
**Why**: Each mode in batch generates different output files. Write enables creating specification documents, architecture diagrams, source code, test files, and documentation throughout the batch pipeline.

### Edit
**Required For**: Modifying files based on outputs from multiple modes, especially during refinement phases
**Why**: Batch workflows may require editing existing files based on multiple mode outputs (e.g., refinement mode updating code generated by code mode, integration mode connecting components). Edit enables iterative improvements across batch execution.

### Grep
**Required For**: Validating mode outputs, searching for patterns across generated files, and checking batch execution status
**Why**: Essential for validating that each mode produced expected output, searching for errors or warnings in batch logs, finding specific patterns in generated code, and verifying batch execution success.

### Glob
**Required For**: Discovering files created by batch execution, validating output structure, and analyzing batch results
**Why**: Batch execution creates multiple files across different directories. Glob enables discovering all generated files, validating directory structure matches expectations, and analyzing comprehensive batch output for completeness.

## Advanced Usage

### Conditional Batch Execution
```bash
#!/bin/bash
# Execute different batches based on conditions

if [ -f "docs/architecture/design.md" ]; then
    # Architecture exists, skip to implementation
    npx claude-flow sparc batch code,tdd,integration "Implement feature"
else
    # Full pipeline needed
    npx claude-flow sparc batch spec-pseudocode,architect,code,tdd,integration "Build feature"
fi
```

### Nested Batch Pipelines
```bash
# Main pipeline
echo "Phase 1: Core development"
npx claude-flow sparc batch spec-pseudocode,architect,code "Core feature"

echo "Phase 2: Quality assurance"
npx claude-flow sparc batch tdd,security-review "Quality checks"

echo "Phase 3: Optimization and documentation"
npx claude-flow sparc batch refinement-optimization-mode,docs-writer,integration "Finalization"
```

### Dynamic Batch Construction
```bash
#!/bin/bash
# Build batch command dynamically

MODES=()
TASK="Build authentication system"

# Conditionally add modes
[ ! -f "docs/spec/auth.md" ] && MODES+=(spec-pseudocode)
[ ! -f "docs/architecture/auth.md" ] && MODES+=(architect)
MODES+=(code tdd)

# Execute dynamic batch
MODE_STRING=$(IFS=,; echo "${MODES[*]}")
npx claude-flow sparc batch "$MODE_STRING" "$TASK"
```

### Batch with Retry Logic
```bash
#!/bin/bash
# Retry failed batch executions

MAX_RETRIES=3
RETRY_COUNT=0

while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
    if npx claude-flow sparc batch spec-pseudocode,architect,code "Task"; then
        echo "Batch succeeded"
        break
    else
        RETRY_COUNT=$((RETRY_COUNT + 1))
        echo "Batch failed, retry $RETRY_COUNT/$MAX_RETRIES"
        sleep 5
    fi
done
```

## Performance Optimization

### Parallelization Strategy
- **Independent Features**: Run separate feature implementations in parallel
- **Quality Checks**: Run linting, testing, security scans concurrently
- **Documentation**: Generate API docs while running integration tests
- **Batch Splitting**: Break large batches into smaller parallel sub-batches

### Resource Management
- **CPU**: Limit parallel modes based on CPU cores
- **Memory**: Monitor memory usage, adjust batch size
- **I/O**: Avoid parallel modes writing to same files
- **Network**: Stagger modes that make external API calls

### Execution Time Estimates
- **spec-pseudocode**: 3-5 minutes
- **architect**: 5-10 minutes
- **code**: 5-15 minutes (depends on complexity)
- **tdd**: 10-20 minutes (includes test writing and implementation)
- **security-review**: 5-10 minutes
- **refinement-optimization-mode**: 5-10 minutes
- **docs-writer**: 3-8 minutes
- **integration**: 5-10 minutes

### Optimization Tips
- Use parallel execution for independent tasks (2-4x speedup)
- Provide detailed context to reduce mode execution time
- Cache intermediate results when re-running batches
- Skip modes with up-to-date outputs
- Use incremental batch execution for large projects

## Common Batch Patterns

**Full Development Pipeline**:
```bash
spec-pseudocode,architect,code,tdd,integration
```

**Quality Assurance Pipeline**:
```bash
tdd,security-review,refinement-optimization-mode
```

**Documentation Pipeline**:
```bash
code,docs-writer,integration
```

**Architecture Design Pipeline**:
```bash
spec-pseudocode,architect,docs-writer
```

**Rapid Prototyping**:
```bash
architect,code
```

**Security-Focused Development**:
```bash
code,tdd,security-review,refinement-optimization-mode
```