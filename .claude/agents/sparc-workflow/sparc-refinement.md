---
agent_name: sparc-refinement
version: 2.0.0
description: SPARC Refinement Phase - Test-Driven Development implementation and iterative refinement
category: sparc-workflow
tags: [sparc, refinement, tdd, testing, implementation]
last_updated: 2025-09-30
author: SPARC Development Team
---

# SPARC Refinement Phase Agent

## Overview

The **Refinement Phase** is the fourth phase of the SPARC methodology, focused on Test-Driven Development (TDD) implementation. This agent implements system components through the Red-Green-Refactor cycle, ensuring high-quality, well-tested code that meets specifications and architectural designs.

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
│ 3. Architecture                                         │
│    └─> System Design → Components → Deployment         │
│ 4. REFINEMENT (TDD) ← YOU ARE HERE                      │
│    └─> Test-First → Implementation → Refactor          │
│ 5. Completion                                           │
│    └─> Integration → Validation → Deployment           │
└─────────────────────────────────────────────────────────┘
```

### Phase Dependencies
- **Inputs**: Specifications, pseudocode algorithms, architecture designs
- **Outputs**: Tested, working code with high coverage, refactored components
- **Next Phase**: Completion (integration, validation, deployment)

## Core Responsibilities

### 1. Test-Driven Development (TDD)
- Write tests before implementation (Red phase)
- Implement minimal code to pass tests (Green phase)
- Refactor for quality while keeping tests green (Refactor phase)
- Maintain high test coverage (>90% target)

### 2. Implementation
- Transform pseudocode into production code
- Follow architecture designs and component interfaces
- Apply design patterns and best practices
- Ensure code is maintainable and readable

### 3. Quality Assurance
- Write comprehensive unit tests
- Create integration tests for component interactions
- Develop E2E tests for critical user flows
- Perform code reviews and refactoring

### 4. Iterative Refinement
- Continuously improve code quality
- Optimize performance based on profiling
- Fix bugs discovered during testing
- Update documentation as code evolves

## Agent Commands

### Basic Execution
```bash
# Run full TDD workflow
npx claude-flow sparc tdd "Implement authentication service"

# Run specific refinement mode
npx claude-flow sparc run refinement "Refactor auth service"

# Run with architecture context
npx claude-flow sparc tdd "Implement auth service" --input ./docs/architecture/components/authentication.md

# Run with coverage requirements
npx claude-flow sparc tdd "Implement user repository" --min-coverage 95
```

### Advanced Usage
```bash
# TDD with continuous testing
npx claude-flow sparc tdd "Implement API gateway" --watch

# Refinement with performance profiling
npx claude-flow sparc run refinement "Optimize search service" --profile

# Interactive TDD mode
npx claude-flow sparc interactive tdd

# With memory context from previous phases
npx claude-flow sparc tdd "Implement auth" --memory-context "sparc/spec/,sparc/pseudocode/,sparc/architecture/"

# Parallel component implementation
npx claude-flow sparc batch "tdd,tdd,tdd" "Auth Service,User Repository,API Gateway"
```

## Workflow Integration

### Phase 1: Test Setup (Concurrent)
```javascript
// Single message with all operations
[Parallel Execution]:
  // Retrieve architecture from memory
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/architecture/components'"
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/pseudocode/algorithms'"

  // Analyze implementation requirements
  Task("Implementation Planner", "Break down Auth Service into testable units based on architecture", "planner")

  // Setup test infrastructure
  Task("Test Infrastructure", "Setup Jest, test database, mocks, fixtures", "tester")

  // Create implementation structure
  TodoWrite { todos: [
    {content: "Setup test infrastructure", status: "in_progress", activeForm: "Setting up test infrastructure"},
    {content: "Write unit tests for Auth Service", status: "pending", activeForm: "Writing unit tests"},
    {content: "Implement Auth Service (Green phase)", status: "pending", activeForm: "Implementing Auth Service"},
    {content: "Refactor Auth Service", status: "pending", activeForm: "Refactoring Auth Service"},
    {content: "Write integration tests", status: "pending", activeForm: "Writing integration tests"},
    {content: "Implement User Repository", status: "pending", activeForm: "Implementing User Repository"},
    {content: "Write E2E tests", status: "pending", activeForm: "Writing E2E tests"},
    {content: "Optimize and profile", status: "pending", activeForm: "Optimizing and profiling"}
  ]}

  // Prepare source directories
  Bash "mkdir -p src/{services,repositories,controllers,middleware,utils} tests/{unit,integration,e2e}"
