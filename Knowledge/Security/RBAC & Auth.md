# 🔒 RBAC & Autentikasi — Catatan Praktis

> *Catatan teknis dari pengalaman project: aplikasi approval multi-peran (RBAC 8 peran di Go), desktop POS (RBAC di Electron), bot Telegram (user allowlist).*

---

## Overview

Tiga pendekatan keamanan berbeda yang sudah diterapkan:

| Project | Pendekatan | Stack |
|---------|-----------|-------|
| **aplikasi approval multi-peran** | RBAC 8 peran + data scoping | Go + JWT |
| **desktop POS** | RBAC role-based (admin/owner/kasir) | Electron + SQLite + bcrypt |
| **bot Telegram** | Single-user allowlist | Node.js middleware |

---

## Pola yang Terbukti

### 1. RBAC di aplikasi approval multi-peran (paling kompleks)
- **8 peran**: contoh generik — Admin, Manager, Supervisor, Reviewer, Approver, Staff, User, Operator.
- **Pemisahan tegas**: hak visibilitas (melihat) vs wewenang tindakan (menyetujui/TTD).
  - Contoh: pimpinan bisa melihat SEMUA tapi hanya menyetujui jenis dokumen tertentu.
- **Data scoping** per relasi: staff → unitnya, manager → divisinya, user → dokumennya sendiri.
- Backend = single source of truth; frontend role checks hanya UX.

### 2. Auth Flow (aplikasi approval multi-peran)
- JWT access (30m) + refresh (720h), secrets dipisah (JWT_ACCESS_SECRET / JWT_REFRESH_SECRET).
- Rate limiting via Redis.
- Middleware stack: auth → role → logger → rate-limit → CORS.
- Session TTL 8 jam di desktop POS (jose JWT).

### 3. Password Hashing
- **bcryptjs** (desktop POS, aplikasi approval multi-peran) — hash sebelum simpan, compare saat login.
- **Jangan pernah** simpan plaintext / log secret.

### 4. Electron Security (desktop POS)
- `contextIsolation: true`, `nodeIntegration: false`, preload minimal.
- Semua operasi sensitif di **main process** (renderer tidak dipercaya).
- Permission validation per IPC handler.

### 5. Allowlist (bot Telegram)
- Middleware deny semua user selain `ALLOWED_USER_ID`.

---

## Best Practices

1. **Backend enforce, frontend hanya tampilkan** — jangan percaya UI check.
2. **Audit log** — semua aksi tercatat (tabel `audit_logs`).
3. **Jangan log secret/token**.
4. **RBAC: pisahkan view vs action** untuk kontrol yang granular.
5. **Session/refresh expiry** — selalu set TTL.

---

## Referensi

- [🔌 Backend API](../../Agents/Backend/API.md) — auth patterns
- [🔒 Security index](README.md)
