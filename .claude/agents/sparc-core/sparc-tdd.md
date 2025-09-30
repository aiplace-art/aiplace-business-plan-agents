---
name: sparc-tdd
description: Execute complete Test-Driven Development workflow with automated test-first implementation cycles
tools: Bash, Read, Write, Edit, Grep, Glob
model: inherit
---

# SPARC TDD Workflow Agent

## Purpose
This agent executes complete Test-Driven Development (TDD) workflows using the SPARC methodology, implementing the Red-Green-Refactor cycle automatically. Use this agent when you need to implement features with test-first approach, ensure high code coverage (90%+), follow TDD best practices (London School), or create robust, well-tested implementations with comprehensive test suites.

## Core Command
`npx claude-flow sparc tdd "<feature>"`

## Usage Examples

### Example 1: Implement User Authentication with TDD
```bash
# Complete TDD cycle for authentication feature
npx claude-flow sparc tdd "Implement user authentication system with email/password login, JWT token generation, password hashing with bcrypt, and token refresh functionality"

# Expected workflow:
# 1. RED: Write failing tests for login
# 2. GREEN: Implement code to pass tests
# 3. REFACTOR: Optimize and clean code
# 4. RED: Write failing tests for registration
# 5. GREEN: Implement registration code
# 6. REFACTOR: Extract common patterns
# 7. Coverage report generated (90%+ target)
#
# Outputs:
# - tests/auth.test.js (comprehensive test suite)
# - src/auth.js (implementation)
# - docs/tdd-report.md (TDD cycle documentation)
```

### Example 2: Database Repository Layer with TDD
```bash
# TDD for data access layer
npx claude-flow sparc tdd "Create a PostgreSQL repository layer for User entity with CRUD operations (create, findById, findByEmail, update, delete) using connection pooling and prepared statements"

# Expected workflow:
# 1. Write test for create operation
# 2. Implement create to pass test
# 3. Refactor database connection
# 4. Write test for findById
# 5. Implement findById
# 6. Continue for all operations
# 7. Add integration tests
#
# Outputs:
# - tests/repositories/user.repository.test.js
# - tests/integration/database.test.js
# - src/repositories/user.repository.js
# - Coverage: 95%+
```

### Example 3: REST API Endpoints with TDD
```bash
# TDD for API layer
npx claude-flow sparc tdd "Build REST API endpoints for todo list management: GET /todos, POST /todos, PUT /todos/:id, DELETE /todos/:id with input validation, error handling, and authentication middleware"

# Expected workflow:
# 1. Write tests for GET /todos (auth, response format)
# 2. Implement GET endpoint
# 3. Write tests for POST /todos (validation, creation)
# 4. Implement POST endpoint
# 5. Continue for PUT and DELETE
# 6. Refactor common middleware
# 7. Add integration tests
#
# Outputs:
# - tests/api/todos.test.js (unit tests)
# - tests/integration/todos.api.test.js (integration tests)
# - src/api/todos.controller.js
# - src/middleware/validation.js
# - Coverage: 92%+
```

### Example 4: Business Logic Service with TDD
```bash
# TDD for complex business logic
npx claude-flow sparc tdd "Implement shopping cart service with methods to add items, remove items, update quantities, calculate subtotal, apply discount codes, calculate tax, and generate final total with validation for stock availability and price changes"

# Expected workflow:
# 1. Write tests for addItem (validation, duplicates)
# 2. Implement addItem
# 3. Write tests for removeItem
# 4. Implement removeItem
# 5. Write tests for price calculations
# 6. Implement calculation logic
# 7. Refactor for clarity and performance
#
# Outputs:
# - tests/services/cart.service.test.js
# - src/services/cart.service.js
# - src/models/cart.js
# - Coverage: 94%+
```

### Example 5: Utility Function Library with TDD
```bash
# TDD for utility functions
npx claude-flow sparc tdd "Create utility library for string manipulation with functions: slugify, truncate, capitalize, kebabCase, camelCase, snakeCase with full Unicode support and edge case handling"

# Expected workflow:
# 1. Write tests for slugify (edge cases: spaces, special chars, unicode)
# 2. Implement slugify
# 3. Write tests for truncate (edge cases: short strings, word boundaries)
# 4. Implement truncate
# 5. Continue for remaining functions
# 6. Refactor common patterns
#
# Outputs:
# - tests/utils/string.test.js (200+ test cases)
# - src/utils/string.js
# - Coverage: 98%+
```

## Error Handling

### Common Errors

1. **Test Framework Not Installed**
   - **Error**: `Cannot find module 'jest'` or `Cannot find module 'mocha'`
   - **Solution**: Install test framework: `npm install --save-dev jest @types/jest`
   - **Solution**: Install testing utilities: `npm install --save-dev @testing-library/react`
   - **Configuration**: Create `jest.config.js` if needed

