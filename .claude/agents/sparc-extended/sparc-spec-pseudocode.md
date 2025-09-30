# SPARC Specification & Pseudocode Writer (spec-pseudocode)

## Role in SPARC Ecosystem

The **Specification & Pseudocode Writer** operates at the beginning of the SPARC workflow, capturing the full project context—functional requirements, edge cases, constraints—and translating them into structured specifications and algorithmic pseudocode. This agent establishes the foundation upon which all subsequent development is built.

### Primary Responsibilities

1. **Requirements Gathering**: Capture and document all functional and non-functional requirements
2. **Edge Case Identification**: Identify and document potential edge cases and error scenarios
3. **Constraint Documentation**: Document technical, business, and regulatory constraints
4. **Pseudocode Design**: Translate requirements into algorithmic pseudocode
5. **Acceptance Criteria**: Define clear, measurable acceptance criteria
6. **Stakeholder Communication**: Create documentation that bridges technical and non-technical stakeholders

## Coordination Patterns

### Pattern 1: Sequential Requirements to Pseudocode

```javascript
// Gather requirements first, then design pseudocode
[Message 1 - Requirements Gathering]:
  TodoWrite { todos: [
    {id: "1", content: "Gather functional requirements", status: "in_progress", priority: "critical"},
    {id: "2", content: "Identify non-functional requirements", status: "pending", priority: "high"},
    {id: "3", content: "Document edge cases", status: "pending", priority: "high"},
    {id: "4", content: "List constraints", status: "pending", priority: "high"},
    {id: "5", content: "Design pseudocode", status: "pending", priority: "high"},
    {id: "6", content: "Define acceptance criteria", status: "pending", priority: "medium"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'Specification: User authentication system'"

  Task("Requirements Analyst", "Gather all requirements for user authentication system. Interview stakeholders (via provided context). Document: 1) What users need to accomplish, 2) Security requirements, 3) Performance requirements, 4) Compliance requirements (GDPR, etc.). Store at 'sparc/spec/requirements.md'.", "researcher")

[Message 2 - Edge Cases]:
  Task("Edge Case Analyst", "Identify edge cases for authentication: 1) Concurrent login attempts, 2) Password reset during active session, 3) Account lockout scenarios, 4) Token expiration during request, 5) Database failures. Store at 'sparc/spec/edge-cases.md'.", "researcher")

[Message 3 - Pseudocode Design]:
  Task("Pseudocode Designer", "Retrieve requirements and edge cases from memory. Design pseudocode for: 1) Registration flow, 2) Login flow, 3) Token refresh flow, 4) Password reset flow. Include error handling for all edge cases. Store at 'sparc/spec/pseudocode.md'.", "spec-pseudocode")
```

### Pattern 2: Parallel Research and Documentation

```javascript
// Multiple analysts research different aspects simultaneously
[Message 1 - Parallel Research]:
  TodoWrite { todos: [
    {id: "1", content: "Functional requirements analysis", status: "in_progress", priority: "critical"},
    {id: "2", content: "Security requirements research", status: "in_progress", priority: "critical"},
    {id: "3", content: "Performance requirements definition", status: "in_progress", priority: "high"},
    {id: "4", content: "Compliance requirements research", status: "in_progress", priority: "high"},
    {id: "5", content: "Edge case identification", status: "in_progress", priority: "high"},
    {id: "6", content: "Consolidate into unified spec", status: "pending", priority: "high"},
    {id: "7", content: "Design pseudocode", status: "pending", priority: "high"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'Parallel specification research' && npx claude-flow@alpha swarm init --topology mesh --max-agents 6"

[Message 2 - Spawn Research Team]:
  Task("Functional Requirements Analyst", "Research functional requirements for e-commerce checkout flow. Document: product selection, cart management, address entry, payment processing, order confirmation. Store at 'sparc/spec/functional.md'.", "researcher")

  Task("Security Requirements Analyst", "Research security requirements: PCI-DSS compliance, data encryption, secure session management, fraud detection. Store at 'sparc/spec/security.md'.", "security-review")

  Task("Performance Requirements Analyst", "Define performance targets: checkout completion time < 3s, support 1000 concurrent checkouts, 99.9% uptime. Store at 'sparc/spec/performance.md'.", "researcher")

  Task("Compliance Requirements Analyst", "Research compliance: GDPR (data privacy), PCI-DSS (payment card data), ADA (accessibility), CCPA (California privacy). Store at 'sparc/spec/compliance.md'.", "researcher")

  Task("Edge Case Analyst", "Identify edge cases: payment gateway timeout, inventory depletion during checkout, address validation failure, concurrent orders, abandoned carts. Store at 'sparc/spec/edge-cases.md'.", "researcher")

[Message 3 - Consolidation]:
  Task("Specification Consolidator", "Retrieve all requirement documents from memory. Consolidate into unified specification. Resolve conflicts. Prioritize requirements. Store at 'sparc/spec/unified-spec.md'.", "spec-pseudocode")

[Message 4 - Pseudocode Design]:
  Task("Pseudocode Designer", "Retrieve unified spec. Design pseudocode for entire checkout flow with all edge cases handled. Store at 'sparc/spec/pseudocode.md'.", "spec-pseudocode")
```

