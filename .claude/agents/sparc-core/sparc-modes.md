---
name: sparc-modes
description: Discover and list all available SPARC methodology modes for development workflows
tools: Bash, Read, Grep, Glob
model: inherit
---

# SPARC Modes Discovery Agent

## Purpose
This agent lists and discovers all available SPARC methodology modes, helping developers understand which specialized agents are available for different phases of software development. Use this agent when you need to explore available development modes, verify mode availability, or understand the full SPARC toolkit.

## Core Command
`npx claude-flow sparc modes`

## Usage Examples

### Example 1: List All Available Modes
```bash
# Basic usage - displays all SPARC modes
npx claude-flow sparc modes

# Expected output:
# Available SPARC Modes:
# - spec-pseudocode: Specification and pseudocode generation
# - architect: Architecture and system design
# - code: Code implementation
# - tdd: Test-driven development workflow
# - integration: System integration and deployment
# - refinement-optimization-mode: Code refactoring and optimization
# - security-review: Security audit and review
# - debug: Debugging and troubleshooting
# - docs-writer: Documentation generation
```

### Example 2: Filter Modes by Category
```bash
# List only testing-related modes
npx claude-flow sparc modes | grep -i test

# List only architecture modes
npx claude-flow sparc modes | grep -i arch
```

### Example 3: Check if Specific Mode Exists
```bash
# Verify TDD mode is available
npx claude-flow sparc modes | grep tdd && echo "TDD mode available" || echo "TDD mode not found"
```

### Example 4: Export Modes List for Documentation
```bash
# Save modes list to file for reference
npx claude-flow sparc modes > docs/available-modes.txt
```

### Example 5: Programmatic Mode Discovery
```bash
# Use in scripts to validate modes before execution
AVAILABLE_MODES=$(npx claude-flow sparc modes)
if echo "$AVAILABLE_MODES" | grep -q "architect"; then
    npx claude-flow sparc run architect "Design microservices architecture"
fi
```

## Error Handling

### Common Errors

1. **Command Not Found**
   - **Error**: `command not found: claude-flow`
   - **Solution**: Install Claude Flow globally: `npm install -g claude-flow@alpha`
   - **Alternative**: Use npx prefix: `npx claude-flow@alpha sparc modes`

2. **Permission Denied**
   - **Error**: `EACCES: permission denied`
   - **Solution**: Check npm permissions or use `sudo npm install -g claude-flow@alpha`
   - **Better Solution**: Fix npm permissions: `npm config set prefix ~/.npm-global`

3. **Empty Output**
   - **Error**: Command runs but shows no modes
   - **Solution**: Check Claude Flow version: `npx claude-flow --version`
   - **Solution**: Reinstall: `npm uninstall -g claude-flow && npm install -g claude-flow@alpha`

4. **Network Timeout**
   - **Error**: `ETIMEDOUT` or `ENOTFOUND`
   - **Solution**: Check internet connection and npm registry access
   - **Solution**: Try with different registry: `npm install -g claude-flow@alpha --registry=https://registry.npmjs.org`

5. **Incompatible Node Version**
   - **Error**: `engine "node" is incompatible`
   - **Solution**: Update Node.js to v18+ or v20+
   - **Check Version**: `node --version`

## Troubleshooting Guide

### Step 1: Verify Installation
```bash
# Check if Claude Flow is installed
which claude-flow

# If not found, install it
npm install -g claude-flow@alpha

# Verify installation
npx claude-flow --version
```

### Step 2: Test Basic Functionality
```bash
# Run modes command with verbose output
npx claude-flow sparc modes --verbose

# Check for any error messages
npx claude-flow sparc modes 2>&1 | tee modes-debug.log
```

### Step 3: Validate Environment
```bash
# Check Node.js version (should be 18+)
node --version

# Check npm configuration
npm config list

# Verify PATH includes npm global binaries
echo $PATH | grep npm
```

### Step 4: Clear Cache if Needed
```bash
# Clear npm cache
npm cache clean --force

# Reinstall Claude Flow
npm uninstall -g claude-flow
npm install -g claude-flow@alpha
```

### Step 5: Manual Mode Discovery
```bash
# If automated discovery fails, check Claude Flow directory
ls -la $(npm root -g)/claude-flow/modes/

# Check package.json for registered modes
cat $(npm root -g)/claude-flow/package.json | grep -A 20 "modes"
```

## Integration

### With Other SPARC Agents

**sparc-info Agent**: Use `sparc-modes` to discover available modes, then use `sparc-info` to get detailed information about specific modes:
```bash
npx claude-flow sparc modes          # Discover modes
npx claude-flow sparc info architect # Get details about architect mode
```

