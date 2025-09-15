# Components

Based on the architectural patterns, tech stack, and data models, I've identified the major logical components across the fullstack system that provide clear separation of concerns and maintainable interfaces.

## Form Builder Engine

**Responsibility:** Core drag-and-drop form creation interface with real-time preview and component management

**Key Interfaces:**
- IFormBuilderService - Form schema manipulation and validation
- IComponentLibrary - Available form component definitions
- IDragDropHandler - Angular CDK drag-and-drop orchestration
- IPreviewRenderer - Real-time form preview generation

**Dependencies:** Angular CDK, Angular Material, FormSchemaService, ComponentRegistry

**Technology Stack:** Angular 18+ standalone components, Angular CDK drag-and-drop, Angular Reactive Forms for internal state management, ViewEncapsulation.ShadowDom for style isolation

## Form Schema Service

**Responsibility:** JSON schema validation, transformation, and versioning for form definitions

**Key Interfaces:**
- ISchemaValidator - JSON schema validation against form rules
- ISchemaTransformer - Convert between internal and storage formats
- IVersionManager - Handle schema migrations and compatibility

**Dependencies:** JSON Schema Validator, TypeScript interfaces from shared package

**Technology Stack:** Pure TypeScript service, JSON Schema validation library, shared type definitions for frontend/backend consistency

## Form Renderer Engine

**Responsibility:** Convert JSON schemas into functional Angular forms for public and preview use

**Key Interfaces:**
- IFormRenderer - Primary rendering service
- IFieldFactory - Dynamic component creation
- IValidationEngine - Real-time form validation
- IThemeApplicator - Dynamic theme application

**Dependencies:** Angular Reactive Forms, Angular Material components, shared type definitions

**Technology Stack:** Angular standalone components with dynamic component loading, Angular Reactive Forms for validation, CSS-in-JS for theme application

## Authentication Service

**Responsibility:** User authentication, JWT token management, and session handling

**Key Interfaces:**
- IAuthService - Login, register, token refresh operations
- ITokenManager - JWT creation, validation, and blacklisting
- IUserManager - User profile and account operations

**Dependencies:** bcrypt for password hashing, jsonwebtoken for JWT operations, Redis for token blacklisting

**Technology Stack:** Express.js middleware pipeline, JWT with refresh token strategy, bcrypt password hashing, Redis for session management

## Form Management API

**Responsibility:** CRUD operations for forms, user management, and form publishing workflow

**Key Interfaces:**
- IFormController - REST endpoint handlers
- IFormRepository - Database abstraction layer
- IPublishingService - Form publication and URL generation

**Dependencies:** Express.js router, TypeORM repositories, User and Form entities

**Technology Stack:** Express.js controllers with TypeScript, TypeORM for database operations, UUID generation for public URLs, middleware for authentication

## Submission Processing Service

**Responsibility:** Handle form submissions, validation, file uploads, and data storage

**Key Interfaces:**
- ISubmissionHandler - Process incoming form data
- IFileUploadManager - Handle S3 file upload operations
- IValidationEngine - Server-side form validation
- IGdprProcessor - GDPR compliance and consent handling

**Dependencies:** AWS S3 SDK, multer for file handling, form schema validation

**Technology Stack:** Express.js with multer middleware, AWS S3 for file storage, PostgreSQL for submission data, validation pipeline matching frontend rules

## Database Layer

**Responsibility:** Data persistence, relationship management, and query optimization

**Key Interfaces:**
- IUserRepository - User account operations
- IFormRepository - Form CRUD and querying
- ISubmissionRepository - Submission storage and retrieval
- IMigrationRunner - Database schema evolution

**Dependencies:** PostgreSQL database, TypeORM entity definitions

**Technology Stack:** TypeORM with PostgreSQL, JSON column types for flexible schema storage, connection pooling for performance, database migrations for schema evolution

## GDPR Compliance Service

**Responsibility:** Data protection, user rights management, and compliance reporting

**Key Interfaces:**
- IGdprManager - Central compliance operations
- IDataExporter - User data export functionality
- IConsentTracker - Consent management and audit trails
- IRetentionManager - Automated data retention policies

**Dependencies:** Database repositories, email service for notifications

**Technology Stack:** TypeScript service layer, PostgreSQL for audit trails, scheduled jobs for retention policies, CSV/JSON export functionality

## Component Diagrams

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
