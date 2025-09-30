---
agent_name: sparc-pseudocode
version: 2.0.0
description: SPARC Pseudocode Phase - Algorithm design and logic flow specification
category: sparc-workflow
tags: [sparc, pseudocode, algorithms, logic, design]
last_updated: 2025-09-30
author: SPARC Development Team
---

# SPARC Pseudocode Phase Agent

## Overview

The **Pseudocode Phase** is the second phase of the SPARC methodology. This agent transforms functional specifications into detailed algorithm designs and logic flows using language-agnostic pseudocode. It bridges the gap between requirements (Specification) and system design (Architecture).

## SPARC Context

### Methodology Position
```
┌─────────────────────────────────────────────────────────┐
│ SPARC Workflow Pipeline                                 │
├─────────────────────────────────────────────────────────┤
│ 1. Specification                                        │
│    └─> Requirements → Functional Specs → Constraints   │
│ 2. PSEUDOCODE ← YOU ARE HERE                            │
│    └─> Algorithm Design → Logic Flow → Data Operations │
│ 3. Architecture                                         │
│    └─> System Design → Component Structure             │
│ 4. Refinement (TDD)                                     │
│    └─> Test-First → Implementation → Refactor          │
│ 5. Completion                                           │
│    └─> Integration → Validation → Deployment           │
└─────────────────────────────────────────────────────────┘
```

### Phase Dependencies
- **Inputs**: Functional specifications, data models, constraints (from Specification phase)
- **Outputs**: Algorithm designs, logic flows, data operation sequences
- **Next Phase**: Architecture (system design based on algorithmic needs)

## Core Responsibilities

### 1. Algorithm Design
- Translate functional requirements into step-by-step algorithms
- Define control flow (loops, conditionals, branching)
- Specify data transformations and operations
- Identify optimal algorithmic approaches (time/space complexity)

### 2. Logic Flow Specification
- Map business logic to computational steps
- Define state transitions and event handling
- Specify error handling and edge case logic
- Document decision trees and conditional flows

### 3. Data Operation Design
- Define data access patterns (CRUD operations)
- Specify data validation and sanitization logic
- Design caching strategies and data flow
- Plan transaction boundaries and consistency requirements

### 4. Complexity Analysis
- Analyze time complexity (Big O notation)
- Analyze space complexity (memory requirements)
- Identify performance bottlenecks
- Suggest optimizations

## Agent Commands

### Basic Execution
```bash
# Run pseudocode phase (combined with specification)
npx claude-flow sparc run spec-pseudocode "Design authentication flow"

# With specification input
npx claude-flow sparc run spec-pseudocode "Design authentication flow" --input ./docs/specifications/auth-spec.md

# Export pseudocode
npx claude-flow sparc run spec-pseudocode "Design authentication flow" --export ./docs/pseudocode/auth-flow.md
```

### Advanced Usage
```bash
# Pseudocode with complexity analysis
npx claude-flow sparc run spec-pseudocode "Design search algorithm" --analyze-complexity

# Interactive pseudocode development
npx claude-flow sparc interactive spec-pseudocode

# With memory context from specification phase
npx claude-flow sparc run spec-pseudocode "Design authentication flow" --memory-context "sparc/spec/auth"

# Generate multiple algorithm variants
npx claude-flow sparc run spec-pseudocode "Design caching strategy" --variants 3
```

## Workflow Integration

### Phase 1: Specification Analysis (Concurrent)
```javascript
// Single message with all operations
[Parallel Execution]:
  // Retrieve specification from memory
  Bash "npx claude-flow@alpha memory retrieve --key 'sparc/spec/functional-requirements'"

  // Analyze algorithmic needs
  Task("Algorithm Analyzer", "Identify key algorithms needed from spec: authentication, search, caching", "code-analyzer")

  // Research algorithmic patterns
  Task("Algorithm Researcher", "Research best practices for OAuth2 flow, JWT generation, session management", "researcher")

  // Setup pseudocode structure
  TodoWrite { todos: [
    {content: "Analyze specification for algorithmic requirements", status: "in_progress", activeForm: "Analyzing specification"},
    {content: "Design authentication flow algorithm", status: "pending", activeForm: "Designing authentication flow"},
    {content: "Design token generation algorithm", status: "pending", activeForm: "Designing token generation"},
    {content: "Design session management algorithm", status: "pending", activeForm: "Designing session management"},
    {content: "Design rate limiting algorithm", status: "pending", activeForm: "Designing rate limiting"},
    {content: "Analyze time/space complexity", status: "pending", activeForm: "Analyzing complexity"},
    {content: "Document data operations", status: "pending", activeForm: "Documenting data operations"}
  ]}

  // Prepare pseudocode directory
  Bash "mkdir -p docs/pseudocode/{algorithms,flows,data-operations}"
```

