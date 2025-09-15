# Epic 1: Foundation & Core Infrastructure

**Epic Goal:** Establish robust technical foundation with Angular + Express.js + PostgreSQL monolith architecture, Docker containerization, user authentication system, and basic project structure that enables rapid feature development while delivering initial form creation proof-of-concept for early validation.

## Story 1.1: Project Setup & Development Environment
As a developer,
I want a complete development environment with Angular, Express.js, and PostgreSQL configured in Docker,
so that I can begin building features immediately with consistent tooling across all environments.

### Acceptance Criteria
1. Docker compose configuration successfully starts Angular frontend, Express.js backend, and PostgreSQL database
2. TypeScript compilation works for both frontend and backend with shared types folder
3. Hot reload functions for Angular development with live browser updates
4. Database migrations run successfully with TypeORM CLI commands
5. Environment variable configuration supports development, staging, and production modes
6. Basic package.json scripts enable common development tasks (start, build, test, migrate)

## Story 1.2: Database Schema & Core Models
As a developer,
I want foundational database entities for users and forms with TypeORM integration,
so that the application can store and retrieve user accounts and form definitions reliably.

### Acceptance Criteria
1. User entity includes id, email, password hash, created/updated timestamps with proper indexing
2. Form entity includes id, user_id foreign key, title, JSON schema column, created/updated timestamps
3. Database migrations create tables with appropriate constraints and relationships
4. TypeORM repositories provide type-safe database operations for users and forms
5. Database connection pooling configured for production scalability
6. Basic database seeding script creates test user accounts and sample forms

## Story 1.3: Authentication System
As a user,
I want to register an account and log in securely,
so that I can create and manage my forms privately with session persistence.

### Acceptance Criteria
1. User registration endpoint validates email format and password strength
2. Login endpoint returns JWT token with appropriate expiration and refresh capability
3. Password hashing uses bcrypt with appropriate salt rounds for security
4. Protected routes require valid JWT authentication with proper error responses
5. Frontend login/register forms provide clear validation feedback and error handling
6. User session persists across browser refreshes with automatic token renewal

## Story 1.4: Basic Form Builder UI Framework
As a user,
I want to see the split-screen form builder interface layout,
so that I can understand how form creation will work and begin experimenting with the platform.

### Acceptance Criteria
1. Split-screen layout displays component library (left), preview area (center), with responsive design
2. Navigation bar includes user account access, form management, and basic branding
3. Empty state messages guide users through their first form creation experience
4. Basic Angular routing connects authentication flows to form builder workspace
5. Component library panel shows placeholder for future form components with visual organization
6. Preview area displays placeholder content indicating where live form preview will appear

## Story 1.5: Hello World Form Creation
As a user,
I want to create a simple text input form and save it,
so that I can validate the complete form creation workflow and see immediate value from the platform.

### Acceptance Criteria
1. User can add a single text input field to the preview area through simple UI interaction
2. Form title can be edited with immediate preview updates
3. Save functionality stores form JSON schema to database with proper user association
4. Form management dashboard displays saved forms with titles and creation dates
5. Saved forms can be reopened for editing with proper state restoration
6. Basic form validation ensures required fields are completed before saving
