# 🔍 Bug Investigation Prompt

> **Fokus:** Mencari root cause bug. Jika root cause sudah diketahui, gunakan [Fix Bug Prompt](Fix%20Bug%20Prompt.md) untuk fix.

## Template

```
Tolong investigasi bug berikut secara sistematis.

## Bug Report
- **Deskripsi:** [apa yang terjadi]
- **Langkah Reproduce:**
  1. ...
  2. ...
- **Expected:** [yang seharusnya terjadi]
- **Actual:** [yang terjadi]
- **Environment:** [OS, browser, versi, dll]

## Langkah Investigasi
1. **Reproduce** — coba reproduce dengan langkah di atas
2. **Kumpulkan Data** — error logs, stack traces, network tab, console
3. **Isolate** — persempit scope (component/module/function apa?)
4. **Hypothesis** — buat tebakan root cause berdasarkan data
5. **Validate** — konfirmasi hypothesis dengan test/eksperimen
6. **Root Cause** — tulis root cause dalam 1-2 kalimat

## Output
- Root cause jelas (1-2 kalimat)
- File:line yang bermasalah
- Data pendukung (logs, screenshot)
- Saran fix (untuk diteruskan ke Fix Bug prompt)
```

## Contoh

```
Tolong investigasi bug: user tidak bisa login setelah registrasi.

## Bug Report
- **Deskripsi:** User baru registrasi, tapi pas login dapat error 500
- **Steps:**
  1. Buka /register, isi form, submit
  2. Dapat "Registrasi berhasil" toast
  3. Redirect ke /login, isi email & password sama
  4. Klik Login — muncul error 500
- **Expected:** Login berhasil, redirect ke dashboard
- **Actual:** Error 500 "Something went wrong"

## Langkah Investigasi
1. Reproduce dengan akun baru
2. Cek server logs & network tab
3. Cek apakah user tersimpan di database?
4. Cek apakah password hashing konsisten (register vs login)?
5. ...

## Output
- Root cause: ...
```

---

*Related: [Fix Bug](../Workflows/Fix%20Bug.md), [Bug Investigation](../Skills/Bug%20Investigation.md)*
