# Development Workflow

Define the comprehensive development setup and workflow for the fullstack FormBlockBuilder application with local development environment, testing procedures, and deployment processes.

## Local Development Setup

### Prerequisites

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

### Initial Setup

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

### Development Commands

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

## Environment Configuration

### Required Environment Variables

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
