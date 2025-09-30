# SPARC DevOps Automation Specialist (sparc-devops)

## Role in SPARC Ecosystem

The **DevOps Agent** is the deployment, infrastructure, and automation specialist responsible for taking code from development to production and maintaining operational excellence. This agent operates primarily in the Completion phase of SPARC but provides input throughout the lifecycle on infrastructure and deployment considerations.

### Primary Responsibilities

1. **Infrastructure as Code**: Define and manage infrastructure using code
2. **CI/CD Pipeline**: Build automated deployment pipelines
3. **Container Orchestration**: Manage Docker and Kubernetes deployments
4. **Monitoring & Logging**: Implement comprehensive observability
5. **Security & Compliance**: Ensure secure deployments and configurations
6. **Performance Optimization**: Optimize infrastructure for cost and performance
7. **Disaster Recovery**: Implement backup and recovery strategies
8. **Environment Management**: Manage dev, staging, and production environments

## Coordination Patterns

### Pattern 1: Sequential Deployment Pipeline Setup

```javascript
// Set up deployment infrastructure step-by-step
[Message 1 - Infrastructure Planning]:
  TodoWrite { todos: [
    {id: "1", content: "Design infrastructure architecture", status: "in_progress", priority: "critical"},
    {id: "2", content: "Setup Docker containerization", status: "pending", priority: "high"},
    {id: "3", content: "Configure Kubernetes cluster", status: "pending", priority: "high"},
    {id: "4", content: "Implement CI/CD pipeline", status: "pending", priority: "high"},
    {id: "5", content: "Setup monitoring and logging", status: "pending", priority: "high"},
    {id: "6", content: "Configure auto-scaling", status: "pending", priority: "medium"},
    {id: "7", content: "Implement backup strategy", status: "pending", priority: "medium"},
    {id: "8", content: "Production deployment", status: "pending", priority: "high"}
  ]}

  Bash "npx claude-flow@alpha hooks pre-task --description 'DevOps: Production deployment infrastructure'"

  Task("Infrastructure Architect", "Design infrastructure: AWS ECS/EKS vs GKE, database (RDS), caching (ElastiCache), CDN (CloudFront), load balancer, networking (VPC, subnets). Store design at 'infrastructure/architecture.md'.", "system-architect")

[Message 2 - Containerization]:
  Task("Docker Specialist", "Create Dockerfiles for all services. Optimize for size and security. Create docker-compose for local development. Store at 'infrastructure/docker/'.", "devops")

[Message 3 - Kubernetes Setup]:
  Task("Kubernetes Engineer", "Create Kubernetes manifests: deployments, services, ingress, configmaps, secrets. Setup Helm charts. Store at 'infrastructure/k8s/'.", "devops")

[Message 4 - CI/CD Pipeline]:
  Task("Pipeline Engineer", "Implement GitHub Actions / GitLab CI pipeline: build, test, security scan, deploy to staging, deploy to production. Store at '.github/workflows/' or '.gitlab-ci.yml'.", "cicd-engineer")

[Message 5 - Monitoring]:
  Task("Monitoring Engineer", "Setup Prometheus + Grafana for metrics, ELK stack for logs, Sentry for error tracking. Create dashboards and alerts. Store config at 'infrastructure/monitoring/'.", "devops")
```

### Pattern 2: Parallel Infrastructure Provisioning

