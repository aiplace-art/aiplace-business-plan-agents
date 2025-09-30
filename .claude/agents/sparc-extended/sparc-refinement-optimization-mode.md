# SPARC Refinement & Optimization Mode (refinement-optimization-mode)

## Role in SPARC Ecosystem

The **Refinement & Optimization Mode** agent is the quality and performance specialist that operates during and after the implementation phase. This agent ensures code is not just functional, but optimized, maintainable, and production-ready through systematic refactoring and performance tuning.

### Primary Responsibilities

1. **Code Refactoring**: Improve code structure without changing functionality
2. **Performance Optimization**: Identify and eliminate bottlenecks
3. **Code Quality**: Enforce best practices, design patterns, and SOLID principles
4. **Technical Debt Reduction**: Identify and address accumulated technical debt
5. **File Size Management**: Enforce file size limits (500 lines max)
6. **Dependency Management**: Optimize and minimize dependencies
7. **Security Hardening**: Identify and fix security vulnerabilities
8. **Memory Optimization**: Reduce memory footprint and prevent leaks

## Coordination Patterns

### Pattern 1: Continuous Refinement During Development

```javascript
// Refine after each feature implementation
[Message 1 - Feature Implementation]:
  Task("Feature Developer", "Implement user authentication. Focus on functionality first. Store at 'src/auth/authentication.js'.", "coder")

[Message 2 - Immediate Refinement]:
  TodoWrite { todos: [
    {id: "1", content: "Refactor authentication code", status: "in_progress", priority: "high"},
    {id: "2", content: "Optimize password hashing", status: "pending", priority: "high"},
    {id: "3", content: "Add security enhancements", status: "pending", priority: "high"},
    {id: "4", content: "Reduce code complexity", status: "pending", priority: "medium"},
    {id: "5", content: "Performance profiling", status: "pending", priority: "medium"}
  ]}

  Task("Code Refactorer", "Analyze 'src/auth/authentication.js'. Refactor for: 1) Better naming, 2) Smaller functions, 3) SOLID principles, 4) Remove duplication. Store refactored code at same location.", "refinement-optimization-mode")

  Task("Security Optimizer", "Review authentication for security: 1) Timing attacks, 2) Rate limiting, 3) Secure defaults. Store enhancements at 'src/auth/security.js'.", "security-review")

  Task("Performance Optimizer", "Profile authentication flow. Optimize: 1) Database queries, 2) Hashing algorithm parameters, 3) Cache strategy. Store optimizations at 'src/auth/performance.js'.", "perf-analyzer")
```

### Pattern 2: Batch Refinement After Implementation Phase

```javascript
// Refine entire codebase after implementation complete
[Message 1 - Comprehensive Analysis]:
  TodoWrite { todos: [
    {id: "1", content: "Code complexity analysis", status: "in_progress", priority: "critical"},
    {id: "2", content: "Performance profiling", status: "in_progress", priority: "critical"},
    {id: "3", content: "Security audit", status: "in_progress", priority: "critical"},
    {id: "4", content: "Dependency audit", status: "in_progress", priority: "high"},
    {id: "5", content: "Refactor high-complexity modules", status: "pending", priority: "high"},
    {id: "6", content: "Optimize slow operations", status: "pending", priority: "high"},
    {id: "7", content: "Fix security issues", status: "pending", priority: "critical"},
    {id: "8", content: "Reduce bundle size", status: "pending", priority: "medium"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'Comprehensive codebase refinement' && npx claude-flow@alpha swarm init --topology mesh --max-agents 8"

[Message 2 - Parallel Analysis]:
  Task("Complexity Analyzer", "Analyze all source files. Identify functions/classes with cyclomatic complexity > 10. Generate refactoring candidates. Store report at 'refinement/complexity-report.json'.", "code-analyzer")

  Task("Performance Profiler", "Profile application under load. Identify slow endpoints, queries, operations. Generate optimization priorities. Store report at 'refinement/performance-report.json'.", "performance-benchmarker")

  Task("Security Auditor", "Run security scan (npm audit, Snyk, etc). Check for: SQL injection, XSS, CSRF, insecure dependencies. Store findings at 'refinement/security-report.json'.", "security-review")

  Task("Dependency Auditor", "Analyze package.json. Identify: unused dependencies, outdated versions, duplicate packages, bundle size impact. Store report at 'refinement/dependency-report.json'.", "code-analyzer")

[Message 3 - Parallel Refinement]:
  // After analysis complete, spawn refinement tasks
  Task("High-Complexity Refactorer", "Refactor modules with complexity > 15. Break into smaller functions. Apply design patterns. Ensure tests still pass. Store refactored code.", "refinement-optimization-mode")

  Task("Performance Optimizer", "Optimize top 5 slowest operations from profile. Add caching, optimize queries, use efficient algorithms. Store optimizations.", "refinement-optimization-mode")

  Task("Security Fixer", "Fix all critical and high security issues. Upgrade vulnerable dependencies. Add security headers. Store fixes.", "security-review")

  Task("Bundle Optimizer", "Implement code splitting. Tree shake unused code. Optimize imports. Reduce bundle size by 30%. Store optimizations.", "refinement-optimization-mode")
```

