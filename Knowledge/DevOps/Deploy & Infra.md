# 🚀 Deploy & Infra — Catatan Praktis dari Project

> *Catatan teknis dari pengalaman deploy: Azure (aplikasi approval multi-peran), Netlify (situs katalog wisata, situs portfolio), GitHub Pages, Hugging Face.*

---

## Overview

Deploy ke **4 platform**:

| Platform | Project | Jenis |
|----------|---------|-------|
| **Azure Container Apps** | aplikasi approval multi-peran | Full-stack production (ACA + Azure MariaDB + ACR) |
| **Netlify** | situs katalog wisata, situs portfolio | Static/SSG frontend |
| **GitHub Pages** | situs katalog wisata (cadangan) | Static export |
| **Vercel (target)** | direktori AI | Static frontend |

---

## Pola yang Terbukti

### 1. Docker Multi-Stage (aplikasi approval multi-peran)
- Stage builder (bun/Next build) → stage production.
- **`NEXT_DISABLE_TURBOPACK=1`** — Turbopack melewati PostCSS → Tailwind v4 directives tidak diproses.
- docker-compose: backend + mariadb + redis + phpMyAdmin, healthcheck + depends_on condition.

### 2. Azure (production full-stack)
- **Azure Container Apps** scale-to-zero (hemat biaya).
- **Azure MariaDB** managed (B_Gen5_1, TLS required).
- **Azure Container Registry** untuk images.
- `infra/setup.sh` + `infra/deploy.sh` — provisioning otomatis.
- **Trusted proxies** config penting untuk log client IP yang benar.

### 3. Static Export (Netlify + GitHub Pages)
- `next export`/static output → deploy murah.
- **withBasePath** untuk semua asset (GitHub Pages sub-path).
- Dual deploy: Netlify (utama) + Pages (cadangan) via GitHub Actions workflow.

### 4. CI/CD
- GitHub Actions: `deploy-backend.yml`, `deploy-frontend.yml`, `playwright.yml`, `pages.yml`.
- Auto-deploy on push + cron untuk regenerasi konten.

---

## Best Practices

- **Healthcheck** di tiap service (backend `/health`, bot port 3000 ready/starting).
- **Secrets via env** — `.env.example` sebagai template, jangan commit `.env` asli.
- **Backup DB terjadwal** — folder `database/backups/`.
- **Rollback plan** — didokumentasikan di `docs/DEPLOY.md` (Azure).
- **Domain + SSL** — custom domain + cert (mis. `contoh.domain.app`).

---

## Referensi

- [🌐 Deploy workflow](../../Workflows/Deploy.md)
- [🚀 DevOps index](README.md)
