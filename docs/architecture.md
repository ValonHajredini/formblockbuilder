# FormBlockBuilder Fullstack Architecture Document

## Introduction

This document outlines the complete fullstack architecture for **FormBlockBuilder**, a professional drag-and-drop form creation platform that eliminates technical barriers for social media marketers. The architecture covers both backend systems and frontend implementation, serving as the definitive guide for AI-driven development to ensure consistency across the entire technology stack.

This unified approach combines traditional backend and frontend concerns into a cohesive monolith architecture with standalone Angular components, streamlined for MVP deployment while enabling future component distribution and scaling.

### Starter Template or Existing Project

**Review of PRD and Technical Assumptions:**

The PRD specifies an Angular + Express.js + PostgreSQL monolith with specific technology preferences:
- Angular 18+ with Angular Material UI and CDK
- Express.js with TypeScript and JWT authentication
- PostgreSQL with TypeORM
- Docker containerization

**Recommended Starter Template Approach:**

Given the specific technology stack and drag-and-drop requirements, I recommend a **custom monorepo setup** rather than existing starters because:

1. **Angular CDK Requirements:** Most starters don't include CDK drag-and-drop configuration
2. **Standalone Component Architecture:** Need Angular 17+ standalone components for encapsulation
3. **Monolith with Component Distribution:** Unique requirement for packageable Angular components
4. **GDPR Integration:** Built-in compliance requires custom architecture

**Decision:** Custom monorepo setup with Nx as the build system for Angular/Express coordination and future component packaging.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-09-15 | v1.0 | Initial fullstack architecture creation | Winston (Architect) |

## High Level Architecture

### Technical Summary

FormBlockBuilder employs a **monolith fullstack architecture** with Angular 18+ frontend and Express.js backend, deployed as containerized services with PostgreSQL for data persistence. The frontend utilizes Angular CDK for drag-and-drop functionality and standalone component architecture for future npm distribution, while the backend provides RESTful APIs with JWT authentication and JSON schema-based form processing. The system integrates GDPR compliance at the data layer and optimizes for mobile-first social media distribution across Facebook, Instagram, Twitter, TikTok, and email campaigns. **Deployment targets containerized environments** (Docker) with cloud-agnostic configuration supporting AWS, Azure, GCP, or on-premises infrastructure, achieving the PRD's goal of professional form creation in 20-30 minutes versus current 2-3 hour workflows.

### Platform and Infrastructure Choice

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

### Repository Structure

**Structure:** Nx Monorepo
**Monorepo Tool:** Nx (Angular-optimized workspace management)
**Package Organization:** Apps (web, api) + Libraries (shared, ui-components) strategy

**Rationale:** Nx provides superior TypeScript workspace management, enables future component packaging as npm modules, and optimizes builds across Angular/Express.js. The monorepo approach facilitates shared TypeScript interfaces between frontend and backend while maintaining deployment flexibility.

### High Level Architecture Diagram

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

### Architectural Patterns

- **Jamstack Architecture:** Static Angular build with serverless-style APIs - _Rationale:_ Optimal performance for form delivery with CDN caching and global distribution
- **Component-Based UI:** Standalone Angular components with ViewEncapsulation - _Rationale:_ Enables future npm packaging and prevents style conflicts in external integrations
- **Repository Pattern:** Abstract data access through TypeORM repositories - _Rationale:_ Enables testing, future database migration flexibility, and clean separation of concerns
- **API Gateway Pattern:** Single ALB entry point with path-based routing - _Rationale:_ Centralized SSL termination, rate limiting, and monitoring
- **JSON Schema-Driven Architecture:** Forms stored as validated JSON with runtime interpretation - _Rationale:_ Maximum flexibility for form evolution without database schema changes
- **Reactive Forms Pattern:** Angular Reactive Forms for all form interactions - _Rationale:_ Type safety, validation control, and consistent state management

## Tech Stack

This is the DEFINITIVE technology selection for the entire project. Based on PRD requirements for Angular + Express.js + PostgreSQL monolith with drag-and-drop functionality, GDPR compliance, and component distribution capability.

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| Frontend Language | TypeScript | 5.2+ | Type-safe development across stack | Ensures consistency between frontend/backend, reduces runtime errors, enables better IDE support |
| Frontend Framework | Angular | 18+ | Professional component architecture | Standalone components for npm packaging, CDK for drag-and-drop, enterprise-grade features |
| UI Component Library | Angular Material | 18+ | Consistent, accessible UI components | WCAG AA compliance built-in, professional design system, extensive component library |
| State Management | Angular Signals | Native | Reactive state management | Built into Angular 18+, eliminates external dependencies, optimal performance |
| Backend Language | TypeScript | 5.2+ | Shared language across stack | Type sharing between frontend/backend, consistent development experience |
| Backend Framework | Express.js | 4.18+ | Flexible API development | Mature ecosystem, excellent TypeScript support, middleware pipeline for GDPR/security |
| API Style | REST | OpenAPI 3.0 | Standard HTTP APIs | Simple integration, excellent tooling, supports form submission workflows |
| Database | PostgreSQL | 15+ | Relational data with JSON support | ACID compliance for user data, JSON columns for form schemas, excellent TypeORM integration |
| Cache | Redis | 7+ | Session and API caching | JWT token blacklisting, form schema caching, rate limiting support |
| File Storage | AWS S3 | Latest | Scalable file uploads | Integration with form file uploads, CDN support, GDPR-compliant data location |
| Authentication | JWT + bcrypt | Latest | Stateless authentication | Scalable across containers, secure password hashing, supports token refresh |
| Frontend Testing | Jest + Testing Library | Latest | Component and unit testing | Angular-optimized testing, user-centric testing approach |
| Backend Testing | Jest + Supertest | Latest | API and integration testing | Consistent testing framework, excellent Express.js integration |
| E2E Testing | Playwright | Latest | Cross-browser automation | Better than Cypress for form testing, excellent mobile simulation |
| Build Tool | Nx | 17+ | Monorepo workspace management | Angular-optimized builds, shared library management, component packaging |
| Bundler | Webpack | Angular CLI | Production optimization | Built into Angular CLI, excellent optimization for component libraries |
| IaC Tool | CDK (TypeScript) | 2+ | Infrastructure as code | Type-safe infrastructure, excellent AWS integration, matches development language |
| CI/CD | GitHub Actions | Latest | Automated deployment pipeline | Free for open source, excellent Docker integration, AWS deployment actions |
| Monitoring | CloudWatch + Sentry | Latest | Application and error monitoring | AWS-native monitoring, excellent error tracking for Angular/Express |
| Logging | Winston + CloudWatch | Latest | Structured application logging | JSON logging format, AWS integration, GDPR audit trail support |
| CSS Framework | Angular Material + Custom | Latest | Consistent styling system | Material Design foundation with custom theming for brand flexibility |

## Data Models

Based on PRD requirements for user accounts, form management, GDPR compliance, and submission handling, I've identified the core business entities that will be shared between frontend and backend:

### User