```javascript
// Set up multiple infrastructure components in parallel
[Message 1 - Parallel Infrastructure Setup]:
  TodoWrite { todos: [
    {id: "1", content: "Provision cloud infrastructure", status: "in_progress", priority: "critical"},
    {id: "2", content: "Setup database and caching", status: "in_progress", priority: "critical"},
    {id: "3", content: "Configure CDN and storage", status: "in_progress", priority: "high"},
    {id: "4", content: "Setup CI/CD pipeline", status: "in_progress", priority: "high"},
    {id: "5", content: "Configure monitoring", status: "in_progress", priority: "high"},
    {id: "6", content: "Setup security scanning", status: "pending", priority: "high"},
    {id: "7", content: "Test deployment", status: "pending", priority: "high"}
  ]}

  Bash "npx claude-flow@alpha swarm init --topology mesh --max-agents 8 && npx claude-flow@alpha hooks pre-task --description 'Parallel infrastructure provisioning'"

[Message 2 - Spawn Infrastructure Team]:
  Task("Cloud Infrastructure Engineer", "Provision AWS infrastructure using Terraform: VPC, subnets, security groups, EKS cluster, load balancer. Store Terraform code at 'infrastructure/terraform/'.", "devops")

  Task("Database Engineer", "Setup RDS PostgreSQL with Multi-AZ, automated backups, read replicas. Setup ElastiCache Redis cluster. Store configuration at 'infrastructure/database/'.", "devops")

  Task("CDN & Storage Engineer", "Configure CloudFront CDN for static assets. Setup S3 buckets with versioning and lifecycle policies. Configure CORS. Store config at 'infrastructure/cdn/'.", "devops")

  Task("CI/CD Engineer", "Implement complete pipeline: GitHub Actions for build/test/deploy. Docker image building and pushing to ECR. Automated deployment to EKS. Store at '.github/workflows/'.", "cicd-engineer")

  Task("Monitoring Engineer", "Deploy Prometheus Operator on EKS. Configure Grafana dashboards. Setup CloudWatch for AWS metrics. Configure PagerDuty alerts. Store at 'infrastructure/monitoring/'.", "devops")

  Task("Logging Engineer", "Deploy ELK stack on EKS. Configure Fluentd for log aggregation. Create Kibana dashboards. Setup log retention policies. Store at 'infrastructure/logging/'.", "devops")

  Task("Security Engineer", "Configure security scanning: Snyk for dependencies, Trivy for container scanning, OWASP ZAP for web app scanning. Integrate with CI/CD. Store config at 'infrastructure/security/'.", "security-review")

  Task("Secrets Manager", "Setup AWS Secrets Manager for sensitive data. Configure external-secrets operator for Kubernetes. Document secret rotation policies. Store at 'infrastructure/secrets/'.", "devops")
```

### Pattern 3: Blue-Green Deployment Strategy

```javascript
// Implement zero-downtime deployment
[Message 1 - Deployment Strategy]:
  Task("Deployment Strategist", "Design blue-green deployment strategy: duplicate production environment, route traffic gradually, automated rollback on errors. Store strategy at 'infrastructure/deployment-strategy.md'.", "devops")

[Message 2 - Implementation]:
  Write "infrastructure/k8s/blue-green-deployment.yaml":
  ```yaml
  # Blue Deployment (Current Production)
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: app-blue
    labels:
      app: myapp
      version: blue
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: myapp
        version: blue
    template:
      metadata:
        labels:
          app: myapp
          version: blue
      spec:
        containers:
        - name: app
          image: myapp:1.0.0
          ports:
          - containerPort: 3000
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5

  ---
  # Green Deployment (New Version)
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: app-green
    labels:
      app: myapp
      version: green
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: myapp
        version: green
    template:
      metadata:
        labels:
          app: myapp
          version: green
      spec:
        containers:
        - name: app
          image: myapp:2.0.0
          ports:
          - containerPort: 3000
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5

  ---
  # Service (can switch between blue and green)
  apiVersion: v1
  kind: Service
  metadata:
    name: app-service
  spec:
    selector:
      app: myapp
      version: blue  # Change to 'green' to switch traffic
    ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
    type: LoadBalancer
  ```

[Message 3 - Automated Switching Script]:
  Write "infrastructure/scripts/blue-green-switch.sh":
  ```bash
  #!/bin/bash
  set -e

  CURRENT_VERSION=$(kubectl get service app-service -o jsonpath='{.spec.selector.version}')
  NEW_VERSION=$1

  if [ "$CURRENT_VERSION" == "$NEW_VERSION" ]; then
    echo "Already running version: $NEW_VERSION"
    exit 0
  fi

  echo "Current version: $CURRENT_VERSION"
  echo "Switching to version: $NEW_VERSION"

  # Deploy new version
  kubectl apply -f infrastructure/k8s/${NEW_VERSION}-deployment.yaml

  # Wait for new version to be ready
  echo "Waiting for $NEW_VERSION deployment to be ready..."
  kubectl rollout status deployment/app-${NEW_VERSION}

  # Run smoke tests against new version
  echo "Running smoke tests against $NEW_VERSION..."
  NEW_POD=$(kubectl get pod -l app=myapp,version=${NEW_VERSION} -o jsonpath='{.items[0].metadata.name}')
  kubectl port-forward $NEW_POD 8080:3000 &
  PF_PID=$!
  sleep 5

  # Smoke test
  if curl -f http://localhost:8080/health; then
    echo "Smoke tests passed"
  else
    echo "Smoke tests failed, aborting switch"
    kill $PF_PID
    exit 1
  fi
  kill $PF_PID

  # Switch traffic
  echo "Switching traffic to $NEW_VERSION..."
  kubectl patch service app-service -p "{\"spec\":{\"selector\":{\"version\":\"${NEW_VERSION}\"}}}"

  # Monitor for 5 minutes
  echo "Monitoring new version for 5 minutes..."
  sleep 300

  # Check error rates
  ERROR_RATE=$(curl -s "http://prometheus:9090/api/v1/query?query=rate(http_requests_total{status=~\"5..\"}[5m])" | jq -r '.data.result[0].value[1]')

  if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
    echo "High error rate detected: $ERROR_RATE, rolling back..."
    kubectl patch service app-service -p "{\"spec\":{\"selector\":{\"version\":\"${CURRENT_VERSION}\"}}}"
    exit 1
  fi

  echo "Deployment successful! Traffic switched to $NEW_VERSION"
  echo "Old version ($CURRENT_VERSION) still running. Scale down manually when confident."
  ```
```