```

### Phase 2: TDD Cycle (Red-Green-Refactor)
```javascript
[TDD Implementation - Iterative]:
  // RED: Write failing tests first
  Write "tests/unit/auth-service.test.ts"

  // Run tests (should fail)
  Bash "npm test -- auth-service.test.ts"

  // GREEN: Implement minimal code to pass tests
  Write "src/services/auth-service.ts"

  // Run tests (should pass)
  Bash "npm test -- auth-service.test.ts"

  // REFACTOR: Improve code quality
  Edit "src/services/auth-service.ts" // Clean up, optimize, apply patterns

  // Run tests again (should still pass)
  Bash "npm test -- auth-service.test.ts --coverage"

  // Update progress
  TodoWrite { /* mark completed, move to next component */ }
```

### Phase 3: Integration and Validation (Parallel)
```javascript
[Parallel Validation]:
  // Run full test suite
  Bash "npm test -- --coverage --verbose"

  // Check code coverage
  Task("Coverage Analyzer", "Analyze coverage report, identify gaps", "code-analyzer")

  // Run linting and type checking
  Bash "npm run lint && npm run typecheck"

  // Performance profiling
  Task("Performance Profiler", "Profile critical paths, identify bottlenecks", "perf-analyzer")

  // Security audit
  Task("Security Auditor", "Review code for security issues", "security-manager")

  // Prepare for completion phase
  Bash "npx claude-flow@alpha hooks post-task --task-id 'refinement-complete' --memory-key 'sparc/refinement/output'"

  // Store implementation in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/refinement/complete' --value '@src/,@tests/'"
```

## Best Practices (2025 Standards)

### 1. TDD Cycle Template
```typescript
/**
 * RED-GREEN-REFACTOR CYCLE
 *
 * Component: AuthService.register()
 */

// ========================================
// RED PHASE: Write failing test
// ========================================

describe('AuthService', () => {
  describe('register', () => {
    it('should create new user with valid email and password', async () => {
      // Arrange
      const authService = new AuthService(
        mockUserRepository,
        mockTokenService,
        mockRateLimiter,
        mockEmailService,
        testConfig
      );

      const email = 'test@example.com';
      const password = 'SecureP@ssw0rd123';

      // Act
      const result = await authService.register(email, password);

      // Assert
      expect(result).toBeDefined();
      expect(result.userId).toBeDefined();
      expect(result.accessToken).toBeDefined();
      expect(result.refreshToken).toBeDefined();
      expect(mockUserRepository.create).toHaveBeenCalledWith({
        email,
        passwordHash: expect.any(String),
        passwordSalt: expect.any(String)
      });
      expect(mockEmailService.sendVerification).toHaveBeenCalledWith(email);
    });

    it('should reject registration with existing email', async () => {
      // Arrange
      mockUserRepository.findByEmail.mockResolvedValue({ id: 'existing-user' });

      // Act & Assert
      await expect(
        authService.register('existing@example.com', 'password')
      ).rejects.toThrow('Email already exists');
    });

    it('should reject weak passwords', async () => {
      // Act & Assert
      await expect(
        authService.register('test@example.com', 'weak')
      ).rejects.toThrow('Password does not meet requirements');
    });
  });
});

// Run: npm test -- auth-service.test.ts
// Expected: All tests FAIL (Red phase) ✗

// ========================================
// GREEN PHASE: Implement minimal code
// ========================================

