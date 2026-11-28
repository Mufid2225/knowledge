# 🔧 Fix Bug Prompt

> **Fokus:** Menerapkan fix minimal untuk bug yang sudah diketahui root cause-nya.
> Jika root cause belum diketahui, gunakan [Bug Investigation Prompt](Bug%20Investigation%20Prompt.md) dulu.

## Template

```
Tolong perbaiki bug berikut dengan minimal fix.

## Bug Info
- **Root Cause:** [sudah diketahui dari investigasi]
- **Lokasi:** [file:line]
- **Deskripsi:** [ringkasan bug]

## Constraints
- **Minimal fix** — jangan refactor/ubah kode yang tidak terkait
- **Jangan ubah behavior** — hanya perbaiki yang salah
- **Regression test** — pastikan fix tidak merusak yang lain
- **Ikuti coding standard** yang ada

## Steps
1. Terapkan fix minimal sesuai root cause
2. Handle edge cases yang terkait
3. Tambahkan test untuk mencegah regression
4. Verifikasi fix works (manual + test)
5. Pastikan tidak ada kode mati/comment tersisa

## Output
- File yang diubah
- Code diff / snippet
- Test yang ditambahkan
- Cara verifikasi
```

## Contoh

```
Tolong fix bug berikut:
- **Root Cause:** Validasi file size ada di middleware tapi error handler-nya return 500 (bukan 413)
- **Lokasi:** src/middleware/upload.ts:45
- **Deskripsi:** Upload file > 5MB return 500 instead of 413

## Constraints
- Minimal fix — jangan refactor upload logic
- Tambahkan test case untuk file > 5MB
- Return error message yang jelas

## Steps
1. Fix error handler di upload middleware
2. Tambahkan PayloadTooLargeError handler
3. Test dengan file berbagai ukuran
```

---

*Related: [Fix Bug](../Workflows/Fix%20Bug.md), [Bug Investigation](../Skills/Bug%20Investigation.md), [Bug Investigation Prompt](Bug%20Investigation%20Prompt.md)*