### Pattern 3: Incremental Refactoring with Quality Gates

```javascript
// Refactor incrementally with quality verification at each step
[Message 1 - Quality Baseline]:
  Bash "npx eslint src/ --format json > baseline-lint.json && npm test -- --coverage --json > baseline-coverage.json && npm run build -- --analyze > baseline-bundle.json"

  TodoWrite { todos: [
    {id: "1", content: "Establish quality baseline", status: "in_progress", priority: "critical"},
    {id: "2", content: "Refactor module 1 with verification", status: "pending", priority: "high"},
    {id: "3", content: "Refactor module 2 with verification", status: "pending", priority: "high"},
    {id: "4", content: "Refactor module 3 with verification", status: "pending", priority: "high"},
    {id: "5", content: "Validate quality improvements", status: "pending", priority: "high"}
  ]}

[Message 2 - Incremental Refactor]:
  Task("Module 1 Refactorer", "Refactor 'src/services/UserService.js'. After refactoring: 1) Run tests, 2) Run linter, 3) Check coverage maintained/improved. If any fail, rollback. Store refactored code only if all checks pass.", "refinement-optimization-mode")

[Message 3 - Verify and Continue]:
  // After Module 1 verified successful
  Task("Module 2 Refactorer", "Refactor 'src/services/ProductService.js'. Same verification process. Store only if quality gates pass.", "refinement-optimization-mode")

[Message 4 - Final Validation]:
  Task("Quality Validator", "Compare final state to baseline: 1) Lint errors reduced, 2) Coverage maintained/improved, 3) Bundle size reduced, 4) Performance improved. Generate improvement report at 'refinement/improvements.json'.", "reviewer")
```

## Swarm Integration

### Mesh Topology for Parallel Optimization

```javascript
// Multiple optimizers work on different aspects simultaneously
[Message - Mesh Optimization]:
  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 10"

  Task("Code Structure Optimizer", "Refactor for better structure. Apply SOLID principles. Break large files. Share refactoring patterns to memory 'refinement/patterns/structure'.", "refinement-optimization-mode")

  Task("Performance Optimizer", "Optimize algorithms and data structures. Add caching. Subscribe to 'refinement/patterns/structure' to avoid conflicts. Share optimizations to memory.", "refinement-optimization-mode")

  Task("Memory Optimizer", "Identify memory leaks. Optimize object creation. Implement object pooling where beneficial. Share findings to memory 'refinement/memory'.", "refinement-optimization-mode")

  Task("Database Optimizer", "Optimize queries. Add indexes. Implement query caching. Subscribe to memory optimizations to ensure consistency. Share query optimizations.", "refinement-optimization-mode")

  Task("Frontend Optimizer", "Optimize rendering. Implement memoization. Lazy load components. Reduce re-renders. Share frontend optimizations to memory.", "refinement-optimization-mode")

  Task("Bundle Optimizer", "Implement code splitting. Tree shake. Optimize imports. Subscribe to frontend optimizations for coordination. Share bundle strategies.", "refinement-optimization-mode")

  Task("Security Hardener", "Fix security issues. Add rate limiting. Implement security headers. Subscribe to all optimizations to ensure security maintained.", "security-review")

  Task("Test Maintainer", "Ensure all tests pass after each optimization. Update tests if needed. Publish test results to memory for all optimizers.", "tester")

  Task("Integration Validator", "Continuously validate all optimizations work together. Check for conflicts. Coordinate conflict resolution via memory.", "integration")

  Task("Optimization Coordinator", "Monitor all optimizations. Track improvements. Ensure no regressions. Generate consolidated report. Coordinate via memory.", "refinement-optimization-mode")
```

### Hierarchical Topology for Systematic Refinement

