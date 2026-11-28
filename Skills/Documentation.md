# 📖 Documentation

> *Panduan menulis dokumentasi yang jelas, berguna, dan mudah dipelihara.*

## Prinsip
- **Tulis untuk pembaca**, bukan untuk diri sendiri
- **Dokumentasikan "why"**, bukan hanya "what" dan "how"
- **Jaga dokumentasi tetap update** — kode berubah, docs harus ikut
- **Gunakan contoh nyata**

## Jenis Dokumentasi

### README
Apa yang harus ada:
- Judul & deskripsi singkat
- Cara install / setup
- Cara penggunaan dasar
- Link ke dokumentasi lanjutan

### API Documentation
- Endpoint, method, path
- Request body & parameter
- Response format & status codes
- Contoh request & response
- Error codes

### Architecture Decision Record (ADR)
- Konteks: kenapa keputusan ini perlu
- Opsi yang dipertimbangkan
- Keputusan yang diambil
- Konsekuensi

### Code Comments
- **Gunakan untuk "why"**, bukan "what"
- Jangan comment kode yang obvious
- Update comment saat kode berubah

## Template

```markdown
# [Module/Fitur]

## Deskripsi
Penjelasan singkat tentang apa dan kenapa.

## Cara Penggunaan
```code
contoh
```
## Catatan
- Gotchas
- Dependencies
- Known limitations
```
