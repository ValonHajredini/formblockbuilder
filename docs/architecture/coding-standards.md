# Coding Standards

## Critical Fullstack Rules

- **Type Sharing:** Always define types in libs/shared and import from @formblockbuilder/shared
- **API Calls:** Never make direct HTTP calls - use the ApiService with proper error handling
- **Environment Variables:** Access only through config objects, never process.env directly
- **Error Handling:** All API routes must use the standard error handler
- **State Updates:** Never mutate state directly - use Angular signals and immutable patterns
- **Database Queries:** Always use repository pattern with TypeORM
- **Authentication:** Validate JWT tokens on every protected route
- **GDPR Compliance:** Log all data access, implement consent tracking

## Documentation Standards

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

## Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `FormBuilderComponent` |
| Services | PascalCase + Service | PascalCase + Service | `FormService` |
| API Routes | - | kebab-case | `/api/v1/form-submissions` |
| Database Tables | - | snake_case | `form_submissions` |
