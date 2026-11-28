# ✅ Commit Convention

> *Standar penulisan pesan commit yang konsisten dan informatif.*

## Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type

| Type | Kegunaan |
|------|----------|
| `feat` | Fitur baru |
| `fix` | Perbaikan bug |
| `refactor` | Refactoring kode (tanpa perubahan behavior) |
| `test` | Menambah / memperbaiki test |
| `docs` | Perubahan dokumentasi |
| `chore` | Maintenance (dependencies, config, dll) |
| `style` | Formatting, styling (bukan CSS) |
| `perf` | Optimasi performa |
| `ci` | Perubahan CI/CD |

### Scope (Opsional)
Bagian dari kode yang diubah, misal: `auth`, `api`, `db`, `ui`.

### Subject
- Maksimal 50 karakter
- Imperative present tense ("add" bukan "added")
- Jangan diakhiri titik

### Body (Opsional)
- Jelaskan **why** dan **what**, bukan **how**
- Maksimal 72 karakter per baris

### Footer (Opsional)
- Referensi issue: `Closes #123`
- Breaking changes: `BREAKING CHANGE: ...`

## Contoh

```
feat(auth): add JWT token refresh mechanism

Users can now refresh their session without re-login.
The refresh token is valid for 7 days.

Closes #42
```

```
fix(api): handle empty search query gracefully

Previously returns 500, now returns empty array.

Closes #18
```

```
refactor: extract payment logic into service class
```
