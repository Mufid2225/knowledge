# 🔧 Fix Bug

> *Workflow untuk memperbaiki bug secara sistematis.*

## Flow

```mermaid
flowchart LR
    A[Report] --> B[Reproduce]
    B --> C[Investigate]
    C --> D[Fix]
    D --> E[Verify]
    E --> F[Deploy]
```

## Langkah-langkah

### 1. Reproduce Bug
- Ikuti [Bug Investigation](../Skills/Bug%20Investigation.md)
- Pastikan bisa reproduce dengan langkah yang jelas

### 2. Buat Branch
```bash
git checkout -b fix/deskripsi-bug
```
- Sebelum membuat/berpindah branch, periksa `git status --short`; branch boleh dipindah bila tree aman.
- Jika tree kotor, jangan otomatis stash/commit/reset/clean atau membuang perubahan. Minta persetujuan atas rencana penanganan spesifik.

### 3. Tulis Test Gagal
- Tulis test yang mereproduksi bug
- Pastikan test fails (konfirmasi bug)

### 4. Implementasi Fix
- Buat minimal fix
- Jangan perbaiki hal lain

### 5. Verify
- Test yang gagal sekarang PASS
- Pastikan tidak ada regression

### 6. Pull Request
- Jelaskan root cause
- Lampirkan langkah reproduksi
- Push/PR menunggu user meninjau diff, target, dan isi lalu memberi persetujuan eksplisit; prefer user sendiri melakukan push.

### 7. Deploy
- Merge ke branch yang sesuai
- Verifikasi di produksi
