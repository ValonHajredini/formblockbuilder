# Core Workflows

Key system workflows illustrating critical user journeys and component interactions, including both frontend and backend flows with error handling and external service integration.

## Form Creation Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant FB as Form Builder
    participant FS as Form Schema Service
    participant API as Form Management API
    participant DB as Database
    participant S3 as AWS S3

    U->>FB: Access form builder
    FB->>API: GET /forms (load existing forms)
    API->>DB: Query user forms
    DB-->>API: Return forms list
    API-->>FB: Forms data

    U->>FB: Create new form
    FB->>FS: Initialize empty schema
    FS-->>FB: Default form schema

    U->>FB: Drag component to canvas
    FB->>FS: Add field to schema
    FS->>FS: Validate schema structure
    FS-->>FB: Updated schema + preview data
    FB->>FB: Update live preview

    U->>FB: Configure field settings
    FB->>FS: Update field validation/properties
    FS-->>FB: Validated field configuration

    U->>FB: Apply theme changes
    FB->>FB: Update theme preview

    U->>FB: Save form
    FB->>API: POST /forms
    API->>API: Validate form data
    API->>DB: Store form + schema
    DB-->>API: Confirm save
    API-->>FB: Form saved confirmation
    FB-->>U: Success notification

    Note over U,S3: Error Handling
    API->>API: Validation fails
    API-->>FB: Error response
    FB-->>U: Validation error display
```

## Form Submission Workflow

```mermaid
sequenceDiagram
    participant EU as End User
    participant PF as Public Form
    participant API as Submission API
    participant VAL as Validation Engine
    participant S3 as AWS S3
    participant DB as Database
    participant GDPR as GDPR Service
    participant EMAIL as SendGrid

    EU->>PF: Access public form URL
    PF->>API: GET /public/forms/{id}
    API->>DB: Fetch published form
    DB-->>API: Form schema + theme
    API-->>PF: Form configuration
    PF->>PF: Render form with theme

    EU->>PF: Fill form fields
    PF->>PF: Real-time validation

    EU->>PF: Upload file (if applicable)
    PF->>S3: Direct upload via presigned URL
    S3-->>PF: Upload confirmation + file URL

    EU->>PF: Submit form
    PF->>API: POST /public/forms/{id}/submit
    API->>VAL: Validate submission data
    VAL->>VAL: Check required fields + formats

    alt Validation Success
        VAL-->>API: Validation passed
        API->>GDPR: Process GDPR consent
        GDPR->>DB: Store consent record
        API->>DB: Store submission data
        DB-->>API: Submission saved

        API->>EMAIL: Send notification email
        EMAIL-->>API: Email queued

        API-->>PF: Success response
        PF-->>EU: Thank you message
    else Validation Failed
        VAL-->>API: Validation errors
        API-->>PF: Error response
        PF-->>EU: Error display + retry
    end

    Note over EU,EMAIL: Async Processing
    EMAIL->>EMAIL: Process email queue
    EMAIL->>GDPR: Log email activity
```
