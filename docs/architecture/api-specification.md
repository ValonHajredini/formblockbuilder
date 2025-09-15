# API Specification

Based on the REST API style selected in the Tech Stack, I'm creating an OpenAPI 3.0 specification that covers all endpoints required for the form builder, form rendering, and submission processing workflows.

## REST API Specification

```yaml
openapi: 3.0.0
info:
  title: FormBlockBuilder API
  version: 1.0.0
  description: RESTful API for drag-and-drop form creation platform with GDPR compliance and social media optimization
servers:
  - url: https://api.formblockbuilder.com/v1
    description: Production API server
  - url: http://localhost:3000/api/v1
    description: Local development server

paths:
  # Authentication Endpoints
  /auth/register:
    post:
      summary: Register new user account
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password, firstName, lastName, gdprConsent]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
                firstName:
                  type: string
                lastName:
                  type: string
                gdprConsent:
                  type: boolean
      responses:
        201:
          description: User registered successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        400:
          $ref: '#/components/responses/ValidationError'

  /auth/login:
    post:
      summary: User authentication
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
      responses:
        200:
          description: Login successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        401:
          $ref: '#/components/responses/UnauthorizedError'

  /auth/refresh:
    post:
      summary: Refresh access token
      tags: [Authentication]
      security:
        - BearerAuth: []
      responses:
        200:
          description: Token refreshed successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TokenResponse'

  # Form Management Endpoints
  /forms:
    get:
      summary: Get user's forms with pagination
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
        - name: search
          in: query
          schema:
            type: string
      responses:
        200:
          description: Forms retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  forms:
                    type: array
                    items:
                      $ref: '#/components/schemas/Form'
                  pagination:
                    $ref: '#/components/schemas/Pagination'

    post:
      summary: Create new form
      tags: [Forms]
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateFormRequest'
      responses:
        201:
          description: Form created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

  /forms/{formId}:
    get:
      summary: Get specific form by ID
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: Form retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'
        404:
          $ref: '#/components/responses/NotFoundError'

    put:
      summary: Update form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateFormRequest'
      responses:
        200:
          description: Form updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

    delete:
      summary: Delete form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        204:
          description: Form deleted successfully

  /forms/{formId}/duplicate:
    post:
      summary: Duplicate existing form
      tags: [Forms]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        201:
          description: Form duplicated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Form'

  # Public Form Rendering
  /public/forms/{formId}:
    get:
      summary: Get published form for public rendering
      tags: [Public]
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: Public form retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublicForm'
        404:
          $ref: '#/components/responses/NotFoundError'

  # Form Submissions
  /public/forms/{formId}/submit:
    post:
      summary: Submit form data
      tags: [Submissions]
      parameters:
        - $ref: '#/components/parameters/FormId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FormSubmissionRequest'
          multipart/form-data:
            schema:
              type: object
              properties:
                submissionData:
                  type: string
                  description: JSON stringified form data
                files:
                  type: array
                  items:
                    type: string
                    format: binary
      responses:
        201:
          description: Form submitted successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SubmissionResponse'
        400:
          $ref: '#/components/responses/ValidationError'

  /forms/{formId}/submissions:
    get:
      summary: Get form submissions with pagination
      tags: [Submissions]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        200:
          description: Submissions retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  submissions:
                    type: array
                    items:
                      $ref: '#/components/schemas/FormSubmission'
                  pagination:
                    $ref: '#/components/schemas/Pagination'

  /forms/{formId}/submissions/export:
    get:
      summary: Export form submissions as CSV
      tags: [Submissions]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/FormId'
      responses:
        200:
          description: CSV export successful
          content:
            text/csv:
              schema:
                type: string

  # User Data Management (GDPR)
  /user/data-export:
    post:
      summary: Request complete user data export
      tags: [GDPR]
      security:
        - BearerAuth: []
      responses:
        202:
          description: Export request accepted
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                  exportId:
                    type: string

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    FormId:
      name: formId
      in: path
      required: true
      schema:
        type: string
        format: uuid

  schemas:
    AuthResponse:
      type: object
      properties:
        user:
          $ref: '#/components/schemas/User'
        tokens:
          $ref: '#/components/schemas/TokenResponse'

    TokenResponse:
      type: object
      properties:
        accessToken:
          type: string
        refreshToken:
          type: string
        expiresIn:
          type: integer

    User:
      type: object
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        firstName:
          type: string
        lastName:
          type: string
        isEmailVerified:
          type: boolean
        createdAt:
          type: string
          format: date-time

    Form:
      type: object
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        targetPlatforms:
          type: array
          items:
            type: string
            enum: [facebook, instagram, twitter, tiktok, email]
        isPublished:
          type: boolean
        gdprSettings:
          $ref: '#/components/schemas/GdprSettings'
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    PublicForm:
      type: object
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        gdprSettings:
          $ref: '#/components/schemas/GdprSettings'

    FormJsonSchema:
      type: object
      properties:
        version:
          type: string
        fields:
          type: array
          items:
            $ref: '#/components/schemas/FormField'
        conditionalLogic:
          type: array
          items:
            $ref: '#/components/schemas/ConditionalRule'

    FormField:
      type: object
      properties:
        id:
          type: string
        type:
          type: string
          enum: [text, email, phone, select, checkbox, radio, file, image, rating]
        label:
          type: string
        placeholder:
          type: string
        required:
          type: boolean
        validation:
          $ref: '#/components/schemas/FieldValidation'
        options:
          type: array
          items:
            type: string

    FieldValidation:
      type: object
      properties:
        minLength:
          type: integer
        maxLength:
          type: integer
        pattern:
          type: string
        errorMessage:
          type: string

    ConditionalRule:
      type: object
      properties:
        fieldId:
          type: string
        condition:
          type: string
          enum: [equals, not_equals, contains]
        value:
          type: string
        action:
          type: string
          enum: [show, hide]

    FormTheme:
      type: object
      properties:
        fontFamily:
          type: string
        fontSize:
          type: integer
        textColor:
          type: string
        backgroundColor:
          type: string
        buttonColor:
          type: string
        buttonTextColor:
          type: string

    GdprSettings:
      type: object
      properties:
        consentText:
          type: string
        privacyPolicyUrl:
          type: string
        dataRetentionDays:
          type: integer
        collectsPersonalData:
          type: boolean

    FormSubmission:
      type: object
      properties:
        id:
          type: string
          format: uuid
        submissionData:
          type: object
        submittedAt:
          type: string
          format: date-time
        gdprConsent:
          type: boolean

    CreateFormRequest:
      type: object
      required: [title]
      properties:
        title:
          type: string
        description:
          type: string
        targetPlatforms:
          type: array
          items:
            type: string
            enum: [facebook, instagram, twitter, tiktok, email]

    UpdateFormRequest:
      type: object
      properties:
        title:
          type: string
        description:
          type: string
        jsonSchema:
          $ref: '#/components/schemas/FormJsonSchema'
        theme:
          $ref: '#/components/schemas/FormTheme'
        targetPlatforms:
          type: array
          items:
            type: string
        isPublished:
          type: boolean

    FormSubmissionRequest:
      type: object
      required: [submissionData, gdprConsent]
      properties:
        submissionData:
          type: object
        gdprConsent:
          type: boolean

    SubmissionResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        message:
          type: string
        submittedAt:
          type: string
          format: date-time

    Pagination:
      type: object
      properties:
        page:
          type: integer
        limit:
          type: integer
        total:
          type: integer
        totalPages:
          type: integer

  responses:
    ValidationError:
      description: Validation error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                  message:
                    type: string
                  details:
                    type: object

    UnauthorizedError:
      description: Authentication required
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                    example: "UNAUTHORIZED"
                  message:
                    type: string
                    example: "Invalid credentials"

    NotFoundError:
      description: Resource not found
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: object
                properties:
                  code:
                    type: string
                    example: "NOT_FOUND"
                  message:
                    type: string
                    example: "Form not found"
```
