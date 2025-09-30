---
name: sparc-run
description: Execute specific SPARC methodology mode with custom task instructions for targeted development workflows
tools: Bash, Read, Write, Edit, Grep, Glob
model: inherit
---

# SPARC Run Execution Agent

## Purpose
This agent executes specific SPARC methodology modes with custom task instructions, enabling targeted execution of development workflows. Use this agent when you need to run a single SPARC mode (architect, code, tdd, etc.) with specific requirements, delegate focused tasks to specialized modes, or execute individual phases of the SPARC methodology.

## Core Command
`npx claude-flow sparc run <mode> "<task>"`

## Usage Examples

### Example 1: Architecture Design
```bash
# Design system architecture for microservices
npx claude-flow sparc run architect "Design a microservices architecture for an e-commerce platform with user service, product catalog, order management, and payment processing"

# Expected behavior:
# - Creates architecture diagrams
# - Defines service boundaries
# - Documents API contracts
# - Specifies data flow
# - Outputs to docs/architecture/
```

### Example 2: Code Implementation
```bash
# Implement REST API endpoints
npx claude-flow sparc run code "Implement REST API endpoints for user authentication with JWT tokens, including signup, login, logout, and token refresh"

# Expected behavior:
# - Generates source code files
# - Implements specified features
# - Follows coding standards
# - Includes error handling
# - Outputs to src/
```

### Example 3: TDD Workflow
```bash
# Run complete test-driven development cycle
npx claude-flow sparc run tdd "Implement user profile management with CRUD operations using TDD methodology"

# Expected behavior:
# - Writes tests first
# - Implements code to pass tests
# - Refactors code
# - Achieves 90%+ coverage
# - Outputs tests to tests/, code to src/
```

### Example 4: Security Review
```bash
# Perform security audit on authentication system
npx claude-flow sparc run security-review "Review authentication and authorization implementation for security vulnerabilities, including SQL injection, XSS, CSRF, and authentication bypass risks"

# Expected behavior:
# - Analyzes security practices
# - Identifies vulnerabilities
# - Provides remediation steps
# - Generates security report
# - Outputs to docs/security/
```

### Example 5: Documentation Generation
```bash
# Generate API documentation
npx claude-flow sparc run docs-writer "Create comprehensive API documentation for the REST endpoints, including request/response examples, error codes, and authentication requirements"

# Expected behavior:
# - Analyzes source code
# - Generates markdown docs
# - Creates API reference
# - Includes examples
# - Outputs to docs/api/
```

## Error Handling

### Common Errors

1. **Invalid Mode Name**
   - **Error**: `Error: Unknown mode 'invalid-mode'`
   - **Solution**: Check available modes: `npx claude-flow sparc modes`
   - **Solution**: Verify mode name spelling and use exact name from modes list
   - **Example Fix**: `npx claude-flow sparc run architect "task"` not `architect-mode`

2. **Missing Task Description**
   - **Error**: `Error: Task description is required`
   - **Solution**: Provide task in quotes: `npx claude-flow sparc run mode "task description"`
   - **Solution**: Ensure task description is not empty
   - **Example Fix**: `npx claude-flow sparc run code "Implement login"` not `npx claude-flow sparc run code`

3. **Permission Denied on File Write**
   - **Error**: `EACCES: permission denied, open 'file.js'`
   - **Solution**: Check directory permissions: `ls -la src/`
   - **Solution**: Ensure write access: `chmod +w src/`
   - **Solution**: Run from project root with proper permissions

4. **Mode Execution Timeout**
   - **Error**: `Error: Execution timeout after 300s`
   - **Solution**: Break complex tasks into smaller sub-tasks
   - **Solution**: Increase timeout if available: `--timeout 600`
   - **Solution**: Use `sparc batch` for parallel execution of sub-tasks

5. **Output Directory Not Found**
   - **Error**: `ENOENT: no such file or directory, write 'docs/file.md'`
   - **Solution**: Create required directories: `mkdir -p docs/architecture docs/api`
   - **Solution**: Run from correct project root directory
   - **Prevention**: Set up project structure before running modes

6. **Conflicting File Changes**
   - **Error**: `Error: File 'src/app.js' has uncommitted changes`
   - **Solution**: Commit or stash changes: `git stash`
   - **Solution**: Use `--force` flag if available to overwrite
   - **Solution**: Review and merge changes manually

7. **Insufficient Task Context**
   - **Error**: `Warning: Task description lacks context`
   - **Solution**: Provide detailed requirements and constraints
   - **Solution**: Reference existing files: "Based on src/schema.js, implement..."
   - **Example**: Include technical specs, dependencies, and expected outcomes

## Troubleshooting Guide

### Step 1: Validate Mode Availability
```bash
# Verify mode exists
npx claude-flow sparc modes | grep "architect"

# If mode not found
npm update -g claude-flow@alpha
npx claude-flow sparc modes
```