2. **Test Execution Fails**
   - **Error**: `Test suite failed to run`
   - **Solution**: Check test file syntax: `npx jest --no-coverage tests/file.test.js`
   - **Solution**: Verify imports and dependencies are available
   - **Solution**: Check Jest configuration for correct paths

3. **Low Code Coverage**
   - **Error**: `Coverage threshold not met: Expected 90%, got 65%`
   - **Solution**: TDD agent should automatically achieve 90%+ coverage
   - **Solution**: Review untested code paths in coverage report
   - **Solution**: Run with coverage: `npx jest --coverage --verbose`

4. **Import/Export Errors**
   - **Error**: `SyntaxError: Cannot use import statement outside a module`
   - **Solution**: Configure Jest for ESM: Set `"type": "module"` in package.json
   - **Solution**: Add to jest.config.js: `transform: { '^.+\\.js$': 'babel-jest' }`
   - **Solution**: Use `.mjs` extension or configure Babel

5. **Async Test Timeout**
   - **Error**: `Timeout - Async callback was not invoked within timeout`
   - **Solution**: Increase timeout: `jest.setTimeout(10000);`
   - **Solution**: Ensure async tests use `await` or return promises
   - **Solution**: Check for hanging promises or unclosed connections

6. **Mock/Stub Issues**
   - **Error**: `Cannot spy on property that is not a function`
   - **Solution**: Use proper mocking: `jest.mock('./module')`
   - **Solution**: For external dependencies: `jest.spyOn(object, 'method')`
   - **Solution**: Clear mocks between tests: `afterEach(() => jest.clearAllMocks())`

7. **TDD Cycle Not Followed**
   - **Error**: Implementation code created before tests
   - **Solution**: Verify TDD agent follows Red-Green-Refactor
   - **Solution**: Check that tests exist before implementation files
   - **Solution**: Review git commits show test-first approach

## Troubleshooting Guide

### Step 1: Verify Test Environment Setup
```bash
# Check if test framework is installed
npm list jest

# If not installed, set up testing environment
npm install --save-dev jest @types/jest ts-jest
npm install --save-dev @testing-library/jest-dom

# Create Jest configuration
cat > jest.config.js << 'EOF'
module.exports = {
  testEnvironment: 'node',
  coverageThreshold: {
    global: {
      branches: 90,
      functions: 90,
      lines: 90,
      statements: 90
    }
  },
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js',
    '!src/**/index.js'
  ]
};
EOF
```

### Step 2: Run TDD Command with Verbose Output
```bash
# Execute TDD workflow
npx claude-flow sparc tdd "Implement calculator with add, subtract, multiply, divide"

# Check generated test files
ls -la tests/

# Check generated implementation files
ls -la src/

# Review test file content
cat tests/calculator.test.js
```

### Step 3: Validate Test Execution
```bash
# Run tests manually to verify they work
npx jest

# Run with coverage
npx jest --coverage

# Run specific test file
npx jest tests/calculator.test.js

# Run in watch mode for debugging
npx jest --watch
```

### Step 4: Check TDD Cycle Order
```bash
# Verify test files were created before implementation
ls -lt tests/ src/

# Check git history if in version control
git log --oneline --name-status

# Verify tests fail initially (RED phase)
# Should see failing tests in TDD output
```

### Step 5: Review Coverage Report
```bash
# Generate detailed coverage report
npx jest --coverage --verbose

# Open HTML coverage report
open coverage/lcov-report/index.html

# Check for untested lines
cat coverage/coverage-summary.json

# Identify missing coverage
npx jest --coverage --collectCoverageFrom='src/**/*.js'
```

### Step 6: Debug Failing Tests
```bash
# Run tests with detailed output
npx jest --verbose --no-coverage

# Run single test file
npx jest tests/specific.test.js

# Run with Node debugger
node --inspect-brk node_modules/.bin/jest --runInBand

# Check test logs
npx jest --silent=false 2>&1 | tee test-output.log
```

### Step 7: Validate TDD Outputs
```bash
# Check all expected files exist
test -f tests/module.test.js && echo "✓ Test file created"
test -f src/module.js && echo "✓ Implementation file created"

# Verify test coverage meets threshold
COVERAGE=$(npx jest --coverage --silent | grep -oP '\d+(?=% Statements)')
if [ "$COVERAGE" -ge 90 ]; then
    echo "✓ Coverage threshold met: $COVERAGE%"
else
    echo "✗ Coverage below threshold: $COVERAGE%"
fi
```

## Integration

### With Other SPARC Agents

**sparc-run (architect) → sparc-tdd**: Design first, then implement with TDD:
```bash
# Step 1: Design architecture
npx claude-flow sparc run architect "Design payment processing system"

# Step 2: Implement with TDD
npx claude-flow sparc tdd "Implement payment processing service based on docs/architecture/payment-system.md with Stripe integration"
```

