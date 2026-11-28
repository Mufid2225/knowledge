# ♻️ Refactor Code

> *Workflow untuk refactoring kode dengan aman.*

## Langkah-langkah

### 1. Identifikasi
- Gunakan [Refactoring](../Skills/Refactoring.md) untuk identifikasi area yang perlu di-refactor
- Prioritaskan berdasarkan: impact × effort

### 2. Persiapan
```bash
git checkout -b refactor/deskripsi
```
- Sebelum membuat/berpindah branch, periksa `git status --short`; jangan otomatis stash/commit/reset/clean atau membuang perubahan awal.
- Minta persetujuan untuk menangani working tree kotor sebelum branch switch.
- Pastikan test coverage untuk area tersebut
- Catat behavior eksisting

### 3. Refactor
- Lakukan refactoring bertahap (jangan sekaligus)
- Siapkan pesan commit setiap langkah kecil, tetapi agent hanya boleh menjalankan commit setelah user meninjau diff dan memberi persetujuan eksplisit; prefer user sendiri menjalankan commit.
- Contoh:
  - `refactor(module): extract validation logic`
  - `refactor(module): rename ambiguous variables`
  - `refactor(module): simplify conditional`

### 4. Validasi
- [ ] Semua test lulus
- [ ] Behavior tidak berubah
- [ ] Tidak ada code smell baru
- [ ] Performance tidak turun

### 5. Review & Merge
- Buat PR dengan judul jelas
- Jelaskan apa yang diubah dan kenapa
- Minta review
- Push/PR/merge adalah tindakan eksternal: minta persetujuan eksplisit setelah user meninjau target dan konten.
