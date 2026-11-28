# 🔌 Backend — API Design Guide

> *Panduan design API untuk Backend Agent. Gunakan sebagai referensi saat membuat atau mengevaluasi API.*

## API Design Principles

### 1. RESTful Conventions
- Gunakan **nouns** untuk resources (bukan verbs)
- HTTP methods untuk actions (GET, POST, PUT, PATCH, DELETE)
- Plural nouns untuk collections: `/users`, `/posts`
- Nested resources untuk relasi: `/users/:id/posts`
- Versioning via URL prefix: `/api/v1/`

### 2. Consistent Response Format

```typescript
// ✅ Sukses Response
{
  "success": true,
  "data": {
    "id": "123",
    "name": "John Doe",
    "email": "john@example.com"
  }
}

// ✅ List Response (dengan pagination)
{
  "success": true,
  "data": [
    { "id": "1", "name": "Item 1" },
    { "id": "2", "name": "Item 2" }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 42,
    "totalPages": 5
  }
}

// ✅ Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  }
}
```

### 3. Proper HTTP Status Codes

| Code | Meaning | Kapan Pakai |
|------|---------|-------------|
| **200** | OK | GET, PUT, PATCH sukses |
| **201** | Created | POST sukses (resource dibuat) |
| **204** | No Content | DELETE sukses |
| **400** | Bad Request | Validation error, invalid input |
| **401** | Unauthorized | Not authenticated |
| **403** | Forbidden | Not authorized (tapi authenticated) |
| **404** | Not Found | Resource tidak ditemukan |
| **409** | Conflict | Duplicate, conflict state |
| **422** | Unprocessable Entity | Business logic validation |
| **429** | Too Many Requests | Rate limit exceeded |
| **500** | Internal Server Error | Unexpected error (jangan expose details) |

---

## Endpoint Design

### Naming Conventions

```
# Resources
GET     /api/v1/users                    # List users
POST    /api/v1/users                    # Create user
GET     /api/v1/users/:id                # Get user by ID
PUT     /api/v1/users/:id                # Replace user
PATCH   /api/v1/users/:id                # Partial update user
DELETE  /api/v1/users/:id                # Delete user

# Nested Resources
GET     /api/v1/users/:id/posts          # List user's posts
POST    /api/v1/users/:id/posts          # Create post for user

# Actions (verbs — hanya untuk non-CRUD)
POST    /api/v1/auth/login               # Login
POST    /api/v1/auth/register            # Register
POST    /api/v1/auth/refresh             # Refresh token
POST    /api/v1/orders/:id/cancel        # Cancel order
POST    /api/v1/payments/:id/refund      # Refund payment
```

### Filtering, Sorting, Pagination

```yaml
# Query parameters convention (contoh — bisa berbeda antar project)
GET /api/v1/users?

# Filtering
  status=active                          # Exact match
  role__in=admin,moderator               # IN clause (double underscore convention)
  created_at__gte=2024-01-01             # Greater than or equal
  name__like=john                        # LIKE / search
  # Alternatif convention: filter[role]=admin, filter[status]=active

# Sorting
  sort=created_at                        # Ascending
  sort=-created_at                       # Descending (prefix -)
  sort=name,-created_at                  # Multiple

# Pagination
  page=1                                 # Page number (1-based)
  limit=10                               # Items per page (default 10, max 100)
  
# Field selection
  fields=id,name,email                   # Only return specified fields

# Include relations
  include=posts,profile                  # Include related resources

# ⚠️ Pilih satu convention dan konsisten di seluruh project!
```

---

## Authentication & Authorization

### JWT Pattern
```typescript
// ✅ Token structure
interface JWTPayload {
  sub: string           // User ID
  role: 'user' | 'admin'
  permissions: string[]
  iat: number           // Issued at
  exp: number           // Expiry
}

// ✅ Token types
const TOKEN_CONFIG = {
  accessToken: {
    secret: process.env.JWT_ACCESS_SECRET,
    expiresIn: '15m'     // Short-lived
  },
  refreshToken: {
    secret: process.env.JWT_REFRESH_SECRET,
    expiresIn: '7d'      // Long-lived
  }
}
```

### RBAC (Role-Based Access Control)
```typescript
// ✅ Guard pattern
@Injectable()
class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  
  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<Role[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ])
    if (!requiredRoles) return true
    
    const { user } = context.switchToHttp().getRequest()
    return requiredRoles.includes(user.role)
  }
}

// ✅ Usage
@Post('/admin/users')
@Roles('admin')
@UseGuards(RolesGuard)
async createUser(@Body() dto: CreateUserDTO) { ... }
```

---

## Rate Limiting

```yaml
# Strategi
Public endpoints:      100 req/min
Authenticated users:   1000 req/min
Premium users:         5000 req/min
Admin users:           10000 req/min (or unlimited)

# Response headers
X-RateLimit-Limit:     100
X-RateLimit-Remaining: 87
X-RateLimit-Reset:     1640995200
Retry-After:           45
```

---

## Validation & DTOs

```typescript
// ✅ Input validation (Zod example)
const CreateUserSchema = z.object({
  email: z.string().email('Invalid email format'),
  password: z.string().min(8, 'Password minimal 8 characters')
    .regex(/[A-Z]/, 'Must contain uppercase')
    .regex(/[0-9]/, 'Must contain number'),
  name: z.string().min(1).max(100),
  role: z.enum(['user', 'admin']).default('user')
})

// ✅ Output DTO (jangan expose internal fields)
class UserResponseDTO {
  id: string
  name: string
  email: string
  createdAt: Date
  
  // ❌ Jangan expose
  // passwordHash
  // internalNotes
  // deletedAt
}
```

---

## API Documentation

### Wajib untuk setiap endpoint:
- [ ] **Description** — apa yang endpoint ini lakukan
- [ ] **Request body** — schema + contoh
- [ ] **Response** — success + error response schema
- [ ] **Authentication** — required / optional
- [ ] **Permissions** — role apa yang boleh akses
- [ ] **Rate limit** — limit spesifik (jika berbeda dari default)

### Tools: OpenAPI / Swagger
```yaml
# ✅ OpenAPI 3.0 example
/users/{id}:
  get:
    summary: Get user by ID
    tags: [Users]
    security:
      - bearerAuth: []
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
          format: uuid
    responses:
      200:
        description: User found
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserResponse'
      404:
        description: User not found
```

---

## Error Handling Checklist

- [ ] Consistent error response format
- [ ] Proper HTTP status codes
- [ ] No stack traces in production
- [ ] Error codes for programmatic handling
- [ ] Validation error messages yang helpful
- [ ] Rate limit errors with Retry-After header
- [ ] Idempotency key for mutating endpoints

---

## Related Skills

| Skill | Digunakan Untuk |
|-------|----------------|
| [API Style Guide](../../Standards/API%20Style%20Guide.md) | API design conventions & standar |
| [Documentation](../../Skills/Documentation.md) | API docs, Swagger/OpenAPI |
| [Bug Investigation](../../Skills/Bug%20Investigation.md) | Debugging API issues |
| [Code Review](../../Skills/Code%20Review.md) | Review API design dan implementation |
| [ARCHITECTURE](ARCHITECTURE.md) | Arsitektur & design patterns |
| [Workflow](Workflow.md) | Backend development workflows |

---

*Referensi: Standard API Style Guide, RESTful API Design, OpenAPI 3.0 Specification*
