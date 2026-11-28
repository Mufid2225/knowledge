# 🏗️ Backend — Architecture Guide

> *Panduan arsitektur untuk Backend Agent. Gunakan sebagai referensi saat mendesain arsitektur system.*

## Architecture Principles

### 1. Separation of Concerns
- **Layers yang jelas** — presentation, business logic, data access
- Setiap layer punya tanggung jawab spesifik
- Dependency injection antar layer
- Hindari circular dependencies

### 2. Single Responsibility
- Setiap module/service fokus ke satu hal
- Service kecil & terfokus (bukan god class)
- Repository pattern untuk data access
- Controller hanya handle HTTP concerns

### 3. Testability
- Dependency injection untuk mocking
- Interface/abstraction untuk external services
- Business logic terpisah dari framework
- Unit test tanpa perlu database/network

### 4. Error Handling by Design
- Bukan afterthought — define dari awal
- Typed errors / custom error classes
- Consistent error response format
- Graceful degradation

### 5. Security by Design
- Auth & authorization sejak layer pertama
- Input validation di setiap entry point
- Rate limiting untuk public endpoints
- Data sanitization & escaping

---

## Recommended Architecture Patterns

### Clean Architecture (Layered)

```
┌─────────────────────────────────────┐
│         Presentation Layer          │
│  (Controllers, Middleware, Routes)  │
├─────────────────────────────────────┤
│         Application Layer           │
│     (Use Cases, Services, DTOs)     │
├─────────────────────────────────────┤
│           Domain Layer              │
│   (Entities, Value Objects, Enums)  │
├─────────────────────────────────────┤
│        Infrastructure Layer         │
│    (Database, External API, Cache)  │
└─────────────────────────────────────┘
```

### Dependency Rule
> **Dependencies hanya boleh指向 ke dalam** (Presentation → Application → Domain).
> Domain layer **tidak tahu** tentang external frameworks/databases.

### Folder Structure
```
src/
├── modules/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.module.ts
│   │   ├── dto/
│   │   │   ├── login.dto.ts
│   │   │   └── register.dto.ts
│   │   └── guards/
│   │       └── jwt-auth.guard.ts
│   └── user/
│       ├── user.controller.ts
│       ├── user.service.ts
│       ├── user.module.ts
│       └── entities/
│           └── user.entity.ts
├── common/
│   ├── decorators/
│   ├── filters/
│   ├── interceptors/
│   ├── pipes/
│   └── guards/
├── config/
│   ├── database.config.ts
│   ├── auth.config.ts
│   └── app.config.ts
└── main.ts
```

---

## Design Patterns

### Repository Pattern
```typescript
// ✅ Interface di domain layer
interface UserRepository {
  findById(id: string): Promise<User | null>
  findByEmail(email: string): Promise<User | null>
  create(data: CreateUserDTO): Promise<User>
  update(id: string, data: Partial<User>): Promise<User>
  delete(id: string): Promise<void>
}

// ✅ Implementation di infrastructure layer
class PrismaUserRepository implements UserRepository {
  constructor(private prisma: PrismaClient) {}
  
  async findById(id: string) {
    return this.prisma.user.findUnique({ where: { id } })
  }
}
```

### Service Pattern
```typescript
// ✅ Business logic di service layer
class UserService {
  constructor(
    private userRepo: UserRepository,
    private emailService: EmailService
  ) {}
  
  async register(dto: RegisterDTO): Promise<User> {
    // 1. Validate
    const existing = await this.userRepo.findByEmail(dto.email)
    if (existing) throw new ConflictException('Email already exists')
    
    // 2. Hash password
    const hashedPassword = await bcrypt.hash(dto.password, 12)
    
    // 3. Create user
    const user = await this.userRepo.create({
      ...dto,
      password: hashedPassword
    })
    
    // 4. Send welcome email (async, jangan block response)
    this.emailService.sendWelcome(user.email).catch(console.error)
    
    return user
  }
}
```

### Error Handling Pattern
```typescript
// ✅ Typed errors
class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
    public details?: unknown
  ) {
    super(message)
  }
}

class NotFoundError extends AppError {
  constructor(resource: string, id: string) {
    super(404, 'RESOURCE_NOT_FOUND', `${resource} with id ${id} not found`)
  }
}

class ValidationError extends AppError {
  constructor(errors: ValidationError[]) {
    super(400, 'VALIDATION_ERROR', 'Validation failed', errors)
  }
}

// ✅ Global exception filter
@Catch(AppError)
class AppExceptionFilter implements ExceptionFilter {
  catch(exception: AppError, host: ArgumentsHost) {
    const ctx = host.switchToHttp()
    const response = ctx.getResponse<Response>()
    
    response.status(exception.statusCode).json({
      success: false,
      error: {
        code: exception.code,
        message: exception.message,
        details: exception.details
      }
    })
  }
}
```

---

## Database Design Patterns

### Migration Strategy
```yaml
# ✅ Aturan Migration
- Version controlled (jangan edit migration yang sudah di-commit)
- Setiap perubahan = migration baru
- Rollback harus tersedia
- Seed data untuk development
- Naming: YYYYMMDD_description.sql
```

### N+1 Query Prevention
```typescript
// ❌ N+1 Problem
const users = await prisma.user.findMany()
for (const user of users) {
  const posts = await prisma.post.findMany({ where: { userId: user.id } })
  // N queries!
}

// ✅ Include / Join
const users = await prisma.user.findMany({
  include: { posts: true }
})
```

### Indexing Strategy
```yaml
# Kapan perlu index:
- Column yang sering di WHERE
- Foreign key columns
- Columns di ORDER BY
- Columns di JOIN conditions

# Hindari:
- Over-indexing (setiap column)
- Index di columns dengan low cardinality (boolean, enum kecil)
- Index tanpa query analysis
```

---

## Caching Strategy

| Layer | Tool | Use Case | TTL |
|-------|------|----------|-----|
| **Application** | In-memory (Map/Node-cache) | Frequent reads, rare writes | 5-60s |
| **Distributed** | Redis | Shared state, session, rate limit | 1-60m |
| **HTTP** | CDN / browser cache | Static assets, public APIs | 1-24h |
| **Database** | Query cache (built-in) | Repeated identical queries | Auto |

---

## Testing Strategy

```
Testing Pyramid (prioritas):
         /\
        / E2E \           ← 10% — Happy path critical flows
       /--------\
      /Integration\        ← 30% — API endpoints, database, external services
     /--------------\
    /   Unit Tests    \    ← 60% — Business logic, services, utilities
   /--------------------\
```

---

## Related Skills

| Skill | Digunakan Untuk |
|-------|----------------|
| [Requirement Analysis](../../Skills/Requirement%20Analysis.md) | Memahami requirements sebelum desain arsitektur |
| [Refactoring](../../Skills/Refactoring.md) | Refactor arsitektur yang sudah ada |
| [Documentation](../../Skills/Documentation.md) | ADR, architecture decision records |
| [Coding Standard](../../Standards/Coding%20Standard.md) | Coding conventions & style |
| [API Style Guide](../../Standards/API%20Style%20Guide.md) | API design conventions |
| [Workflow](Workflow.md) | Backend development workflows |

---

*Referensi: Clean Architecture (Robert C. Martin), Domain-Driven Design, SOLID Principles*
