---
name: sparc-info
description: Retrieve detailed information, documentation, and usage guidelines for specific SPARC modes
tools: Bash, Read, Grep, Glob
model: inherit
---

# SPARC Info Documentation Agent

## Purpose
This agent retrieves detailed information, documentation, and usage guidelines for specific SPARC modes, helping developers understand mode capabilities, parameters, and best practices. Use this agent when you need to learn about a specific mode before using it, understand mode parameters and options, troubleshoot mode-specific issues, or explore mode capabilities and limitations.

## Core Command
`npx claude-flow sparc info <mode>`

## Usage Examples

### Example 1: Get Architect Mode Information
```bash
# Retrieve detailed info about architect mode
npx claude-flow sparc info architect

# Expected output:
# Mode: architect
# Description: Design scalable, secure, and modular architectures
# Purpose: System architecture design and documentation
# Inputs: Feature requirements, constraints, technical stack
# Outputs: Architecture diagrams, component designs, API contracts
# Best for: System design, microservices architecture, database schema
# Dependencies: None
# Estimated time: 5-15 minutes depending on complexity
# Example usage:
#   npx claude-flow sparc run architect "Design microservices architecture"
```

### Example 2: Get TDD Mode Information
```bash
# Learn about TDD workflow mode
npx claude-flow sparc info tdd

# Expected output:
# Mode: tdd
# Description: Test-Driven Development workflow (London School)
# Purpose: Implement features with test-first approach
# Methodology: Red-Green-Refactor cycle
# Coverage target: 90%+ code coverage
# Inputs: Feature requirements, acceptance criteria
# Outputs: Test files (tests/), implementation files (src/)
# Test frameworks: Jest (default), Mocha, Vitest
# Best for: Business logic, API endpoints, utilities
# Example usage:
#   npx claude-flow sparc tdd "Implement user authentication"
```

### Example 3: Get Code Mode Information
```bash
# Understand code implementation mode
npx claude-flow sparc info code

# Expected output:
# Mode: code
# Description: Implement production-ready code from specifications
# Purpose: Code generation and implementation
# Style: Clean, maintainable, documented code
# Inputs: Requirements, pseudocode, architecture docs
# Outputs: Source code files with documentation
# Languages: JavaScript, TypeScript, Python, Go, Rust (and more)
# Best for: Feature implementation, refactoring, code generation
# Example usage:
#   npx claude-flow sparc run code "Implement REST API endpoints"
```

### Example 4: Get Security Review Mode Information
```bash
# Learn about security audit mode
npx claude-flow sparc info security-review

# Expected output:
# Mode: security-review
# Description: Security audit and vulnerability assessment
# Purpose: Identify security risks and provide remediation
# Checks: SQL injection, XSS, CSRF, auth bypass, secrets exposure
# Standards: OWASP Top 10, CWE, SANS Top 25
# Inputs: Source code, configuration files
# Outputs: Security report with findings and recommendations
# Severity levels: Critical, High, Medium, Low, Info
# Best for: Pre-deployment audits, compliance checks
# Example usage:
#   npx claude-flow sparc run security-review "Audit authentication system"
```

### Example 5: Compare Multiple Modes
```bash
# Get info on multiple modes for comparison
npx claude-flow sparc info spec-pseudocode
npx claude-flow sparc info architect
npx claude-flow sparc info code

# Use to understand workflow progression:
# spec-pseudocode → architect → code
```

## Error Handling

### Common Errors

1. **Invalid Mode Name**
   - **Error**: `Error: Unknown mode 'invalid-mode'`
   - **Solution**: List available modes first: `npx claude-flow sparc modes`
   - **Solution**: Check mode name spelling (case-sensitive)
   - **Example**: Use `architect` not `architecture` or `Architect`

2. **Mode Documentation Not Found**
   - **Error**: `No documentation available for mode 'mode-name'`
   - **Solution**: Verify mode exists: `npx claude-flow sparc modes | grep mode-name`
   - **Solution**: Update Claude Flow: `npm update -g claude-flow@alpha`
   - **Solution**: Check for typos in mode name

3. **Incomplete Information Displayed**
   - **Error**: Only partial mode information shown
   - **Solution**: Use verbose flag if available: `npx claude-flow sparc info mode --verbose`
   - **Solution**: Check version: `npx claude-flow --version` (v2.0.0+ recommended)
   - **Solution**: Review online documentation for additional details