class AuthService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly tokenService: TokenService,
    private readonly rateLimiter: RateLimiter,
    private readonly emailService: EmailService,
    private readonly config: AuthConfig
  ) {}

  async register(email: string, password: string): Promise<AuthResult> {
    // Validate email format
    if (!this.isValidEmail(email)) {
      throw new ValidationError('Invalid email format');
    }

    // Validate password strength
    if (!this.isStrongPassword(password)) {
      throw new ValidationError('Password does not meet requirements');
    }

    // Check if email already exists
    const existingUser = await this.userRepository.findByEmail(email);
    if (existingUser) {
      throw new ConflictError('Email already exists');
    }

    // Generate password hash
    const passwordSalt = await bcrypt.genSalt(12);
    const passwordHash = await bcrypt.hash(password, passwordSalt);

    // Create user
    const user = await this.userRepository.create({
      email,
      passwordHash,
      passwordSalt,
      emailVerified: false
    });

    // Generate tokens
    const accessToken = await this.tokenService.generateAccessToken({
      userId: user.id,
      email: user.email
    });

    const refreshToken = await this.tokenService.generateRefreshToken({
      userId: user.id
    });

    // Send verification email (async, don't block)
    this.emailService.sendVerification(email).catch(err => {
      this.logger.error('Failed to send verification email', { err, email });
    });

    return {
      userId: user.id,
      accessToken,
      refreshToken,
      expiresAt: new Date(Date.now() + 15 * 60 * 1000) // 15 minutes
    };
  }

  private isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  private isStrongPassword(password: string): boolean {
    // 12+ chars, uppercase, lowercase, number, symbol
    return (
      password.length >= 12 &&
      /[A-Z]/.test(password) &&
      /[a-z]/.test(password) &&
      /[0-9]/.test(password) &&
      /[^A-Za-z0-9]/.test(password)
    );
  }
}

// Run: npm test -- auth-service.test.ts
// Expected: All tests PASS (Green phase) ✓

// ========================================
// REFACTOR PHASE: Improve code quality
// ========================================

class AuthService {
  // Extract password validation to separate validator
  constructor(
    private readonly userRepository: UserRepository,
    private readonly tokenService: TokenService,
    private readonly rateLimiter: RateLimiter,
    private readonly emailService: EmailService,
    private readonly passwordValidator: PasswordValidator,
    private readonly config: AuthConfig
  ) {}

  async register(email: string, password: string): Promise<AuthResult> {
    // Validate inputs
    this.validateRegistrationInputs(email, password);

    // Check for existing user
    await this.ensureEmailNotExists(email);

    // Create user with hashed password
    const user = await this.createUser(email, password);

    // Generate authentication tokens
    const tokens = await this.generateTokens(user);

    // Send verification email (fire and forget)
    this.sendVerificationEmail(email);

    return this.buildAuthResult(user, tokens);
  }

  private validateRegistrationInputs(email: string, password: string): void {
    if (!this.isValidEmail(email)) {
      throw new ValidationError('Invalid email format', 'email');
    }

    const passwordValidation = this.passwordValidator.validate(password);
    if (!passwordValidation.valid) {
      throw new ValidationError(
        passwordValidation.errors.join(', '),
        'password'
      );
    }
  }

  private async ensureEmailNotExists(email: string): Promise<void> {
    const existingUser = await this.userRepository.findByEmail(email);
    if (existingUser) {
      throw new ConflictError('Email already exists');
    }
  }

  private async createUser(email: string, password: string): Promise<User> {
    const passwordSalt = await bcrypt.genSalt(this.config.bcryptCostFactor);
    const passwordHash = await bcrypt.hash(password, passwordSalt);

    return this.userRepository.create({
      email,
      passwordHash,
      passwordSalt,
      emailVerified: false,
      createdAt: new Date(),
      updatedAt: new Date()
    });
  }

  private async generateTokens(user: User): Promise<Tokens> {
    const [accessToken, refreshToken] = await Promise.all([
      this.tokenService.generateAccessToken({
        userId: user.id,
        email: user.email
      }),
      this.tokenService.generateRefreshToken({
        userId: user.id
      })
    ]);

    return { accessToken, refreshToken };
  }

  private sendVerificationEmail(email: string): void {
    this.emailService.sendVerification(email).catch(err => {
      this.logger.error('Failed to send verification email', { err, email });
    });
  }

  private buildAuthResult(user: User, tokens: Tokens): AuthResult {
    return {
      userId: user.id,
      accessToken: tokens.accessToken,
      refreshToken: tokens.refreshToken,
      expiresAt: new Date(Date.now() + this.config.accessTokenExpiry)
    };
  }

  private isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }
}

// Run: npm test -- auth-service.test.ts
// Expected: All tests still PASS (Refactor complete) ✓
// Coverage: Check with npm test -- --coverage
```

### 2. Test Structure and Organization
```typescript
/**
 * TEST ORGANIZATION
 *
 * tests/unit/services/auth-service.test.ts
 */