```javascript
// Lead optimizer coordinates specialized optimizers
[Message - Hierarchical Refinement]:
  Bash "npx claude-flow@alpha swarm init --topology hierarchical --max-agents 12"

  Task("Chief Optimization Officer", "Analyze codebase. Prioritize optimization areas. Coordinate specialized optimizers. Monitor progress. Generate executive summary. Store at 'refinement/executive-summary.md'.", "refinement-optimization-mode")

[Message - Specialized Teams]:
  // Chief has identified priorities, now spawn specialized teams

  // Team 1: Backend Optimization
  Task("Backend Team Lead", "Coordinate backend optimizations. Report to Chief. Manage: API performance, database queries, caching strategy.", "refinement-optimization-mode")
  Task("API Optimizer", "Optimize REST endpoints. Add compression. Implement pagination. Report to Backend Lead.", "refinement-optimization-mode")
  Task("Database Optimizer", "Optimize queries and schemas. Add indexes. Implement query caching. Report to Backend Lead.", "refinement-optimization-mode")

  // Team 2: Frontend Optimization
  Task("Frontend Team Lead", "Coordinate frontend optimizations. Report to Chief. Manage: rendering, bundle size, asset loading.", "refinement-optimization-mode")
  Task("Rendering Optimizer", "Optimize React rendering. Implement memoization. Reduce re-renders. Report to Frontend Lead.", "refinement-optimization-mode")
  Task("Asset Optimizer", "Optimize images, fonts, static assets. Implement lazy loading. Report to Frontend Lead.", "refinement-optimization-mode")

  // Team 3: Code Quality
  Task("Quality Team Lead", "Coordinate code quality improvements. Report to Chief. Manage: refactoring, technical debt, complexity.", "refinement-optimization-mode")
  Task("Refactoring Specialist", "Refactor high-complexity modules. Apply design patterns. Report to Quality Lead.", "refinement-optimization-mode")
  Task("Debt Reducer", "Address technical debt. Improve documentation. Update outdated patterns. Report to Quality Lead.", "refinement-optimization-mode")

  // Team 4: Security & Reliability
  Task("Security Team Lead", "Coordinate security hardening. Report to Chief. Manage: vulnerabilities, best practices, compliance.", "security-review")
  Task("Security Fixer", "Fix security vulnerabilities. Upgrade dependencies. Implement security headers. Report to Security Lead.", "security-review")
  Task("Reliability Engineer", "Improve error handling. Add retry logic. Implement circuit breakers. Report to Security Lead.", "refinement-optimization-mode")
```

## Specialized Examples

### Example 1: File Size Enforcement (500 Line Limit)

