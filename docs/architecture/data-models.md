# Data Models

Based on PRD requirements for user accounts, form management, GDPR compliance, and submission handling, I've identified the core business entities that will be shared between frontend and backend:

## User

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

### TypeScript Interface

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

### Relationships

- One-to-many with Form (user owns multiple forms)
- One-to-many with FormSubmission (for GDPR data export)

## Form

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

### TypeScript Interface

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

### Relationships

- Many-to-one with User (form belongs to user)
- One-to-many with FormSubmission (form receives submissions)

## FormSubmission

**Purpose:** Represents individual form responses submitted by end users

**Key Attributes:**
- id: string (UUID) - Unique submission identifier
- formId: string - Foreign key to Form
- submissionData: object - User-provided form data
- submitterIP: string - IP address for spam prevention
- userAgent: string - Browser information for analytics
- gdprConsent: boolean - Whether user provided GDPR consent
- submittedAt: Date - Submission timestamp

### TypeScript Interface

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

### Relationships

- Many-to-one with Form (submission belongs to form)
- References User indirectly through Form for GDPR exports

## FormField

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

### TypeScript Interface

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

### Relationships

- Embedded within Form's jsonSchema
- Referenced by ConditionalRule for logic dependencies
