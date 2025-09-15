# High Level Architecture

## Technical Summary

FormBlockBuilder employs a **monolith fullstack architecture** with Angular 18+ frontend and Express.js backend, deployed as containerized services with PostgreSQL for data persistence. The frontend utilizes Angular CDK for drag-and-drop functionality and standalone component architecture for future npm distribution, while the backend provides RESTful APIs with JWT authentication and JSON schema-based form processing. The system integrates GDPR compliance at the data layer and optimizes for mobile-first social media distribution across Facebook, Instagram, Twitter, TikTok, and email campaigns. **Deployment targets containerized environments** (Docker) with cloud-agnostic configuration supporting AWS, Azure, GCP, or on-premises infrastructure, achieving the PRD's goal of professional form creation in 20-30 minutes versus current 2-3 hour workflows.

## Platform and Infrastructure Choice

Based on PRD requirements for rapid development, social media optimization, and component distribution:

**Option 1: AWS Full Stack (Recommended)**
- **Pros:** Comprehensive service ecosystem, excellent Docker support via ECS/Fargate, RDS PostgreSQL managed service, CloudFront CDN for global form delivery, mature CI/CD with CodePipeline
- **Cons:** Vendor lock-in, cost complexity at scale
- **Best For:** Production scalability and enterprise features

**Option 2: Vercel + Supabase**
- **Pros:** Excellent Angular deployment, instant scaling, integrated auth, simplified development workflow
- **Cons:** Limited backend customization, potential vendor lock-in for complex GDPR requirements
- **Best For:** Rapid MVP deployment

**Option 3: Azure Container Instances**
- **Pros:** Strong enterprise integration, competitive pricing, excellent TypeScript/Angular support
- **Cons:** Smaller ecosystem compared to AWS
- **Best For:** Enterprise customers or Microsoft ecosystem integration

**Recommendation: AWS Full Stack** for production readiness, with local Docker development environment.

**Platform:** AWS
**Key Services:** ECS Fargate (containers), RDS PostgreSQL, CloudFront CDN, ALB (load balancer), Route 53 (DNS)
**Deployment Host and Regions:** us-east-1 (primary), eu-west-1 (GDPR compliance)

## Repository Structure

**Structure:** Nx Monorepo
**Monorepo Tool:** Nx (Angular-optimized workspace management)
**Package Organization:** Apps (web, api) + Libraries (shared, ui-components) strategy

**Rationale:** Nx provides superior TypeScript workspace management, enables future component packaging as npm modules, and optimizes builds across Angular/Express.js. The monorepo approach facilitates shared TypeScript interfaces between frontend and backend while maintaining deployment flexibility.

## High Level Architecture Diagram

```mermaid
graph TB
    subgraph "User Access"
        User[Social Media Users]
        Builder[Form Builders]
    end

    subgraph "CDN/Edge"
        CF[CloudFront CDN]
    end

    subgraph "Application Layer"
        ALB[Application Load Balancer]
        subgraph "ECS Fargate Cluster"
            Web[Angular Frontend Container]
            API[Express.js Backend Container]
        end
    end

    subgraph "Data Layer"
        RDS[(PostgreSQL RDS)]
        S3[File Storage S3]
    end

    subgraph "External Services"
        Social[Social Media APIs]
        GDPR[GDPR Services]
    end

    User --> CF
    Builder --> CF
    CF --> ALB
    ALB --> Web
    ALB --> API
    Web --> API
    API --> RDS
    API --> S3
    API --> Social
    API --> GDPR
```

## Architectural Patterns

- **Jamstack Architecture:** Static Angular build with serverless-style APIs - _Rationale:_ Optimal performance for form delivery with CDN caching and global distribution
- **Component-Based UI:** Standalone Angular components with ViewEncapsulation - _Rationale:_ Enables future npm packaging and prevents style conflicts in external integrations
- **Repository Pattern:** Abstract data access through TypeORM repositories - _Rationale:_ Enables testing, future database migration flexibility, and clean separation of concerns
- **API Gateway Pattern:** Single ALB entry point with path-based routing - _Rationale:_ Centralized SSL termination, rate limiting, and monitoring
- **JSON Schema-Driven Architecture:** Forms stored as validated JSON with runtime interpretation - _Rationale:_ Maximum flexibility for form evolution without database schema changes
- **Reactive Forms Pattern:** Angular Reactive Forms for all form interactions - _Rationale:_ Type safety, validation control, and consistent state management