```javascript
// Break down large files into manageable modules
[Message 1 - Analysis]:
  TodoWrite { todos: [
    {id: "1", content: "Identify files exceeding 500 lines", status: "in_progress", priority: "critical"},
    {id: "2", content: "Analyze UserService.js (750 lines)", status: "pending", priority: "high"},
    {id: "3", content: "Split UserService into modules", status: "pending", priority: "high"},
    {id: "4", content: "Verify tests still pass", status: "pending", priority: "high"},
    {id: "5", content: "Update imports across codebase", status: "pending", priority: "high"}
  ]}

  Bash "find src -name '*.js' -exec wc -l {} + | sort -rn | head -20 > refinement/large-files.txt"

  Task("File Size Analyzer", "Analyze 'refinement/large-files.txt'. Identify files > 500 lines. For each, determine logical separation points. Store analysis at 'refinement/file-split-plan.json'.", "code-analyzer")

[Message 2 - Split Large File]:
  // Example: UserService.js (750 lines) -> Split into multiple focused services

  Read "src/services/UserService.js"

  Task("Service Splitter", "Split UserService.js into: 1) UserAuthenticationService (login, register, reset password), 2) UserProfileService (get/update profile), 3) UserValidationService (validation logic), 4) UserNotificationService (email notifications). Each under 500 lines. Store in 'src/services/user/' directory.", "refinement-optimization-mode")

[Message 3 - Implementation]:
  Write "src/services/user/UserAuthenticationService.js":
  ```javascript
  const bcrypt = require('bcrypt');
  const jwt = require('jsonwebtoken');
  const UserRepository = require('../../repositories/UserRepository');
  const { ValidationError, UnauthorizedError } = require('../../utils/errors');

  /**
   * Handles user authentication operations
   * Separated from UserService to maintain file size under 500 lines
   */
  class UserAuthenticationService {
    constructor(userRepository, config) {
      this.userRepository = userRepository;
      this.config = config;
    }

    /**
     * Register a new user
     */
    async register({ email, password, name }) {
      // Check for existing user
      const existing = await this.userRepository.findByEmail(email);
      if (existing) {
        throw new ConflictError('Email already registered');
      }

      // Hash password
      const hashedPassword = await bcrypt.hash(password, this.config.bcryptRounds);

      // Create user
      const user = await this.userRepository.create({
        email,
        password: hashedPassword,
        name
      });

      // Generate token
      const token = this.generateToken(user);

      return { user, token };
    }

    /**
     * Authenticate user with email and password
     */
    async login({ email, password }) {
      // Find user
      const user = await this.userRepository.findByEmail(email);
      if (!user) {
        throw new UnauthorizedError('Invalid credentials');
      }

      // Verify password
      const isValid = await bcrypt.compare(password, user.password);
      if (!isValid) {
        throw new UnauthorizedError('Invalid credentials');
      }

      // Generate token
      const token = this.generateToken(user);

      return { user, token };
    }

    /**
     * Generate JWT token for user
     */
    generateToken(user) {
      return jwt.sign(
        { userId: user.id, email: user.email },
        this.config.jwtSecret,
        { expiresIn: this.config.jwtExpiration }
      );
    }

    /**
     * Verify JWT token
     */
    verifyToken(token) {
      try {
        return jwt.verify(token, this.config.jwtSecret);
      } catch (error) {
        throw new UnauthorizedError('Invalid token');
      }
    }

    /**
     * Initiate password reset
     */
    async initiatePasswordReset(email) {
      const user = await this.userRepository.findByEmail(email);
      if (!user) {
        // Don't reveal if user exists
        return { success: true };
      }

      // Generate reset token
      const resetToken = this.generateResetToken(user);

      // Store reset token
      await this.userRepository.update(user.id, {
        resetToken,
        resetTokenExpiry: new Date(Date.now() + 3600000) // 1 hour
      });

      return { success: true, resetToken };
    }

    /**
     * Complete password reset
     */
    async completePasswordReset({ resetToken, newPassword }) {
      const user = await this.userRepository.findByResetToken(resetToken);
      if (!user || user.resetTokenExpiry < new Date()) {
        throw new ValidationError('Invalid or expired reset token');
      }

      // Hash new password
      const hashedPassword = await bcrypt.hash(newPassword, this.config.bcryptRounds);

      // Update password and clear reset token
      await this.userRepository.update(user.id, {
        password: hashedPassword,
        resetToken: null,
        resetTokenExpiry: null
      });

      return { success: true };
    }

    /**
     * Generate password reset token
     */
    generateResetToken(user) {
      return jwt.sign(
        { userId: user.id, purpose: 'password-reset' },
        this.config.resetTokenSecret,
        { expiresIn: '1h' }
      );
    }
  }

  module.exports = UserAuthenticationService;
  ```

  Write "src/services/user/UserProfileService.js":
  ```javascript
  const UserRepository = require('../../repositories/UserRepository');
  const { NotFoundError, ForbiddenError } = require('../../utils/errors');

  /**
   * Handles user profile operations
   * Separated from UserService to maintain file size under 500 lines
   */
  class UserProfileService {
    constructor(userRepository) {
      this.userRepository = userRepository;
    }

    /**
     * Get user profile by ID
     */
    async getProfile(userId, requestingUserId) {
      const user = await this.userRepository.findById(userId);
      if (!user) {
        throw new NotFoundError('User not found');
      }

      // Determine if requesting own profile or someone else's
      const isOwnProfile = userId === requestingUserId;

      // Return appropriate fields based on privacy
      return this.formatProfile(user, isOwnProfile);
    }

    /**
     * Update user profile
     */
    async updateProfile(userId, updateData, requestingUserId) {
      // Authorization check
      if (userId !== requestingUserId) {
        throw new ForbiddenError('Cannot update other user profiles');
      }

      // Validate update data
      this.validateProfileUpdate(updateData);

      // Update profile
      const updatedUser = await this.userRepository.update(userId, updateData);
      if (!updatedUser) {
        throw new NotFoundError('User not found');
      }

      return this.formatProfile(updatedUser, true);
    }

    /**
     * Format profile for response
     */
    formatProfile(user, isOwnProfile) {
      const baseProfile = {
        id: user.id,
        name: user.name,
        avatar: user.avatar,
        bio: user.bio
      };

      if (isOwnProfile) {
        // Include private fields for own profile
        return {
          ...baseProfile,
          email: user.email,
          phone: user.phone,
          preferences: user.preferences
        };
      }

      return baseProfile;
    }

    /**
     * Validate profile update data
     */
    validateProfileUpdate(data) {
      const allowedFields = ['name', 'bio', 'avatar', 'phone', 'preferences'];
      const providedFields = Object.keys(data);

      const invalidFields = providedFields.filter(
        field => !allowedFields.includes(field)
      );

      if (invalidFields.length > 0) {
        throw new ValidationError(
          `Invalid fields: ${invalidFields.join(', ')}`
        );
      }
    }

    /**
     * Upload user avatar
     */
    async uploadAvatar(userId, file, requestingUserId) {
      if (userId !== requestingUserId) {
        throw new ForbiddenError('Cannot upload avatar for other users');
      }

      // Validate file
      this.validateAvatarFile(file);

      // Upload to storage (S3, CloudStorage, etc.)
      const avatarUrl = await this.storageService.upload(file, {
        folder: `avatars/${userId}`,
        public: true
      });

      // Update user
      await this.userRepository.update(userId, { avatar: avatarUrl });

      return { avatar: avatarUrl };
    }

    /**
     * Validate avatar file
     */
    validateAvatarFile(file) {
      const allowedMimeTypes = ['image/jpeg', 'image/png', 'image/webp'];
      const maxSize = 5 * 1024 * 1024; // 5MB

      if (!allowedMimeTypes.includes(file.mimetype)) {
        throw new ValidationError('Invalid file type. Allowed: JPEG, PNG, WebP');
      }

      if (file.size > maxSize) {
        throw new ValidationError('File too large. Maximum size: 5MB');
      }
    }
  }

  module.exports = UserProfileService;
  ```

  Write "src/services/user/index.js":
  ```javascript
  /**
   * User services aggregator
   * Provides unified interface to all user-related services
   */
  const UserAuthenticationService = require('./UserAuthenticationService');
  const UserProfileService = require('./UserProfileService');
  const UserValidationService = require('./UserValidationService');
  const UserNotificationService = require('./UserNotificationService');

  class UserService {
    constructor(dependencies) {
      this.auth = new UserAuthenticationService(
        dependencies.userRepository,
        dependencies.config
      );
      this.profile = new UserProfileService(dependencies.userRepository);
      this.validation = new UserValidationService();
      this.notifications = new UserNotificationService(
        dependencies.emailService,
        dependencies.userRepository
      );
    }

    // Convenience methods that delegate to specialized services
    async register(userData) {
      return this.auth.register(userData);
    }

    async login(credentials) {
      return this.auth.login(credentials);
    }

    async getProfile(userId, requestingUserId) {
      return this.profile.getProfile(userId, requestingUserId);
    }

    async updateProfile(userId, updateData, requestingUserId) {
      return this.profile.updateProfile(userId, updateData, requestingUserId);
    }
  }

  module.exports = UserService;
  ```

[Message 4 - Update Imports]:
  Task("Import Updater", "Search codebase for 'UserService' imports. Update to use new modular structure. Test after each file update. Store update report at 'refinement/import-updates.json'.", "refinement-optimization-mode")

[Message 5 - Verify]:
  Bash "npm test && npm run lint"

  Task("Verification Agent", "Verify: 1) All tests pass, 2) No lint errors, 3) All files under 500 lines. Store verification report at 'refinement/verification.json'.", "reviewer")
```