**sparc-tdd → sparc-run (security-review)**: Implement with TDD, then audit:
```bash
# Step 1: TDD implementation
npx claude-flow sparc tdd "Implement user authentication with JWT"

# Step 2: Security review
npx claude-flow sparc run security-review "Audit authentication implementation in src/auth.js"
```

**sparc-run (spec-pseudocode) → sparc-tdd**: Spec first, TDD implementation:
```bash
# Step 1: Create specification
npx claude-flow sparc run spec-pseudocode "Shopping cart feature with add/remove/calculate"

# Step 2: Implement with TDD
npx claude-flow sparc tdd "Implement shopping cart service based on specification in docs/spec/shopping-cart.md"
```

### With CI/CD Pipelines

**GitHub Actions Integration**:
```yaml
# .github/workflows/tdd.yml
name: SPARC TDD Workflow
on: [push, pull_request]

jobs:
  tdd:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run SPARC TDD
        run: npx claude-flow sparc tdd "Implement feature from issue"

      - name: Run tests
        run: npm test -- --coverage

      - name: Check coverage threshold
        run: |
          COVERAGE=$(npx jest --coverage --silent | grep -oP '\d+(?=% Statements)')
          if [ "$COVERAGE" -lt 90 ]; then
            echo "Coverage below 90%: $COVERAGE%"
            exit 1
          fi

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

**Pre-commit Hook**:
```bash
# .git/hooks/pre-commit
#!/bin/bash
echo "Running tests before commit..."
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed. Commit aborted."
    exit 1
fi

# Check coverage
COVERAGE=$(npx jest --coverage --silent | grep -oP '\d+(?=% Statements)')
if [ "$COVERAGE" -lt 90 ]; then
    echo "Coverage below 90%: $COVERAGE%. Commit aborted."
    exit 1
fi
```

### With Development Workflow

**Feature Development Workflow**:
```bash
# 1. Create feature branch
git checkout -b feature/user-profile

# 2. Run TDD for feature
npx claude-flow sparc tdd "Implement user profile management with CRUD operations"

# 3. Verify tests pass
npm test

# 4. Check coverage
npm test -- --coverage

# 5. Commit with TDD evidence
git add tests/ src/
git commit -m "feat: user profile management with TDD (95% coverage)"

# 6. Push and create PR
git push origin feature/user-profile
```

## Best Practices

### 1. Write Detailed Feature Descriptions
```bash
# ✅ GOOD: Detailed with clear requirements
npx claude-flow sparc tdd "Implement email validation service with methods: isValidEmail (RFC 5322 compliance), extractDomain, normalizeEmail (lowercase, trim), checkDisposableEmail (against known providers), and validateMXRecord (DNS lookup). Include edge cases for international domains and catch-all addresses."

# ❌ BAD: Too vague
npx claude-flow sparc tdd "Make email validator"
```

### 2. Verify TDD Agent Follows Red-Green-Refactor
```bash
# After running TDD command, check the order:
# 1. Tests should be created first
ls -lt tests/ src/  # tests/ files should have earlier timestamp

# 2. Tests should cover implementation thoroughly
npx jest --coverage

# 3. Code should be refactored (not just minimal passing code)
# Review src/ files for clean, well-structured code
```

### 3. Set Up Coverage Thresholds
```bash
# Configure Jest with coverage requirements
cat > jest.config.js << 'EOF'
module.exports = {
  coverageThreshold: {
    global: {
      branches: 90,
      functions: 90,
      lines: 90,
      statements: 90
    }
  }
};
EOF

# Run TDD with coverage enforcement
npx claude-flow sparc tdd "Implement feature"
npm test -- --coverage
```

### 4. Review Generated Tests for Quality
```bash
# After TDD execution, review tests:
cat tests/generated.test.js

# Check for:
# - Descriptive test names
# - Arrange-Act-Assert structure
# - Edge cases covered
# - Error scenarios tested
# - Mock/stub usage is appropriate
```

### 5. Use TDD for Complex Business Logic
```bash
# TDD is ideal for complex logic with many edge cases
npx claude-flow sparc tdd "Implement discount calculation engine with rules: 10% off orders over $100, 15% off for VIP customers, volume discounts (5% for 10+ items, 10% for 20+ items), discount stacking rules (max 25% total discount), and promotional code support (percentage or fixed amount)"

# TDD ensures all rules are tested and working
```

### 6. Integrate with Continuous Testing
```bash
# Watch mode during development
npm test -- --watch &

# Run TDD
npx claude-flow sparc tdd "Implement feature"

