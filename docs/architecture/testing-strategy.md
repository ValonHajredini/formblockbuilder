# Testing Strategy

## Testing Pyramid

```
        E2E Tests (10%)
       /              \
    Integration Tests (20%)
   /                      \
Frontend Unit (35%)  Backend Unit (35%)
```

## Test Organization

### Frontend Tests
```
apps/web/tests/
├── unit/                    # Component and service tests
├── integration/             # Feature workflow tests
└── e2e/                    # Full user journey tests
```

### Backend Tests
```
apps/api/tests/
├── unit/                    # Service and repository tests
├── integration/             # API endpoint tests
└── e2e/                    # Complete API workflow tests
```