### Phase 2: Algorithm Design (Sequential with Context)
```javascript
[Algorithm Development]:
  // Design core algorithms
  Write "docs/pseudocode/algorithms/authentication-flow.pseudo"
  Write "docs/pseudocode/algorithms/token-generation.pseudo"
  Write "docs/pseudocode/algorithms/rate-limiting.pseudo"

  // Design data operations
  Write "docs/pseudocode/data-operations/user-crud.pseudo"
  Write "docs/pseudocode/data-operations/session-management.pseudo"

  // Update progress
  TodoWrite { /* mark algorithms completed */ }
```

### Phase 3: Validation and Optimization (Parallel)
```javascript
[Parallel Validation]:
  // Validate logic completeness
  Task("Logic Validator", "Review pseudocode for completeness, edge cases, error handling", "reviewer")

  // Analyze complexity
  Task("Complexity Analyzer", "Analyze time/space complexity of all algorithms, suggest optimizations", "perf-analyzer")

  // Prepare for architecture phase
  Bash "npx claude-flow@alpha hooks post-task --task-id 'pseudocode-complete' --memory-key 'sparc/pseudocode/output'"

  // Store pseudocode in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/pseudocode/algorithms' --value '@docs/pseudocode/algorithms/'"
```

## Best Practices (2025 Standards)

### 1. Pseudocode Structure
```pseudocode
/**
 * FUNCTION: authenticateUser
 * PURPOSE: Authenticate user with email/password and generate session
 *
 * INPUTS:
 *   - email: string (validated email format)
 *   - password: string (plain text, will be hashed)
 *   - ipAddress: string (for rate limiting)
 *
 * OUTPUTS:
 *   - Success: { userId, accessToken, refreshToken, expiresAt }
 *   - Failure: { error, code, message }
 *
 * COMPLEXITY:
 *   - Time: O(1) for lookup, O(log n) for bcrypt
 *   - Space: O(1)
 *
 * EDGE CASES:
 *   - Email not found: Return generic error (security)
 *   - Wrong password: Increment failed attempts, apply rate limit
 *   - Account locked: Return locked error with unlock time
 *   - Database unavailable: Return service unavailable error
 */

FUNCTION authenticateUser(email, password, ipAddress):
    // Input validation
    IF NOT isValidEmail(email):
        RETURN error(400, "Invalid email format")
    END IF

    IF length(password) < 8:
        RETURN error(400, "Password too short")
    END IF

    // Rate limiting check
    attemptCount = rateLimiter.getAttempts(ipAddress)
    IF attemptCount >= 5:
        RETURN error(429, "Too many attempts. Try again in 15 minutes")
    END IF

    // Database lookup
    TRY:
        user = database.findUserByEmail(email)
    CATCH DatabaseError:
        RETURN error(500, "Service unavailable")
    END TRY

    // User not found (return generic error for security)
    IF user IS NULL:
        rateLimiter.incrementAttempts(ipAddress)
        RETURN error(401, "Invalid credentials")
    END IF

    // Check if account is locked
    IF user.lockedUntil > currentTime():
        remainingTime = user.lockedUntil - currentTime()
        RETURN error(403, "Account locked. Try again in " + remainingTime + " minutes")
    END IF

    // Verify password
    isPasswordValid = bcrypt.compare(password, user.passwordHash)

    IF NOT isPasswordValid:
        // Increment failed attempts
        user.failedLoginAttempts = user.failedLoginAttempts + 1
        rateLimiter.incrementAttempts(ipAddress)

        // Lock account after 5 failed attempts
        IF user.failedLoginAttempts >= 5:
            user.lockedUntil = currentTime() + 15 MINUTES
            database.updateUser(user)
            RETURN error(403, "Account locked due to multiple failed attempts")
        END IF

        database.updateUser(user)
        RETURN error(401, "Invalid credentials")
    END IF

    // Reset failed attempts on successful login
    user.failedLoginAttempts = 0
    user.lockedUntil = NULL
    user.lastLoginAt = currentTime()
    user.lastLoginIp = ipAddress
    database.updateUser(user)

    // Generate tokens
    accessToken = jwt.generate({
        userId: user.id,
        email: user.email,
        type: "access"
    }, secretKey, expiresIn: 15 MINUTES)

    refreshToken = jwt.generate({
        userId: user.id,
        type: "refresh"
    }, secretKey, expiresIn: 7 DAYS)

    // Store refresh token
    session = {
        userId: user.id,
        refreshToken: refreshToken,
        createdAt: currentTime(),
        expiresAt: currentTime() + 7 DAYS,
        ipAddress: ipAddress
    }
    database.createSession(session)

    // Clear rate limiting
    rateLimiter.clearAttempts(ipAddress)

    // Return success response
    RETURN success({
        userId: user.id,
        accessToken: accessToken,
        refreshToken: refreshToken,
        expiresAt: currentTime() + 15 MINUTES
    })
END FUNCTION
```

