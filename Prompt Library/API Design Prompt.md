# 🔌 API Design Prompt

> **Fokus:** Mendesain endpoint REST API yang konsisten, aman, dan terstruktur.

## Template

```
Tolong desain API endpoint untuk fitur berikut.

## Requirements
- **Fitur:** [deskripsi fitur]
- **Stack:** [Node.js/Python/Go + framework]
- **Auth:** [JWT / Session / API Key / Public]
- **Database:** [PostgreSQL/MongoDB/dll]

## Output yang Diharapkan
- Daftar endpoints (method, path, params, body, response)
- Request & response schema
- Error responses
- Auth/permissions per endpoint
- Contoh curl / fetch

## Constraints
- Ikuti RESTful conventions
- Consistent response format
- Proper HTTP status codes
- Input validation di setiap endpoint
- Rate limiting untuk public endpoints
```

## Contoh

```
Tolong desain API untuk fitur manajemen blog post:
- Stack: Node.js + Express + Prisma + PostgreSQL
- Auth: JWT
- Role: admin (CRUD all) + user (CRUD own)

## Output
- Endpoints untuk CRUD posts, comments, tags
- Filtering, sorting, pagination untuk list endpoints
- Authentication & authorization logic
- Error handling pattern

Ikuti [API Style Guide](../Standards/API%20Style%20Guide.md) yang sudah ada.
```

---

*Related: [API Style Guide](../Standards/API%20Style%20Guide.md), [API](../Agents/Backend/API.md), [Workflow](../Agents/Backend/Workflow.md), [Documentation](../Skills/Documentation.md)*