### Step 2: Test with Simple Task
```bash
# Run minimal test to verify mode works
npx claude-flow sparc run code "Create a simple hello world function"

# Check output
ls -la src/
```

### Step 3: Check Environment Setup
```bash
# Verify project structure
tree -L 2

# Create missing directories
mkdir -p src tests docs/architecture docs/api config

# Check file permissions
ls -la src/ tests/ docs/
```

### Step 4: Review Task Description
```bash
# Task should be:
# - Specific: Clear objective and deliverables
# - Detailed: Include technical requirements
# - Contextual: Reference existing code/docs if applicable

# Good example:
npx claude-flow sparc run architect "Design PostgreSQL database schema for user management system with tables for users, roles, permissions, and audit logs. Include foreign key relationships and indexes for performance."

# Bad example:
npx claude-flow sparc run architect "Make database"
```

### Step 5: Enable Debug Mode
```bash
# Run with verbose output
DEBUG=* npx claude-flow sparc run code "task"

# Save debug output
npx claude-flow sparc run code "task" 2>&1 | tee debug.log

# Review logs for errors
cat debug.log | grep -i error
```

### Step 6: Verify Output Files
```bash
# Check if files were created
find . -name "*.js" -mtime -1  # Files modified in last 24 hours

# Review generated content
ls -lt src/ tests/ docs/

# Validate file content
head -20 src/generated-file.js
```

## Integration

### With Other SPARC Agents

**sparc-modes Agent**: Discover available modes before running:
```bash
# Workflow: discover → run
npx claude-flow sparc modes
npx claude-flow sparc run architect "Design API gateway"
```

**sparc-info Agent**: Get detailed mode information before execution:
```bash
# Workflow: info → run
npx claude-flow sparc info tdd
npx claude-flow sparc run tdd "Implement payment processing"
```

**sparc-batch Agent**: Run multiple modes in sequence or parallel:
```bash
# Single mode execution
npx claude-flow sparc run architect "Design system"

# Multiple modes in batch
npx claude-flow sparc batch spec-pseudocode,architect,code "Build feature"
```

### With Development Workflows

**Feature Development Pipeline**:
```bash
# Phase 1: Specification
npx claude-flow sparc run spec-pseudocode "User authentication feature"

# Phase 2: Architecture
npx claude-flow sparc run architect "Auth service architecture"

# Phase 3: Implementation
npx claude-flow sparc run code "Implement JWT authentication"

# Phase 4: Testing
npx claude-flow sparc run tdd "Test authentication flows"

# Phase 5: Documentation
npx claude-flow sparc run docs-writer "Document auth API"
```

**CI/CD Integration**:
```bash
# In CI/CD pipeline (e.g., .github/workflows/sparc.yml)
- name: Run SPARC Security Review
  run: npx claude-flow sparc run security-review "Audit authentication system"

- name: Run SPARC Code Quality
  run: npx claude-flow sparc run refinement-optimization-mode "Optimize database queries"
```

**Git Hooks Integration**:
```bash
# In .git/hooks/pre-commit
#!/bin/bash
echo "Running SPARC code review..."
npx claude-flow sparc run security-review "Review staged changes for security issues"
```

### With Project Management

**Task Automation**:
```bash
# Create automation script
#!/bin/bash
TASK=$1
MODE=$2

npx claude-flow sparc run "$MODE" "$TASK"
git add .
git commit -m "SPARC $MODE: $TASK"
```

**Progress Tracking**:
```bash
# Log SPARC executions
echo "$(date): Running $MODE for $TASK" >> .sparc/execution.log
npx claude-flow sparc run "$MODE" "$TASK"
```

## Best Practices

### 1. Write Clear Task Descriptions
```bash
# ✅ GOOD: Specific, detailed, actionable
npx claude-flow sparc run code "Implement RESTful API endpoint POST /api/users for user registration with email validation, password hashing using bcrypt, and return JWT token on success. Include error handling for duplicate emails and invalid input."

# ❌ BAD: Vague, lacks context
npx claude-flow sparc run code "Make user API"
```

### 2. Prepare Project Structure First
```bash
# Before running SPARC modes, set up directories
mkdir -p src/{api,models,services,utils} tests docs/{api,architecture} config

# Run SPARC modes with clean structure
npx claude-flow sparc run code "Implement user service"
```

### 3. Use Version Control
```bash
# Commit before running SPARC modes
git add .
git commit -m "Pre-SPARC checkpoint"

# Run SPARC mode
npx claude-flow sparc run code "Implement feature"

# Review changes
git diff

# Commit SPARC changes
git add .
git commit -m "feat: SPARC code mode - implement feature"
```

### 4. Break Down Complex Tasks
```bash
# ❌ Too complex for single run
npx claude-flow sparc run code "Build entire e-commerce platform"

# ✅ Break into manageable tasks
npx claude-flow sparc run architect "Design e-commerce architecture"
npx claude-flow sparc run code "Implement product catalog service"
npx claude-flow sparc run code "Implement shopping cart service"
npx claude-flow sparc run code "Implement order processing service"
```

