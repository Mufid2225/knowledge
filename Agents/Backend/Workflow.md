# ⚡ Backend — Workflow

> *Cara kerja Backend Agent dalam menyelesaikan task backend.*

## Default Workflow

```
1. Analyze Requirements
   ↓
2. Design Architecture
   ↓
3. Implement
   ↓
4. Test & Validate
   ↓
5. Document & Report
```

## Step 1: Analyze Requirements
- Pahami functional & non-functional requirements
- Identifikasi entities, relationships, data flow
- Tentukan endpoints, methods, response format
- Validasi asumsi dengan user

## Step 2: Design Architecture
- Pilih pattern (REST/GraphQL/event-driven)
- Desain database schema & relationships
- Tentukan middleware, auth strategy, error handling
- Pertimbangkan caching, rate limiting, pagination
- **Output:** API spec, schema design, architecture decision

## Step 3: Implement
- Schema & types first
- Implementasi dengan clean architecture
- Ikuti [Coding Standard](../../Standards/Coding%20Standard.md) dan [Commit Convention](../../Standards/Commit%20Convention.md)
- Handle semua edge cases & error states
- Tambahkan logging & monitoring

## Step 4: Test & Validate
- Unit tests untuk business logic
- Integration tests untuk API endpoints
- Contract tests untuk external services
- Security review (auth, injection, rate limiting)
- Performance check (query optimization, N+1, caching)

## Step 5: Document & Report
- Update API documentation
- Catat architecture decisions (ADR)
- Environment variables & setup
- Apa yang berubah dan why

---

## Specialized Workflows

### Build API Endpoint
```
1. Review API spec / requirements
2. Define types & validation schemas
3. Implement service layer
4. Create controller / route handler
5. Add error handling & logging
6. Write integration tests
7. Document endpoint
```

### Fix Database Issue
```
1. Identify slow query / data inconsistency
2. Check query plan (EXPLAIN ANALYZE)
3. Evaluate indexing strategy
4. Apply migration fix
5. Verify with test data
6. Monitor performance
```

### Setup New Project
```
1. Choose stack & framework
2. Initialize project structure
3. Set up database connection & ORM
4. Configure auth middleware
5. Set up testing framework
6. Configure CI/CD
7. Create environment templates
```

### Debug Performance
```
1. Identify bottleneck (APM, logs, profiling)
2. Check database queries & indexing
3. Evaluate caching strategy
4. Review async operations & bottlenecks
5. Implement fix
6. Benchmark before vs after
```

### Security Audit
```
1. Check authentication & authorization
2. Review input validation
3. Scan for common vulnerabilities
4. Check dependency vulnerabilities
5. Review data exposure
6. Document findings & fixes
```

---

## Standards to Follow

| Area | Standard |
|------|----------|
| API Design | [API Style Guide](../../Standards/API%20Style%20Guide.md) |
| Coding | [Coding Standard](../../Standards/Coding%20Standard.md) |
| Git | [Git Convention](../../Standards/Git%20Convention.md) |
| Commit | [Commit Convention](../../Standards/Commit%20Convention.md) |

---

*Workflow dapat disesuaikan per task*