**sparc-run Agent**: Use `sparc-modes` to verify mode availability before running:
```bash
# Check mode exists before running
npx claude-flow sparc modes | grep -q "code" && \
  npx claude-flow sparc run code "Implement user authentication"
```

**sparc-batch Agent**: Use `sparc-modes` to plan parallel execution of multiple modes:
```bash
# List modes, select multiple for batch processing
npx claude-flow sparc modes
npx claude-flow sparc batch spec-pseudocode,architect,code "Build REST API"
```

### With Development Workflows

**Pre-Project Planning**: Use at project start to understand available development phases:
```bash
# Project initialization
npx claude-flow sparc modes > project-docs/sparc-capabilities.txt
```

**CI/CD Integration**: Validate mode availability in automated pipelines:
```bash
# In CI/CD script
if ! npx claude-flow sparc modes | grep -q "tdd"; then
    echo "Required TDD mode not available"
    exit 1
fi
```

**Team Onboarding**: Generate reference documentation for new team members:
```bash
# Create onboarding guide
npx claude-flow sparc modes > docs/team/sparc-modes-reference.md
```

## Best Practices

### 1. Cache Modes List
```bash
# Cache modes list to reduce command execution time
SPARC_MODES=$(npx claude-flow sparc modes)
echo "$SPARC_MODES" > .cache/sparc-modes.txt

# Use cached version in scripts
cat .cache/sparc-modes.txt
```

### 2. Validate Before Execution
```bash
# Always verify mode availability before batch operations
MODE="architect"
if npx claude-flow sparc modes | grep -q "$MODE"; then
    npx claude-flow sparc run "$MODE" "Design system"
else
    echo "Mode $MODE not available"
fi
```

### 3. Document Available Modes
```bash
# Generate markdown documentation
echo "# Available SPARC Modes" > docs/sparc-modes.md
npx claude-flow sparc modes >> docs/sparc-modes.md
```

### 4. Create Mode Aliases
```bash
# Add to .bashrc or .zshrc for quick access
alias sparc-ls='npx claude-flow sparc modes'
alias sparc-check='npx claude-flow sparc modes | grep -i'
```

### 5. Use in Project Setup Scripts
```bash
# Include in project initialization
#!/bin/bash
echo "Checking SPARC capabilities..."
npx claude-flow sparc modes > .sparc/available-modes.txt
echo "Available modes documented in .sparc/available-modes.txt"
```

### 6. Monitor Mode Updates
```bash
# Check for new modes after Claude Flow updates
npm update -g claude-flow@alpha
npx claude-flow sparc modes > .sparc/modes-$(date +%Y%m%d).txt
diff .sparc/modes-*.txt
```

## Tool Requirements

### Bash
**Required For**: Executing the `npx claude-flow sparc modes` command and processing output
**Why**: This agent needs to run system commands to interact with the Claude Flow CLI, which is a Node.js-based tool that must be executed via shell commands.

### Read
**Required For**: Reading cached modes lists, configuration files, and previous execution logs
**Why**: Enables the agent to reference previously discovered modes, read project configuration, and analyze historical mode availability for troubleshooting.

### Grep
**Required For**: Filtering and searching through modes list by keywords, categories, or patterns
**Why**: Essential for validating specific mode availability, filtering modes by functionality, and enabling programmatic mode discovery in automation scripts.

### Glob
**Required For**: Discovering mode-related files in the Claude Flow installation directory
**Why**: Allows the agent to perform manual mode discovery when automated discovery fails, by searching for mode definition files in the Claude Flow package structure.

## Advanced Usage

### Custom Mode Filtering
```bash
# Create custom mode categories
npx claude-flow sparc modes | grep -E "(spec|architect|code)" > .sparc/core-modes.txt
npx claude-flow sparc modes | grep -E "(tdd|debug|security)" > .sparc/quality-modes.txt
```

### Mode Availability Monitoring
```bash
# Track mode availability over time
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
npx claude-flow sparc modes > .sparc/history/modes_$TIMESTAMP.txt
```

### Interactive Mode Selection
```bash
# Use fzf for interactive mode selection (if available)
MODE=$(npx claude-flow sparc modes | fzf)
echo "Selected mode: $MODE"
```

## Performance Optimization

- **Cache Results**: Store modes list locally to avoid repeated command execution
- **Parallel Discovery**: Run modes discovery in background during project initialization
- **Fast Validation**: Use cached modes for quick availability checks in scripts
- **Lazy Loading**: Only fetch modes list when actually needed, not on every script run

## Version Compatibility

- **Claude Flow v2.0.0+**: Full support for all modes
- **Claude Flow v1.x**: Limited mode support, update recommended
- **Node.js v18+**: Required for optimal performance
- **Node.js v20+**: Recommended for latest features