4. **Command Not Found**
   - **Error**: `command not found: claude-flow`
   - **Solution**: Install Claude Flow: `npm install -g claude-flow@alpha`
   - **Solution**: Use npx: `npx claude-flow@alpha sparc info mode`
   - **Solution**: Check PATH includes npm global binaries

5. **Output Formatting Issues**
   - **Error**: Garbled or unformatted output
   - **Solution**: Pipe through less: `npx claude-flow sparc info mode | less`
   - **Solution**: Save to file: `npx claude-flow sparc info mode > mode-info.txt`
   - **Solution**: Check terminal encoding: `echo $LANG`

## Troubleshooting Guide

### Step 1: Verify Mode Exists
```bash
# List all available modes
npx claude-flow sparc modes

# Check if specific mode is available
npx claude-flow sparc modes | grep -i "architect"

# Count available modes
npx claude-flow sparc modes | wc -l
```

### Step 2: Run Info Command
```bash
# Get mode information
npx claude-flow sparc info architect

# Save output for review
npx claude-flow sparc info architect > docs/mode-info-architect.txt

# Get info with error logging
npx claude-flow sparc info architect 2>&1 | tee info-debug.log
```

### Step 3: Verify Output Completeness
```bash
# Check output contains key sections
OUTPUT=$(npx claude-flow sparc info architect)

echo "$OUTPUT" | grep -q "Description" && echo "✓ Has description"
echo "$OUTPUT" | grep -q "Purpose" && echo "✓ Has purpose"
echo "$OUTPUT" | grep -q "Example" && echo "✓ Has examples"
echo "$OUTPUT" | grep -q "Inputs" && echo "✓ Has inputs info"
echo "$OUTPUT" | grep -q "Outputs" && echo "✓ Has outputs info"
```

### Step 4: Compare with Online Documentation
```bash
# If local info is incomplete, check online docs
# https://github.com/ruvnet/claude-flow/blob/main/docs/modes/

# Or use web fetch to get latest docs
curl -s https://raw.githubusercontent.com/ruvnet/claude-flow/main/docs/modes/architect.md
```

### Step 5: Test Mode After Learning
```bash
# After reading mode info, test with simple task
npx claude-flow sparc info code

# Then try running the mode
npx claude-flow sparc run code "Create a simple hello world function"

# Verify output matches documented behavior
ls -la src/
```

## Integration

### With Other SPARC Agents

**sparc-modes → sparc-info**: Discover then learn:
```bash
# Workflow: List modes → Get detailed info
npx claude-flow sparc modes | grep -i test
npx claude-flow sparc info tdd
npx claude-flow sparc info debug
```

**sparc-info → sparc-run**: Learn then execute:
```bash
# Workflow: Read documentation → Run mode
npx claude-flow sparc info architect
# [Review output to understand mode capabilities]
npx claude-flow sparc run architect "Design payment processing system"
```

**sparc-info → sparc-batch**: Understand modes before batch execution:
```bash
# Learn about multiple modes
npx claude-flow sparc info spec-pseudocode
npx claude-flow sparc info architect
npx claude-flow sparc info code

# Plan batch execution based on understanding
npx claude-flow sparc batch spec-pseudocode,architect,code "Build feature"
```

### With Project Planning

**Pre-Project Research**:
```bash
# Before starting project, research relevant modes
mkdir -p docs/sparc-modes

# Document each mode you'll use
npx claude-flow sparc info spec-pseudocode > docs/sparc-modes/spec-pseudocode.md
npx claude-flow sparc info architect > docs/sparc-modes/architect.md
npx claude-flow sparc info tdd > docs/sparc-modes/tdd.md
npx claude-flow sparc info integration > docs/sparc-modes/integration.md

# Create project plan based on mode capabilities
cat > docs/project-plan.md << 'EOF'
# Project Plan

## Phase 1: Specification
Mode: spec-pseudocode
Duration: 2 days

## Phase 2: Architecture
Mode: architect
Duration: 3 days

## Phase 3: Implementation
Mode: tdd
Duration: 10 days

## Phase 4: Integration
Mode: integration
Duration: 2 days
EOF
```

**Team Onboarding**:
```bash
# Create mode reference guide for team
cat > docs/team/sparc-modes-guide.md << 'EOF'
# SPARC Modes Quick Reference

## Available Modes

$(npx claude-flow sparc modes)

## Mode Details

EOF

# Append info for each mode
for mode in spec-pseudocode architect code tdd integration security-review; do
    echo "### $mode" >> docs/team/sparc-modes-guide.md
    npx claude-flow sparc info "$mode" >> docs/team/sparc-modes-guide.md
    echo "" >> docs/team/sparc-modes-guide.md
done
```