**Purpose:** Represents form creators who build and manage forms through the platform

**Key Attributes:**
- id: string (UUID) - Primary identifier for user accounts
- email: string - Unique login identifier with validation
- passwordHash: string - Bcrypt-hashed password for security
- firstName: string - User's first name for personalization
- lastName: string - User's last name for personalization
- isEmailVerified: boolean - Email verification status for security
- gdprConsent: Date - Timestamp of GDPR consent acceptance
- createdAt: Date - Account creation timestamp
- updatedAt: Date - Last profile modification timestamp

#### TypeScript Interface

```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  firstName: string;
  lastName: string;
  isEmailVerified: boolean;
  gdprConsent: Date;
  createdAt: Date;
  updatedAt: Date;
}
```

#### Relationships

- One-to-many with Form (user owns multiple forms)
- One-to-many with FormSubmission (for GDPR data export)

### Form

**Purpose:** Represents the form definition including structure, styling, and configuration created by users

**Key Attributes:**
- id: string (UUID) - Unique form identifier for public URLs
- userId: string - Foreign key to User (form owner)
- title: string - Form display title
- description: string - Optional form description
- jsonSchema: object - Complete form structure and validation rules
- theme: object - Color, font, and styling configuration
- targetPlatforms: string[] - Selected social media platforms
- isPublished: boolean - Whether form is accessible via public URL
- gdprSettings: object - GDPR compliance configuration
- createdAt: Date - Form creation timestamp
- updatedAt: Date - Last modification timestamp

#### TypeScript Interface

```typescript
interface Form {
  id: string;
  userId: string;
  title: string;
  description?: string;
  jsonSchema: FormJsonSchema;
  theme: FormTheme;
  targetPlatforms: ('facebook' | 'instagram' | 'twitter' | 'tiktok' | 'email')[];
  isPublished: boolean;
  gdprSettings: GdprSettings;
  createdAt: Date;
  updatedAt: Date;
}

interface FormJsonSchema {
  version: string;
  fields: FormField[];
  conditionalLogic?: ConditionalRule[];
}

interface FormTheme {
  fontFamily: string;
  fontSize: number;
  textColor: string;
  backgroundColor: string;
  buttonColor: string;
  buttonTextColor: string;
}

interface GdprSettings {
  consentText: string;
  privacyPolicyUrl?: string;
  dataRetentionDays: number;
  collectsPersonalData: boolean;
}
```

#### Relationships

- Many-to-one with User (form belongs to user)
- One-to-many with FormSubmission (form receives submissions)

### FormSubmission

**Purpose:** Represents individual form responses submitted by end users

**Key Attributes:**
- id: string (UUID) - Unique submission identifier
- formId: string - Foreign key to Form
- submissionData: object - User-provided form data
- submitterIP: string - IP address for spam prevention
- userAgent: string - Browser information for analytics
- gdprConsent: boolean - Whether user provided GDPR consent
- submittedAt: Date - Submission timestamp

#### TypeScript Interface

```typescript
interface FormSubmission {
  id: string;
  formId: string;
  submissionData: Record<string, any>;
  submitterIP: string;
  userAgent: string;
  gdprConsent: boolean;
  submittedAt: Date;
}
```

#### Relationships

- Many-to-one with Form (submission belongs to form)
- References User indirectly through Form for GDPR exports

### FormField

**Purpose:** Represents individual form components within a form's JSON schema

**Key Attributes:**
- id: string - Unique field identifier within form
- type: string - Field type (text, email, select, etc.)
- label: string - User-visible field label
- placeholder: string - Field placeholder text
- required: boolean - Whether field is mandatory
- validation: object - Validation rules and error messages
- options: string[] - For select/radio/checkbox fields
- conditionalRules: object - Show/hide logic configuration

#### TypeScript Interface

```typescript
interface FormField {
  id: string;
  type: 'text' | 'email' | 'phone' | 'select' | 'checkbox' | 'radio' | 'file' | 'image' | 'rating' | 'textarea';
  label: string;
  placeholder?: string;
  required: boolean;
  validation: FieldValidation;
  options?: string[]; // For select, radio, checkbox
  conditionalRules?: ConditionalRule[];
}

interface FieldValidation {
  minLength?: number;
  maxLength?: number;
  pattern?: string;
  errorMessage?: string;
}

interface ConditionalRule {
  fieldId: string;
  condition: 'equals' | 'not_equals' | 'contains';
  value: string;
  action: 'show' | 'hide';
}
```

#### Relationships

- Embedded within Form's jsonSchema
- Referenced by ConditionalRule for logic dependencies

## API Specification

Based on the REST API style selected in the Tech Stack, I'm creating an OpenAPI 3.0 specification that covers all endpoints required for the form builder, form rendering, and submission processing workflows.

### REST API Specification