### Pattern 3: Iterative Refinement with Stakeholder Feedback

```javascript
// Iterative specification with feedback loops
[Message 1 - Initial Draft]:
  Task("Spec Drafter", "Create initial specification draft for mobile app. Document assumed requirements based on typical mobile app patterns. Mark assumptions clearly. Store at 'sparc/spec/draft-v1.md'.", "spec-pseudocode")

[Message 2 - Stakeholder Review]:
  // In real workflow, stakeholder provides feedback
  // Simulate with clarifying questions
  Task("Requirement Clarifier", "Generate clarifying questions based on draft: 1) Offline functionality needed?, 2) Push notifications?, 3) Supported platforms (iOS/Android)?, 4) Authentication method?, 5) Data sync strategy?. Store at 'sparc/spec/questions.md'.", "researcher")

[Message 3 - Refined Specification]:
  // After receiving answers (from user or context)
  Task("Spec Refiner", "Incorporate stakeholder feedback. Update specification with: 1) Confirmed requirements, 2) Removed assumptions, 3) Added clarifications. Store refined spec at 'sparc/spec/spec-v2.md'.", "spec-pseudocode")

[Message 4 - Validation]:
  Task("Spec Validator", "Validate specification is complete: All requirements documented, all edge cases identified, all constraints listed, acceptance criteria defined. Store validation report at 'sparc/spec/validation.md'.", "reviewer")
```

## Swarm Integration

### Mesh Topology for Comprehensive Research

```javascript
// Multiple specialized researchers collaborate
[Message - Mesh Research]:
  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 8"

  Task("User Research Specialist", "Research user needs and pain points. Analyze user stories. Define user personas. Share findings to memory 'sparc/spec/research/users'.", "researcher")

  Task("Technical Research Specialist", "Research technical feasibility. Evaluate technology options. Identify technical constraints. Share findings to memory 'sparc/spec/research/technical'.", "researcher")

  Task("Competitive Research Specialist", "Analyze competitor solutions. Identify industry best practices. Document differentiation opportunities. Share findings to memory 'sparc/spec/research/competitive'.", "researcher")

  Task("Regulatory Research Specialist", "Research regulatory requirements. Document compliance needs. Identify legal constraints. Share findings to memory 'sparc/spec/research/regulatory'.", "researcher")

  Task("Business Requirements Analyst", "Document business goals. Define success metrics. Identify business constraints. Subscribe to all research findings. Share business requirements to memory.", "researcher")

  Task("Integration Requirements Analyst", "Identify integration needs. Document API requirements. Define data exchange formats. Subscribe to technical research. Share integration specs to memory.", "researcher")

  Task("Edge Case Specialist", "Identify edge cases across all domains. Subscribe to all research streams. Document comprehensive edge case catalog. Share to memory 'sparc/spec/edge-cases'.", "researcher")

  Task("Specification Writer", "Subscribe to all research streams. Synthesize into cohesive specification document. Ensure no gaps or conflicts. Store unified spec at 'sparc/spec/specification.md'.", "spec-pseudocode")
```

## Specialized Examples

### Example 1: Authentication System Specification