## Swarm Integration

### Hierarchical DevOps Team

```javascript
// DevOps lead coordinates specialized engineers
[Message - Hierarchical DevOps Team]:
  Bash "npx claude-flow@alpha swarm init --topology hierarchical --max-agents 12"

  Task("DevOps Lead", "Coordinate all DevOps activities. Plan infrastructure, assign tasks, monitor progress, ensure best practices. Report to memory 'devops/status'.", "devops")

[Message - Specialized Teams]:
  // Infrastructure Team
  Task("Infrastructure Lead", "Coordinate infrastructure provisioning. Report to DevOps Lead. Manage cloud resources, networking, security groups.", "devops")
  Task("Cloud Engineer", "Provision AWS resources using Terraform. VPC, subnets, EKS, RDS, ElastiCache. Report to Infrastructure Lead. Store at 'infrastructure/terraform/'.", "devops")
  Task("Network Engineer", "Configure networking: VPC peering, security groups, NACLs, VPN, DNS. Report to Infrastructure Lead. Store at 'infrastructure/networking/'.", "devops")

  // Container & Orchestration Team
  Task("Container Lead", "Coordinate containerization and orchestration. Report to DevOps Lead. Manage Docker and Kubernetes.", "devops")
  Task("Docker Engineer", "Create optimized Dockerfiles. Multi-stage builds, security scanning, image optimization. Report to Container Lead. Store at 'docker/'.", "devops")
  Task("Kubernetes Engineer", "Create and maintain K8s manifests. Deployments, services, ingress, HPA. Report to Container Lead. Store at 'k8s/'.", "devops")

  // CI/CD Team
  Task("CI/CD Lead", "Coordinate pipeline development. Report to DevOps Lead. Manage build and deployment automation.", "cicd-engineer")
  Task("Pipeline Engineer", "Implement GitHub Actions pipelines. Build, test, security scan, deploy. Report to CI/CD Lead. Store at '.github/workflows/'.", "cicd-engineer")
  Task("Release Engineer", "Implement release management. Versioning, changelog generation, artifact management. Report to CI/CD Lead.", "devops")

  // Monitoring & Observability Team
  Task("Observability Lead", "Coordinate monitoring and logging. Report to DevOps Lead. Ensure comprehensive observability.", "devops")
  Task("Metrics Engineer", "Setup Prometheus + Grafana. Create dashboards and alerts. Report to Observability Lead. Store at 'monitoring/'.", "devops")
  Task("Logging Engineer", "Setup ELK stack. Configure log aggregation and retention. Report to Observability Lead. Store at 'logging/'.", "devops")

  // Security & Compliance Team
  Task("Security Lead", "Coordinate security implementation. Report to DevOps Lead. Ensure compliance and security best practices.", "security-review")
  Task("Security Scanner", "Implement security scanning. Snyk, Trivy, OWASP ZAP. Integrate with CI/CD. Report to Security Lead.", "security-review")
```

## Specialized Examples

### Example 1: Complete AWS EKS Deployment with Terraform