```yaml
openapi: 3.0.0
info:
  title: FormBlockBuilder API
  version: 1.0.0
  description: RESTful API for drag-and-drop form creation platform with GDPR compliance and social media optimization
servers:
  - url: https://api.formblockbuilder.com/v1
    description: Production API server
  - url: http://localhost:3000/api/v1
    description: Local development server

paths:
  # Authentication Endpoints
  /auth/register:
    post:
      summary: Register new user account
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password, firstName, lastName, gdprConsent]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
                firstName:
                  type: string
                lastName:
                  type: string
                gdprConsent:
                  type: boolean
      responses:
        201:
          description: User registered successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        400:
          $ref: '#/components/responses/ValidationError'

  /auth/login:
    post:
      summary: User authentication
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
      responses:
        200:
          description: Login successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        401:
          $ref: '#/components/responses/UnauthorizedError'

  /auth/refresh:
    post:
      summary: Refresh access token
      tags: [Authentication]
      security:
        - BearerAuth: []
      responses:
        200:
          description: Token refreshed successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TokenResponse'

  # Form Management Endpoints
  /forms:
    get:
      summary: Get user's forms with pagination
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
        - name: search
          in: query
          schema:
            type: string
      responses:
        200:
          description: Forms retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  forms:
                    type: array
                    items:
                      $ref: '#/components/schemas/Form'
                  pagination:
                    $ref: '#/components/schemas/Pagination'

    post:
      summary: Create new form
      tags: [Forms]
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateFormRequest'
      responses:
        201:
          description: Form created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

  /forms/{formId}:
    get:
      summary: Get specific form by ID
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: Form retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'
        404:
          $ref: '#/components/responses/NotFoundError'

    put:
      summary: Update form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateFormRequest'
      responses:
        200:
          description: Form updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

    delete:
      summary: Delete form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        204:
          description: Form deleted successfully

  /forms/{formId}/duplicate:
    post:
      summary: Duplicate existing form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        201:
          description: Form duplicated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

  # Public Form Rendering
  /public/forms/{formId}:
    get:
      summary: Get published form for public rendering
      tags: [Public]
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: Public form retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublicForm'
        404:
          $ref: '#/components/responses/NotFoundError'

  # Form Submissions
  /public/forms/{formId}/submit:
    post:
      summary: Submit form data
      tags: [Submissions]
      parameters:
        - $ref: '#/components/parameters/FormId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FormSubmissionRequest'
          multipart/form-data:
            schema:
              type: object
              properties:
                submissionData:
                  type: string
                  description: JSON stringified form data
                files:
                  type: array
                  items:
                    type: string
                    format: binary
      responses:
        201:
          description: Form submitted successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SubmissionResponse'
        400:
          $ref: '#/components/responses/ValidationError'

  /forms/{formId}/submissions:
    get:
      summary: Get form submissions with pagination
      tags: [Submissions]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        200:
          description: Submissions retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  submissions:
                    type: array
                    items:
                      $ref: '#/components/schemas/FormSubmission'
                  pagination:
                    $ref: '#/components/schemas/Pagination'

  /forms/{formId}/submissions/export:
    get:
      summary: Export form submissions as CSV
      tags: [Submissions]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: CSV export successful
          content:
            text/csv:
              schema:
                type: string

  # User Data Management (GDPR)
  /user/data-export:
    post:
      summary: Request complete user data export
      tags: [GDPR]
      security:
        - BearerAuth: []
      responses:
        202:
          description: Export request accepted
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                  exportId:
                    type: string

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    FormId:
      name: formId
      in: path
      required: true
      schema:
        type: string
        format: uuid

  schemas:
    AuthResponse:
      type: object
      properties:
        user:
          $ref: '#/components/schemas/User'
        tokens:
          $ref: '#/components/schemas/TokenResponse'

    TokenResponse:
      type: object
      properties:
        accessToken:
          type: string
        refreshToken:
          type: string
        expiresIn:
          type: integer

    User:
      type: object
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        firstName:
          type: string
        lastName:
          type: string
        isEmailVerified:
          type: boolean
        createdAt:
          type: string
          format: date-time

    Form:
      type: object
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        targetPlatforms:
          type: array
          items:
            type: string
            enum: [facebook, instagram, twitter, tiktok, email]
        isPublished:
          type: boolean
        gdprSettings:
          $ref: '#/components/schemas/GdprSettings'
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    PublicForm:
      type: object
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        gdprSettings:
          $ref: '#/components/schemas/GdprSettings'

    FormJsonSchema:
      type: object
      properties:
        version:
          type: string
        fields:
          type: array
          items:
            $ref: '#/components/schemas/FormField'
        conditionalLogic:
          type: array
          items:
            $ref: '#/components/schemas/ConditionalRule'

    FormField:
      type: object
      properties:
        id:
          type: string
        type:
          type: string
          enum: [text, email, phone, select, checkbox, radio, file, image, rating]
        label:
          type: string
        placeholder:
          type: string
        required:
          type: boolean
        validation:
          $ref: '#/components/schemas/FieldValidation'
        options:
          type: array
          items:
            type: string

    FieldValidation:
      type: object
      properties:
        minLength:
          type: integer
        maxLength:
          type: integer
        pattern:
          type: string
        errorMessage:
          type: string

    ConditionalRule:
      type: object
      properties:
        fieldId:
          type: string
        condition:
          type: string
          enum: [equals, not_equals, contains]
        value:
          type: string
        action:
          type: string
          enum: [show, hide]

    FormTheme:
      type: object
      properties:
        fontFamily:
          type: string
        fontSize:
          type: integer
        textColor:
          type: string
        backgroundColor:
          type: string
        buttonColor:
          type: string
        buttonTextColor:
          type: string

    GdprSettings:
      type: object
      properties:
        consentText:
          type: string
        privacyPolicyUrl:
          type: string
        dataRetentionDays:
          type: integer
        collectsPersonalData:
          type: boolean

    FormSubmission:
      type: object
      properties:
        id:
          type: string
          format: uuid
        submissionData:
          type: object
        submittedAt:
          type: string
          format: date-time
        gdprConsent:
          type: boolean

    CreateFormRequest:
      type: object
      required: [title]
      properties:
        title:
          type: string
        description:
          type: string
        targetPlatforms:
          type: array
          items:
            type: string
            enum: [facebook, instagram, twitter, tiktok, email]

    UpdateFormRequest:
      type: object
      properties:
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        targetPlatforms:
          type: array
          items:
            type: string
        isPublished:
          type: boolean

    FormSubmissionRequest:
      type: object
      required: [submissionData, gdprConsent]
      properties:
        submissionData:
          type: object
        gdprConsent:
          type: boolean

    SubmissionResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        message:
          type: string
        submittedAt:
          type: string
          format: date-time

    Pagination:
      type: object
      properties:
        page:
          type: integer
        limit:
          type: integer
        total:
          type: integer
        totalPages:
          type: integer

  responses:
    ValidationError:
      description: Validation error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                  message:
                    type: string
                  details:
                    type: object

    UnauthorizedError:
      description: Authentication required
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                    example: "UNAUTHORIZED"
                  message:
                    type: string
                    example: "Invalid credentials"

    NotFoundError:
      description: Resource not found
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                    example: "NOT_FOUND"
                  message:
                    type: string
                    example: "Form not found"
```

## Components

Based on the architectural patterns, tech stack, and data models, I've identified the major logical components across the fullstack system that provide clear separation of concerns and maintainable interfaces.

### Form Builder Engine

**Responsibility:** Core drag-and-drop form creation interface with real-time preview and component management

**Key Interfaces:**
- IFormBuilderService - Form schema manipulation and validation
- IComponentLibrary - Available form component definitions
- IDragDropHandler - Angular CDK drag-and-drop orchestration
- IPreviewRenderer - Real-time form preview generation

**Dependencies:** Angular CDK, Angular Material, FormSchemaService, ComponentRegistry

**Technology Stack:** Angular 18+ standalone components, Angular CDK drag-and-drop, Angular Reactive Forms for internal state management, ViewEncapsulation.ShadowDom for style isolation

### Form Schema Service

**Responsibility:** JSON schema validation, transformation, and versioning for form definitions

**Key Interfaces:**
- ISchemaValidator - JSON schema validation against form rules
- ISchemaTransformer - Convert between internal and storage formats
- IVersionManager - Handle schema migrations and compatibility

**Dependencies:** JSON Schema Validator, TypeScript interfaces from shared package

**Technology Stack:** Pure TypeScript service, JSON Schema validation library, shared type definitions for frontend/backend consistency

### Form Renderer Engine

**Responsibility:** Convert JSON schemas into functional Angular forms for public and preview use

**Key Interfaces:**
- IFormRenderer - Primary rendering service
- IFieldFactory - Dynamic component creation
- IValidationEngine - Real-time form validation
- IThemeApplicator - Dynamic theme application

**Dependencies:** Angular Reactive Forms, Angular Material components, shared type definitions

**Technology Stack:** Angular standalone components with dynamic component loading, Angular Reactive Forms for validation, CSS-in-JS for theme application

### Authentication Service

**Responsibility:** User authentication, JWT token management, and session handling

