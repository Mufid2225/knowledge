# 🗄️ MariaDB vs SQLite — Kapan Pakai yang Mana (Catatan Praktis)

> *Catatan teknis dari pengalaman project: aplikasi approval multi-peran (MariaDB), desktop POS (SQLite), bot Telegram (SQLite), web app kecil (Supabase/PostgreSQL).*

---

## Overview

Tiga database dipakai di project nyata — ini ringkasannya:

| Database | Dipakai di | Untuk |
|----------|-----------|-------|
| **MariaDB 11.5** | aplikasi approval multi-peran | Web app multi-user, production di Azure |
| **SQLite** | desktop POS, bot Telegram | Desktop app / bot single-user |
| **Supabase (PostgreSQL)** | web app kecil | Web app kecil + auth managed |

---

## Perbandingan Praktis

| Aspek | MariaDB (server) | SQLite (embedded) |
|-------|------------------|-------------------|
| **Arsitektur** | Server terpisah, multi-client | Embedded, satu file |
| **Concurrency** | Multi-user bersamaan ✅ | Single-writer (WAL mode membantu) |
| **Kecepatan** | Network + server | Tercepat untuk single-user |
| **Deploy** | Butuh setup (Docker/Azure) | Copy file saja |
| **Cocok untuk** | Web app multi-user | Desktop app, bot, prototyping |
| **Library di Go** | go-sql-driver/mysql | better-sqlite3 (Node) / modernc.org (Go) |

---

## Pola yang Terbukti

### SQLite di desktop POS
- **better-sqlite3** (native, synchronous) — jauh lebih cepat dari sql.js untuk transaksi real-time.
- DB disimpan di `userData` Electron — data aman dari uninstall.
- **Checkout atomik**: transaksi + item + payment + stok + audit ditulis bersama dalam satu transaksi.
- Tabel: products, transactions, transaction_items, payments, users, sessions, stock_movements, audit_logs.

### MariaDB di aplikasi approval multi-peran
- Foreign keys + hubungan proper.
- **ref_values terpusat** — enum dikelola tanpa perubahan schema.
- **Soft deletes** untuk compliance & history.
- Migrasi bertahap (`database/migrations/001-005+`).
- **Auto-migrate** di startup Go (`config.RunAutoMigrate`).

### SQLite di bot Telegram
- `data.db` (tugas/percakapan) vs `memory.db` (knowledge graph) — pisah concern.
- Retention otomatis: `cleanupConversations(90 hari)`.

---

## Kapan Pakai Apa (Rekomendasi)

1. **Web app multi-user / production** → MariaDB/PostgreSQL (server DB).
2. **Desktop app / bot pribadi** → SQLite.
3. **Prototype / learning** → SQLite dulu, migrasi ke server DB kalau perlu.
4. **Butuh auth managed + realtime** → Supabase.

---

## Referensi

- [🗄️ Database index](README.md)