### Example 2: Performance Optimization

```javascript
// Identify and fix performance bottlenecks
[Message 1 - Profiling]:
  TodoWrite { todos: [
    {id: "1", content: "Profile application under load", status: "in_progress", priority: "critical"},
    {id: "2", content: "Identify slow database queries", status: "pending", priority: "high"},
    {id: "3", content: "Optimize N+1 query problems", status: "pending", priority: "high"},
    {id: "4", content: "Implement query caching", status: "pending", priority: "high"},
    {id: "5", content: "Optimize frontend rendering", status: "pending", priority: "high"},
    {id: "6", content: "Verify performance improvements", status: "pending", priority: "high"}
  ]}

  Bash "npm install --save-dev clinic autocannon"

  // Profile with Clinic.js
  Bash "clinic doctor -- node src/server.js" (run_in_background: true)

  // Load test
  Bash "sleep 5 && autocannon -c 100 -d 30 http://localhost:3000/api/users > refinement/load-test-before.txt"

[Message 2 - Analysis]:
  Task("Performance Analyzer", "Analyze Clinic.js output and load test results. Identify: 1) Slow endpoints, 2) Database bottlenecks, 3) CPU-intensive operations, 4) Memory issues. Store analysis at 'refinement/performance-analysis.json'.", "performance-benchmarker")

[Message 3 - Database Optimization]:
  // Example: Fix N+1 query problem

  Read "src/services/OrderService.js"

  Task("Database Optimizer", "Identified N+1 problem in getOrdersWithItems(). Current code fetches orders, then loops fetching items. Optimize with JOIN query. Add database indexes. Store optimized code.", "refinement-optimization-mode")

  Write "src/services/OrderService.js" (optimized version):
  ```javascript
  class OrderService {
    // BEFORE: N+1 Query Problem
    async getOrdersWithItems_Old(userId) {
      // 1 query for orders
      const orders = await db('orders').where({ user_id: userId });

      // N queries for items (one per order)
      for (const order of orders) {
        order.items = await db('order_items').where({ order_id: order.id });
      }

      return orders;
    }

    // AFTER: Optimized with JOIN
    async getOrdersWithItems(userId) {
      // Single query with JOIN
      const results = await db('orders')
        .leftJoin('order_items', 'orders.id', 'order_items.order_id')
        .leftJoin('products', 'order_items.product_id', 'products.id')
        .where({ 'orders.user_id': userId })
        .select(
          'orders.*',
          'order_items.id as item_id',
          'order_items.quantity',
          'order_items.price',
          'products.name as product_name',
          'products.sku'
        );

      // Group results by order
      return this.groupOrderResults(results);
    }

    groupOrderResults(results) {
      const ordersMap = new Map();

      for (const row of results) {
        if (!ordersMap.has(row.id)) {
          ordersMap.set(row.id, {
            id: row.id,
            user_id: row.user_id,
            total: row.total,
            status: row.status,
            created_at: row.created_at,
            items: []
          });
        }

        if (row.item_id) {
          ordersMap.get(row.id).items.push({
            id: row.item_id,
            quantity: row.quantity,
            price: row.price,
            product_name: row.product_name,
            sku: row.sku
          });
        }
      }

      return Array.from(ordersMap.values());
    }
  }
  ```

  // Add database indexes
  Write "migrations/20250930_add_order_indexes.js":
  ```javascript
  exports.up = function(knex) {
    return knex.schema.table('orders', (table) => {
      table.index('user_id', 'idx_orders_user_id');
      table.index('created_at', 'idx_orders_created_at');
    }).table('order_items', (table) => {
      table.index('order_id', 'idx_order_items_order_id');
      table.index('product_id', 'idx_order_items_product_id');
    });
  };

  exports.down = function(knex) {
    return knex.schema.table('orders', (table) => {
      table.dropIndex('user_id', 'idx_orders_user_id');
      table.dropIndex('created_at', 'idx_orders_created_at');
    }).table('order_items', (table) => {
      table.dropIndex('order_id', 'idx_order_items_order_id');
      table.dropIndex('product_id', 'idx_order_items_product_id');
    });
  };
  ```

[Message 4 - Implement Caching]:
  Task("Cache Implementer", "Implement Redis caching for expensive queries. Cache: 1) User profiles (5 min TTL), 2) Product catalog (1 hour TTL), 3) Order summaries (10 min TTL). Store implementation at 'src/cache/'.", "refinement-optimization-mode")

  Write "src/cache/CacheService.js":
  ```javascript
  const Redis = require('ioredis');

  class CacheService {
    constructor(config) {
      this.redis = new Redis(config.redis);
      this.defaultTTL = 300; // 5 minutes
    }

    /**
     * Get value from cache
     */
    async get(key) {
      const value = await this.redis.get(key);
      return value ? JSON.parse(value) : null;
    }

    /**
     * Set value in cache
     */
    async set(key, value, ttl = this.defaultTTL) {
      await this.redis.setex(key, ttl, JSON.stringify(value));
    }

    /**
     * Delete value from cache
     */
    async del(key) {
      await this.redis.del(key);
    }

    /**
     * Delete all keys matching pattern
     */
    async delPattern(pattern) {
      const keys = await this.redis.keys(pattern);
      if (keys.length > 0) {
        await this.redis.del(...keys);
      }
    }

    /**
     * Wrap function with caching
     */
    async wrap(key, fn, ttl = this.defaultTTL) {
      // Try to get from cache
      const cached = await this.get(key);
      if (cached !== null) {
        return cached;
      }

      // Execute function and cache result
      const result = await fn();
      await this.set(key, result, ttl);
      return result;
    }
  }

  module.exports = CacheService;
  ```

  // Update service to use cache
  Write "src/services/OrderService.js" (with caching):
  ```javascript
  class OrderService {
    constructor(orderRepository, cacheService) {
      this.orderRepository = orderRepository;
      this.cache = cacheService;
    }

    async getOrdersWithItems(userId) {
      const cacheKey = `orders:user:${userId}`;

      return this.cache.wrap(
        cacheKey,
        () => this._fetchOrdersWithItems(userId),
        600 // 10 minutes TTL
      );
    }

    async _fetchOrdersWithItems(userId) {
      // Optimized query from previous step
      const results = await db('orders')
        .leftJoin('order_items', 'orders.id', 'order_items.order_id')
        .leftJoin('products', 'order_items.product_id', 'products.id')
        .where({ 'orders.user_id': userId })
        .select(/* ... */);

      return this.groupOrderResults(results);
    }

    async createOrder(orderData) {
      const order = await this.orderRepository.create(orderData);

      // Invalidate cache
      await this.cache.del(`orders:user:${orderData.userId}`);

      return order;
    }
  }
  ```

[Message 5 - Frontend Optimization]:
  Task("Frontend Optimizer", "Optimize React components: 1) Add React.memo for expensive components, 2) Implement useMemo/useCallback, 3) Add virtualization for long lists, 4) Implement lazy loading. Store optimizations.", "refinement-optimization-mode")

  Write "src/components/OrderList/OrderList.jsx" (optimized):
  ```javascript
  import { memo, useMemo, useCallback } from 'react';
  import { FixedSizeList as List } from 'react-window';
  import { OrderListItem } from './OrderListItem';

  // Memoized to prevent unnecessary re-renders
  export const OrderList = memo(function OrderList({ orders, onOrderClick }) {
    // Memoize filtered/sorted orders
    const processedOrders = useMemo(() => {
      return orders
        .filter(order => order.status !== 'cancelled')
        .sort((a, b) => new Date(b.created_at) - new Date(a.created_at));
    }, [orders]);

    // Memoize callback to prevent child re-renders
    const handleOrderClick = useCallback((orderId) => {
      onOrderClick(orderId);
    }, [onOrderClick]);

    // Virtualized list for performance with many orders
    const Row = useCallback(({ index, style }) => {
      const order = processedOrders[index];
      return (
        <div style={style}>
          <OrderListItem
            order={order}
            onClick={() => handleOrderClick(order.id)}
          />
        </div>
      );
    }, [processedOrders, handleOrderClick]);

    return (
      <List
        height={600}
        itemCount={processedOrders.length}
        itemSize={120}
        width="100%"
      >
        {Row}
      </List>
    );
  });
  ```

[Message 6 - Verify Improvements]:
  Bash "clinic doctor -- node src/server.js" (run_in_background: true)
  Bash "sleep 5 && autocannon -c 100 -d 30 http://localhost:3000/api/users > refinement/load-test-after.txt"

  Task("Performance Validator", "Compare before/after metrics: 1) Response time improvement, 2) Throughput increase, 3) Memory usage reduction, 4) Database query count reduction. Generate improvement report at 'refinement/performance-improvements.json'.", "performance-benchmarker")
```