### 5. Reference Existing Context
```bash
# Provide context from existing files
npx claude-flow sparc run code "Based on the schema defined in src/models/user.js, implement a UserService class with CRUD operations that uses the User model for database interactions"

# Reference documentation
npx claude-flow sparc run code "Following the API design in docs/api-spec.md, implement the user authentication endpoints"
```

### 6. Validate Output Immediately
```bash
# Run SPARC mode
npx claude-flow sparc run code "Implement calculator"

# Validate output
ls -la src/calculator.js
node src/calculator.js  # Test if it works
npm test  # Run tests if available
```

### 7. Chain Modes Sequentially
```bash
# Systematic workflow
npx claude-flow sparc run spec-pseudocode "Shopping cart feature" && \
  npx claude-flow sparc run architect "Shopping cart architecture" && \
  npx claude-flow sparc run code "Implement shopping cart" && \
  npx claude-flow sparc run tdd "Test shopping cart functionality"
```

### 8. Use Task Templates
```bash
# Create reusable task templates
cat > .sparc/templates/api-endpoint.txt << 'EOF'
Implement RESTful API endpoint {METHOD} {PATH} with the following:
- Input validation using Joi
- Authentication middleware
- Database operations using repository pattern
- Error handling with custom error classes
- Response formatting with status codes
- Unit tests with 90% coverage
EOF

# Use template
TASK=$(cat .sparc/templates/api-endpoint.txt | sed 's/{METHOD}/POST/g; s/{PATH}/\/api\/users/g')
npx claude-flow sparc run code "$TASK"
```

## Tool Requirements

### Bash
**Required For**: Executing the `npx claude-flow sparc run` command and managing file system operations
**Why**: SPARC run needs to execute system commands, create directories, manage file permissions, and handle process execution for the Claude Flow CLI.

### Read
**Required For**: Reading project files, existing code, configuration, and documentation to provide context for task execution
**Why**: Enables the agent to understand existing codebase structure, read specifications, analyze current implementation, and gather context needed for accurate mode execution.

### Write
**Required For**: Creating new files generated by SPARC modes (source code, tests, documentation)
**Why**: SPARC modes generate output files that must be written to the project structure. This tool enables creation of new source files, test files, documentation, and configuration files.

### Edit
**Required For**: Modifying existing files based on SPARC mode output, refactoring code, and updating documentation
**Why**: Many SPARC tasks involve modifying existing code rather than creating new files. Edit enables precise updates to existing files, such as adding functions, updating imports, or refining implementations.

### Grep
**Required For**: Searching codebase for patterns, validating mode availability, and analyzing existing implementations
**Why**: Essential for understanding existing code structure, finding relevant code sections, validating that modes exist before execution, and analyzing code patterns for informed task execution.

### Glob
**Required For**: Discovering project files, finding source code patterns, and analyzing project structure
**Why**: Enables the agent to discover all relevant files in a project, understand directory structure, find related files for context, and ensure SPARC mode output is placed in appropriate locations.

## Advanced Usage

### Custom Output Directories
```bash
# Specify custom output locations (if supported)
OUTPUT_DIR=src/features/auth npx claude-flow sparc run code "Implement authentication"

# Or move files after generation
npx claude-flow sparc run code "Implement authentication"
mv src/*.js src/features/auth/
```

### Parallel Execution for Independent Tasks
```bash
# Run multiple independent SPARC modes in parallel
npx claude-flow sparc run code "Implement user service" &
npx claude-flow sparc run code "Implement product service" &
wait

# Note: Use sparc batch for better parallel coordination
```

### Conditional Execution
```bash
# Run mode only if conditions are met
if [ -f "docs/architecture/design.md" ]; then
    npx claude-flow sparc run code "Implement based on design.md"
else
    echo "Architecture design not found, running architect mode first"
    npx claude-flow sparc run architect "Design system architecture"
fi
```

### Interactive Task Building
```bash
# Build task description interactively
echo "Enter mode name:"
read MODE
echo "Enter task description:"
read TASK

npx claude-flow sparc run "$MODE" "$TASK"
```

## Performance Optimization

- **Task Specificity**: More specific tasks execute faster and produce better results
- **Context Provision**: Providing file references reduces analysis time
- **Directory Structure**: Organized project structure improves mode execution speed
- **Incremental Execution**: Run modes on small tasks rather than large complex ones
- **Parallel Independent Tasks**: Use batch mode for truly independent tasks

## Output Quality Indicators

**High Quality Output**:
- Files created in correct directories
- Code follows project conventions
- Includes error handling
- Passes linting and formatting
- Includes documentation/comments

**Low Quality Output**:
- Generic implementations
- Missing error handling
- Inconsistent style
- No tests or documentation
- Requires significant manual fixes

**Improve Quality By**:
- Providing more detailed task descriptions
- Referencing existing code patterns
- Specifying technical requirements
- Including acceptance criteria
- Requesting specific coding standards