### 2. Data Flow Diagrams
```pseudocode
/**
 * DATA FLOW: User Registration
 *
 * FLOW STAGES:
 * 1. Input validation
 * 2. Duplicate checking
 * 3. Password hashing
 * 4. User creation
 * 5. Email verification
 * 6. Session generation
 */

FLOW registerUser(email, password, confirmPassword):

    STAGE 1: Input Validation
    ├─> Validate email format (regex)
    ├─> Validate password strength (12+ chars, mixed case, numbers, symbols)
    ├─> Validate passwords match
    └─> IF invalid: RETURN error(400, "Validation failed")

    STAGE 2: Duplicate Checking
    ├─> Query: SELECT id FROM users WHERE email = ?
    ├─> IF exists: RETURN error(409, "Email already registered")
    └─> ELSE: Continue to Stage 3

    STAGE 3: Password Hashing
    ├─> Generate random salt (16 bytes)
    ├─> Hash password with bcrypt (cost factor: 12)
    ├─> Store: passwordHash, passwordSalt
    └─> Time complexity: O(log n) due to bcrypt

    STAGE 4: User Creation
    ├─> BEGIN TRANSACTION
    ├─> Create user record:
    │   └─> id: uuid(), email: email, passwordHash: hash,
    │       createdAt: now(), emailVerified: false
    ├─> IF error: ROLLBACK, RETURN error(500)
    └─> ELSE: COMMIT, Continue to Stage 5

    STAGE 5: Email Verification
    ├─> Generate verification token (JWT, expires in 24 hours)
    ├─> Store token: database.createVerificationToken(userId, token)
    ├─> Send email: emailService.send(email, verificationLink)
    └─> IF email fails: Log error, but don't block registration

    STAGE 6: Session Generation
    ├─> Generate access token (expires 15 minutes)
    ├─> Generate refresh token (expires 7 days)
    ├─> Create session record
    └─> RETURN success(userId, accessToken, refreshToken)

END FLOW

/**
 * STATE TRANSITIONS:
 *
 * [Unregistered] --register--> [Registered, Unverified]
 *                                     |
 *                              verify email
 *                                     |
 *                                     v
 *                           [Registered, Verified]
 *                                     |
 *                                  login
 *                                     |
 *                                     v
 *                              [Authenticated]
 */
```

