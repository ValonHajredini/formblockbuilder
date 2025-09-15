# Tech Stack

This is the DEFINITIVE technology selection for the entire project. Based on PRD requirements for Angular + Express.js + PostgreSQL monolith with drag-and-drop functionality, GDPR compliance, and component distribution capability.

## Technology Stack Table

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