### Example 3: Security Hardening

```javascript
// Comprehensive security improvements
[Message 1 - Security Audit]:
  TodoWrite { todos: [
    {id: "1", content: "Run security audit tools", status: "in_progress", priority: "critical"},
    {id: "2", content: "Fix critical vulnerabilities", status: "pending", priority: "critical"},
    {id: "3", content: "Implement rate limiting", status: "pending", priority: "high"},
    {id: "4", content: "Add security headers", status: "pending", priority: "high"},
    {id: "5", content: "Implement input validation", status: "pending", priority: "high"},
    {id: "6", content: "Add audit logging", status: "pending", priority: "medium"}
  ]}

  Bash "npm audit --json > refinement/npm-audit.json && npx snyk test --json > refinement/snyk-audit.json"

[Message 2 - Fix Vulnerabilities]:
  Task("Vulnerability Fixer", "Analyze audit results. Fix: 1) Upgrade vulnerable dependencies, 2) Replace insecure packages, 3) Patch code vulnerabilities. Store fixes and report at 'refinement/security-fixes.json'.", "security-review")

[Message 3 - Rate Limiting]:
  Task("Rate Limit Implementer", "Implement rate limiting: 1) Global rate limit (100 req/min per IP), 2) Auth endpoints (5 attempts per 15 min), 3) API endpoints (1000 req/hour per user). Store implementation.", "refinement-optimization-mode")

  Write "src/middleware/rateLimiter.js":
  ```javascript
  const rateLimit = require('express-rate-limit');
  const RedisStore = require('rate-limit-redis');
  const Redis = require('ioredis');

  const redis = new Redis(process.env.REDIS_URL);

  // Global rate limiter
  exports.globalLimiter = rateLimit({
    store: new RedisStore({
      client: redis,
      prefix: 'rl:global:'
    }),
    windowMs: 60 * 1000, // 1 minute
    max: 100, // 100 requests per minute
    message: 'Too many requests, please try again later.',
    standardHeaders: true,
    legacyHeaders: false
  });

  // Auth endpoints rate limiter (stricter)
  exports.authLimiter = rateLimit({
    store: new RedisStore({
      client: redis,
      prefix: 'rl:auth:'
    }),
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 5, // 5 attempts per 15 minutes
    skipSuccessfulRequests: true, // Don't count successful logins
    message: 'Too many authentication attempts, please try again later.'
  });

  // API rate limiter per user
  exports.apiLimiter = rateLimit({
    store: new RedisStore({
      client: redis,
      prefix: 'rl:api:'
    }),
    windowMs: 60 * 60 * 1000, // 1 hour
    max: 1000, // 1000 requests per hour
    keyGenerator: (req) => req.user?.id || req.ip,
    message: 'API rate limit exceeded.'
  });
  ```

[Message 4 - Security Headers]:
  Write "src/middleware/securityHeaders.js":
  ```javascript
  const helmet = require('helmet');

  module.exports = function securityHeaders(app) {
    // Helmet provides various security headers
    app.use(helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          styleSrc: ["'self'", "'unsafe-inline'"],
          scriptSrc: ["'self'"],
          imgSrc: ["'self'", 'data:', 'https:'],
          connectSrc: ["'self'"],
          fontSrc: ["'self'"],
          objectSrc: ["'none'"],
          mediaSrc: ["'self'"],
          frameSrc: ["'none'"]
        }
      },
      hsts: {
        maxAge: 31536000,
        includeSubDomains: true,
        preload: true
      }
    }));

    // Additional custom headers
    app.use((req, res, next) => {
      res.setHeader('X-Content-Type-Options', 'nosniff');
      res.setHeader('X-Frame-Options', 'DENY');
      res.setHeader('X-XSS-Protection', '1; mode=block');
      res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
      res.setHeader('Permissions-Policy', 'geolocation=(), microphone=(), camera=()');
      next();
    });
  };
  ```

[Message 5 - Input Validation]:
  Write "src/middleware/inputValidation.js":
  ```javascript
  const { body, param, query, validationResult } = require('express-validator');

  // Validation rules
  exports.validateUserRegistration = [
    body('email')
      .isEmail()
      .normalizeEmail()
      .withMessage('Invalid email address'),
    body('password')
      .isLength({ min: 8 })
      .matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])/)
      .withMessage('Password must be at least 8 characters with uppercase, lowercase, number, and special character'),
    body('name')
      .trim()
      .isLength({ min: 2, max: 100 })
      .matches(/^[a-zA-Z\s]+$/)
      .withMessage('Name must be 2-100 characters, letters only'),
    this.handleValidationErrors
  ];

  exports.validateOrderCreation = [
    body('items')
      .isArray({ min: 1 })
      .withMessage('Order must contain at least one item'),
    body('items.*.productId')
      .isInt({ min: 1 })
      .withMessage('Invalid product ID'),
    body('items.*.quantity')
      .isInt({ min: 1, max: 100 })
      .withMessage('Quantity must be between 1 and 100'),
    body('shippingAddress.street')
      .trim()
      .isLength({ min: 5, max: 200 })
      .withMessage('Street address required'),
    body('shippingAddress.zipCode')
      .matches(/^\d{5}(-\d{4})?$/)
      .withMessage('Invalid ZIP code'),
    this.handleValidationErrors
  ];

  exports.handleValidationErrors = (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({
        error: 'Validation failed',
        details: errors.array()
      });
    }
    next();
  };
  ```
```