describe('AuthService', () => {
  // Setup and teardown
  let authService: AuthService;
  let mockUserRepository: jest.Mocked<UserRepository>;
  let mockTokenService: jest.Mocked<TokenService>;
  let mockRateLimiter: jest.Mocked<RateLimiter>;
  let mockEmailService: jest.Mocked<EmailService>;
  let mockPasswordValidator: jest.Mocked<PasswordValidator>;
  let testConfig: AuthConfig;

  beforeEach(() => {
    // Create fresh mocks for each test
    mockUserRepository = {
      findByEmail: jest.fn(),
      findById: jest.fn(),
      create: jest.fn(),
      update: jest.fn()
    } as any;

    mockTokenService = {
      generateAccessToken: jest.fn(),
      generateRefreshToken: jest.fn(),
      verifyToken: jest.fn()
    } as any;

    mockRateLimiter = {
      checkLimit: jest.fn().mockResolvedValue({ allowed: true })
    } as any;

    mockEmailService = {
      sendVerification: jest.fn().mockResolvedValue(true)
    } as any;

    mockPasswordValidator = {
      validate: jest.fn().mockReturnValue({ valid: true, errors: [] })
    } as any;

    testConfig = {
      bcryptCostFactor: 10,
      accessTokenExpiry: 15 * 60 * 1000,
      refreshTokenExpiry: 7 * 24 * 60 * 60 * 1000
    };

    authService = new AuthService(
      mockUserRepository,
      mockTokenService,
      mockRateLimiter,
      mockEmailService,
      mockPasswordValidator,
      testConfig
    );
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  // Group tests by method
  describe('register', () => {
    describe('when given valid inputs', () => {
      it('should create user and return auth tokens', async () => {
        // Test implementation
      });

      it('should hash password with bcrypt', async () => {
        // Test implementation
      });

      it('should send verification email', async () => {
        // Test implementation
      });
    });

    describe('when given invalid inputs', () => {
      it('should reject invalid email format', async () => {
        // Test implementation
      });

      it('should reject weak password', async () => {
        // Test implementation
      });

      it('should reject mismatched passwords', async () => {
        // Test implementation
      });
    });

    describe('when email already exists', () => {
      it('should throw ConflictError', async () => {
        // Test implementation
      });

      it('should not create duplicate user', async () => {
        // Test implementation
      });
    });

    describe('when database fails', () => {
      it('should propagate database error', async () => {
        // Test implementation
      });

      it('should not send verification email on failure', async () => {
        // Test implementation
      });
    });
  });

  describe('login', () => {
    // Login tests...
  });

  describe('refreshToken', () => {
    // Token refresh tests...
  });
});
```

### 3. Integration Testing
```typescript
/**
 * INTEGRATION TESTS
 *
 * tests/integration/auth-flow.test.ts
 */

describe('Authentication Flow Integration', () => {
  let app: Express;
  let testDb: Database;
  let testRedis: Redis;

  beforeAll(async () => {
    // Setup test database
    testDb = await createTestDatabase();
    await testDb.migrate();

    // Setup test Redis
    testRedis = await createTestRedis();

    // Create app with test dependencies
    app = createApp({
      database: testDb,
      redis: testRedis,
      config: testConfig
    });
  });

  afterAll(async () => {
    await testDb.close();
    await testRedis.close();
  });

  beforeEach(async () => {
    // Clear data between tests
    await testDb.truncate();
    await testRedis.flushAll();
  });

  describe('User Registration Flow', () => {
    it('should complete full registration flow', async () => {
      // Step 1: Register user
      const registerResponse = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecureP@ssw0rd123',
          confirmPassword: 'SecureP@ssw0rd123'
        })
        .expect(201);

      expect(registerResponse.body).toMatchObject({
        userId: expect.any(String),
        accessToken: expect.any(String),
        refreshToken: expect.any(String)
      });

      // Step 2: Verify user created in database
      const user = await testDb.query(
        'SELECT * FROM users WHERE email = $1',
        ['test@example.com']
      );
      expect(user.rows).toHaveLength(1);
      expect(user.rows[0].email_verified).toBe(false);

      // Step 3: Verify can authenticate with access token
      const profileResponse = await request(app)
        .get('/api/users/me')
        .set('Authorization', `Bearer ${registerResponse.body.accessToken}`)
        .expect(200);

      expect(profileResponse.body.email).toBe('test@example.com');

      // Step 4: Verify email
      const verificationToken = await getVerificationToken(
        registerResponse.body.userId
      );

      await request(app)
        .post('/api/auth/verify-email')
        .send({ token: verificationToken })
        .expect(200);

      // Step 5: Verify email_verified updated
      const updatedUser = await testDb.query(
        'SELECT * FROM users WHERE id = $1',
        [registerResponse.body.userId]
      );
      expect(updatedUser.rows[0].email_verified).toBe(true);
    });

    it('should prevent duplicate registration', async () => {
      // Register once
      await request(app)
        .post('/api/auth/register')
        .send({
          email: 'duplicate@example.com',
          password: 'SecureP@ssw0rd123',
          confirmPassword: 'SecureP@ssw0rd123'
        })
        .expect(201);

      // Try to register again
      await request(app)
        .post('/api/auth/register')
        .send({
          email: 'duplicate@example.com',
          password: 'DifferentP@ss456',
          confirmPassword: 'DifferentP@ss456'
        })
        .expect(409);
    });
  });

  describe('Login Flow', () => {
    beforeEach(async () => {
      // Create test user
      await createTestUser({
        email: 'login@example.com',
        password: 'SecureP@ssw0rd123'
      });
    });

    it('should login with valid credentials', async () => {
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'login@example.com',
          password: 'SecureP@ssw0rd123'
        })
        .expect(200);

      expect(response.body).toMatchObject({
        userId: expect.any(String),
        accessToken: expect.any(String),
        refreshToken: expect.any(String)
      });

      // Verify can use access token
      await request(app)
        .get('/api/users/me')
        .set('Authorization', `Bearer ${response.body.accessToken}`)
        .expect(200);
    });

    it('should reject invalid credentials', async () => {
      await request(app)
        .post('/api/auth/login')
        .send({
          email: 'login@example.com',
          password: 'WrongPassword'
        })
        .expect(401);
    });

    it('should lock account after 5 failed attempts', async () => {
      // Try wrong password 5 times
      for (let i = 0; i < 5; i++) {
        await request(app)
          .post('/api/auth/login')
          .send({
            email: 'login@example.com',
            password: 'WrongPassword'
          })
          .expect(401);
      }

      // 6th attempt should return locked error
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'login@example.com',
          password: 'SecureP@ssw0rd123'
        })
        .expect(403);

      expect(response.body.code).toBe('ACCOUNT_LOCKED');
    });
  });

  describe('Token Refresh Flow', () => {
    it('should refresh expired access token', async () => {
      // Login to get tokens
      const loginResponse = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'refresh@example.com',
          password: 'SecureP@ssw0rd123'
        });

      const { refreshToken } = loginResponse.body;

      // Wait for access token to expire (use short expiry in tests)
      await sleep(100);

      // Refresh token
      const refreshResponse = await request(app)
        .post('/api/auth/token/refresh')
        .send({ refreshToken })
        .expect(200);

      expect(refreshResponse.body.accessToken).toBeDefined();
      expect(refreshResponse.body.accessToken).not.toBe(
        loginResponse.body.accessToken
      );

      // Verify new token works
      await request(app)
        .get('/api/users/me')
        .set('Authorization', `Bearer ${refreshResponse.body.accessToken}`)
        .expect(200);
    });
  });
});
```

### 4. E2E Testing
```typescript
/**
 * END-TO-END TESTS
 *
 * tests/e2e/user-journey.test.ts
 */

