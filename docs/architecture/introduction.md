# Introduction

This document outlines the complete fullstack architecture for **FormBlockBuilder**, a professional drag-and-drop form creation platform that eliminates technical barriers for social media marketers. The architecture covers both backend systems and frontend implementation, serving as the definitive guide for AI-driven development to ensure consistency across the entire technology stack.

This unified approach combines traditional backend and frontend concerns into a cohesive monolith architecture with standalone Angular components, streamlined for MVP deployment while enabling future component distribution and scaling.

## Starter Template or Existing Project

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

## Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-09-15 | v1.0 | Initial fullstack architecture creation | Winston (Architect) |