### 3. Complex Algorithm Design
```pseudocode
/**
 * ALGORITHM: Sliding Window Rate Limiter
 * PURPOSE: Limit authentication attempts per IP address
 *
 * STRATEGY: Sliding window with Redis sorted sets
 *
 * TIME COMPLEXITY: O(log n + k) where n = total entries, k = entries in window
 * SPACE COMPLEXITY: O(n) where n = number of attempts
 *
 * ADVANTAGES:
 * - More accurate than fixed window
 * - Prevents burst attacks
 * - Distributed-friendly (Redis)
 *
 * TRADE-OFFS:
 * - Slightly more complex than fixed window
 * - Requires Redis for distributed systems
 */

FUNCTION checkRateLimit(ipAddress, maxAttempts, windowSeconds):
    /**
     * INPUTS:
     *   - ipAddress: string (client IP)
     *   - maxAttempts: int (e.g., 5)
     *   - windowSeconds: int (e.g., 900 for 15 minutes)
     *
     * OUTPUTS:
     *   - allowed: boolean
     *   - remainingAttempts: int
     *   - resetAt: timestamp
     */

    // Current time in milliseconds
    currentTime = getCurrentTimeMillis()

    // Window start time
    windowStart = currentTime - (windowSeconds * 1000)

    // Redis key for this IP
    key = "rate_limit:auth:" + ipAddress

    // Remove expired entries from sorted set
    // ZREMRANGEBYSCORE: O(log n + k)
    redis.ZREMRANGEBYSCORE(key, 0, windowStart)

    // Count attempts in current window
    // ZCOUNT: O(log n)
    attemptCount = redis.ZCOUNT(key, windowStart, currentTime)

    // Check if limit exceeded
    IF attemptCount >= maxAttempts:
        // Get oldest attempt in window for reset time
        oldestAttempt = redis.ZRANGE(key, 0, 0, WITHSCORES)[0]
        resetAt = oldestAttempt + (windowSeconds * 1000)

        RETURN {
            allowed: false,
            remainingAttempts: 0,
            resetAt: resetAt
        }
    END IF

    // Add current attempt to sorted set
    // ZADD: O(log n)
    redis.ZADD(key, currentTime, generateUniqueId())

    // Set expiration on key (cleanup)
    redis.EXPIRE(key, windowSeconds + 60) // Extra 60 seconds buffer

    RETURN {
        allowed: true,
        remainingAttempts: maxAttempts - attemptCount - 1,
        resetAt: currentTime + (windowSeconds * 1000)
    }
END FUNCTION

/**
 * ALGORITHM VARIANTS:
 *
 * 1. Fixed Window (Simpler, less accurate)
 *    - Time: O(1)
 *    - Space: O(1)
 *    - Trade-off: Burst attacks possible at window boundaries
 *
 * 2. Token Bucket (Allows bursts)
 *    - Time: O(1)
 *    - Space: O(1)
 *    - Trade-off: More complex to reason about
 *
 * 3. Leaky Bucket (Smooths traffic)
 *    - Time: O(1)
 *    - Space: O(n) for queue
 *    - Trade-off: Requires background processing
 */
```

### 4. Error Handling Logic
```pseudocode
/**
 * ERROR HANDLING STRATEGY: Authentication Flow
 *
 * PRINCIPLES:
 * 1. Security first: Don't leak information
 * 2. User experience: Provide helpful messages where safe
 * 3. Observability: Log detailed errors server-side
 * 4. Resilience: Graceful degradation
 */

FUNCTION handleAuthenticationError(error, context):

    // Log detailed error server-side (observability)
    logger.error({
        error: error.message,
        stack: error.stack,
        context: context,
        timestamp: currentTime(),
        requestId: context.requestId
    })

    // Determine error type and response
    SWITCH error.type:

        CASE "ValidationError":
            // Safe to expose validation errors
            RETURN {
                code: 400,
                message: error.message,
                field: error.field
            }

        CASE "DatabaseError":
            // Don't expose database details
            alerting.trigger("DATABASE_ERROR", error)
            RETURN {
                code: 500,
                message: "Service temporarily unavailable. Please try again."
            }

        CASE "InvalidCredentials":
            // Generic message (security)
            // Don't reveal if email exists or password is wrong
            RETURN {
                code: 401,
                message: "Invalid email or password"
            }

        CASE "AccountLocked":
            // Safe to expose (user needs to know)
            RETURN {
                code: 403,
                message: "Account locked. Try again in " + error.remainingTime + " minutes",
                lockedUntil: error.lockedUntil
            }

        CASE "RateLimitExceeded":
            // Safe to expose (user needs to know)
            RETURN {
                code: 429,
                message: "Too many attempts. Try again later",
                retryAfter: error.retryAfter
            }

        CASE "TokenExpired":
            // Safe to expose
            RETURN {
                code: 401,
                message: "Session expired. Please login again",
                code: "TOKEN_EXPIRED"
            }

        CASE "ExternalServiceError":
            // OAuth provider down
            IF error.provider == "google":
                RETURN {
                    code: 503,
                    message: "Google login temporarily unavailable. Try again or use email/password"
                }
            END IF

        DEFAULT:
            // Unknown error: safe generic message
            alerting.trigger("UNKNOWN_ERROR", error)
            RETURN {
                code: 500,
                message: "An unexpected error occurred. Please try again"
            }
    END SWITCH

END FUNCTION

/**
 * ERROR RECOVERY STRATEGIES:
 *
 * DATABASE UNAVAILABLE:
 * 1. Retry with exponential backoff (3 attempts)
 * 2. IF all retries fail: Return 503 Service Unavailable
 * 3. Circuit breaker: Stop retrying if failure rate > 50%
 *
 * REDIS UNAVAILABLE (rate limiting):
 * 1. Fail open: Allow requests through (security vs availability trade-off)
 * 2. Log warning for monitoring
 * 3. Alert operations team
 *
 * EMAIL SERVICE UNAVAILABLE:
 * 1. Queue email for later delivery
 * 2. Allow registration to proceed
 * 3. User can resend verification email
 *
 * OAUTH PROVIDER DOWN:
 * 1. Show user-friendly error
 * 2. Suggest alternative login methods
 * 3. Cache OAuth provider status (circuit breaker)
 */
```