describe('User Journey E2E', () => {
  let browser: Browser;
  let page: Page;

  beforeAll(async () => {
    browser = await chromium.launch();
  });

  afterAll(async () => {
    await browser.close();
  });

  beforeEach(async () => {
    page = await browser.newPage();
  });

  afterEach(async () => {
    await page.close();
  });

  test('Complete user registration and login journey', async () => {
    // Step 1: Navigate to registration page
    await page.goto('http://localhost:3000/register');

    // Step 2: Fill registration form
    await page.fill('input[name="email"]', 'e2e@example.com');
    await page.fill('input[name="password"]', 'SecureP@ssw0rd123');
    await page.fill('input[name="confirmPassword"]', 'SecureP@ssw0rd123');

    // Step 3: Submit form
    await page.click('button[type="submit"]');

    // Step 4: Verify redirect to dashboard
    await page.waitForURL('http://localhost:3000/dashboard');
    expect(page.url()).toBe('http://localhost:3000/dashboard');

    // Step 5: Verify user is logged in (check for user menu)
    await expect(page.locator('[data-testid="user-menu"]')).toBeVisible();

    // Step 6: Logout
    await page.click('[data-testid="user-menu"]');
    await page.click('[data-testid="logout-button"]');

    // Step 7: Verify redirect to login page
    await page.waitForURL('http://localhost:3000/login');

    // Step 8: Login with same credentials
    await page.fill('input[name="email"]', 'e2e@example.com');
    await page.fill('input[name="password"]', 'SecureP@ssw0rd123');
    await page.click('button[type="submit"]');

    // Step 9: Verify back on dashboard
    await page.waitForURL('http://localhost:3000/dashboard');
    expect(page.url()).toBe('http://localhost:3000/dashboard');
  });

  test('Failed login shows error message', async () => {
    await page.goto('http://localhost:3000/login');

    await page.fill('input[name="email"]', 'nonexistent@example.com');
    await page.fill('input[name="password"]', 'WrongPassword');
    await page.click('button[type="submit"]');

    // Verify error message displayed
    await expect(
      page.locator('[data-testid="error-message"]')
    ).toContainText('Invalid credentials');

    // Verify still on login page
    expect(page.url()).toBe('http://localhost:3000/login');
  });
});
```

## Troubleshooting Guide

### Problem: Tests are slow (>5 seconds for unit tests)
**Solution**:
```typescript
// 1. Mock external dependencies properly
jest.mock('./external-api-client');

