# 🐹 Go — Clean Architecture dengan Gin (Catatan Praktis)

> *Catatan teknis dari backend aplikasi approval multi-peran: sistem approval production dengan Go 1.25 + Gin.*

---

## Overview

Backend aplikasi approval multi-peran ini adalah contoh **clean architecture** yang solid:

```
middleware (JWT, role, rate-limit, CORS)
    → handler (HTTP layer)
        → service (business logic)
            → repository (SQL + transaksi)
                → MariaDB + Redis
```

---

## Pola yang Terbukti

### 1. Lapisan & Tanggung Jawab

| Layer | Contoh File | Tanggung Jawab |
|-------|------------|----------------|
| **domain/** | `letter.go`, `user.go` | Entity definitions |
| **handler/** | `auth_handler.go`, `letter_handler.go` | Parsing input, HTTP response |
| **service/** | `auth_service.go`, `letter_service.go` | Business rules, workflow |
| **repository/** | `letter_repository.go`, `approval_engine.go` | SQL queries, transactions |
| **middleware/** | `auth_middleware.go`, `role_middleware.go` | JWT auth, RBAC, rate-limit |

### 2. Backend = Single Source of Truth
- **Semua** validasi keamanan (auth, RBAC, workflow, data integrity) di backend.
- Frontend hanya presentation layer — "frontend role checks are UX-only".

### 3. Approval Engine (State Machine)
- Workflow multi-tahap: pemohon → reviewer → manager → admin → pimpinan.
- **Intelligent routing**: auto-skip tahap berdasarkan jadwal & delegasi.
- **Nomor surat atomik** (`ABC/001/ORG/V/2026`) — thread-safe, anti-duplikat.

### 4. Middleware Stack
- **Rate limiting** via Redis (multi-rate-limiter).
- **SSE** untuk real-time notifications (event bus + SSE handler).
- JWT access (30m default) + refresh (720h).

### 5. Testing
- Unit test per layer (`permission_handler_test.go`, `approval_engine_test.go`, `jwt_test.go`).

---

## Best Practices

- **Never trust renderer input** — validasi ulang semua di backend.
- **Audit trail** — semua aksi tercatat (tabel `audit_logs`).
- **Soft deletes** — data dipertahankan untuk compliance.
- **DB_TLS=true** untuk managed database (Azure MariaDB).

---

## Referensi

- [🏗️ Backend ARCHITECTURE](../../Agents/Backend/ARCHITECTURE.md)
- [🔌 Backend API](../../Agents/Backend/API.md)
- [🗄️ MariaDB vs SQLite](../Database/MariaDB%20vs%20SQLite.md)
