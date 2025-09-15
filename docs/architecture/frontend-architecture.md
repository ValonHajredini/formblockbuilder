# Frontend Architecture

Define frontend-specific architecture details based on Angular 18+ standalone components with drag-and-drop functionality, theming system, and component distribution capability.

## Component Architecture

### Component Organization

```
src/
├── app/
│   ├── core/                          # Singleton services and guards
│   │   ├── auth/
│   │   │   ├── auth.guard.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.interceptor.ts
│   │   ├── api/
│   │   │   ├── api.service.ts
│   │   │   └── api.models.ts
│   │   └── layout/
│   │       ├── header.component.ts
│   │       └── sidebar.component.ts
│   ├── shared/                        # Reusable components and utilities
│   │   ├── components/
│   │   │   ├── ui/                    # Basic UI components
│   │   │   └── form-controls/         # Custom form controls
│   │   ├── directives/
│   │   └── pipes/
│   ├── features/                      # Feature modules
│   │   ├── dashboard/
│   │   ├── form-builder/
│   │   ├── form-renderer/
│   │   └── auth/
│   └── main.ts                        # Application bootstrap
```

### Component Template

```typescript
import { Component, input, output, computed, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'app-form-field',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatButtonModule],
  template: `
    <div class="form-field" [class.required]="required()">
      <label [for]="fieldId()">{{ label() }}</label>
      <input
        [id]="fieldId()"
        [type]="fieldType()"
        [placeholder]="placeholder()"
        [formControl]="control()"
        (blur)="onBlur.emit($event)"
        (focus)="onFocus.emit($event)"
      />
      @if (errorMessage()) {
        <div class="error-message">{{ errorMessage() }}</div>
      }
    </div>
  `,
  styleUrls: ['./form-field.component.scss']
})
export class FormFieldComponent {
  // Inputs using new signal-based API
  label = input.required<string>();
  placeholder = input<string>('');
  fieldType = input<string>('text');
  required = input<boolean>(false);
  control = input.required<FormControl>();

  // Outputs
  onBlur = output<FocusEvent>();
  onFocus = output<FocusEvent>();

  // Computed properties
  fieldId = computed(() => `field-${Math.random().toString(36).substr(2, 9)}`);
  errorMessage = computed(() => {
    const control = this.control();
    if (control.invalid && control.touched) {
      return control.errors?.['required'] ? 'This field is required' :
             control.errors?.['email'] ? 'Please enter a valid email' :
             'Invalid input';
    }
    return null;
  });
}
```

## State Management Architecture

### State Structure

```typescript
// State services using Angular Signals
@Injectable({
  providedIn: 'root'
})
export class UserStateService {
  private _currentUser = signal<User | null>(null);
  private _isAuthenticated = signal<boolean>(false);
  private _isLoading = signal<boolean>(false);

  // Read-only computed signals
  currentUser = this._currentUser.asReadonly();
  isAuthenticated = this._isAuthenticated.asReadonly();
  isLoading = this._isLoading.asReadonly();

  // Actions
  setUser(user: User) {
    this._currentUser.set(user);
    this._isAuthenticated.set(true);
  }

  clearUser() {
    this._currentUser.set(null);
    this._isAuthenticated.set(false);
  }
}
```

### State Management Patterns

- **Signal-Based Reactivity:** Angular 18+ signals for fine-grained reactivity without zone.js overhead
- **Service-Based State:** Domain-specific state services rather than global state store
- **Computed Derived State:** Automatic state derivation using computed signals
- **Immutable Updates:** State mutations through signal setters for change detection optimization

## Routing Architecture

### Route Organization

```
/                                      # Landing page redirect to /dashboard
├── /auth/
│   ├── /login                         # User authentication
│   ├── /register                      # User registration
│   └── /forgot-password               # Password reset
├── /dashboard                         # User dashboard (protected)
├── /forms/
│   ├── /new                          # Create new form (protected)
│   ├── /:id/edit                     # Edit existing form (protected)
│   ├── /:id/preview                  # Preview form (protected)
│   └── /:id/analytics               # Form analytics (protected)
├── /public/
│   └── /forms/:id                    # Public form rendering
├── /settings                          # User settings (protected)
└── /help                             # Help documentation
```

## Frontend Services Layer

### API Client Setup

```typescript
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = environment.apiUrl;

  get<T>(endpoint: string): Observable<T> {
    return this.http.get<ApiResponse<T>>(`${this.baseUrl}${endpoint}`)
      .pipe(
        map(response => response.data),
        catchError(this.handleError)
      );
  }

  private handleError(error: HttpErrorResponse) {
    let errorMessage = 'An unexpected error occurred';

    if (error.error instanceof ErrorEvent) {
      errorMessage = error.error.message;
    } else {
      errorMessage = error.error?.error?.message ||
                   `Error ${error.status}: ${error.message}`;
    }

    return throwError(() => new Error(errorMessage));
  }
}
```
