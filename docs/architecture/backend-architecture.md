# Backend Architecture

Define backend-specific architecture details for Express.js API with TypeORM, JWT authentication, and GDPR compliance in a containerized monolith structure.

## Service Architecture

### Controller/Route Organization

```
src/
├── controllers/                       # Request handlers
├── services/                          # Business logic layer
├── repositories/                      # Data access layer
├── middleware/                        # Express middleware
├── entities/                          # TypeORM entities
├── validators/                        # Request validation schemas
├── utils/                            # Utility functions
└── app.ts                           # Express application setup
```

### Controller Template

```typescript
@controller('/api/v1/forms')
@injectable()
export class FormController {
  constructor(
    @inject('FormService') private formService: FormService
  ) {}

  @httpGet('/', authenticate)
  async getForms(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const userId = req.user!.id;
      const page = parseInt(req.query.page as string) || 1;
      const limit = parseInt(req.query.limit as string) || 10;

      const result = await this.formService.getUserForms(userId, {
        page,
        limit
      });

      const response: ApiResponse<{ forms: Form[]; pagination: any }> = {
        success: true,
        data: result,
        message: 'Forms retrieved successfully'
      };

      res.json(response);
    } catch (error) {
      next(error);
    }
  }
}
```

## Database Architecture

### Data Access Layer

```typescript
@injectable()
export class FormRepository {
  private repository: Repository<Form>;

  constructor(
    @inject('DataSource') private dataSource: DataSource
  ) {
    this.repository = this.dataSource.getRepository(Form);
  }

  async findByUserId(
    userId: string,
    options: PaginationOptions
  ): Promise<PaginationResult<Form>> {
    const queryBuilder = this.repository
      .createQueryBuilder('form')
      .where('form.userId = :userId', { userId })
      .orderBy('form.updatedAt', 'DESC');

    const offset = (options.page - 1) * options.limit;
    queryBuilder.skip(offset).take(options.limit);

    const [forms, total] = await queryBuilder.getManyAndCount();

    return {
      data: forms,
      pagination: {
        page: options.page,
        limit: options.limit,
        total,
        totalPages: Math.ceil(total / options.limit)
      }
    };
  }
}
```

## Authentication and Authorization

### Auth Flow

```mermaid
sequenceDiagram
    participant Client as Angular App
    participant API as Express API
    participant Auth as Auth Service
    participant DB as Database
    participant Redis as Redis Cache

    Client->>API: POST /auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Query user by email
    DB-->>Auth: User record
    Auth->>Auth: Verify password hash

    alt Valid Credentials
        Auth->>Auth: Generate JWT tokens
        Auth->>Redis: Store refresh token
        Auth-->>API: Access + refresh tokens
        API-->>Client: Authentication success
    else Invalid Credentials
        Auth-->>API: Authentication failed
        API-->>Client: 401 Unauthorized
    end
```

### Middleware/Guards

```typescript
@injectable()
export class AuthMiddleware {
  authenticate = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ): Promise<void> => {
    try {
      const authHeader = req.headers.authorization;

      if (!authHeader || !authHeader.startsWith('Bearer ')) {
        throw new UnauthorizedError('No valid authorization header');
      }

      const token = authHeader.substring(7);
      const decoded = verify(token, process.env.JWT_SECRET!) as JwtPayload;

      const user = await this.userService.findById(decoded.sub);
      if (!user) {
        throw new UnauthorizedError('User not found');
      }

      req.user = {
        id: user.id,
        email: user.email,
        isEmailVerified: user.isEmailVerified
      };

      next();
    } catch (error) {
      res.status(401).json({
        success: false,
        error: {
          code: 'UNAUTHORIZED',
          message: 'Invalid or expired token'
        }
      });
    }
  };
}
```