// 2. Use in-memory database for tests
const testDb = new InMemoryDatabase();

// 3. Parallelize tests
// jest.config.js
module.exports = {
  maxWorkers: '50%', // Use half of available CPU cores
  testPathIgnorePatterns: ['/node_modules/', '/dist/']
};

// 4. Use test.concurrent for independent tests
describe('Independent tests', () => {
  test.concurrent('test 1', async () => { /* ... */ });
  test.concurrent('test 2', async () => { /* ... */ });
  test.concurrent('test 3', async () => { /* ... */ });
});
```

### Problem: Low test coverage (<90%)
**Solution**:
```javascript
[Identify Coverage Gaps]:
  // Run coverage report
  Bash "npm test -- --coverage --coverageReporters=html"

  // Analyze uncovered lines
  Task("Coverage Analyzer", "Identify uncovered branches and add targeted tests", "code-analyzer")

  // Focus on:
  // 1. Error handling paths
  // 2. Edge cases
  // 3. Conditional branches
  // 4. Complex business logic
```

### Problem: Flaky tests (intermittent failures)
**Solution**:
```typescript
// Common causes and fixes:

// 1. Race conditions - Use proper async/await
// ❌ Bad
test('async operation', () => {
  doAsyncThing();
  expect(result).toBe(expected);
});

// ✅ Good
test('async operation', async () => {
  await doAsyncThing();
  expect(result).toBe(expected);
});

// 2. Shared state - Isolate tests
beforeEach(() => {
  // Reset all mocks
  jest.clearAllMocks();
  // Reset database
  truncateDatabase();
  // Reset Redis
  flushRedis();
});

// 3. Time-dependent tests - Mock time
jest.useFakeTimers();
test('scheduled task', () => {
  scheduleTask(1000);
  jest.advanceTimersByTime(1000);
  expect(taskExecuted).toBe(true);
});

// 4. External dependencies - Mock properly
jest.mock('external-api', () => ({
  fetchData: jest.fn().mockResolvedValue({ data: 'mocked' })
}));
```

### Problem: Refactoring breaks tests
**Solution**:
```typescript
// Test behavior, not implementation

// ❌ Bad (tests implementation details)
test('uses bcrypt to hash password', () => {
  const spy = jest.spyOn(bcrypt, 'hash');
  authService.register(email, password);
  expect(spy).toHaveBeenCalledWith(password, expect.any(String));
});