### With Decision Making

**Mode Selection Helper**:
```bash
#!/bin/bash
# Script to help choose appropriate mode

echo "What do you need to do?"
echo "1) Design system architecture"
echo "2) Implement features"
echo "3) Write tests"
echo "4) Review security"
echo "5) Generate documentation"

read -p "Enter choice (1-5): " choice

case $choice in
    1)
        npx claude-flow sparc info architect
        read -p "Run architect mode? (y/n): " run
        [ "$run" = "y" ] && npx claude-flow sparc run architect
        ;;
    2)
        npx claude-flow sparc info code
        read -p "Run code mode? (y/n): " run
        [ "$run" = "y" ] && npx claude-flow sparc run code
        ;;
    3)
        npx claude-flow sparc info tdd
        read -p "Run TDD mode? (y/n): " run
        [ "$run" = "y" ] && npx claude-flow sparc tdd
        ;;
    4)
        npx claude-flow sparc info security-review
        read -p "Run security review? (y/n): " run
        [ "$run" = "y" ] && npx claude-flow sparc run security-review
        ;;
    5)
        npx claude-flow sparc info docs-writer
        read -p "Run docs writer? (y/n): " run
        [ "$run" = "y" ] && npx claude-flow sparc run docs-writer
        ;;
esac
```

## Best Practices

### 1. Always Research Before Using New Modes
```bash
# ✅ GOOD: Learn about mode first
npx claude-flow sparc info refinement-optimization-mode
# [Read and understand output]
npx claude-flow sparc run refinement-optimization-mode "Optimize database queries"

# ❌ BAD: Run unfamiliar mode blindly
npx claude-flow sparc run refinement-optimization-mode "Do something"
```

### 2. Document Mode Capabilities for Team
```bash
# Create team reference documentation
mkdir -p docs/team/sparc-reference

# Document each mode
for mode in $(npx claude-flow sparc modes | awk '{print $1}'); do
    npx claude-flow sparc info "$mode" > "docs/team/sparc-reference/$mode.md"
done

# Create index
ls docs/team/sparc-reference/ > docs/team/sparc-reference/INDEX.md
```

### 3. Compare Modes for Task Selection
```bash
# When unsure which mode to use, compare options
echo "=== CODE MODE ===" > mode-comparison.txt
npx claude-flow sparc info code >> mode-comparison.txt

echo "=== TDD MODE ===" >> mode-comparison.txt
npx claude-flow sparc info tdd >> mode-comparison.txt

# Review and decide
cat mode-comparison.txt | less
```

### 4. Save Mode Info for Offline Reference
```bash
# Create offline documentation cache
mkdir -p .cache/sparc-mode-info

npx claude-flow sparc modes | while read mode desc; do
    [ -n "$mode" ] && npx claude-flow sparc info "$mode" > ".cache/sparc-mode-info/$mode.txt"
done

# Use offline when needed
cat .cache/sparc-mode-info/architect.txt
```

### 5. Create Mode Usage Templates
```bash
# After reading mode info, create usage templates
cat > templates/sparc-architect-template.sh << 'EOF'
#!/bin/bash
# Template for using architect mode

# Mode info: npx claude-flow sparc info architect

# Usage:
TASK="Design [system/component] with [requirements]"
npx claude-flow sparc run architect "$TASK"

# Expected outputs:
# - docs/architecture/[component]-design.md
# - docs/architecture/[component]-diagram.png
EOF

chmod +x templates/sparc-architect-template.sh
```

### 6. Integrate Info into CI/CD
```yaml
# .github/workflows/sparc-validation.yml
name: Validate SPARC Modes

on: [push]

jobs:
  validate-modes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Check SPARC modes available
        run: |
          npx claude-flow sparc modes

      - name: Validate required modes
        run: |
          for mode in architect code tdd security-review; do
            if ! npx claude-flow sparc info "$mode" > /dev/null 2>&1; then
              echo "Required mode $mode not available"
              exit 1
            fi
          done
```

### 7. Create Interactive Mode Explorer
```bash
#!/bin/bash
# Interactive mode information explorer

while true; do
    echo "Available modes:"
    npx claude-flow sparc modes | nl

    read -p "Enter mode number to learn more (or 'q' to quit): " choice

    [ "$choice" = "q" ] && break

    mode=$(npx claude-flow sparc modes | sed -n "${choice}p" | awk '{print $1}')

    if [ -n "$mode" ]; then
        clear
        npx claude-flow sparc info "$mode"
        read -p "Press Enter to continue..."
        clear
    fi
done
```