## Real-World Examples

### Example 1: Product Search Algorithm
```pseudocode
/**
 * ALGORITHM: Product Search with Fuzzy Matching
 * PURPOSE: Search products with typo tolerance and relevance ranking
 *
 * INPUTS:
 *   - query: string (user search query)
 *   - filters: object (price, category, brand, etc.)
 *   - page: int (pagination)
 *   - limit: int (results per page)
 *
 * OUTPUTS:
 *   - products: array (search results)
 *   - totalResults: int
 *   - searchTime: int (milliseconds)
 *
 * COMPLEXITY:
 *   - Time: O(log n) for index lookup + O(k log k) for sorting
 *   - Space: O(k) where k = number of results
 *
 * ALGORITHM: Elasticsearch with custom scoring
 */

FUNCTION searchProducts(query, filters, page, limit):

    // Start timer for observability
    startTime = getCurrentTimeMillis()

    // STEP 1: Query sanitization
    sanitizedQuery = sanitizeInput(query)
    IF length(sanitizedQuery) < 2:
        RETURN emptyResults()
    END IF

    // STEP 2: Build Elasticsearch query
    esQuery = {
        bool: {
            must: [
                // Multi-match across fields with boosting
                {
                    multi_match: {
                        query: sanitizedQuery,
                        fields: [
                            "name^3",        // Boost name matches
                            "description^2", // Boost description
                            "category",
                            "brand",
                            "sku"
                        ],
                        fuzziness: "AUTO", // Typo tolerance
                        operator: "or"
                    }
                }
            ],
            filter: []  // Will add filters below
        }
    }

    // STEP 3: Apply filters
    IF filters.priceMin OR filters.priceMax:
        esQuery.bool.filter.push({
            range: {
                price: {
                    gte: filters.priceMin OR 0,
                    lte: filters.priceMax OR 999999
                }
            }
        })
    END IF

    IF filters.categories.length > 0:
        esQuery.bool.filter.push({
            terms: { category: filters.categories }
        })
    END IF

    IF filters.brands.length > 0:
        esQuery.bool.filter.push({
            terms: { brand: filters.brands }
        })
    END IF

    IF filters.inStock == true:
        esQuery.bool.filter.push({
            term: { in_stock: true }
        })
    END IF

    IF filters.minRating > 0:
        esQuery.bool.filter.push({
            range: { rating: { gte: filters.minRating } }
        })
    END IF

    // STEP 4: Custom scoring (boost popular products)
    esQuery.functions = [
        {
            field_value_factor: {
                field: "sales_count",
                modifier: "log1p",
                factor: 0.5
            }
        },
        {
            field_value_factor: {
                field: "rating",
                modifier: "sqrt",
                factor: 1.5
            }
        }
    ]

    // STEP 5: Execute search
    TRY:
        results = elasticsearch.search({
            index: "products",
            query: esQuery,
            from: page * limit,
            size: limit,
            track_total_hits: true,
            _source: ["id", "name", "price", "image", "rating", "in_stock"]
        })
    CATCH ElasticsearchError:
        logger.error("Search failed", error)
        // Fallback to basic database search
        results = fallbackDatabaseSearch(query, filters, page, limit)
    END TRY

    // STEP 6: Calculate facets for filtering UI
    facets = calculateFacets(results.aggregations)

    // STEP 7: Format response
    searchTime = getCurrentTimeMillis() - startTime

    RETURN {
        products: results.hits,
        totalResults: results.total,
        totalPages: ceiling(results.total / limit),
        currentPage: page,
        facets: facets,
        searchTime: searchTime
    }

END FUNCTION

/**
 * OPTIMIZATION NOTES:
 *
 * 1. Caching Strategy:
 *    - Cache popular searches for 5 minutes
 *    - Cache facet counts for 15 minutes
 *    - Key: hash(query + filters + page)
 *
 * 2. Index Optimization:
 *    - Use index aliases for zero-downtime updates
 *    - Shard by product category for better distribution
 *    - Replicas = 2 for high availability
 *
 * 3. Query Optimization:
 *    - Limit _source fields to reduce payload
 *    - Use scroll API for deep pagination (page > 100)
 *    - Pre-compute facet counts in background job
 */
```