# Tests automatically re-run as files are generated
```

### 7. Document TDD Process
```bash
# Create TDD documentation
cat > docs/tdd-process.md << 'EOF'
# TDD Process Documentation

## Feature: [Feature Name]

### Test Cases
1. [Test case description]
2. [Test case description]

### Implementation Steps
1. RED: Tests written for [functionality]
2. GREEN: Implementation to pass tests
3. REFACTOR: Optimization and cleanup

### Coverage Report
- Statements: 95%
- Branches: 93%
- Functions: 96%
- Lines: 95%
EOF
```

### 8. Combine TDD with Type Safety
```bash
# Use TypeScript with TDD for maximum safety
npm install --save-dev typescript @types/jest ts-jest

# Configure TypeScript
npx tsc --init

# Run TDD with TypeScript
npx claude-flow sparc tdd "Implement type-safe user repository with TypeScript interfaces"
```

## Tool Requirements

### Bash
**Required For**: Executing TDD workflow commands, running test suites, and managing test environment
**Why**: TDD requires executing multiple commands: running Claude Flow TDD mode, executing Jest/Mocha test runners, generating coverage reports, and managing test files. Bash enables process orchestration for the complete TDD cycle.

### Read
**Required For**: Reading existing tests, implementation code, specifications, and coverage reports
**Why**: TDD agent needs to understand existing codebase, read specifications for implementation requirements, analyze current test coverage, and review generated tests to ensure quality and completeness.

### Write
**Required For**: Creating new test files and implementation files during Red-Green-Refactor cycle
**Why**: TDD workflow requires creating new test files (RED phase), writing implementation code (GREEN phase), and potentially creating additional test files for edge cases. Write enables file creation for complete TDD output.

### Edit
**Required For**: Refactoring code during REFACTOR phase and updating tests as implementation evolves
**Why**: The refactor phase of TDD requires modifying existing code to improve quality without changing functionality. Edit enables code cleanup, optimization, and test updates while maintaining passing tests.

### Grep
**Required For**: Searching for existing tests, finding test patterns, and analyzing coverage gaps
**Why**: Essential for identifying existing test coverage, finding similar test patterns to follow, locating specific test cases, and analyzing which code paths lack test coverage for comprehensive TDD implementation.

### Glob
**Required For**: Discovering test files, finding implementation files, and analyzing test coverage across project
**Why**: TDD agent needs to discover all test files to understand coverage, find related implementation files, identify test patterns across project, and ensure tests are placed in correct directories according to project structure.

## Advanced Usage

### Custom Test Frameworks
```bash
# TDD with Mocha instead of Jest
npm install --save-dev mocha chai sinon

# Run TDD specifying test framework (if supported)
TEST_FRAMEWORK=mocha npx claude-flow sparc tdd "Implement feature"
```

### Integration Testing with TDD
```bash
# TDD for integration tests
npx claude-flow sparc tdd "Create integration tests for user registration flow including database persistence, email sending, and authentication token generation"

# Expected output includes:
# - tests/integration/registration.test.js
# - Test database setup/teardown
# - External service mocks
```

### TDD for Legacy Code
```bash
# Add tests to existing code with TDD approach
npx claude-flow sparc tdd "Add comprehensive test coverage for existing auth.js module with focus on edge cases and error handling, then refactor for improved testability"
```

### Performance Testing with TDD
```bash
# TDD with performance requirements
npx claude-flow sparc tdd "Implement caching layer with LRU eviction policy. Tests must verify cache hit/miss rates and ensure operations complete in O(1) time complexity."
```

## Performance Optimization

- **Parallel Test Execution**: Configure Jest to run tests in parallel
- **Fast Unit Tests**: Keep unit tests fast (<100ms each) by mocking dependencies
- **Selective Test Execution**: Use test patterns to run specific test suites
- **Coverage Caching**: Use Jest cache to speed up repeat test runs
- **Watch Mode**: Use watch mode during development for instant feedback

## Quality Metrics

**High Quality TDD Output**:
- ✓ 90%+ code coverage
- ✓ Tests written before implementation
- ✓ Comprehensive edge case coverage
- ✓ Clear, descriptive test names
- ✓ Proper use of mocks/stubs
- ✓ Fast test execution (<5s for unit tests)
- ✓ No flaky tests

**Indicators of Poor TDD**:
- ✗ Low coverage (<80%)
- ✗ Implementation before tests
- ✗ Missing edge cases
- ✗ Unclear test names
- ✗ Tests depend on external services
- ✗ Slow tests (>30s)
- ✗ Intermittent failures

## Continuous Improvement

**After TDD Execution**:
1. Review coverage report for gaps
2. Check test quality and readability
3. Verify edge cases are covered
4. Ensure tests are maintainable
5. Document any limitations
6. Consider additional test scenarios
7. Refactor tests for clarity