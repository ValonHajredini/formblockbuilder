# Unified Project Structure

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