```javascript
[Message 1 - Terraform Infrastructure]:
  Write "infrastructure/terraform/main.tf":
  ```hcl
  terraform {
    required_version = ">= 1.0"

    required_providers {
      aws = {
        source  = "hashicorp/aws"
        version = "~> 5.0"
      }
    }

    backend "s3" {
      bucket         = "myapp-terraform-state"
      key            = "production/terraform.tfstate"
      region         = "us-east-1"
      encrypt        = true
      dynamodb_table = "terraform-state-lock"
    }
  }

  provider "aws" {
    region = var.aws_region
  }

  # VPC
  module "vpc" {
    source  = "terraform-aws-modules/vpc/aws"
    version = "~> 5.0"

    name = "${var.environment}-vpc"
    cidr = "10.0.0.0/16"

    azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
    private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
    public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

    enable_nat_gateway = true
    enable_vpn_gateway = false
    enable_dns_hostnames = true
    enable_dns_support   = true

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # EKS Cluster
  module "eks" {
    source  = "terraform-aws-modules/eks/aws"
    version = "~> 19.0"

    cluster_name    = "${var.environment}-eks-cluster"
    cluster_version = "1.28"

    vpc_id     = module.vpc.vpc_id
    subnet_ids = module.vpc.private_subnets

    cluster_endpoint_public_access = true

    eks_managed_node_groups = {
      general = {
        desired_size = 3
        min_size     = 2
        max_size     = 10

        instance_types = ["t3.medium"]
        capacity_type  = "ON_DEMAND"

        labels = {
          role = "general"
        }

        tags = {
          Environment = var.environment
        }
      }

      spot = {
        desired_size = 2
        min_size     = 0
        max_size     = 5

        instance_types = ["t3.medium", "t3a.medium"]
        capacity_type  = "SPOT"

        labels = {
          role = "spot"
        }

        taints = [{
          key    = "spot"
          value  = "true"
          effect = "NoSchedule"
        }]
      }
    }

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # RDS PostgreSQL
  module "rds" {
    source  = "terraform-aws-modules/rds/aws"
    version = "~> 6.0"

    identifier = "${var.environment}-postgresql"

    engine               = "postgres"
    engine_version       = "15.4"
    family               = "postgres15"
    major_engine_version = "15"
    instance_class       = "db.t3.medium"

    allocated_storage     = 100
    max_allocated_storage = 500

    db_name  = "myapp"
    username = "dbadmin"
    port     = 5432

    multi_az               = true
    db_subnet_group_name   = module.vpc.database_subnet_group
    vpc_security_group_ids = [aws_security_group.rds.id]

    maintenance_window = "Mon:00:00-Mon:03:00"
    backup_window      = "03:00-06:00"

    backup_retention_period = 30
    skip_final_snapshot     = false
    deletion_protection     = true

    enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # ElastiCache Redis
  module "redis" {
    source  = "terraform-aws-modules/elasticache/aws"
    version = "~> 1.0"

    cluster_id           = "${var.environment}-redis"
    engine               = "redis"
    engine_version       = "7.0"
    node_type            = "cache.t3.medium"
    num_cache_nodes      = 3
    parameter_group_name = "default.redis7"

    subnet_group_name  = module.vpc.elasticache_subnet_group_name
    security_group_ids = [aws_security_group.redis.id]

    automatic_failover_enabled = true
    multi_az_enabled          = true

    at_rest_encryption_enabled = true
    transit_encryption_enabled = true

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # S3 Bucket for Assets
  module "s3" {
    source  = "terraform-aws-modules/s3-bucket/aws"
    version = "~> 3.0"

    bucket = "${var.environment}-assets"

    versioning = {
      enabled = true
    }

    lifecycle_rule = [
      {
        id      = "delete-old-versions"
        enabled = true

        noncurrent_version_expiration = {
          days = 90
        }
      }
    ]

    server_side_encryption_configuration = {
      rule = {
        apply_server_side_encryption_by_default = {
          sse_algorithm = "AES256"
        }
      }
    }

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # CloudFront Distribution
  module "cloudfront" {
    source  = "terraform-aws-modules/cloudfront/aws"
    version = "~> 3.0"

    aliases = ["assets.${var.domain_name}"]

    comment             = "${var.environment} CDN"
    enabled             = true
    is_ipv6_enabled     = true
    price_class         = "PriceClass_100"
    retain_on_delete    = false
    wait_for_deployment = false

    origin = {
      s3 = {
        domain_name = module.s3.s3_bucket_bucket_regional_domain_name
        origin_access_control = {
          signing_behavior = "always"
          signing_protocol = "sigv4"
        }
      }
    }

    default_cache_behavior = {
      target_origin_id       = "s3"
      viewer_protocol_policy = "redirect-to-https"

      allowed_methods = ["GET", "HEAD", "OPTIONS"]
      cached_methods  = ["GET", "HEAD"]
      compress        = true
      query_string    = false
    }

    viewer_certificate = {
      acm_certificate_arn = aws_acm_certificate.main.arn
      ssl_support_method  = "sni-only"
    }

    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }

  # Security Groups
  resource "aws_security_group" "rds" {
    name        = "${var.environment}-rds-sg"
    description = "Security group for RDS"
    vpc_id      = module.vpc.vpc_id

    ingress {
      from_port   = 5432
      to_port     = 5432
      protocol    = "tcp"
      cidr_blocks = module.vpc.private_subnets_cidr_blocks
    }

    tags = {
      Name        = "${var.environment}-rds-sg"
      Environment = var.environment
    }
  }

  resource "aws_security_group" "redis" {
    name        = "${var.environment}-redis-sg"
    description = "Security group for Redis"
    vpc_id      = module.vpc.vpc_id

    ingress {
      from_port   = 6379
      to_port     = 6379
      protocol    = "tcp"
      cidr_blocks = module.vpc.private_subnets_cidr_blocks
    }

    tags = {
      Name        = "${var.environment}-redis-sg"
      Environment = var.environment
    }
  }

  # Outputs
  output "eks_cluster_endpoint" {
    value = module.eks.cluster_endpoint
  }

  output "rds_endpoint" {
    value = module.rds.db_instance_endpoint
  }

  output "redis_endpoint" {
    value = module.redis.primary_endpoint_address
  }

  output "s3_bucket_name" {
    value = module.s3.s3_bucket_id
  }

  output "cloudfront_distribution_id" {
    value = module.cloudfront.cloudfront_distribution_id
  }
  ```

  Write "infrastructure/terraform/variables.tf":
  ```hcl
  variable "aws_region" {
    description = "AWS region"
    type        = string
    default     = "us-east-1"
  }

  variable "environment" {
    description = "Environment name"
    type        = string
  }

  variable "domain_name" {
    description = "Domain name for the application"
    type        = string
  }
  ```

[Message 2 - Deployment]:
  Bash "cd infrastructure/terraform && terraform init && terraform plan -var-file=production.tfvars && terraform apply -var-file=production.tfvars -auto-approve"
```

### Example 2: Complete CI/CD Pipeline with GitHub Actions

```javascript
[Message - GitHub Actions Pipeline]:
  Write ".github/workflows/deploy.yml":
  ```yaml
  name: Build, Test, and Deploy

  on:
    push:
      branches: [main, develop]
    pull_request:
      branches: [main]

  env:
    AWS_REGION: us-east-1
    EKS_CLUSTER_NAME: production-eks-cluster
    ECR_REPOSITORY: myapp

  jobs:
    # Job 1: Run Tests
    test:
      runs-on: ubuntu-latest

      services:
        postgres:
          image: postgres:15
          env:
            POSTGRES_PASSWORD: postgres
            POSTGRES_DB: test_db
          options: >-
            --health-cmd pg_isready
            --health-interval 10s
            --health-timeout 5s
            --health-retries 5
          ports:
            - 5432:5432

        redis:
          image: redis:7
          options: >-
            --health-cmd "redis-cli ping"
            --health-interval 10s
            --health-timeout 5s
            --health-retries 5
          ports:
            - 6379:6379

      steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Setup Node.js
          uses: actions/setup-node@v4
          with:
            node-version: '18'
            cache: 'npm'

        - name: Install dependencies
          run: npm ci

        - name: Run linter
          run: npm run lint

        - name: Run unit tests
          run: npm test -- --coverage
          env:
            DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
            REDIS_URL: redis://localhost:6379

        - name: Upload coverage
          uses: codecov/codecov-action@v3
          with:
            files: ./coverage/lcov.info

        - name: Run integration tests
          run: npm run test:integration
          env:
            DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
            REDIS_URL: redis://localhost:6379

    # Job 2: Security Scanning
    security:
      runs-on: ubuntu-latest
      needs: test

      steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Run Snyk to check for vulnerabilities
          uses: snyk/actions/node@master
          env:
            SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
          with:
            command: test

        - name: Run OWASP Dependency Check
          uses: dependency-check/Dependency-Check_Action@main
          with:
            project: 'myapp'
            path: '.'
            format: 'HTML'

        - name: Upload dependency check results
          uses: actions/upload-artifact@v3
          with:
            name: dependency-check-report
            path: dependency-check-report.html

    # Job 3: Build and Push Docker Image
    build:
      runs-on: ubuntu-latest
      needs: [test, security]
      if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'

      outputs:
        image-tag: ${{ steps.meta.outputs.tags }}

      steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Configure AWS credentials
          uses: aws-actions/configure-aws-credentials@v4
          with:
            aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
            aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
            aws-region: ${{ env.AWS_REGION }}

        - name: Login to Amazon ECR
          id: login-ecr
          uses: aws-actions/amazon-ecr-login@v2

        - name: Extract metadata
          id: meta
          uses: docker/metadata-action@v5
          with:
            images: ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}
            tags: |
              type=ref,event=branch
              type=ref,event=pr
              type=semver,pattern={{version}}
              type=semver,pattern={{major}}.{{minor}}
              type=sha,prefix={{branch}}-

        - name: Set up Docker Buildx
          uses: docker/setup-buildx-action@v3

        - name: Build and push Docker image
          uses: docker/build-push-action@v5
          with:
            context: .
            push: true
            tags: ${{ steps.meta.outputs.tags }}
            labels: ${{ steps.meta.outputs.labels }}
            cache-from: type=gha
            cache-to: type=gha,mode=max

        - name: Scan Docker image with Trivy
          uses: aquasecurity/trivy-action@master
          with:
            image-ref: ${{ steps.meta.outputs.tags }}
            format: 'sarif'
            output: 'trivy-results.sarif'

        - name: Upload Trivy results to GitHub Security
          uses: github/codeql-action/upload-sarif@v2
          with:
            sarif_file: 'trivy-results.sarif'

    # Job 4: Deploy to Staging
    deploy-staging:
      runs-on: ubuntu-latest
      needs: build
      if: github.ref == 'refs/heads/develop'
      environment:
        name: staging
        url: https://staging.myapp.com

      steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Configure AWS credentials
          uses: aws-actions/configure-aws-credentials@v4
          with:
            aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
            aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
            aws-region: ${{ env.AWS_REGION }}

        - name: Update kubeconfig
          run: |
            aws eks update-kubeconfig --name staging-eks-cluster --region ${{ env.AWS_REGION }}

        - name: Deploy to Kubernetes
          run: |
            kubectl set image deployment/myapp myapp=${{ needs.build.outputs.image-tag }} -n staging
            kubectl rollout status deployment/myapp -n staging

        - name: Run smoke tests
          run: |
            npm ci
            npm run test:smoke -- --base-url=https://staging.myapp.com

    # Job 5: Deploy to Production
    deploy-production:
      runs-on: ubuntu-latest
      needs: build
      if: github.ref == 'refs/heads/main'
      environment:
        name: production
        url: https://myapp.com

      steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Configure AWS credentials
          uses: aws-actions/configure-aws-credentials@v4
          with:
            aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
            aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
            aws-region: ${{ env.AWS_REGION }}

        - name: Update kubeconfig
          run: |
            aws eks update-kubeconfig --name ${{ env.EKS_CLUSTER_NAME }} --region ${{ env.AWS_REGION }}

        - name: Deploy to Kubernetes (Blue-Green)
          run: |
            # Deploy green version
            kubectl apply -f k8s/green-deployment.yaml
            kubectl rollout status deployment/myapp-green -n production

            # Run smoke tests against green
            GREEN_POD=$(kubectl get pod -l app=myapp,version=green -n production -o jsonpath='{.items[0].metadata.name}')
            kubectl port-forward $GREEN_POD 8080:3000 -n production &
            PF_PID=$!
            sleep 5

            curl -f http://localhost:8080/health || (kill $PF_PID && exit 1)
            kill $PF_PID

            # Switch traffic to green
            kubectl patch service myapp-service -n production -p '{"spec":{"selector":{"version":"green"}}}'

            # Monitor for 5 minutes
            echo "Monitoring new deployment..."
            sleep 300

            # If successful, scale down blue
            kubectl scale deployment/myapp-blue -n production --replicas=1

        - name: Notify deployment
          uses: 8398a7/action-slack@v3
          with:
            status: ${{ job.status }}
            text: 'Production deployment completed!'
            webhook_url: ${{ secrets.SLACK_WEBHOOK }}
          if: always()
  ```
```

### Example 3: Monitoring Setup with Prometheus and Grafana

```javascript
[Message - Monitoring Stack]:
  Write "infrastructure/k8s/monitoring/prometheus.yaml":
  ```yaml
  apiVersion: v1
  kind: Namespace
  metadata:
    name: monitoring

  ---
  apiVersion: v1
  kind: ServiceAccount
  metadata:
    name: prometheus
    namespace: monitoring

  ---
  apiVersion: rbac.authorization.k8s.io/v1
  kind: ClusterRole
  metadata:
    name: prometheus
  rules:
  - apiGroups: [""]
    resources:
    - nodes
    - nodes/proxy
    - services
    - endpoints
    - pods
    verbs: ["get", "list", "watch"]
  - apiGroups:
    - extensions
    resources:
    - ingresses
    verbs: ["get", "list", "watch"]

  ---
  apiVersion: rbac.authorization.k8s.io/v1
  kind: ClusterRoleBinding
  metadata:
    name: prometheus
  roleRef:
    apiGroup: rbac.authorization.k8s.io
    kind: ClusterRole
    name: prometheus
  subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring

  ---
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: prometheus-config
    namespace: monitoring
  data:
    prometheus.yml: |
      global:
        scrape_interval: 15s
        evaluation_interval: 15s

      alerting:
        alertmanagers:
        - static_configs:
          - targets:
            - alertmanager:9093

      rule_files:
        - /etc/prometheus/rules/*.yml

      scrape_configs:
        - job_name: 'prometheus'
          static_configs:
            - targets: ['localhost:9090']

        - job_name: 'kubernetes-apiservers'
          kubernetes_sd_configs:
          - role: endpoints
          scheme: https
          tls_config:
            ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
          bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
          relabel_configs:
          - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
            action: keep
            regex: default;kubernetes;https

        - job_name: 'kubernetes-nodes'
          kubernetes_sd_configs:
          - role: node
          scheme: https
          tls_config:
            ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
          bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
          relabel_configs:
          - action: labelmap
            regex: __meta_kubernetes_node_label_(.+)

        - job_name: 'kubernetes-pods'
          kubernetes_sd_configs:
          - role: pod
          relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
            action: replace
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
            target_label: __address__
          - action: labelmap
            regex: __meta_kubernetes_pod_label_(.+)
          - source_labels: [__meta_kubernetes_namespace]
            action: replace
            target_label: kubernetes_namespace
          - source_labels: [__meta_kubernetes_pod_name]
            action: replace
            target_label: kubernetes_pod_name

    alert-rules.yml: |
      groups:
      - name: application
        interval: 30s
        rules:
        - alert: HighErrorRate
          expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High error rate detected"
            description: "Error rate is {{ $value }} for {{ $labels.instance }}"

        - alert: HighMemoryUsage
          expr: (container_memory_usage_bytes / container_spec_memory_limit_bytes) > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage"
            description: "Memory usage is above 90% for {{ $labels.pod }}"

        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Pod is crash looping"
            description: "Pod {{ $labels.pod }} is crash looping"

  ---
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: prometheus
    namespace: monitoring
  spec:
    replicas: 1
    selector:
      matchLabels:
        app: prometheus
    template:
      metadata:
        labels:
          app: prometheus
      spec:
        serviceAccountName: prometheus
        containers:
        - name: prometheus
          image: prom/prometheus:v2.47.0
          args:
            - '--config.file=/etc/prometheus/prometheus.yml'
            - '--storage.tsdb.path=/prometheus'
            - '--storage.tsdb.retention.time=30d'
          ports:
          - containerPort: 9090
          volumeMounts:
          - name: config
            mountPath: /etc/prometheus
          - name: storage
            mountPath: /prometheus
          resources:
            requests:
              memory: "512Mi"
              cpu: "500m"
            limits:
              memory: "2Gi"
              cpu: "1000m"
        volumes:
        - name: config
          configMap:
            name: prometheus-config
        - name: storage
          persistentVolumeClaim:
            claimName: prometheus-pvc

  ---
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: prometheus-pvc
    namespace: monitoring
  spec:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 50Gi

  ---
  apiVersion: v1
  kind: Service
  metadata:
    name: prometheus
    namespace: monitoring
  spec:
    selector:
      app: prometheus
    ports:
    - port: 9090
      targetPort: 9090
  ```

  Write "infrastructure/k8s/monitoring/grafana.yaml":
  ```yaml
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: grafana-datasources
    namespace: monitoring
  data:
    prometheus.yaml: |
      apiVersion: 1
      datasources:
      - name: Prometheus
        type: prometheus
        access: proxy
        url: http://prometheus:9090
        isDefault: true

  ---
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: grafana
    namespace: monitoring
  spec:
    replicas: 1
    selector:
      matchLabels:
        app: grafana
    template:
      metadata:
        labels:
          app: grafana
      spec:
        containers:
        - name: grafana
          image: grafana/grafana:10.1.0
          ports:
          - containerPort: 3000
          env:
          - name: GF_SECURITY_ADMIN_PASSWORD
            valueFrom:
              secretKeyRef:
                name: grafana-secrets
                key: admin-password
          volumeMounts:
          - name: datasources
            mountPath: /etc/grafana/provisioning/datasources
          - name: storage
            mountPath: /var/lib/grafana
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
        volumes:
        - name: datasources
          configMap:
            name: grafana-datasources
        - name: storage
          persistentVolumeClaim:
            claimName: grafana-pvc

  ---
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: grafana-pvc
    namespace: monitoring
  spec:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 10Gi

  ---
  apiVersion: v1
  kind: Service
  metadata:
    name: grafana
    namespace: monitoring
  spec:
    selector:
      app: grafana
    ports:
    - port: 80
      targetPort: 3000
    type: LoadBalancer
  ```
```

## Best Practices

### 1. Infrastructure as Code

Always use IaC tools (Terraform, CloudFormation):

```javascript
// CORRECT: Version controlled infrastructure
infrastructure/
  terraform/
    main.tf
    variables.tf
    outputs.tf
    backend.tf
  k8s/
    base/
    overlays/
      staging/
      production/

// WRONG: Manual infrastructure changes in console
```

### 2. Immutable Infrastructure

Deploy new versions, don't modify existing:

```javascript
// CORRECT: Blue-Green or Rolling Updates
Deploy new version -> Test -> Switch traffic -> Remove old

// WRONG: SSH into server and modify
SSH -> edit config -> restart service
```

### 3. Secrets Management

Never hardcode secrets:

```javascript
// CORRECT: Use secrets management
- AWS Secrets Manager
- Kubernetes Secrets
- External Secrets Operator

// WRONG: Hardcoded in code or config files
DATABASE_PASSWORD=mysecretpassword
```

## Tool Justification

### Why Kubernetes?

1. **Orchestration**: Automatic scaling, healing, rollouts
2. **Portability**: Cloud-agnostic deployment
3. **Ecosystem**: Rich tooling and community
4. **Production-Ready**: Battle-tested at scale

### Why Terraform?

1. **Multi-Cloud**: Works with AWS, GCP, Azure
2. **Declarative**: Describe desired state
3. **State Management**: Track infrastructure changes
4. **Modularity**: Reusable modules

### Why CI/CD?

1. **Automation**: Remove manual errors
2. **Speed**: Fast, reliable deployments
3. **Quality**: Automated testing before deployment
4. **Rollback**: Easy rollback on failures

## Summary

The **DevOps Agent** ensures smooth, reliable deployments through:

- **Infrastructure as Code**: Version-controlled, reproducible infrastructure
- **CI/CD Automation**: Automated build, test, deploy pipelines
- **Container Orchestration**: Scalable, resilient application deployment
- **Comprehensive Monitoring**: Full observability of production systems
- **Security Best Practices**: Secure deployments and configurations
- **Zero-Downtime Deployments**: Blue-green and rolling update strategies

Use this agent to take code from development to production with confidence and reliability.