# ⚛️ Next.js — App Router & Pages Router (Catatan Praktis)

> *Catatan teknis yang disarikan dari pengalaman project: aplikasi approval multi-peran, situs portfolio, web app kecil, situs katalog wisata, direktori AI.*

---

## Overview

Next.js dipakai di **5 project** dengan dua router mode:

| Mode | Dipakai di | Karakter |
|------|-----------|----------|
| **Pages Router** | aplikasi approval multi-peran (14), direktori AI (14), project lama lainnya (14) | Stabil, SSG-friendly, `pages/api/` |
| **App Router** | situs portfolio (16), web app kecil (16), situs katalog wisata (16) | Modern, server components, nested layouts |

**Kesimpulan praktis:** project baru memakai App Router 16; project lama (14) tetap Pages Router.

---

## Pola yang Terbukti (dari Project Nyata)

### 1. Deprecation Notes (Next.js 16)
- `params` di `page.tsx` adalah **`Promise`** — wajib `await` sebelum pakai.
- Prop `priority` pada `<Image>` **deprecated** — pakai `qualities: [75]` di `next.config.ts`.
- `<Image>` wajib prop `sizes` untuk gambar responsif.
- shadcn/ui button (`@base-ui/react/button`) **tidak mendukung `asChild`** — pakai `<a>` dengan className untuk link-button.
- **Turbopack melewati PostCSS** → masalah dengan Tailwind v4 directives; set `NEXT_DISABLE_TURBOPACK=1` saat build.

### 2. Static Export (Next 14, Pages Router)
- `next export` / static output → deploy murah di Netlify/GitHub Pages.
- **withBasePath** wajib untuk semua path asset lokal agar jalan di sub-path (GitHub Pages).
- Contoh: situs katalog wisata punya `build-ghpages.mjs` khusus static export.

### 3. Data Terpusat
- Semua data di satu file (mis. `lib/data.ts` di situs portfolio) — mudah dirawat, satu source of truth.

### 4. Proxy Rewrite (Dual Backend)
- `NEXT_PUBLIC_API_URL=/api/v1` relatif → rewrite proxy ke backend aplikasi approval multi-peran: LAN/tunnel sharing tanpa expose port backend.

---

## Best Practices

- `"use client"` di atas untuk client components; server components default untuk `page.tsx`.
- `import type` untuk type-only imports.
- **`no any`** — gunakan `unknown`/generics.
- Verifikasi build setelah perubahan: `bun run build` / `npm run build`.

---

## Referensi

- [⚡ React Best Practices](../../Skills/React%20Best%20Practices.md)