**Key Interfaces:**
- IAuthService - Login, register, token refresh operations
- ITokenManager - JWT creation, validation, and blacklisting
- IUserManager - User profile and account operations

**Dependencies:** bcrypt for password hashing, jsonwebtoken for JWT operations, Redis for token blacklisting

**Technology Stack:** Express.js middleware pipeline, JWT with refresh token strategy, bcrypt password hashing, Redis for session management

### Form Management API

**Responsibility:** CRUD operations for forms, user management, and form publishing workflow

**Key Interfaces:**
- IFormController - REST endpoint handlers
- IFormRepository - Database abstraction layer
- IPublishingService - Form publication and URL generation

**Dependencies:** Express.js router, TypeORM repositories, User and Form entities

**Technology Stack:** Express.js controllers with TypeScript, TypeORM for database operations, UUID generation for public URLs, middleware for authentication

### Submission Processing Service

**Responsibility:** Handle form submissions, validation, file uploads, and data storage

**Key Interfaces:**
- ISubmissionHandler - Process incoming form data
- IFileUploadManager - Handle S3 file upload operations
- IValidationEngine - Server-side form validation
- IGdprProcessor - GDPR compliance and consent handling

**Dependencies:** AWS S3 SDK, multer for file handling, form schema validation

**Technology Stack:** Express.js with multer middleware, AWS S3 for file storage, PostgreSQL for submission data, validation pipeline matching frontend rules

### Database Layer

**Responsibility:** Data persistence, relationship management, and query optimization

**Key Interfaces:**
- IUserRepository - User account operations
- IFormRepository - Form CRUD and querying
- ISubmissionRepository - Submission storage and retrieval
- IMigrationRunner - Database schema evolution

**Dependencies:** PostgreSQL database, TypeORM entity definitions

**Technology Stack:** TypeORM with PostgreSQL, JSON column types for flexible schema storage, connection pooling for performance, database migrations for schema evolution

### GDPR Compliance Service

**Responsibility:** Data protection, user rights management, and compliance reporting

**Key Interfaces:**
- IGdprManager - Central compliance operations
- IDataExporter - User data export functionality
- IConsentTracker - Consent management and audit trails
- IRetentionManager - Automated data retention policies

**Dependencies:** Database repositories, email service for notifications

**Technology Stack:** TypeScript service layer, PostgreSQL for audit trails, scheduled jobs for retention policies, CSV/JSON export functionality

### Component Diagrams

```mermaid
graph TB
    subgraph "Frontend Layer"
        FB[Form Builder Engine]
        FR[Form Renderer Engine]
        FS[Form Schema Service]
        AUTH_FE[Auth Guard Service]
    end

    subgraph "API Layer"
        API[Express.js API Gateway]
        AUTH_BE[Authentication Service]
        FORM_API[Form Management API]
        SUB_API[Submission Processing]
    end

    subgraph "Service Layer"
        GDPR[GDPR Compliance Service]
        FILE[File Upload Manager]
        VALID[Validation Engine]
    end

    subgraph "Data Layer"
        DB[Database Layer]
        REDIS[(Redis Cache)]
        S3[(AWS S3 Storage)]
    end

    FB --> FS
    FB --> FR
    FB --> AUTH_FE
    FR --> FS

    AUTH_FE --> AUTH_BE
    FB --> FORM_API
    FR --> SUB_API

    AUTH_BE --> DB
    AUTH_BE --> REDIS
    FORM_API --> DB
    SUB_API --> VALID
    SUB_API --> FILE
    SUB_API --> GDPR
    SUB_API --> DB

    GDPR --> DB
    FILE --> S3
    VALID --> FS

    API --> AUTH_BE
    API --> FORM_API
    API --> SUB_API
```

## External APIs

Based on PRD requirements for social media optimization, file uploads, email notifications, and GDPR compliance, I've identified the key external service integrations needed for FormBlockBuilder.

### AWS S3 API

- **Purpose:** Secure file and image upload storage for form submissions
- **Documentation:** https://docs.aws.amazon.com/s3/
- **Base URL(s):** https://s3.amazonaws.com, https://s3.{region}.amazonaws.com
- **Authentication:** AWS IAM credentials with S3 bucket policies
- **Rate Limits:** 3,500 PUT/COPY/POST/DELETE requests per second per prefix

**Key Endpoints Used:**
- `PUT /bucket-name/object-key` - Upload files directly from frontend
- `POST /bucket-name` - Multipart upload for large files
- `GET /bucket-name/object-key` - Retrieve uploaded files
- `DELETE /bucket-name/object-key` - Remove files (GDPR compliance)

**Integration Notes:** Presigned URL strategy for direct frontend uploads, lifecycle policies for automatic file cleanup, CORS configuration for cross-origin uploads from form domains

### SendGrid Email API

- **Purpose:** Transactional emails for user registration, password reset, and form submission notifications
- **Documentation:** https://docs.sendgrid.com/api-reference
- **Base URL(s):** https://api.sendgrid.com/v3
- **Authentication:** Bearer token authentication
- **Rate Limits:** 600 requests per minute for free tier, higher for paid plans

**Key Endpoints Used:**
- `POST /mail/send` - Send transactional emails
- `POST /templates` - Create email templates for notifications
- `GET /stats` - Track email delivery statistics
- `POST /suppression/unsubscribes` - Handle unsubscribe requests

**Integration Notes:** Template-based emails for consistency, webhook integration for delivery tracking, unsubscribe handling for GDPR compliance

### Open Graph Scraper API

- **Purpose:** Generate rich social media previews for shared form URLs
- **Documentation:** https://www.opengraph.io/documentation
- **Base URL(s):** https://opengraph.io/api/1.1/site
- **Authentication:** API key authentication
- **Rate Limits:** 1,000 requests per month for free tier

**Key Endpoints Used:**
- `GET /site/{url}` - Extract Open Graph meta data
- `POST /bulk` - Batch process multiple URLs

**Integration Notes:** Cache scraped data to minimize API calls, fallback to manual Open Graph tags for form URLs, integration with social platform optimization features

### reCAPTCHA v3 API

- **Purpose:** Spam protection for form submissions without user interaction
- **Documentation:** https://developers.google.com/recaptcha/docs/v3
- **Base URL(s):** https://www.google.com/recaptcha/api
- **Authentication:** Site key (public) and secret key (server-side verification)
- **Rate Limits:** 1,000 requests per minute per site

**Key Endpoints Used:**
- `POST /siteverify` - Verify reCAPTCHA tokens server-side
- JavaScript API for frontend token generation

**Integration Notes:** Score-based verification (0.0-1.0), configurable threshold per form, analytics integration for spam detection patterns

## Core Workflows

Key system workflows illustrating critical user journeys and component interactions, including both frontend and backend flows with error handling and external service integration.

