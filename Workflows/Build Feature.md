# ✨ Build Feature

> *Workflow end-to-end untuk membangun fitur baru.*

## Flow

```mermaid
flowchart LR
    A[PRD] --> B[Requirement Analysis]
    B --> C[Design]
    C --> D[Implementation]
    D --> E[Testing]
    E --> F[Review]
    F --> G[Merge & Deploy]
```

## Langkah-langkah

### 1. CEK PRD
- Pastikan `PRD.md` project sudah ada (template: [PRD_TEMPLATE.md](../Templates/PRD_TEMPLATE.md))
- Belum ada? Buat dulu bersama pemilik / tanya pemilik
- Dokumen lain (`ARCHITECTURE.md`, `DESIGN.md`, `API.md`, `TESTING.md`) dibuat hanya kalau relevan

### 2. Requirement Analysis
- Gunakan [Requirement Analysis](../Skills/Requirement%20Analysis.md) untuk analisis kebutuhan
- Pastikan acceptance criteria jelas

### 3. Design
- Tentukan approach teknis
- Buat ADR jika diperlukan

### 4. Branching
```bash
git checkout -b feat/nama-fitur
```
- Sebelum membuat atau berpindah branch, periksa `git status --short` dan pahami perubahan awal.
- Jika working tree kotor, jangan diam-diam stash/commit/reset/clean atau menimpa perubahan. Jelaskan opsi dan minta persetujuan sebelum tindakan yang mengubah Git state.

### 5. Implementation
- Tulis test terlebih dahulu (TDD) jika memungkinkan
- Ikuti [Coding Standard](../Standards/Coding%20Standard.md)
- Siapkan pesan sesuai [Commit Convention](../Standards/Commit%20Convention.md) hanya bila diminta; jangan menjalankan commit sebelum user meninjau diff dan memberi persetujuan eksplisit untuk commit tersebut.

### 6. Self Review
- Cek ulang kode sendiri sebelum PR
- Jalankan test dan linter

### 7. Pull Request
- Buat PR ke `develop`
- Deskripsikan perubahan dengan jelas
- Membuat PR/push adalah mutasi eksternal: tampilkan target dan konten lalu minta persetujuan eksplisit. Prefer user sendiri melakukan push.

### 8. Post Merge
- Hapus branch
- Verifikasi di staging
