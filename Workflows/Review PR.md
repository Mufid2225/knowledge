# 📬 Review PR

> *Workflow untuk melakukan review pull request.*

## Langkah-langkah

### 1. Persiapan
- Pahami konteks PR (baca deskripsi)
- Cek ukuran PR — jika terlalu besar, minta dipecah

### 2. Review Menggunakan [Code Review](../Skills/Code%20Review.md)

#### Cek Cepat
- [ ] Apakah build/tests passing?
- [ ] Apakah ada konflik?
- [ ] Apakah branch naming sesuai konvensi?

#### Review Mendalam
- [ ] Apakah kode sesuai requirement?
- [ ] Apakah ada test?
- [ ] Apakah kode mudah dibaca dan dipelihara?
- [ ] Apakah ada security issue?
- [ ] Apakah ada performance concern?

### 3. Feedback
- Berikan feedback yang konstruktif
- Bedakan antara:
  - **Must fix** 🚫 — blocking, harus diperbaiki
  - **Should fix** ⚠️ — sebaiknya diperbaiki
  - **Nice to have** 💡 — saran opsional

### 4. Approval
- Approve hanya jika yakin
- Jangan approve jika ada must fix

## Checklist Reviewer

- [ ] Kode works as intended
- [ ] Edge cases handled
- [ ] Error handling memadai
- [ ] Tests mencakup perubahan
- [ ] Dokumentasi diupdate jika perlu
- [ ] Tidak ada kode mati/dead code