### Form Creation Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant FB as Form Builder
    participant FS as Form Schema Service
    participant API as Form Management API
    participant DB as Database
    participant S3 as AWS S3

    U->>FB: Access form builder
    FB->>API: GET /forms (load existing forms)
    API->>DB: Query user forms
    DB-->>API: Return forms list
    API-->>FB: Forms data

    U->>FB: Create new form
    FB->>FS: Initialize empty schema
    FS-->>FB: Default form schema

    U->>FB: Drag component to canvas
    FB->>FS: Add field to schema
    FS->>FS: Validate schema structure
    FS-->>FB: Updated schema + preview data
    FB->>FB: Update live preview

    U->>FB: Configure field settings
    FB->>FS: Update field validation/properties
    FS-->>FB: Validated field configuration

    U->>FB: Apply theme changes
    FB->>FB: Update theme preview

    U->>FB: Save form
    FB->>API: POST /forms
    API->>API: Validate form data
    API->>DB: Store form + schema
    DB-->>API: Confirm save
    API-->>FB: Form saved confirmation
    FB-->>U: Success notification

    Note over U,S3: Error Handling
    API->>API: Validation fails
    API-->>FB: Error response
    FB-->>U: Validation error display
```

### Form Submission Workflow

```mermaid
sequenceDiagram
    participant EU as End User
    participant PF as Public Form
    participant API as Submission API
    participant VAL as Validation Engine
    participant S3 as AWS S3
    participant DB as Database
    participant GDPR as GDPR Service
    participant EMAIL as SendGrid

    EU->>PF: Access public form URL
    PF->>API: GET /public/forms/{id}
    API->>DB: Fetch published form
    DB-->>API: Form schema + theme
    API-->>PF: Form configuration
    PF->>PF: Render form with theme

    EU->>PF: Fill form fields
    PF->>PF: Real-time validation

    EU->>PF: Upload file (if applicable)
    PF->>S3: Direct upload via presigned URL
    S3-->>PF: Upload confirmation + file URL

    EU->>PF: Submit form
    PF->>API: POST /public/forms/{id}/submit
    API->>VAL: Validate submission data
    VAL->>VAL: Check required fields + formats

    alt Validation Success
        VAL-->>API: Validation passed
        API->>GDPR: Process GDPR consent
        GDPR->>DB: Store consent record
        API->>DB: Store submission data
        DB-->>API: Submission saved

        API->>EMAIL: Send notification email
        EMAIL-->>API: Email queued

        API-->>PF: Success response
        PF-->>EU: Thank you message
    else Validation Failed
        VAL-->>API: Validation errors
        API-->>PF: Error response
        PF-->>EU: Error display + retry
    end

    Note over EU,EMAIL: Async Processing
    EMAIL->>EMAIL: Process email queue
    EMAIL->>GDPR: Log email activity
```

## Database Schema

Transforming the conceptual data models into concrete PostgreSQL schema with performance optimizations, proper constraints, and GDPR compliance considerations.

```sql
-- Enable UUID extension for primary keys
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table with GDPR compliance
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    is_email_verified BOOLEAN DEFAULT FALSE,
    gdpr_consent TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT name_length CHECK (length(first_name) >= 1 AND length(last_name) >= 1)
);

-- Forms table with JSON schema storage
CREATE TABLE forms (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    json_schema JSONB NOT NULL,
    theme JSONB NOT NULL DEFAULT '{}',
    target_platforms TEXT[] DEFAULT '{}',
    is_published BOOLEAN DEFAULT FALSE,
    gdpr_settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT title_length CHECK (length(title) >= 1 AND length(title) <= 255),
    CONSTRAINT valid_platforms CHECK (
        target_platforms <@ ARRAY['facebook', 'instagram', 'twitter', 'tiktok', 'email']
    )
);

-- Form submissions table
CREATE TABLE form_submissions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    form_id UUID NOT NULL REFERENCES forms(id) ON DELETE CASCADE,
    submission_data JSONB NOT NULL,
    submitter_ip INET NOT NULL,
    user_agent TEXT,
    gdpr_consent BOOLEAN NOT NULL,
    submitted_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT submission_data_not_empty CHECK (jsonb_typeof(submission_data) = 'object')
);

-- Audit log for GDPR compliance
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(50) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT valid_action CHECK (action IN (
        'CREATE', 'READ', 'UPDATE', 'DELETE', 'LOGIN', 'LOGOUT', 'EXPORT_DATA'
    ))
);

-- JWT token blacklist for security
CREATE TABLE token_blacklist (
    jti UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_type VARCHAR(20) NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    blacklisted_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT valid_token_type CHECK (token_type IN ('access', 'refresh'))
);

-- File uploads tracking for GDPR and cleanup
CREATE TABLE file_uploads (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    form_id UUID REFERENCES forms(id) ON DELETE CASCADE,
    submission_id UUID REFERENCES form_submissions(id) ON DELETE CASCADE,
    original_filename VARCHAR(255) NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    s3_bucket VARCHAR(100) NOT NULL,
    file_size BIGINT NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    uploaded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Constraints
    CONSTRAINT file_size_positive CHECK (file_size > 0),
    CONSTRAINT filename_not_empty CHECK (length(original_filename) > 0)
);

-- Indexes for performance optimization
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);

CREATE INDEX idx_forms_user_id ON forms(user_id);
CREATE INDEX idx_forms_is_published ON forms(is_published);
CREATE INDEX idx_forms_created_at ON forms(created_at);
CREATE INDEX idx_forms_updated_at ON forms(updated_at);

-- GIN indexes for JSONB columns
CREATE INDEX idx_forms_json_schema ON forms USING gin(json_schema);
CREATE INDEX idx_forms_theme ON forms USING gin(theme);
CREATE INDEX idx_forms_gdpr_settings ON forms USING gin(gdpr_settings);

CREATE INDEX idx_submissions_form_id ON form_submissions(form_id);
CREATE INDEX idx_submissions_submitted_at ON form_submissions(submitted_at);
CREATE INDEX idx_submissions_ip ON form_submissions(submitter_ip);
CREATE INDEX idx_submissions_data ON form_submissions USING gin(submission_data);

CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
CREATE INDEX idx_audit_logs_resource ON audit_logs(resource_type, resource_id);

CREATE INDEX idx_token_blacklist_expires ON token_blacklist(expires_at);
CREATE INDEX idx_token_blacklist_user ON token_blacklist(user_id);

