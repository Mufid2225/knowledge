# 🏗️ Clean Architecture — Panduan Global

> *Prinsip arsitektur berlapis yang berlaku untuk semua project (web, desktop, bot, API). Ditulis generik — pola yang sama terbukti di backend (Go), desktop (Electron), dan bot.*

---

## 🧱 1. Prinsip Inti

1. **Dependency rule** — dependensi hanya mengarah ke dalam: domain tidak tahu tentang infra.
2. **Pemisahan concern** — tiap lapisan punya satu tanggung jawab, tidak tercampur.
3. **Single source of truth** — aturan bisnis & keamanan hidup di satu tempat (bukan diduplikasi di UI).
4. **Testable** — logika bisnis bisa diuji tanpa runtime eksternal (DB, window, network).

---

## 🏛️ 2. Lapisan Standar

```
[middleware / adapter]  →  HTTP entry, auth, CORS, rate-limit
        ↓
[handler / controller]  →  parse input, panggil service, bentuk response
        ↓
[service / usecase]     →  business logic, workflow, state machine
        ↓
[repository]            →  akses data (SQL, file, remote API)
        ↓
[database / infra]      →  MariaDB, SQLite, Redis, dll
```

| Lapisan | Tanggung Jawab | JANGAN |
|---------|---------------|--------|
| **Handler** | Validasi input, status code, response shape | Business logic |
| **Service** | Aturan bisnis, workflow, transaksi antar-entity | Query SQL langsung / UI |
| **Repository** | Query, transaksi, mapping DB→model | Business rules |
| **Domain/Model** | Entity, value object, invariants | Tergantung framework |

---

## 🔄 3. Pola yang Terbukti

### Repository pattern
- Service tidak pernah menyentuh SQL langsung — lewat repository.
- Mudah diganti DB (SQLite ↔ MariaDB) dan mudah di-mock untuk test.

### State machine untuk workflow
- Proses multi-tahap (approval, order, pipeline) → state machine eksplisit:
  - daftar state, transisi valid, aksi per transisi.
- **Intelligent routing**: auto-skip tahap berdasarkan aturan (jadwal, delegasi, peran).

### DI (Dependency Injection)
- Constructor injection: service menerima repository/DB sebagai parameter.
- Bootstrap terpusat di entry — file import tidak punya side-effect.
- Tanpa framework berat cukup: factory function / manual wiring.

### Anti-corruption layer (untuk integrasi eksternal)
- Isolasi API eksternal (provider, third-party) di belakang interface sendiri.
- Kalau provider berubah, hanya satu tempat yang berubah.

---

## ⚖️ 4. Kapan Memakai Arsitektur Penuh?

| Skala | Rekomendasi |
|-------|-------------|
| Script / tool sekali pakai | Tanpa arsitektur — langsung, minimal |
| CLI / bot kecil | Service + repository sederhana |
| Web app / desktop app / API produksi | Clean architecture penuh (layer di atas) |
| Microservices | Clean architecture per service + boundary contract (OpenAPI) |

> **Prinsip pragmatis:** mulai dari yang paling sederhana yang masih testable; naikkan kompleksitas saat requirement terbukti — jangan over-engineer di awal.

---

## 📐 5. Keputusan Arsitektur (ADR)

Setiap keputusan arsitektur penting dicatat sebagai **ADR** — mencegah AI/anggota tim menyarankan ulang hal yang sudah ditolak.

> 📄 Format template lengkap ada di [ADR_TEMPLATE](../../Templates/ADR_TEMPLATE.md) (ADR ringan).

---

## 🧠 6. Anti-Pattern yang Harus Dihindari

- **God object / service raksasa** (2.000+ baris) → pecah per domain.
- **Logika bisnis di UI/handler** → pindah ke service.
- **Query tersebar di banyak file** → sentralkan di repository.
- **`any`/untyped antar-lapisan** → DTO eksplisit.
- **Side-effect saat import** → semua inisialisasi di bootstrap.
- **Merge tanpa verifikasi** → integrasi tim wajib dipastikan tidak menimpa perubahan (lihat alur kolaborasi).

---

## 🔗 Terkait

- [🏗️ Architecture Knowledge](README.md)
- [🐹 Go Clean Architecture — implementasi nyata pola ini](../Backend/Go%20Clean%20Architecture.md)
- [⚙️ Backend ARCHITECTURE guide](../../Agents/Backend/ARCHITECTURE.md)
- [📌 ADR Template](../../Templates/ADR_TEMPLATE.md)
- [🔌 API Style Guide](../../Standards/API%20Style%20Guide.md)

---