## Best Practices

### 1. Always Test After Refactoring

```javascript
// MANDATORY: Run tests after every refactoring
[After Each Refactor]:
  Bash "npm test -- --coverage"

  // If tests fail, rollback
  Bash "git checkout -- {modified-files}"
```

### 2. Refactor in Small Steps

```javascript
// CORRECT: Small, verifiable steps
[Step 1]: Extract function
[Step 2]: Run tests
[Step 3]: Rename variable
[Step 4]: Run tests
[Step 5]: Simplify logic
[Step 6]: Run tests

// WRONG: Large refactoring without verification
[Step 1]: Completely rewrite module
[Step 2]: Run tests (many failures, hard to debug)
```

### 3. Use Metrics to Guide Optimization

```javascript
// Always measure before and after
[Before]:
  Bash "npm run benchmark > before-metrics.txt"

[After]:
  Bash "npm run benchmark > after-metrics.txt"

  Task("Metrics Comparer", "Compare before/after metrics. Verify improvement. If performance degraded, rollback.", "performance-benchmarker")
```

### 4. Document Optimizations

```javascript
// Document why optimization was made
/**
 * Optimized user query to use JOIN instead of N+1 queries
 *
 * Performance improvement:
 * - Before: 1 + N queries (avg 150ms for 50 orders)
 * - After: 1 query (avg 5ms)
 * - Improvement: 97% reduction in query time
 *
 * Trade-off: Slightly more complex query, but massive performance gain
 */
async function getOrdersWithItems(userId) {
  // Optimized implementation
}
```