CREATE INDEX idx_file_uploads_form ON file_uploads(form_id);
CREATE INDEX idx_file_uploads_submission ON file_uploads(submission_id);
CREATE INDEX idx_file_uploads_s3_key ON file_uploads(s3_key);
```

## Frontend Architecture

Define frontend-specific architecture details based on Angular 18+ standalone components with drag-and-drop functionality, theming system, and component distribution capability.

### Component Architecture

#### Component Organization

```
src/
├── app/
│   ├── core/                          # Singleton services and guards
│   │   ├── auth/
│   │   │   ├── auth.guard.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.interceptor.ts
│   │   ├── api/
│   │   │   ├── api.service.ts
│   │   │   └── api.models.ts
│   │   └── layout/
│   │       ├── header.component.ts
│   │       └── sidebar.component.ts
│   ├── shared/                        # Reusable components and utilities
│   │   ├── components/
│   │   │   ├── ui/                    # Basic UI components
│   │   │   └── form-controls/         # Custom form controls
│   │   ├── directives/
│   │   └── pipes/
│   ├── features/                      # Feature modules
│   │   ├── dashboard/
│   │   ├── form-builder/
│   │   ├── form-renderer/
│   │   └── auth/
│   └── main.ts                        # Application bootstrap
```

#### Component Template

```typescript
import { Component, input, output, computed, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'app-form-field',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatButtonModule],
  template: `
    <div class="form-field" [class.required]="required()">
      <label [for]="fieldId()">{{ label() }}</label>
      <input
        [id]="fieldId()"
        [type]="fieldType()"
        [placeholder]="placeholder()"
        [formControl]="control()"
        (blur)="onBlur.emit($event)"
        (focus)="onFocus.emit($event)"
      />
      @if (errorMessage()) {
        <div class="error-message">{{ errorMessage() }}</div>
      }
    </div>
  `,
  styleUrls: ['./form-field.component.scss']
})
export class FormFieldComponent {
  // Inputs using new signal-based API
  label = input.required<string>();
  placeholder = input<string>('');
  fieldType = input<string>('text');
  required = input<boolean>(false);
  control = input.required<FormControl>();

  // Outputs
  onBlur = output<FocusEvent>();
  onFocus = output<FocusEvent>();

  // Computed properties
  fieldId = computed(() => `field-${Math.random().toString(36).substr(2, 9)}`);
  errorMessage = computed(() => {
    const control = this.control();
    if (control.invalid && control.touched) {
      return control.errors?.['required'] ? 'This field is required' :
             control.errors?.['email'] ? 'Please enter a valid email' :
             'Invalid input';
    }
    return null;
  });
}
```

### State Management Architecture

#### State Structure

```typescript
// State services using Angular Signals
@Injectable({
  providedIn: 'root'
})
export class UserStateService {
  private _currentUser = signal<User | null>(null);
  private _isAuthenticated = signal<boolean>(false);
  private _isLoading = signal<boolean>(false);

  // Read-only computed signals
  currentUser = this._currentUser.asReadonly();
  isAuthenticated = this._isAuthenticated.asReadonly();
  isLoading = this._isLoading.asReadonly();

  // Actions
  setUser(user: User) {
    this._currentUser.set(user);
    this._isAuthenticated.set(true);
  }

  clearUser() {
    this._currentUser.set(null);
    this._isAuthenticated.set(false);
  }
}
```

#### State Management Patterns

- **Signal-Based Reactivity:** Angular 18+ signals for fine-grained reactivity without zone.js overhead
- **Service-Based State:** Domain-specific state services rather than global state store
- **Computed Derived State:** Automatic state derivation using computed signals
- **Immutable Updates:** State mutations through signal setters for change detection optimization

### Routing Architecture

#### Route Organization

```
/                                      # Landing page redirect to /dashboard
├── /auth/
│   ├── /login                         # User authentication
│   ├── /register                      # User registration
│   └── /forgot-password               # Password reset
├── /dashboard                         # User dashboard (protected)
├── /forms/
│   ├── /new                          # Create new form (protected)
│   ├── /:id/edit                     # Edit existing form (protected)
│   ├── /:id/preview                  # Preview form (protected)
│   └── /:id/analytics               # Form analytics (protected)
├── /public/
│   └── /forms/:id                    # Public form rendering
├── /settings                          # User settings (protected)
└── /help                             # Help documentation
```

### Frontend Services Layer

#### API Client Setup

```typescript
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = environment.apiUrl;

  get<T>(endpoint: string): Observable<T> {
    return this.http.get<ApiResponse<T>>(`${this.baseUrl}${endpoint}`)
      .pipe(
        map(response => response.data),
        catchError(this.handleError)
      );
  }

  private handleError(error: HttpErrorResponse) {
    let errorMessage = 'An unexpected error occurred';

    if (error.error instanceof ErrorEvent) {
      errorMessage = error.error.message;
    } else {
      errorMessage = error.error?.error?.message ||
                   `Error ${error.status}: ${error.message}`;
    }

    return throwError(() => new Error(errorMessage));
  }
}
```

## Backend Architecture

Define backend-specific architecture details for Express.js API with TypeORM, JWT authentication, and GDPR compliance in a containerized monolith structure.

### Service Architecture

#### Controller/Route Organization

```
src/
├── controllers/                       # Request handlers
├── services/                          # Business logic layer
├── repositories/                      # Data access layer
├── middleware/                        # Express middleware
├── entities/                          # TypeORM entities
├── validators/                        # Request validation schemas
├── utils/                            # Utility functions
└── app.ts                           # Express application setup
```

#### Controller Template

```typescript
@controller('/api/v1/forms')
@injectable()
export class FormController {
  constructor(
    @inject('FormService') private formService: FormService
  ) {}

  @httpGet('/', authenticate)
  async getForms(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const userId = req.user!.id;
      const page = parseInt(req.query.page as string) || 1;
      const limit = parseInt(req.query.limit as string) || 10;

      const result = await this.formService.getUserForms(userId, {
        page,
        limit
      });

      const response: ApiResponse<{ forms: Form[]; pagination: any }> = {
        success: true,
        data: result,
        message: 'Forms retrieved successfully'
      };

      res.json(response);
    } catch (error) {
      next(error);
    }
  }
}
```

### Database Architecture

#### Data Access Layer

```typescript
@injectable()
export class FormRepository {
  private repository: Repository<Form>;

  constructor(
    @inject('DataSource') private dataSource: DataSource
  ) {
    this.repository = this.dataSource.getRepository(Form);
  }

  async findByUserId(
    userId: string,
    options: PaginationOptions
  ): Promise<PaginationResult<Form>> {
    const queryBuilder = this.repository
      .createQueryBuilder('form')
      .where('form.userId = :userId', { userId })
      .orderBy('form.updatedAt', 'DESC');

    const offset = (options.page - 1) * options.limit;
    queryBuilder.skip(offset).take(options.limit);

    const [forms, total] = await queryBuilder.getManyAndCount();

    return {
      data: forms,
      pagination: {
        page: options.page,
        limit: options.limit,
        total,
        totalPages: Math.ceil(total / options.limit)
      }
    };
  }
}
```

### Authentication and Authorization

#### Auth Flow

```mermaid
sequenceDiagram
    participant Client as Angular App
    participant API as Express API
    participant Auth as Auth Service
    participant DB as Database
    participant Redis as Redis Cache

    Client->>API: POST /auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Query user by email
    DB-->>Auth: User record
    Auth->>Auth: Verify password hash

    alt Valid Credentials
        Auth->>Auth: Generate JWT tokens
        Auth->>Redis: Store refresh token
        Auth-->>API: Access + refresh tokens
        API-->>Client: Authentication success
    else Invalid Credentials
        Auth-->>API: Authentication failed
        API-->>Client: 401 Unauthorized
    end
