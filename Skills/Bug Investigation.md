# 🐛 Bug Investigation

> *Framework sistematis untuk menginvestigasi dan memperbaiki bug.*

## Prinsip
- **1 bug = 1 root cause** — jangan tebak-tebak
- **Reproduce first** — pastikan bug bisa direproduksi
- **Isolate** — persempit area masalah

## Langkah-langkah

### 1. Reproduksi
- Langkah apa yang memicu bug?
- Apakah konsisten atau intermittent?
- Environment apa yang terpengaruh?

### 2. Kumpulkan Informasi
- Error logs & stack traces
- Input yang menyebabkan bug
- Output yang diharapkan vs aktual
- Screenshot / rekaman (jika UI)

### 3. Analisis
- Cari pola: regression? race condition? edge case?
- Gunakan binary search (git bisect) jika perlu
- Baca kode di area terkait

### 4. Root Cause
- Tulis root cause dalam 1-2 kalimat
- Bedakan antara symptom dan penyebab

### 5. Fix & Verify
- Tulis fix minimal
- Pastikan tidak ada regression
- Tambahkan test

## Checklist Investigasi

- [ ] Bug bisa direproduksi?
- [ ] Ada error log?
- [ ] Kapan terakhir kali berfungsi?
- [ ] Apakah ada perubahan terkait?
- [ ] Environment spesifik?