## Tool Requirements

### Bash
**Required For**: Executing `npx claude-flow sparc info` command and processing output
**Why**: The agent needs to run system commands to interact with Claude Flow CLI, which provides mode documentation through command-line interface. Bash enables execution and output processing.

### Read
**Required For**: Reading cached mode documentation, project documentation references, and offline info files
**Why**: Enables reading previously cached mode information for offline access, reviewing project-specific mode usage documentation, and accessing local documentation when CLI is unavailable.

### Grep
**Required For**: Searching mode documentation for specific keywords, filtering output, and validating content
**Why**: Essential for finding specific information within mode documentation, filtering modes by capability, validating that required documentation sections exist, and extracting specific details from mode info output.

### Glob
**Required For**: Discovering cached mode documentation files and finding related documentation
**Why**: Allows agent to discover locally cached mode info files, find related documentation in project structure, and locate mode-specific configuration files for comprehensive information gathering.

## Advanced Usage

### Mode Comparison Script
```bash
#!/bin/bash
# Compare multiple modes side by side

modes=("$@")

for mode in "${modes[@]}"; do
    echo "========== $mode =========="
    npx claude-flow sparc info "$mode" | head -20
    echo ""
done

# Usage:
# ./compare-modes.sh architect code tdd
```

### Auto-generate Mode Documentation Website
```bash
#!/bin/bash
# Generate static site with all mode documentation

mkdir -p docs/site/modes

# Generate HTML for each mode
npx claude-flow sparc modes | while read mode desc; do
    [ -n "$mode" ] && {
        cat > "docs/site/modes/$mode.html" << EOF
<!DOCTYPE html>
<html>
<head><title>$mode - SPARC Mode</title></head>
<body>
<h1>$mode</h1>
<pre>
$(npx claude-flow sparc info "$mode")
</pre>
</body>
</html>
EOF
    }
done

# Generate index
cat > docs/site/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>SPARC Modes Documentation</title></head>
<body>
<h1>SPARC Modes</h1>
<ul>
EOF

ls docs/site/modes/*.html | while read file; do
    mode=$(basename "$file" .html)
    echo "<li><a href='modes/$mode.html'>$mode</a></li>" >> docs/site/index.html
done

echo "</ul></body></html>" >> docs/site/index.html
```

### JSON Export for Programmatic Access
```bash
#!/bin/bash
# Export mode info as JSON for programmatic use

echo "{" > sparc-modes.json
first=true

npx claude-flow sparc modes | while read mode desc; do
    [ -n "$mode" ] && {
        [ "$first" = false ] && echo "," >> sparc-modes.json
        first=false

        echo "  \"$mode\": {" >> sparc-modes.json
        echo "    \"description\": \"$desc\"," >> sparc-modes.json
        echo "    \"info\": \"$(npx claude-flow sparc info "$mode" | tr '\n' ' ')\"" >> sparc-modes.json
        echo "  }" >> sparc-modes.json
    }
done

echo "}" >> sparc-modes.json
```

## Performance Optimization

- **Cache Mode Info**: Store mode information locally to reduce repeated CLI calls
- **Batch Info Retrieval**: Get info for multiple modes in single script execution
- **Offline Documentation**: Maintain local copy of mode docs for instant access
- **Index Creation**: Build searchable index of mode capabilities
- **Quick Reference**: Create condensed quick-reference guide for frequently used modes

## Integration with Development Tools

### VSCode Snippet
```json
// .vscode/snippets.json
{
  "SPARC Info Command": {
    "prefix": "sparc-info",
    "body": [
      "npx claude-flow sparc info ${1:mode}",
      "$0"
    ],
    "description": "Get SPARC mode information"
  }
}
```

### Shell Alias
```bash
# Add to .bashrc or .zshrc
alias si='npx claude-flow sparc info'
alias sm='npx claude-flow sparc modes'

# Usage:
# si architect
# sm | grep test
```

## Documentation Quality Indicators

**Good Mode Documentation Includes**:
- Clear description and purpose
- Input requirements
- Output specifications
- Usage examples
- Best practices
- Limitations or constraints
- Estimated execution time
- Dependencies or prerequisites

**Request Updates If Missing**:
- Critical information gaps
- Outdated examples
- Incorrect command syntax
- Missing error handling info