```

#### Middleware/Guards

```typescript
@injectable()
export class AuthMiddleware {
  authenticate = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ): Promise<void> => {
    try {
      const authHeader = req.headers.authorization;

      if (!authHeader || !authHeader.startsWith('Bearer ')) {
        throw new UnauthorizedError('No valid authorization header');
      }

      const token = authHeader.substring(7);
      const decoded = verify(token, process.env.JWT_SECRET!) as JwtPayload;

      const user = await this.userService.findById(decoded.sub);
      if (!user) {
        throw new UnauthorizedError('User not found');
      }

      req.user = {
        id: user.id,
        email: user.email,
        isEmailVerified: user.isEmailVerified
      };

      next();
    } catch (error) {
      res.status(401).json({
        success: false,
        error: {
          code: 'UNAUTHORIZED',
          message: 'Invalid or expired token'
        }
      });
    }
  };
}
```

## Unified Project Structure

Create a comprehensive Nx monorepo structure that accommodates both Angular frontend and Express.js backend with shared libraries, testing infrastructure, and deployment configuration.

```
formblockbuilder/
├── .github/                           # CI/CD workflows and templates
│   └── workflows/
│       ├── ci.yml                     # Continuous integration pipeline
│       ├── deploy-staging.yml         # Staging deployment workflow
│       └── deploy-production.yml      # Production deployment workflow
├── apps/                              # Application packages
│   ├── web/                           # Angular frontend application
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── core/               # Singleton services and guards
│   │   │   │   ├── shared/             # Reusable components and utilities
│   │   │   │   ├── features/           # Feature modules
│   │   │   │   └── main.ts             # Application bootstrap
│   │   │   ├── assets/                 # Static assets
│   │   │   └── styles.scss             # Global styles
│   │   ├── tests/                      # Frontend tests
│   │   └── project.json                # Nx project configuration
│   └── api/                            # Express.js backend application
│       ├── src/
│       │   ├── controllers/            # Request handlers
│       │   ├── services/               # Business logic layer
│       │   ├── repositories/           # Data access layer
│       │   ├── middleware/             # Express middleware
│       │   ├── entities/               # TypeORM entities
│       │   ├── migrations/             # Database migrations
│       │   ├── config/                 # Configuration files
│       │   ├── app.ts                  # Express application setup
│       │   └── server.ts               # Server entry point
│       ├── tests/                      # Backend tests
│       └── project.json                # Nx project configuration
├── libs/                              # Shared libraries
│   ├── shared/                        # Shared types and utilities
│   │   ├── src/
│   │   │   └── lib/
│   │   │       ├── types/              # Shared TypeScript interfaces
│   │   │       ├── constants/          # Shared constants
│   │   │       └── utils/              # Shared utility functions
│   │   └── project.json
│   ├── ui-components/                 # Shared UI component library
│   │   ├── src/
│   │   │   └── lib/
│   │   │       ├── components/
│   │   │       ├── directives/
│   │   │       └── services/
│   │   └── project.json
│   └── testing/                       # Shared testing utilities
│       ├── src/
│       │   └── lib/
│       │       ├── mocks/
│       │       ├── fixtures/
│       │       └── helpers/
│       └── project.json
├── tools/                             # Build and development tools
│   ├── scripts/
│   └── docker/
├── infrastructure/                    # Infrastructure as Code
│   ├── aws/
│   └── kubernetes/
├── docs/                              # Project documentation
│   ├── architecture.md               # This architecture document
│   ├── api/                          # API documentation
│   └── development/
├── nx.json                            # Nx workspace configuration
├── package.json                       # Root package.json with workspace deps
├── docker-compose.yml                 # Local development environment
└── README.md                          # Project overview and setup
```

## Development Workflow

Define the comprehensive development setup and workflow for the fullstack FormBlockBuilder application with local development environment, testing procedures, and deployment processes.

### Local Development Setup

#### Prerequisites

```bash
# Node.js 18+ with npm
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Docker and Docker Compose for local services
sudo apt-get update
sudo apt-get install -y docker.io docker-compose

# Nx CLI for workspace management
npm install -g @nx/cli

# PostgreSQL client tools for database management
sudo apt-get install -y postgresql-client
```

#### Initial Setup

```bash
# Clone repository and install dependencies
git clone git@github.com:ValonHajredini/formblockbuilder.git
cd formblockbuilder

# Install all workspace dependencies
npm install

# Copy environment configuration
cp .env.example .env.local

# Start local infrastructure services
docker-compose up -d postgres redis localstack

# Run database migrations
npm run migrate

# Seed database with development data
npm run seed

# Generate shared types
nx build shared

# Build shared UI components library
nx build ui-components
```

#### Development Commands

```bash
# Start all services in development mode
npm run dev

# Start frontend only (Angular dev server)
npm run dev:web

# Start backend only (Express with nodemon)
npm run dev:api

# Database operations
npm run migrate           # Run pending migrations
npm run seed             # Seed development data
npm run db:reset         # Reset database completely

# Testing commands
npm run test             # Run all tests
npm run test:unit        # Unit tests only
npm run test:e2e         # End-to-end tests only

# Build operations
nx build web             # Build frontend for production
nx build api             # Build backend for production
nx build-all             # Build all packages

# Linting and formatting
npm run lint             # Lint all projects
npm run format           # Format code with Prettier
```

### Environment Configuration

#### Required Environment Variables

```bash
# Frontend (.env.local for web app)
VITE_API_URL=http://localhost:3000/api/v1
VITE_PUBLIC_FORM_URL=http://localhost:3000/public
VITE_RECAPTCHA_SITE_KEY=your_recaptcha_site_key

# Backend (.env for API)
DATABASE_URL=postgresql://formbuilder:password@localhost:5432/formbuilder_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_super_secret_jwt_key_change_in_production
AWS_S3_BUCKET=formbuilder-uploads
SENDGRID_API_KEY=your_sendgrid_api_key
NODE_ENV=development
PORT=3000
```

## Deployment Architecture

Define deployment strategy and infrastructure configuration for production-ready FormBlockBuilder deployment on AWS with containerized applications.

### Deployment Strategy

**Frontend Deployment:**
- **Platform:** AWS CloudFront + S3
- **Build Command:** `nx build web --configuration=production`
- **Output Directory:** `dist/apps/web`
- **CDN/Edge:** CloudFront global edge locations with S3 origin

**Backend Deployment:**
- **Platform:** AWS ECS Fargate with Application Load Balancer
- **Build Command:** `nx build api --configuration=production && docker build`
- **Deployment Method:** Blue-green deployment with health checks

### CI/CD Pipeline

```yaml
name: Deploy FormBlockBuilder

on:
  push:
    branches: [main, staging]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test

      - name: Build applications
        run: |
          nx build web --configuration=production
          nx build api --configuration=production

  deploy-production:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production

    steps:
      - uses: actions/checkout@v4
      - name: Deploy to production
        run: |
          # Production deployment steps
          echo "Production deployment"