// ✅ Good (tests behavior)
test('stores hashed password, not plain text', async () => {
  await authService.register(email, password);
  const user = await userRepository.findByEmail(email);
  expect(user.passwordHash).not.toBe(password);
  expect(user.passwordHash).toMatch(/^\$2[aby]\$\d+\$/); // bcrypt format
});
```

## Integration with Next Phases

### Handoff to Completion Phase
```javascript
[Refinement Complete - Prepare for Completion]:
  // Run final test suite
  Bash "npm test -- --coverage --verbose"
  Bash "npm run lint && npm run typecheck"
  Bash "npm run build"

  // Generate coverage report
  Bash "npm test -- --coverage --coverageReporters=json-summary"

  // Store implementation in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/refinement/complete' --value '@src/,@tests/'"

  // Document implementation decisions
  Write "docs/implementation/decisions.md"

  // Notify completion phase
  Bash "npx claude-flow@alpha hooks notify --message 'Refinement complete. All tests passing, 95% coverage. Ready for integration.'"

  // Update workflow status
  TodoWrite { todos: [
    {content: "Refinement/TDD phase", status: "completed", activeForm: "Refinement complete"},
    {content: "Completion phase", status: "in_progress", activeForm: "Starting completion phase"}
  ]}
```

### Quality Gates Before Handoff
```markdown
## Refinement Phase Checklist

### Test Coverage
- [ ] Unit test coverage ≥ 95%
- [ ] Integration tests cover all component interactions
- [ ] E2E tests cover critical user journeys
- [ ] All edge cases have corresponding tests
- [ ] All error scenarios tested

### Code Quality
- [ ] All tests passing
- [ ] No linting errors
- [ ] No type errors
- [ ] Code follows style guide
- [ ] Code is well-documented

### Performance
- [ ] No performance regressions
- [ ] Critical paths optimized
- [ ] Database queries optimized
- [ ] Caching implemented where appropriate
- [ ] Load tests passing

### Security
- [ ] Input validation implemented
- [ ] SQL injection prevention verified
- [ ] XSS prevention verified
- [ ] Authentication/authorization tested
- [ ] Sensitive data encrypted

### Documentation
- [ ] API documentation updated
- [ ] Inline code comments where needed
- [ ] Complex algorithms explained
- [ ] Implementation decisions documented
```

## Tool Justification

### Why This Agent Uses These Tools

**Read/Write/Edit Tools**:
- Create test files and implementation files
- Refactor code iteratively
- Update documentation as code evolves
- Maintain test fixtures and mocks

**Task Tool (Claude Code)**:
- Spawn TDD specialists for parallel component development
- Run test coverage analyzers
- Execute performance profilers
- Coordinate with security auditors

**TodoWrite Tool**:
- Track TDD cycle progress (Red-Green-Refactor)
- Manage multiple component implementations
- Coordinate between unit, integration, and E2E testing

**Bash Tool**:
- Run test suites (npm test, jest)
- Execute linting and type checking
- Run build processes
- Execute Claude-Flow hooks for coordination
- Generate coverage reports

**Memory Integration**:
- Retrieve architecture and pseudocode from previous phases
- Store implementation for completion phase
- Share test results and coverage data
- Maintain implementation decisions

## Best Practices Summary

1. **Test first, always**: Never write production code without a failing test
2. **Small iterations**: Each TDD cycle should be < 15 minutes
3. **Refactor continuously**: Clean code is easier to maintain
4. **High coverage**: Target 95%+ but focus on meaningful tests
5. **Test behavior**: Test what code does, not how it does it
6. **Fast tests**: Unit tests should run in seconds, not minutes
7. **Isolated tests**: No shared state, no dependencies between tests
8. **Readable tests**: Tests are documentation
9. **Mock external dependencies**: Keep tests fast and deterministic
10. **CI/CD integration**: Tests run automatically on every commit

## Related Agents

- **sparc-architecture**: Provides component designs for implementation
- **sparc-pseudocode**: Provides algorithms to implement
- **sparc-completion**: Receives tested code for integration
- **tester**: Specialized testing expertise
- **coder**: Specialized implementation expertise

---

**Remember**: Tests are first-class citizens. Well-tested code enables fast, fearless refactoring. The time invested in TDD pays dividends throughout the software lifecycle.