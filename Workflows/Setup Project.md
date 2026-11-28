# 🚀 Setup Project

> *Workflow untuk memulai project baru.*

## Langkah-langkah

### 1. PRD Dulu
- Pastikan `PRD.md` sudah ada SEBELUM scaffolding (template: [PRD_TEMPLATE.md](../Templates/PRD_TEMPLATE.md))
- Belum ada? Buat dulu bersama pemilik / tanya pemilik

### 2. Inisialisasi Repository
```bash
git init
```

### 3. Setup Struktur Dasar
- Buat direktori sesuai standar project (monolith / modular)
- Setup package manager (npm, pip, go mod, dll)

### 4. Setup Code Quality
- Linter & formatter (ESLint, Prettier, Ruff, dll)
- Pre-commit hooks (husky, pre-commit)
- Editor config (.editorconfig)

### 5. Setup Testing
- Test framework (Jest, Vitest, Pytest, dll)
- Test configuration & coverage

### 6. Setup CI/CD
- GitHub Actions / GitLab CI
- Build, lint, test pipeline

### 7. Dokumentasi Awal
- **PRD.md** — acuan semua keputusan (wajib, sudah dibuat di langkah 1)
- README.md
- Contributing guide
- [Coding Standard](../Standards/Coding%20Standard.md)

### 8. Initial Commit
```bash
git add .
git commit -m "chore: initial project setup"
```