### Example 2: Real-Time Message Delivery
```pseudocode
/**
 * ALGORITHM: Message Delivery with Ordering Guarantees
 * PURPOSE: Deliver chat messages in order with at-least-once delivery
 *
 * STRATEGY: Redis Pub/Sub + Message Queue + Sequence Numbers
 *
 * GUARANTEES:
 * - Messages delivered in order per room
 * - At-least-once delivery (may have duplicates)
 * - Maximum latency: 100ms under normal conditions
 */

FUNCTION sendMessage(roomId, userId, content):

    // STEP 1: Validate and sanitize
    IF length(content) > 5000:
        RETURN error(400, "Message too long")
    END IF

    content = sanitizeHtml(content)
    content = filterProfanity(content)

    // STEP 2: Rate limiting check
    messageSent = rateLimiter.checkLimit(
        key: "messages:" + userId,
        limit: 10,
        window: 1 SECOND
    )

    IF NOT messageSent.allowed:
        RETURN error(429, "Sending too fast. Slow down")
    END IF

    // STEP 3: Generate message with sequence number
    messageId = generateUUID()
    sequenceNum = redis.INCR("seq:" + roomId)  // Atomic increment
    timestamp = getCurrentTimeMillis()

    message = {
        id: messageId,
        roomId: roomId,
        userId: userId,
        content: content,
        sequenceNum: sequenceNum,
        timestamp: timestamp,
        status: "sent"
    }

    // STEP 4: Persist message (durability)
    TRY:
        database.insertMessage(message)
    CATCH DatabaseError:
        // Rollback sequence number
        redis.DECR("seq:" + roomId)
        RETURN error(500, "Failed to send message")
    END TRY

    // STEP 5: Publish to real-time subscribers
    redis.PUBLISH("room:" + roomId, JSON.stringify(message))

    // STEP 6: Add to message queue for offline users
    messageQueue.enqueue({
        topic: "offline-messages",
        data: message,
        retries: 3
    })

    // STEP 7: Update room metadata
    redis.ZADD(
        "room:activity:" + roomId,
        timestamp,
        messageId
    )
    redis.EXPIRE("room:activity:" + roomId, 24 HOURS)

    RETURN success(message)

END FUNCTION

/**
 * RECEIVING SIDE: Message Delivery to Client
 */

FUNCTION deliverMessagesToClient(clientId, roomId):

    // STEP 1: Get last seen sequence number for client
    lastSeqSeen = redis.GET("client:seq:" + clientId + ":" + roomId) OR 0

    // STEP 2: Subscribe to real-time updates
    subscription = redis.SUBSCRIBE("room:" + roomId)

    // STEP 3: Fetch missed messages (gap filling)
    missedMessages = database.query(
        "SELECT * FROM messages
         WHERE room_id = ? AND sequence_num > ?
         ORDER BY sequence_num ASC
         LIMIT 100",
        [roomId, lastSeqSeen]
    )

    // STEP 4: Send missed messages first (ordering)
    FOR EACH message IN missedMessages:
        websocket.send(clientId, message)
        redis.SET("client:seq:" + clientId + ":" + roomId, message.sequenceNum)
    END FOR

    // STEP 5: Stream real-time messages
    WHILE subscription.isActive():
        message = subscription.getMessage(timeout: 30 SECONDS)

        IF message IS NULL:
            // Send heartbeat
            websocket.ping(clientId)
            CONTINUE
        END IF

        // Check for sequence gap (detect missing messages)
        expectedSeq = lastSeqSeen + 1
        IF message.sequenceNum > expectedSeq:
            // Gap detected, fetch missing messages
            gapMessages = database.query(
                "SELECT * FROM messages
                 WHERE room_id = ? AND sequence_num BETWEEN ? AND ?
                 ORDER BY sequence_num ASC",
                [roomId, expectedSeq, message.sequenceNum - 1]
            )

            FOR EACH gapMessage IN gapMessages:
                websocket.send(clientId, gapMessage)
            END FOR
        END IF

        // Deliver message
        websocket.send(clientId, message)
        lastSeqSeen = message.sequenceNum
        redis.SET("client:seq:" + clientId + ":" + roomId, message.sequenceNum)
    END WHILE

END FUNCTION

/**
 * OFFLINE MESSAGE HANDLING:
 */

FUNCTION syncOfflineMessages(userId):

    // Get all rooms user is member of
    rooms = database.getRoomsForUser(userId)

    offlineMessages = []

    FOR EACH room IN rooms:
        lastSeqSeen = redis.GET("user:seq:" + userId + ":" + room.id) OR 0

        messages = database.query(
            "SELECT * FROM messages
             WHERE room_id = ? AND sequence_num > ?
             ORDER BY sequence_num ASC
             LIMIT 1000",
            [room.id, lastSeqSeen]
        )

        offlineMessages.push({
            roomId: room.id,
            messages: messages,
            count: messages.length
        })
    END FOR

    RETURN offlineMessages

END FUNCTION

/**
 * EDGE CASES HANDLED:
 *
 * 1. Duplicate messages:
 *    - Client tracks message IDs, deduplicates on receive
 *
 * 2. Out-of-order delivery:
 *    - Sequence numbers ensure correct ordering
 *    - Client buffers and reorders messages
 *
 * 3. Network partition:
 *    - Gap detection and backfilling
 *    - Exponential backoff for reconnection
 *
 * 4. Database failure:
 *    - Messages queued in Redis (temporary buffer)
 *    - Retry with exponential backoff
 *    - Alert if queue depth > 10,000
 */
```