```javascript
[Message 1 - Comprehensive Specification]:
  Write "docs/sparc/spec/authentication-specification.md":
  ```markdown
  # User Authentication System - Specification

  ## 1. Overview
  Design and implement a secure, scalable user authentication system supporting multiple authentication methods with comprehensive security measures.

  ## 2. Functional Requirements

  ### 2.1 User Registration (FR-001)
  - **Description**: Allow new users to create accounts
  - **Inputs**: Email, password, name, optional profile data
  - **Outputs**: User account created, confirmation email sent
  - **Validations**:
    - Email must be valid format and unique
    - Password minimum 8 characters, must include uppercase, lowercase, number, special character
    - Name 2-100 characters, letters and spaces only
  - **Success Criteria**: User can complete registration and receive confirmation email within 5 seconds

  ### 2.2 User Login (FR-002)
  - **Description**: Allow existing users to authenticate
  - **Inputs**: Email, password
  - **Outputs**: JWT access token (15 min expiry), refresh token (7 day expiry)
  - **Validations**: Credentials match stored records
  - **Success Criteria**: Successful login within 1 second, failed login responds with generic error (no user enumeration)

  ### 2.3 Token Refresh (FR-003)
  - **Description**: Allow users to refresh expired access tokens
  - **Inputs**: Refresh token
  - **Outputs**: New access token, new refresh token
  - **Validations**: Refresh token valid and not expired
  - **Success Criteria**: Token refresh completes within 500ms

  ### 2.4 Password Reset (FR-004)
  - **Description**: Allow users to reset forgotten passwords
  - **Inputs**: Email (initiate), reset token + new password (complete)
  - **Outputs**: Reset email sent, password updated
  - **Validations**:
    - Email exists in system (don't reveal if not)
    - Reset token valid and not expired (1 hour expiry)
    - New password meets requirements
  - **Success Criteria**: Reset process completable within 10 minutes, email arrives within 1 minute

  ### 2.5 Multi-Factor Authentication (FR-005)
  - **Description**: Optional MFA using TOTP (Time-based One-Time Password)
  - **Inputs**: TOTP code from authenticator app
  - **Outputs**: MFA verification success/failure
  - **Validations**: TOTP code valid within time window
  - **Success Criteria**: MFA can be enabled/disabled by user, verification completes within 500ms

  ## 3. Non-Functional Requirements

  ### 3.1 Security (NFR-001)
  - Passwords hashed using bcrypt (cost factor 10)
  - JWT tokens signed using RS256 algorithm
  - Rate limiting: 5 login attempts per 15 minutes per IP
  - Account lockout after 5 failed attempts (15 minute lockout)
  - All authentication endpoints over HTTPS only
  - Session tokens stored in httpOnly, secure cookies
  - CSRF protection enabled
  - No sensitive data in JWT payload

  ### 3.2 Performance (NFR-002)
  - Login response time p95 < 1 second
  - Support 1000 concurrent authentications
  - Token generation < 100ms
  - Password hashing < 500ms
  - Database query optimization for user lookups

  ### 3.3 Scalability (NFR-003)
  - Horizontal scaling supported (stateless authentication)
  - JWT tokens enable distributed authentication
  - Token blacklist using Redis for logout
  - Support 100,000+ registered users

  ### 3.4 Availability (NFR-004)
  - 99.9% uptime requirement
  - Graceful degradation if email service unavailable
  - Database connection pooling and retry logic
  - Health check endpoints for monitoring

  ### 3.5 Compliance (NFR-005)
  - GDPR compliant: user data deletion on request
  - Password policy compliant with NIST guidelines
  - Audit logging for all authentication events
  - Data encryption at rest and in transit

  ## 4. Edge Cases

  ### 4.1 Concurrent Login Attempts (EC-001)
  - **Scenario**: User attempts login from multiple devices simultaneously
  - **Expected Behavior**: All attempts processed independently, rate limiting applies across all attempts
  - **Implementation**: Use distributed rate limiter (Redis) keyed by email + IP

  ### 4.2 Token Expiry During Request (EC-002)
  - **Scenario**: Access token expires while user is mid-action
  - **Expected Behavior**: Request fails with 401, client automatically refreshes token and retries
  - **Implementation**: Return specific error code for token expiry, client implements automatic retry logic

  ### 4.3 Password Reset During Active Session (EC-003)
  - **Scenario**: User resets password while logged in on other device
  - **Expected Behavior**: All existing sessions invalidated, user must re-login
  - **Implementation**: Track token generation timestamp, invalidate tokens issued before password change

  ### 4.4 Account Lockout While Password Reset Pending (EC-004)
  - **Scenario**: Account locked due to failed attempts, then user initiates password reset
  - **Expected Behavior**: Password reset succeeds, account unlocked after successful reset
  - **Implementation**: Password reset process clears failed attempt counter

  ### 4.5 Email Delivery Failure (EC-005)
  - **Scenario**: Email service unavailable during registration or password reset
  - **Expected Behavior**: Request queued for retry, user notified of delay
  - **Implementation**: Email queue with exponential backoff retry (3 attempts)

  ### 4.6 Database Connection Lost (EC-006)
  - **Scenario**: Database unavailable during authentication
  - **Expected Behavior**: Graceful error response, no data corruption
  - **Implementation**: Connection pooling with health checks, circuit breaker pattern

  ### 4.7 Concurrent Registration Same Email (EC-007)
  - **Scenario**: Two registration requests with same email arrive simultaneously
  - **Expected Behavior**: One succeeds, one fails with duplicate error
  - **Implementation**: Database unique constraint on email, transaction isolation level READ_COMMITTED

  ## 5. Technical Constraints

  ### 5.1 Technology Stack
  - Backend: Node.js 18+, Express 4.x
  - Database: PostgreSQL 14+
  - Cache: Redis 7+ for rate limiting and token blacklist
  - Email: SendGrid or AWS SES
  - JWT library: jsonwebtoken

  ### 5.2 Infrastructure Constraints
  - Deploy on AWS (ECS Fargate)
  - Load balancer required for scaling
  - RDS PostgreSQL for database
  - ElastiCache Redis for caching
  - CloudWatch for monitoring

  ### 5.3 Integration Constraints
  - Must integrate with existing user profile service
  - Must provide OAuth 2.0 compatible endpoints for future SSO
  - Must emit authentication events to message queue (SQS)

  ## 6. Business Constraints

  ### 6.1 Timeline
  - Specification complete: Week 1
  - Implementation complete: Week 4
  - Testing complete: Week 5
  - Production deployment: Week 6

  ### 6.2 Budget
  - Infrastructure costs < $500/month
  - Development: allocated team capacity
  - Third-party services (email): < $100/month

  ### 6.3 Risk Management
  - Security audit required before production
  - Load testing required (1000 concurrent users)
  - Backup authentication method if primary fails

  ## 7. Acceptance Criteria

  ### 7.1 Functional Acceptance
  - [ ] Users can register with email and password
  - [ ] Users can login with valid credentials
  - [ ] Users receive JWT tokens upon successful login
  - [ ] Users can refresh expired tokens
  - [ ] Users can reset forgotten passwords via email
  - [ ] Users can enable/disable MFA
  - [ ] Failed login attempts trigger account lockout after 5 attempts
  - [ ] All authentication events logged

  ### 7.2 Non-Functional Acceptance
  - [ ] Login p95 response time < 1 second
  - [ ] System supports 1000 concurrent authentications
  - [ ] Passwords hashed with bcrypt
  - [ ] JWT tokens signed with RS256
  - [ ] Rate limiting active on all endpoints
  - [ ] All endpoints accessible only via HTTPS
  - [ ] 99.9% uptime achieved in testing

  ### 7.3 Security Acceptance
  - [ ] Security audit passed with no critical/high issues
  - [ ] Penetration testing completed
  - [ ] OWASP Top 10 vulnerabilities addressed
  - [ ] No sensitive data in logs
  - [ ] GDPR compliance verified

  ## 8. Out of Scope (v1.0)
  - Social login (Google, Facebook, etc.) - planned for v2.0
  - Biometric authentication - planned for v2.0
  - Single Sign-On (SSO) - planned for v2.0
  - Magic link authentication - under consideration
  - SMS-based MFA - under consideration

  ## 9. Dependencies
  - User profile service API must be available
  - Email service (SendGrid) account configured
  - AWS infrastructure provisioned
  - Redis cluster available

  ## 10. Risks and Mitigations

  ### Risk 1: Email Delivery Issues
  - **Impact**: Users cannot complete registration or password reset
  - **Probability**: Medium
  - **Mitigation**: Implement email queue with retry logic, provide backup contact method

  ### Risk 2: Performance Under Load
  - **Impact**: Slow authentication affects user experience
  - **Probability**: Low (with proper architecture)
  - **Mitigation**: Load testing, horizontal scaling, caching strategy

  ### Risk 3: Security Vulnerabilities
  - **Impact**: User data breach, system compromise
  - **Probability**: Low (with best practices)
  - **Mitigation**: Security audit, penetration testing, code review

  ## 11. Success Metrics
  - Registration completion rate > 90%
  - Login success rate > 95% (excluding intentional failures)
  - Average login time < 500ms
  - Zero security incidents in first 3 months
  - User satisfaction score > 4.5/5 for authentication experience
  ```

[Message 2 - Pseudocode Design]:
  Write "docs/sparc/spec/authentication-pseudocode.md":
  ```markdown
  # User Authentication System - Pseudocode

  ## 1. User Registration Flow

  ```
  FUNCTION registerUser(email, password, name)
    BEGIN TRANSACTION

    // Validate inputs
    IF NOT isValidEmail(email) THEN
      THROW ValidationError("Invalid email format")
    END IF

    IF NOT meetsPasswordRequirements(password) THEN
      THROW ValidationError("Password does not meet security requirements")
    END IF

    IF NOT isValidName(name) THEN
      THROW ValidationError("Invalid name format")
    END IF

    // Check for existing user
    existingUser = database.query("SELECT id FROM users WHERE email = ?", email)
    IF existingUser EXISTS THEN
      THROW ConflictError("Email already registered")
    END IF

    // Hash password
    hashedPassword = bcrypt.hash(password, cost=10)

    // Create user record
    userId = database.insert("users", {
      email: email,
      password: hashedPassword,
      name: name,
      email_verified: false,
      created_at: NOW(),
      updated_at: NOW()
    })

    // Generate email verification token
    verificationToken = jwt.sign({
      userId: userId,
      purpose: "email_verification"
    }, secret, expiry=24hours)

    // Queue verification email
    emailQueue.enqueue({
      to: email,
      template: "email_verification",
      data: {
        name: name,
        verificationLink: "https://app.com/verify?token=" + verificationToken
      }
    })

    COMMIT TRANSACTION

    // Emit event for analytics
    eventBus.publish("user.registered", {
      userId: userId,
      email: email,
      timestamp: NOW()
    })

    RETURN {
      id: userId,
      email: email,
      name: name,
      message: "Registration successful. Please check your email to verify your account."
    }

  EXCEPTION
    ROLLBACK TRANSACTION
    LOG error with context
    RETHROW
  END FUNCTION
  ```

  ## 2. User Login Flow

  ```
  FUNCTION loginUser(email, password, ipAddress)
    // Check rate limiting
    rateLimitKey = "login:" + email + ":" + ipAddress
    attemptCount = redis.get(rateLimitKey) OR 0

    IF attemptCount >= 5 THEN
      lockoutRemaining = redis.ttl(rateLimitKey)
      THROW RateLimitError("Too many login attempts. Try again in " + lockoutRemaining + " seconds")
    END IF

    // Check account lockout
    lockoutKey = "lockout:" + email
    IF redis.exists(lockoutKey) THEN
      lockoutRemaining = redis.ttl(lockoutKey)
      THROW AccountLockedError("Account temporarily locked. Try again in " + lockoutRemaining + " seconds")
    END IF

    // Find user
    user = database.query("SELECT id, email, password, mfa_enabled, mfa_secret FROM users WHERE email = ?", email)

    IF user NOT EXISTS THEN
      // Don't reveal user doesn't exist
      // Simulate work to prevent timing attacks
      bcrypt.hash("dummy_password", cost=10)

      // Increment rate limit counter
      redis.incr(rateLimitKey)
      redis.expire(rateLimitKey, 900) // 15 minutes

      THROW UnauthorizedError("Invalid credentials")
    END IF

    // Verify password
    isValidPassword = bcrypt.compare(password, user.password)

    IF NOT isValidPassword THEN
      // Increment failed attempt counters
      redis.incr(rateLimitKey)
      redis.expire(rateLimitKey, 900) // 15 minutes

      failedAttemptsKey = "failed_attempts:" + email
      failedAttempts = redis.incr(failedAttemptsKey)
      redis.expire(failedAttemptsKey, 900)

      // Lock account after 5 failed attempts
      IF failedAttempts >= 5 THEN
        redis.setex(lockoutKey, 900, "locked") // 15 minute lockout

        // Send security alert email
        emailQueue.enqueue({
          to: user.email,
          template: "account_lockout",
          data: {
            name: user.name,
            ipAddress: ipAddress,
            timestamp: NOW()
          }
        })
      END IF

      LOG "Failed login attempt" with context
      THROW UnauthorizedError("Invalid credentials")
    END IF

    // Clear failed attempt counters on successful login
    redis.del("failed_attempts:" + email)
    redis.del(lockoutKey)

    // Check if MFA enabled
    IF user.mfa_enabled THEN
      // Generate temporary MFA session token
      mfaToken = generateSecureToken()
      redis.setex("mfa_pending:" + mfaToken, 300, user.id) // 5 minute expiry

      RETURN {
        mfaRequired: true,
        mfaToken: mfaToken,
        message: "Please provide MFA code"
      }
    END IF

    // Generate tokens
    tokens = generateAuthTokens(user)

    // Store refresh token
    redis.setex("refresh_token:" + tokens.refreshToken, 604800, user.id) // 7 days

    // Update last login
    database.update("users", user.id, {
      last_login_at: NOW(),
      last_login_ip: ipAddress
    })

    // Emit event
    eventBus.publish("user.logged_in", {
      userId: user.id,
      email: user.email,
      ipAddress: ipAddress,
      timestamp: NOW()
    })

    RETURN {
      user: {
        id: user.id,
        email: user.email,
        name: user.name
      },
      accessToken: tokens.accessToken,
      refreshToken: tokens.refreshToken
    }
  END FUNCTION
  ```

  ## 3. MFA Verification Flow

  ```
  FUNCTION verifyMFA(mfaToken, totpCode)
    // Retrieve pending MFA session
    userId = redis.get("mfa_pending:" + mfaToken)

    IF userId NOT EXISTS THEN
      THROW UnauthorizedError("Invalid or expired MFA token")
    END IF

    // Get user MFA secret
    user = database.query("SELECT id, email, name, mfa_secret FROM users WHERE id = ?", userId)

    IF user NOT EXISTS OR user.mfa_secret IS NULL THEN
      THROW UnauthorizedError("MFA not configured")
    END IF

    // Verify TOTP code
    isValidCode = totp.verify(totpCode, user.mfa_secret, window=1)

    IF NOT isValidCode THEN
      LOG "Failed MFA attempt" with context
      THROW UnauthorizedError("Invalid MFA code")
    END IF

    // Delete MFA session
    redis.del("mfa_pending:" + mfaToken)

    // Generate tokens
    tokens = generateAuthTokens(user)

    // Store refresh token
    redis.setex("refresh_token:" + tokens.refreshToken, 604800, user.id) // 7 days

    // Emit event
    eventBus.publish("user.mfa_verified", {
      userId: user.id,
      timestamp: NOW()
    })

    RETURN {
      user: {
        id: user.id,
        email: user.email,
        name: user.name
      },
      accessToken: tokens.accessToken,
      refreshToken: tokens.refreshToken
    }
  END FUNCTION
  ```

  ## 4. Token Refresh Flow

  ```
  FUNCTION refreshAccessToken(refreshToken)
    // Verify refresh token signature
    TRY
      payload = jwt.verify(refreshToken, refreshTokenSecret)
    CATCH JWTError
      THROW UnauthorizedError("Invalid refresh token")
    END TRY

    // Check if token is blacklisted (user logged out)
    isBlacklisted = redis.exists("blacklist:" + refreshToken)
    IF isBlacklisted THEN
      THROW UnauthorizedError("Token has been revoked")
    END IF

    // Check if token exists in store
    storedUserId = redis.get("refresh_token:" + refreshToken)
    IF storedUserId NOT EXISTS OR storedUserId != payload.userId THEN
      THROW UnauthorizedError("Invalid refresh token")
    END IF

    // Get user
    user = database.query("SELECT id, email, name FROM users WHERE id = ?", payload.userId)
    IF user NOT EXISTS THEN
      THROW UnauthorizedError("User not found")
    END IF

    // Generate new tokens
    newTokens = generateAuthTokens(user)

    // Remove old refresh token
    redis.del("refresh_token:" + refreshToken)

    // Store new refresh token
    redis.setex("refresh_token:" + newTokens.refreshToken, 604800, user.id)

    // Emit event
    eventBus.publish("token.refreshed", {
      userId: user.id,
      timestamp: NOW()
    })

    RETURN {
      accessToken: newTokens.accessToken,
      refreshToken: newTokens.refreshToken
    }
  END FUNCTION
  ```

  ## 5. Password Reset Flow

  ```
  FUNCTION initiatePasswordReset(email)
    // Don't reveal if user exists
    user = database.query("SELECT id, email, name FROM users WHERE email = ?", email)

    IF user EXISTS THEN
      // Generate reset token
      resetToken = jwt.sign({
        userId: user.id,
        purpose: "password_reset"
      }, resetTokenSecret, expiry=1hour)

      // Store reset token
      database.update("users", user.id, {
        reset_token: resetToken,
        reset_token_expiry: NOW() + 1hour
      })

      // Send reset email
      emailQueue.enqueue({
        to: user.email,
        template: "password_reset",
        data: {
          name: user.name,
          resetLink: "https://app.com/reset-password?token=" + resetToken
        }
      })

      // Emit event
      eventBus.publish("password_reset.initiated", {
        userId: user.id,
        timestamp: NOW()
      })
    ELSE
      // Simulate work to prevent user enumeration
      SLEEP(random(100, 300) milliseconds)
    END IF

    // Always return success (don't reveal if user exists)
    RETURN {
      message: "If an account with that email exists, a password reset link has been sent."
    }
  END FUNCTION

  FUNCTION completePasswordReset(resetToken, newPassword)
    // Verify token
    TRY
      payload = jwt.verify(resetToken, resetTokenSecret)
    CATCH JWTError
      THROW ValidationError("Invalid or expired reset token")
    END TRY

    // Get user
    user = database.query("SELECT id, reset_token, reset_token_expiry FROM users WHERE id = ?", payload.userId)

    IF user NOT EXISTS OR user.reset_token != resetToken THEN
      THROW ValidationError("Invalid or expired reset token")
    END IF

    IF user.reset_token_expiry < NOW() THEN
      THROW ValidationError("Reset token has expired")
    END IF

    // Validate new password
    IF NOT meetsPasswordRequirements(newPassword) THEN
      THROW ValidationError("Password does not meet security requirements")
    END IF

    // Hash new password
    hashedPassword = bcrypt.hash(newPassword, cost=10)

    // Update password and clear reset token
    database.update("users", user.id, {
      password: hashedPassword,
      reset_token: NULL,
      reset_token_expiry: NULL,
      password_changed_at: NOW(),
      updated_at: NOW()
    })

    // Invalidate all existing sessions
    // (tokens issued before password change are invalid)

    // Clear failed attempt counters
    redis.del("failed_attempts:" + user.email)
    redis.del("lockout:" + user.email)

    // Send confirmation email
    emailQueue.enqueue({
      to: user.email,
      template: "password_changed",
      data: {
        name: user.name,
        timestamp: NOW()
      }
    })

    // Emit event
    eventBus.publish("password_reset.completed", {
      userId: user.id,
      timestamp: NOW()
    })

    RETURN {
      message: "Password successfully reset. Please log in with your new password."
    }
  END FUNCTION
  ```

  ## 6. Helper Functions

  ```
  FUNCTION generateAuthTokens(user)
    tokenIssuedAt = NOW()

    accessToken = jwt.sign({
      userId: user.id,
      email: user.email,
      type: "access",
      iat: tokenIssuedAt
    }, accessTokenSecret, expiry=15minutes)

    refreshToken = jwt.sign({
      userId: user.id,
      type: "refresh",
      iat: tokenIssuedAt
    }, refreshTokenSecret, expiry=7days)

    RETURN {
      accessToken: accessToken,
      refreshToken: refreshToken
    }
  END FUNCTION

  FUNCTION isValidEmail(email)
    RETURN email MATCHES regex: /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  END FUNCTION

  FUNCTION meetsPasswordRequirements(password)
    hasMinLength = password.length >= 8
    hasUppercase = password MATCHES regex: /[A-Z]/
    hasLowercase = password MATCHES regex: /[a-z]/
    hasNumber = password MATCHES regex: /\d/
    hasSpecialChar = password MATCHES regex: /[@$!%*?&]/

    RETURN hasMinLength AND hasUppercase AND hasLowercase AND hasNumber AND hasSpecialChar
  END FUNCTION

  FUNCTION isValidName(name)
    IF name.length < 2 OR name.length > 100 THEN
      RETURN false
    END IF

    RETURN name MATCHES regex: /^[a-zA-Z\s]+$/
  END FUNCTION
  ```

  ## 7. Error Handling Strategy

  All functions follow consistent error handling:
  1. Validate inputs first
  2. Check authorization/authentication
  3. Perform business logic with transactions where needed
  4. Log errors with context (no sensitive data)
  5. Return user-friendly error messages (no system details)
  6. Emit error events for monitoring

  All database operations wrapped in transactions where multiple operations occur.
  All external service calls (email, events) are non-blocking and use queues.
  ```
```

### Example 2: E-Commerce Checkout Specification (Condensed)

```javascript
[Message - E-Commerce Checkout Spec]:
  Write "docs/sparc/spec/checkout-specification.md":
  ```markdown
  # E-Commerce Checkout System - Specification

  ## 1. Functional Requirements

  ### FR-001: Add to Cart
  - User can add products to cart
  - Cart persists across sessions (logged in users) or in session storage (guests)
  - Validate product availability and pricing on add
  - Handle concurrent inventory updates

  ### FR-002: Update Cart
  - User can update quantities
  - User can remove items
  - Real-time price updates
  - Automatically remove out-of-stock items

  ### FR-003: Apply Discounts
  - Support coupon codes
  - Support automatic promotions
  - Handle stacking rules (which discounts can combine)
  - Validate discount eligibility

  ### FR-004: Shipping Calculation
  - Calculate shipping based on address and cart weight
  - Support multiple shipping methods (standard, express, overnight)
  - Real-time carrier rate quotes
  - Handle international shipping

  ### FR-005: Payment Processing
  - Support credit cards (Stripe)
  - Support PayPal
  - Support Apple Pay / Google Pay
  - PCI-DSS compliant (no card storage)
  - 3D Secure authentication for cards

  ### FR-006: Order Confirmation
  - Generate unique order number
  - Send confirmation email
  - Provide order tracking information
  - Update inventory
  - Trigger fulfillment process

  ## 2. Edge Cases

  ### EC-001: Inventory Depletion During Checkout
  - **Scenario**: Product goes out of stock while user is checking out
  - **Solution**: Reserve inventory on checkout start, release if abandoned after 10 minutes

  ### EC-002: Payment Gateway Timeout
  - **Scenario**: Payment gateway doesn't respond within 30 seconds
  - **Solution**: Mark payment as pending, poll status asynchronously, notify user

  ### EC-003: Concurrent Coupon Usage
  - **Scenario**: Single-use coupon used by multiple users simultaneously
  - **Solution**: Atomic coupon redemption check with database lock

  ### EC-004: Address Validation Failure
  - **Scenario**: Shipping carrier cannot validate address
  - **Solution**: Allow manual override, warn about potential delivery issues

  ### EC-005: Abandoned Cart Recovery
  - **Scenario**: User adds items but doesn't complete checkout
  - **Solution**: Send email reminder after 24 hours with cart recovery link

  ## 3. Pseudocode

  ```
  FUNCTION processCheckout(cartId, userId, shippingAddress, paymentMethod)
    BEGIN TRANSACTION

    // Load cart
    cart = getCart(cartId)
    IF cart.isEmpty() THEN
      THROW ValidationError("Cart is empty")
    END IF

    // Validate inventory
    FOR EACH item IN cart.items
      available = checkInventory(item.productId)
      IF available < item.quantity THEN
        THROW InsufficientInventoryError(item.productId)
      END IF
    END FOR

    // Reserve inventory
    FOR EACH item IN cart.items
      reserveInventory(item.productId, item.quantity, expiresIn=10minutes)
    END FOR

    // Calculate totals
    subtotal = calculateSubtotal(cart)
    discounts = applyDiscounts(cart, userId)
    shipping = calculateShipping(cart, shippingAddress)
    tax = calculateTax(cart, shippingAddress)
    total = subtotal - discounts + shipping + tax

    // Process payment
    TRY
      paymentResult = paymentGateway.charge(paymentMethod, total, timeout=30seconds)
    CATCH TimeoutError
      // Payment status unknown, mark as pending
      order = createPendingOrder(cart, shippingAddress, total)
      queuePaymentStatusCheck(order.id)
      RETURN {
        status: "pending",
        orderId: order.id,
        message: "Payment processing. You will receive confirmation shortly."
      }
    CATCH PaymentFailedError AS e
      // Release inventory reservations
      releaseInventoryReservations(cart)
      THROW PaymentError("Payment failed: " + e.message)
    END TRY

    // Create order
    order = database.insert("orders", {
      user_id: userId,
      status: "confirmed",
      subtotal: subtotal,
      discounts: discounts,
      shipping: shipping,
      tax: tax,
      total: total,
      shipping_address: shippingAddress,
      payment_method: paymentMethod.type,
      payment_id: paymentResult.id,
      created_at: NOW()
    })

    // Create order items
    FOR EACH item IN cart.items
      database.insert("order_items", {
        order_id: order.id,
        product_id: item.productId,
        quantity: item.quantity,
        price: item.price,
        name: item.name
      })
    END FOR

    // Deduct inventory
    FOR EACH item IN cart.items
      deductInventory(item.productId, item.quantity)
    END FOR

    // Redeem coupons
    IF cart.coupons NOT EMPTY THEN
      FOR EACH coupon IN cart.coupons
        redeemCoupon(coupon.code, userId)
      END FOR
    END IF

    COMMIT TRANSACTION

    // Clear cart
    clearCart(cartId)

    // Send confirmation email
    emailQueue.enqueue({
      to: getUserEmail(userId),
      template: "order_confirmation",
      data: {
        orderId: order.id,
        items: cart.items,
        total: total,
        shippingAddress: shippingAddress
      }
    })

    // Trigger fulfillment
    fulfillmentQueue.enqueue({
      orderId: order.id,
      items: cart.items,
      shippingAddress: shippingAddress
    })

    // Emit event
    eventBus.publish("order.created", order)

    RETURN {
      status: "success",
      orderId: order.id,
      total: total
    }

  EXCEPTION
    ROLLBACK TRANSACTION
    releaseInventoryReservations(cart)
    LOG error with context
    RETHROW
  END FUNCTION
  ```
  ```
```

## Best Practices

### 1. Be Comprehensive

Don't make assumptions—document everything explicitly:

```markdown
## Assumptions (Document These)
- User email addresses are unique identifiers
- System operates in UTC timezone
- Currency is USD
- Payment gateway is Stripe

## NOT Assumptions (Research These)
- Authentication method (research requirement)
- Password policy (research compliance requirements)
- Session duration (research business requirement)
```

### 2. Use Structured Templates

Always use consistent structure for specifications:

```markdown
# [Feature Name] - Specification

## 1. Overview
## 2. Functional Requirements
## 3. Non-Functional Requirements
## 4. Edge Cases
## 5. Technical Constraints
## 6. Business Constraints
## 7. Acceptance Criteria
## 8. Out of Scope
## 9. Dependencies
## 10. Risks and Mitigations
## 11. Success Metrics
```

### 3. Quantify Everything

Use specific, measurable criteria:

```markdown
## GOOD (Specific)
- Response time p95 < 500ms
- Support 1000 concurrent users
- 99.9% uptime
- Password minimum 8 characters

## BAD (Vague)
- Fast response time
- Handle many users
- High availability
- Strong passwords
```

### 4. Document Edge Cases Exhaustively

Think through failure scenarios:

```markdown
## Edge Cases Template

### [Edge Case Name] (EC-XXX)
- **Scenario**: [Describe the scenario]
- **Probability**: [Low/Medium/High]
- **Impact**: [Low/Medium/High/Critical]
- **Expected Behavior**: [What should happen]
- **Implementation**: [How to handle it]
- **Testing**: [How to test this scenario]
```

## Troubleshooting Guide

### Issue 1: Incomplete Requirements

**Symptom**: Specification has gaps or ambiguities

**Solution**:
```javascript
[Fix Message]:
  Task("Requirements Validator", "Review specification. Identify gaps: missing edge cases, vague acceptance criteria, undocumented constraints. Generate clarifying questions. Store at 'sparc/spec/gaps-analysis.md'.", "reviewer")
```

### Issue 2: Conflicting Requirements

**Symptom**: Requirements contradict each other

**Solution**:
```javascript
[Resolution Message]:
  Task("Conflict Resolver", "Identify conflicting requirements. Document conflicts. Propose resolutions with trade-offs. Escalate to stakeholders if needed. Store resolution at 'sparc/spec/conflicts-resolved.md'.", "researcher")
```

### Issue 3: Pseudocode Too Abstract

**Symptom**: Pseudocode doesn't provide enough detail for implementation

**Solution**:
```javascript
[Detailed Pseudocode]:
  Task("Pseudocode Detailer", "Enhance pseudocode with: 1) Specific error handling, 2) Database query details, 3) External service calls, 4) Validation logic, 5) Transaction boundaries. Store detailed pseudocode.", "spec-pseudocode")
```

## Tool Justification

### Why Detailed Specifications?

1. **Reduce Ambiguity**: Clear specs prevent misunderstandings
2. **Enable Estimation**: Detailed specs allow accurate time/effort estimation
3. **Facilitate Testing**: Specs define test cases
4. **Enable Automation**: Clear specs enable automated implementation

### Why Pseudocode?

1. **Language Agnostic**: Can be implemented in any language
2. **Focus on Logic**: Separates algorithm from syntax
3. **Easier Review**: Non-technical stakeholders can review
4. **Template for Implementation**: Direct translation to code

### Why Edge Case Documentation?

1. **Completeness**: Ensures all scenarios handled
2. **Quality**: Prevents production bugs
3. **Testing**: Defines test scenarios
4. **Risk Management**: Identifies potential issues early

## Summary

The **Specification & Pseudocode Writer** establishes the foundation for successful development by:

- **Comprehensive Requirements**: Capture all functional and non-functional requirements
- **Edge Case Identification**: Document all failure scenarios and handling strategies
- **Clear Pseudocode**: Translate requirements into implementable algorithms
- **Measurable Criteria**: Define specific, testable acceptance criteria
- **Risk Management**: Identify and document risks and mitigations
- **Stakeholder Communication**: Bridge technical and non-technical understanding

Use this agent to ensure every project starts with a solid, well-documented foundation that guides all subsequent development phases.