```

### Environments

| Environment | Frontend URL | Backend URL | Purpose |
|-------------|--------------|-------------|---------|
| Development | http://localhost:4200 | http://localhost:3000 | Local development |
| Staging | https://staging.formblockbuilder.com | https://api-staging.formblockbuilder.com | Pre-production testing |
| Production | https://formblockbuilder.com | https://api.formblockbuilder.com | Live environment |

## Security and Performance

### Security Requirements

**Frontend Security:**
- CSP Headers: `default-src 'self'; script-src 'self' 'unsafe-inline'`
- XSS Prevention: Angular's built-in sanitization + DOMPurify
- Secure Storage: Encrypted localStorage for JWT tokens

**Backend Security:**
- Input Validation: Joi schemas with strict validation
- Rate Limiting: 100 requests/minute per IP, 5 auth attempts per 15 minutes
- CORS Policy: Whitelist frontend domains only

**Authentication Security:**
- Token Storage: HttpOnly cookies for refresh tokens
- Session Management: JWT with 15-minute expiration
- Password Policy: Minimum 8 characters with complexity requirements

### Performance Optimization

**Frontend Performance:**
- Bundle Size Target: <500KB initial bundle
- Loading Strategy: Route-based lazy loading
- Caching Strategy: Service worker for static assets

**Backend Performance:**
- Response Time Target: <200ms for API endpoints
- Database Optimization: Query optimization, connection pooling
- Caching Strategy: Redis for session data and query results

## Testing Strategy

### Testing Pyramid

```
        E2E Tests (10%)
       /              \
    Integration Tests (20%)
   /                      \
Frontend Unit (35%)  Backend Unit (35%)
```

### Test Organization

#### Frontend Tests
```
apps/web/tests/
├── unit/                    # Component and service tests
├── integration/             # Feature workflow tests
└── e2e/                    # Full user journey tests
```

#### Backend Tests
```
apps/api/tests/
├── unit/                    # Service and repository tests
├── integration/             # API endpoint tests
└── e2e/                    # Complete API workflow tests
```

## Coding Standards

### Critical Fullstack Rules

- **Type Sharing:** Always define types in libs/shared and import from @formblockbuilder/shared
- **API Calls:** Never make direct HTTP calls - use the ApiService with proper error handling
- **Environment Variables:** Access only through config objects, never process.env directly
- **Error Handling:** All API routes must use the standard error handler
- **State Updates:** Never mutate state directly - use Angular signals and immutable patterns
- **Database Queries:** Always use repository pattern with TypeORM
- **Authentication:** Validate JWT tokens on every protected route
- **GDPR Compliance:** Log all data access, implement consent tracking

### Documentation Standards

**JSDoc Requirements:**
- **All public functions** must have JSDoc comments with description, parameters, return values, and examples
- **All public interfaces** must include JSDoc descriptions for each property
- **All public classes** must have class-level JSDoc with purpose and usage examples
- **All exported constants** must include JSDoc descriptions and usage context
- **Complex algorithms** must include JSDoc with implementation notes and complexity analysis

**JSDoc Format Examples:**

```typescript
/**
 * Validates form submission data against the form's JSON schema
 * @param formSchema - The form's validation schema containing field definitions
 * @param submissionData - User-provided form data to validate
 * @param options - Validation options including strict mode and custom validators
 * @returns Promise resolving to validation result with errors array
 * @throws {ValidationError} When schema is malformed or missing required fields
 * @example
 * ```typescript
 * const result = await validateFormSubmission(
 *   schema,
 *   { email: 'user@example.com' },
 *   { strict: true }
 * );
 * if (!result.isValid) {
 *   console.log(result.errors);
 * }
 * ```
 */
async function validateFormSubmission(
  formSchema: FormJsonSchema,
  submissionData: Record<string, any>,
  options: ValidationOptions = {}
): Promise<ValidationResult> {
  // Implementation
}

/**
 * Represents a form field configuration with validation rules
 * @interface FormField
 * @property {string} id - Unique identifier for the field within the form
 * @property {FieldType} type - The type of form field (text, email, select, etc.)
 * @property {string} label - User-visible label for the field
 * @property {boolean} required - Whether the field is mandatory for form submission
 * @property {FieldValidation} validation - Validation rules and error messages
 * @example
 * ```typescript
 * const emailField: FormField = {
 *   id: 'user-email',
 *   type: 'email',
 *   label: 'Email Address',
 *   required: true,
 *   validation: { errorMessage: 'Please enter a valid email' }
 * };
 * ```
 */
interface FormField {
  id: string;
  type: FieldType;
  label: string;
  required: boolean;
  validation: FieldValidation;
}
```

### Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `FormBuilderComponent` |
| Services | PascalCase + Service | PascalCase + Service | `FormService` |
| API Routes | - | kebab-case | `/api/v1/form-submissions` |
| Database Tables | - | snake_case | `form_submissions` |

## Error Handling Strategy

### Error Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Backend API
    participant DB as Database
    participant Log as Error Logger

    FE->>API: API Request
    API->>DB: Database Query

    alt Database Error
        DB-->>API: Database Error
        API->>Log: Log error details
        API-->>FE: Standardized error response
        FE->>FE: Display user notification
    else Success
        DB-->>API: Query result
        API-->>FE: Success response
    end
```

### Error Response Format

```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

### Frontend Error Handling

```typescript
@Injectable({
  providedIn: 'root'
})
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: Error): void {
    console.error('Global error:', error);

    if (error instanceof HttpErrorResponse) {
      this.notificationService.error(
        error.error?.error?.message || 'An unexpected error occurred'
      );
    }

    this.monitoringService.captureException(error);
  }
}
```

### Backend Error Handling

```typescript
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse();

    let status = 500;
    let message = 'Internal server error';

    if (exception instanceof ValidationError) {
      status = 400;
      message = exception.message;
    }

    const errorResponse = {
      error: {
        code: 'VALIDATION_ERROR',
        message,
        timestamp: new Date().toISOString()
      }
    };

    this.logger.error(exception);
    response.status(status).json(errorResponse);
  }
}
```

## Monitoring and Observability

### Monitoring Stack

- **Frontend Monitoring:** Sentry for error tracking, Google Analytics for user behavior
- **Backend Monitoring:** CloudWatch for infrastructure, Sentry for application errors
- **Error Tracking:** Centralized error aggregation with user context
- **Performance Monitoring:** Real User Monitoring (RUM) and synthetic monitoring

### Key Metrics

**Frontend Metrics:**
- Core Web Vitals (LCP, FID, CLS)
- JavaScript errors and unhandled promise rejections
- API response times from client perspective
- User interactions and conversion funnels

**Backend Metrics:**
- Request rate, error rate, response time (RED metrics)
- Database query performance and connection pool utilization
- Memory usage, CPU utilization, disk I/O
- Background job processing times and failure rates

---

*FormBlockBuilder Fullstack Architecture Document v1.0*
*Generated by Winston (Architect Agent) - 2025-09-15*
*🏗️ Ready for AI-driven development and production deployment*