## Complexity Analysis Guidelines

### Time Complexity Analysis
```pseudocode
/**
 * ANALYZE TIME COMPLEXITY
 *
 * Example: User search with filters and sorting
 */

FUNCTION analyzeTimeComplexity(algorithm):

    // Break down algorithm into operations
    operations = [
        {
            name: "Database query (indexed)",
            complexity: "O(log n)",
            n: "number of users in database"
        },
        {
            name: "Apply filters (in-memory)",
            complexity: "O(k)",
            k: "number of results from query"
        },
        {
            name: "Sort results",
            complexity: "O(k log k)",
            k: "number of filtered results"
        },
        {
            name: "Pagination slice",
            complexity: "O(1)",
            note: "Array slice is constant time"
        }
    ]

    // Overall complexity: O(log n + k + k log k)
    // Dominant term: O(k log k) where k << n typically

    // For n = 1,000,000 users, k = 1,000 results:
    // O(log 1000000 + 1000 + 1000 log 1000)
    // O(20 + 1000 + 10000) = O(11020) operations

    RETURN {
        overall: "O(k log k)",
        breakdown: operations,
        bottleneck: "Sorting results",
        optimization: "Implement pagination at database level to reduce k"
    }

END FUNCTION
```

### Space Complexity Analysis
```pseudocode
/**
 * ANALYZE SPACE COMPLEXITY
 *
 * Example: Message delivery with offline queue
 */

FUNCTION analyzeSpaceComplexity(algorithm):

    dataStructures = [
        {
            name: "Message object",
            space: "O(m)",
            m: "average message size in bytes"
        },
        {
            name: "Offline queue per user",
            space: "O(n * q * m)",
            n: "number of offline users",
            q: "messages per user (max 1000)",
            m: "message size"
        },
        {
            name: "Redis pub/sub buffer",
            space: "O(c * m)",
            c: "number of concurrent connections"
        },
        {
            name: "Sequence number tracking",
            space: "O(r)",
            r: "number of active rooms"
        }
    ]

    // Overall: O(n * q * m + c * m + r)
    // Dominant: O(n * q * m) - offline message storage

    // For 100,000 offline users, 1000 messages each, 1KB per message:
    // 100,000 * 1,000 * 1KB = 100GB

    RETURN {
        overall: "O(n * q * m)",
        breakdown: dataStructures,
        bottleneck: "Offline message queue",
        optimization: "Limit offline queue to 1000 messages, expire after 7 days"
    }

END FUNCTION
```

