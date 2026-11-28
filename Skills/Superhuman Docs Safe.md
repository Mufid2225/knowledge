# Superhuman Docs Safe

> Skill lokal untuk akses aman ke Superhuman Docs melalui MCP atau REST API resmi.

## Kegunaan

- Membaca struktur dokumen, halaman, schema tabel, dan baris task.
- Menambahkan atau memperbarui baris memakai MCP; memakai REST API Python sebagai alternatif saat MCP tidak tersedia/kena kuota.
- Menangani mutasi REST yang asynchronous (HTTP 202) dan memverifikasi hasilnya.

## Lokasi skill OpenCode

`~/.config/opencode/skills/superhuman-docs-safe/SKILL.md`

## Aturan keamanan

- Prioritaskan Superhuman Docs MCP saat terhubung; jika MCP gagal/tidak tersedia atau terkena kuota, gunakan REST API resmi sebagai fallback.
- Token dibaca dari environment variable `SUPERHUMAN_API_TOKEN`; jangan pernah ditulis ke chat, log, script, `.env`, atau repository.
- Gunakan token dengan restriction ke doc/table yang dibutuhkan dan hak akses minimum.
- Minta persetujuan eksplisit sebelum setiap perubahan data; setelah menulis, baca kembali dan verifikasi.
- REST API memiliki rate limit sendiri—bukan akses tanpa batas. Hormati HTTP 429 dan gunakan retry/backoff terbatas.
- Jangan mengulang mutasi yang hasilnya belum jelas sebelum membaca data untuk menghindari duplikasi.

## Catatan koneksi

- Superhuman Docs MCP dapat membaca dokumen dan task table; saat MCP memberi pesan weekly request limit, gunakan REST API sebagai fallback.
- REST API resmi (`https://coda.io/apis/v1`) dapat dipakai untuk GET doc dan GET rows menggunakan token environment lokal.
- ID API berbeda dari bagian browser URL: untuk dokumen dengan browser URL `_dXXXX`, API `docId`-nya adalah `XXXX` (prefiks `_d` tidak disertakan).
- Mutasi REST bersifat asynchronous (HTTP 202); selalu baca kembali untuk memverifikasi hasilnya.

## Referensi

- [Superhuman Docs REST API](../Knowledge/Tools/Superhuman%20Docs%20REST%20API.md)
- [Superhuman Docs API basics](https://help.superhuman.com/hc/en-us/articles/46210310809613-Superhuman-Docs-API-basics)
- [Superhuman Docs API reference](https://coda.io/developers/apis/v1)
