# 🔌 API Style Guide

> *Standar desain dan implementasi REST API.*

## Prinsip
- **Konsisten** — endpoint, naming, response format
- **Predictable** — ikuti convention yang sudah umum
- **Backward compatible** — jangan breaking change tanpa alasan kuat
- **Self-documenting** — URL dan parameter yang jelas

## URL Structure

```
/{version}/{resource}
/{version}/{resource}/{id}
/{version}/{resource}/{id}/sub-resource
```

Contoh:
```
/api/v1/users
/api/v1/users/123
/api/v1/users/123/orders
```

### Naming
- **Plural nouns**: `/users` bukan `/user`
- **Kebab-case**: `/order-items` bukan `/orderItems`
- **Lowercase**: semua lowercase

## HTTP Methods

| Method | Action | Contoh |
|--------|--------|--------|
| `GET` | Read / list | `GET /api/v1/users` |
| `POST` | Create | `POST /api/v1/users` |
| `PUT` | Replace | `PUT /api/v1/users/123` |
| `PATCH` | Partial update | `PATCH /api/v1/users/123` |
| `DELETE` | Delete | `DELETE /api/v1/users/123` |

## Response Format

### Success
```json
{
  "data": { ... },
  "meta": {
    "page": 1,
    "perPage": 20,
    "total": 100
  }
}
```

### Error
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      { "field": "email", "message": "must not be empty" }
    ]
  }
}
```

## Status Codes

| Range | Arti |
|-------|------|
| 200-299 | Success |
| 400-499 | Client Error |
| 500-599 | Server Error |

### Common Codes
- `200` OK
- `201` Created
- `204` No Content (delete success)
- `400` Bad Request
- `401` Unauthorized
- `403` Forbidden
- `404` Not Found
- `409` Conflict
- `422` Unprocessable Entity
- `429` Too Many Requests
- `500` Internal Server Error