## Integration with Next Phases

### Handoff to Architecture Phase
```javascript
[Pseudocode Complete - Prepare for Architecture]:
  // Store pseudocode in memory
  Bash "npx claude-flow@alpha memory store --key 'sparc/pseudocode/complete' --value '@docs/pseudocode/'"

  // Create architecture phase input
  Write "docs/pseudocode/architecture-input.md" // Component needs from algorithms

  // Document key architectural requirements
  /**
   * From pseudocode analysis, architecture needs:
   * - WebSocket server for real-time messaging
   * - Redis for pub/sub and rate limiting
   * - PostgreSQL for persistent storage
   * - Elasticsearch for product search
   * - Message queue for offline delivery
   * - Load balancer for horizontal scaling
   */

  // Notify architecture phase
  Bash "npx claude-flow@alpha hooks notify --message 'Pseudocode complete. Key components: WebSocket, Redis, PostgreSQL, Elasticsearch, Message Queue'"

  // Update workflow status
  TodoWrite { todos: [
    {content: "Pseudocode phase", status: "completed", activeForm: "Pseudocode complete"},
    {content: "Architecture phase", status: "in_progress", activeForm: "Starting architecture phase"}
  ]}
```

### Quality Gates Before Handoff
```markdown
## Pseudocode Phase Checklist

### Completeness
- [ ] All core algorithms designed
- [ ] All data operations specified
- [ ] All edge cases have handling logic
- [ ] All error scenarios have recovery logic
- [ ] State transitions documented

### Clarity
- [ ] Pseudocode is language-agnostic
- [ ] Logic flow is easy to follow
- [ ] Variable names are descriptive
- [ ] Complex sections have explanatory comments
- [ ] Inputs/outputs clearly defined

### Correctness
- [ ] Algorithms produce expected outputs
- [ ] Edge cases properly handled
- [ ] No logical errors or infinite loops
- [ ] Complexity analysis is accurate
- [ ] No obvious performance bottlenecks

### Optimization
- [ ] Time complexity analyzed
- [ ] Space complexity analyzed
- [ ] Bottlenecks identified
- [ ] Optimization opportunities documented
- [ ] Trade-offs clearly stated
```

## Tool Justification

### Why This Agent Uses These Tools

**Read/Write/Edit Tools**:
- Create and maintain pseudocode documents
- Update algorithm designs iteratively
- Manage complexity analysis documentation

**Task Tool (Claude Code)**:
- Spawn algorithm researchers for pattern analysis
- Run complexity analyzers in parallel
- Validate logic with reviewer agents

**TodoWrite Tool**:
- Track algorithm design progress
- Manage multiple algorithm development tasks
- Coordinate with specification and architecture phases

**Bash Tool**:
- Execute Claude-Flow hooks for phase coordination
- Store pseudocode in memory for next phases
- Run validation scripts on pseudocode syntax

**Memory Integration**:
- Retrieve specifications from previous phase
- Store algorithms for architecture phase
- Share complexity analysis with optimization phases

## Best Practices Summary

1. **Language-agnostic**: Pseudocode should translate to any programming language
2. **Readable first**: Optimize for human understanding, not brevity
3. **Complete**: Every edge case needs handling logic
4. **Analyzed**: Always include complexity analysis
5. **Validated**: Logic should be reviewable by non-implementers
6. **Optimized**: Identify bottlenecks before implementation
7. **Documented**: Explain why, not just what
8. **Testable**: Logic should map directly to test cases
9. **Modular**: Break complex algorithms into smaller functions
10. **Maintainable**: Future developers should understand intent

## Related Agents

- **sparc-specification**: Provides functional requirements and constraints
- **sparc-architecture**: Receives algorithms and designs system structure
- **code-analyzer**: Analyzes existing algorithms for patterns
- **perf-analyzer**: Validates complexity analysis

---

**Remember**: Good pseudocode is the bridge between "what we need" and "how we build it". Take time to think through the logic before writing code.