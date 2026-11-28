# 🟦 TypeScript & Node.js — Panduan Global

> *Best practice TypeScript (strict) dan Node.js (ESM) yang berlaku di semua project — web, desktop (Electron), bot, scripts. Disusun dari pola yang terbukti di project nyata, tetapi ditulis generik.*

---

## 🎯 1. TypeScript Strict — Non-Negotiable

### Konfigurasi dasar yang terbukti

```jsonc
// tsconfig.json (acuan — opsi lanjutan boleh disesuaikan per project)
{
  "compilerOptions": {
    "strict": true,              // wajib — aktifkan semua strict checks
    "noUncheckedIndexedAccess": true,  // akses array/record => mungkin undefined
    "exactOptionalPropertyTypes": true, // optional ≠ undefined eksplisit
    "noImplicitOverride": true,  // wajib kata kunci `override`
    "verbatimModuleSyntax": true // import type dipisah dari import value
  }
}
```

### Prinsip yang mencegah bug di production

| Prinsip | Kenapa |
|---------|--------|
| **`strict: true` sejak awal** | Migrasi dari non-strict jauh lebih mahal daripada mulai strict |
| **DTO eksplisit, jangan `any`** | Jembatan antar-lapisan (preload/IPC/API) harus punya tipe konkret |
| **Nullable explicit** | `string \| null` bukan `string` — jangan sembunyikan kemungkinan null |
| **Type narrowing** | Gunakan `if (x === undefined)` dll, bukan cast paksa `as` |
| **`unknown` untuk input eksternal** | Validasi dulu dengan type guard, baru narrow ke tipe konkret |
| **Jangan `as` untuk menghindari error** | `as` adalah jalan keluar darurat, bukan solusi |

### Type guard (validasi runtime → tipe aman)

```ts
function isNote(value: unknown): value is string {
  return typeof value === 'string'
}
// lalu: const notes = raw.notes.filter(isNote) // aman & ter-narrow
```

> 💡 Contoh nyata: bug `[object Object]` muncul karena array berisi object dipaksa jadi string. Type guard mencegah kelas bug ini sejak awal.

---

## 📦 2. Node.js — ESM & Project Structure

### ESM (module) — standar modern

```jsonc
// package.json
{
  "type": "module",          // ESM default
  "packageManager": "pnpm@11.1.2"  // pin package manager
}
```

- **`import`/`export` statis** — tree-shaking & tooling lebih baik daripada `require`.
- **Extension wajib di import relatif** (`./file.js`) untuk ESM Node murni (tanpa bundler).
- **`import type`** terpisah dari `import` value (dengan `verbatimModuleSyntax`).

### Struktur folder service (terbukti testable)

```
src/
├── main/ (entry tipis — wiring saja)
├── modules/
│   ├── services/          # class per domain (satu tanggung jawab)
│   │   └── repositories/  # akses data terisolasi
│   └── interfaces/        # DTO shared
└── __tests__/             # test colocated per domain
```

### Dependency Injection manual (tanpa framework)

- **Entry tipis**: `index.ts` hanya merangkai service + memanggil `bootstrapApp()`.
- **Lifecycle terpisah** dari import — impor file tidak boleh punya side-effect.
- DI manual cukup untuk kebanyakan project — hindari framework berat tanpa kebutuhan.

---

## ⚠️ 3. Error Handling — Pola yang Konsisten

| Situasi | Pola |
|---------|------|
| **Async failure** | `try/catch` di boundary; reject handler global untuk non-fatal (mis. target closed, ERR_ABORTED) |
| **Unhandled rejection** | `process.on('unhandledRejection')` — filter yang memang bisa diabaikan |
| **HTTP/API layer** | Error → status code + struktur error konsisten (error message terpusat) |
| **Retry** | Rate limit / transient → retry dengan backoff + batas maksimal |
| **Type narrowing error** | Validasi input sebelum dipakai — jangan percaya payload eksternal |

```ts
process.on('unhandledRejection', (reason) => {
  const msg = reason instanceof Error ? reason.message : String(reason)
  if (isNonFatal(msg)) return   // mis. target closed saat reload
  console.error('Unhandled Rejection:', reason)
})
```

---

## 🧪 4. Testing — Quality Gate

| Jenis | Tools | Cakupan |
|-------|-------|---------|
| Unit (logic murni) | Vitest/Jest | Service, repository, validasi — tanpa runtime berat |
| Integration (DB) | Vitest + SQLite | Repository + migration (migrate up → test → clean) |
| E2E | Playwright | Alur lengkap dengan profil/user-data disposable |

**Quality gate minimum:** lint bersih → typecheck 0 error → semua test lulus → build sukses → retest manual kasus bug asli.

---

## ⚙️ 5. Tooling

- **Lint**: ESLint flat config (`eslint.config.mjs`) — jangan abaikan error actual, pisahkan warn.
- **Format**: Prettier dengan config di repo (`.prettierrc.yaml`) — konsisten di semua kontributor.
- **Package manager**: pnpm (cepat, deterministik) atau bun — pin via `packageManager` field.
- **Typecheck terpisah per target**: `tsconfig.node.json` (main/server) vs `tsconfig.web.json` (renderer) — beda lingkungan, beda lib.

---

## 🔗 Terkait

- [💻 Programming Knowledge](README.md)
- [⚛️ Electron — pola Node.js/TS di desktop](../Frontend/Electron%20App%20Development.md)
- [🐹 Clean Architecture (Go) — pola lapisan yang sama](../Backend/Go%20Clean%20Architecture.md)
- [📏 Coding Standard](../../Standards/Coding%20Standard.md)
- [⚛️ Next.js — TS di web](../Frontend/Next.js%20App%20Router.md)

---
