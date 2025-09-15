# Technical Assumptions

## Repository Structure: Monorepo
Single repository containing separate folders for frontend (Angular), backend (Express.js), database (migrations/seeds), and shared types/interfaces. This approach enables shared TypeScript interfaces between frontend and backend while maintaining clear separation of concerns and enabling unified deployment strategies.

## Service Architecture
**Monolith:** Single deployable application using Express.js backend with Angular frontend, architected with standalone Angular components that can be packaged as npm modules for external integration. This provides MVP simplicity while enabling future component distribution and integration with other Angular applications.

## Testing Requirements
**Unit + Integration Testing:** Comprehensive testing strategy including:
- Unit tests for individual Angular components and services
- Integration tests for API endpoints and database interactions
- Form validation and submission workflow testing
- Cross-browser compatibility testing for form rendering
- Mobile responsiveness testing across devices

## Additional Technical Assumptions and Requests

**Frontend Architecture:**
- Angular 18+ with TypeScript for type safety and modern framework features
- Angular Material UI for consistent, accessible component library
- Angular CDK for drag-and-drop functionality and component primitives
- Angular Reactive Forms for form validation and state management
- Standalone component architecture with ViewEncapsulation for style isolation

**Backend Architecture:**
- Express.js with Node.js 18+ and TypeScript for consistent language usage
- JWT authentication for stateless session management
- Express middleware pipeline for CORS, rate limiting, and body parsing
- RESTful API design with OpenAPI/Swagger documentation generation

**Database Architecture:**
- PostgreSQL 15+ for robust relational data management and JSON support
- TypeORM for database migrations, entity management, and type-safe queries
- JSON column types for flexible form schema storage
- Connection pooling for performance and scalability

**Deployment and Infrastructure:**
- Docker containerization with multi-stage builds for optimized production images
- docker-compose for local development environment consistency
- Environment-agnostic configuration using environment variables
- Support for deployment to major cloud providers (AWS, Azure, GCP) or on-premises

**Security and Compliance:**
- Input validation and sanitization at both API and database levels
- Rate limiting for API endpoints to prevent abuse
- User data encryption at rest using PostgreSQL encryption features
- GDPR compliance built into data models with audit trails and user rights management

**Performance Optimizations:**
- Angular OnPush change detection strategy for form builder components
- Lazy loading for form component library to reduce initial bundle size
- Database indexing strategy for form queries and user management
- CDN-ready static asset organization for global form delivery