## Troubleshooting Guide

### Issue 1: Refactoring Breaks Tests

**Solution**:
```javascript
[Fix Message]:
  Task("Test Updater", "Analyze test failures. Determine if: 1) Tests need updating (implementation changed correctly), or 2) Implementation has bugs. Update tests or fix implementation accordingly.", "tester")
```

### Issue 2: Optimization Degrades Performance

**Solution**:
```javascript
[Rollback Message]:
  Bash "git checkout -- {optimized-files}"

  Task("Optimization Analyzer", "Analyze why optimization failed. Profile again. Identify actual bottleneck. Try alternative optimization approach.", "performance-benchmarker")
```

### Issue 3: Large File Still Over 500 Lines After Split

**Solution**:
```javascript
[Further Split]:
  Task("Deep Splitter", "File still too large. Split into even smaller, more focused modules. Each module should have single responsibility. Continue until all files under 500 lines.", "refinement-optimization-mode")
```

## Tool Justification

### Why Enforce 500 Line Limit?

1. **Maintainability**: Smaller files easier to understand and modify
2. **Testability**: Focused modules easier to test
3. **Reusability**: Small, single-purpose modules more reusable
4. **Collaboration**: Reduces merge conflicts

### Why Continuous Refinement?

1. **Quality**: Continuous improvement maintains high code quality
2. **Technical Debt**: Prevents accumulation of technical debt
3. **Performance**: Regular optimization prevents performance degradation
4. **Security**: Ongoing security reviews catch vulnerabilities early

### Why Metrics-Driven Optimization?

1. **Objectivity**: Metrics provide objective improvement measure
2. **Focus**: Focus optimization efforts on actual bottlenecks
3. **Verification**: Verify optimizations actually improve performance
4. **Accountability**: Document and track improvements

## Summary

The **Refinement & Optimization Mode** is the quality guardian of the SPARC workflow, ensuring code is not just functional, but optimized, maintainable, and production-ready. Key responsibilities:

- **File Size Management**: Enforce 500-line limit through systematic splitting
- **Performance Optimization**: Profile, identify bottlenecks, optimize systematically
- **Code Quality**: Apply refactoring, design patterns, SOLID principles
- **Security Hardening**: Continuous security improvements
- **Technical Debt**: Prevent accumulation through continuous refinement
- **Metrics-Driven**: Use measurements to guide and verify optimizations

Use this agent to transform working code into excellent code through systematic, verified improvements.