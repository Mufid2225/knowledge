
# Notion Manager Safe

> Skill umum untuk membaca dan mengelola Notion dengan REST API sebagai jalur
> utama, MCP sebagai fallback, serta konfirmasi dan perlindungan data.

## Kapan Digunakan

- QA report dan test case.
- Bug report dan hasil verifikasi.
- Research notes dan technical spike.
- Project context, design brief, dan screen specification.
- ADR, keputusan, progres, dan release notes.

## Peran Notion dan Trello

| Tool | Peran utama |
|---|---|
| Notion | Dokumentasi, knowledge, test case, keputusan, dan catatan historis |
| Trello | Task execution, bug card, status pekerjaan, dan checklist operasional |

Notion dapat digunakan sendiri. Jika dipakai bersama Trello, simpan URL Trello
di Notion dan URL Notion di Trello. Tidak ada sinkronisasi otomatis tanpa
workflow yang menjalankannya.

## Urutan Akses

1. **REST API resmi Notion adalah jalur utama** untuk read dan write jika token/API
   akses yang disetujui tersedia di environment lokal.
2. **Notion MCP adalah fallback**, bukan jalur pertama: gunakan hanya jika REST API
   tidak tersedia, gagal karena autentikasi/koneksi, endpoint yang dibutuhkan tidak
   didukung, atau format respons API tidak dapat ditangani dengan aman.
3. Jika satu jalur gagal, jangan langsung mengulang mutasi lewat jalur lain. Baca
   state terkini dahulu untuk memastikan apakah mutasi pertama sebenarnya berhasil.
4. Catat jalur yang digunakan dan kegagalan/fallback yang terjadi; jangan pernah
   menampilkan nilai token atau credential.

### REST API praktis

- Pakai base URL dan API version yang didokumentasikan Notion saat ini. Kirim
  `Authorization: Bearer <token>`, `Notion-Version`, dan `Content-Type: application/json`
  dari proses lokal; jangan tulis token literal ke command yang tersimpan, file,
  output, atau shell history.
- Temukan resource dengan pencarian judul/nama, lalu baca metadata dan schema
  resource yang ditemukan. Jangan mengandalkan hasil pencarian saja untuk
  mengasumsikan parent/workspace atau tipe resource.
- Baca/query record dengan pagination sampai semua hasil yang relevan tercakup.
  Cocokkan kandidat duplikat dengan ID case, judul, commit, serta relasi yang ada.
- Bentuk payload sesuai property type dari schema aktual, misalnya title, rich
  text, number, select, atau URL. Jangan menebak nama property atau opsi select.
- Untuk rate limit atau error sementara, patuhi petunjuk retry/backoff yang
  dikembalikan API dan batasi retry. Untuk timeout setelah write, baca ulang state
  sebelum mencoba ulang.
- Setelah write, GET halaman/record yang dibuat atau diubah dan pastikan field
  utama serta relasi cross-link benar. HTTP sukses saja belum membuktikan payload
  yang dimaksud tersimpan.

## Alur Aman

1. Identifikasi project dan jenis catatan, serta baca instruksi lokal yang relevan.
2. **Pastikan destination yang benar:** cari berdasarkan nama database/page di
   workspace yang dimaksud melalui REST API. Verifikasi nama, parent/workspace,
   tipe resource, dan schema/property. ID dari riwayat boleh menjadi petunjuk,
   tetapi jangan dianggap benar tanpa mencocokkan resource.
3. Query record yang relevan sebelum menulis untuk menemukan duplikat, status
   terkini, serta ID/nomor berikutnya jika memang diperlukan. Jangan mengasumsikan
   nomor berikutnya dari catatan percakapan lama.
4. Cocokkan field payload dengan schema aktual; jangan membuat database/property
   atau mengubah schema secara otomatis.
5. Susun draft, lalu tampilkan destination, record yang akan dibuat/diubah,
   property/payload, relasi Trello, dan efek archive/delete. Minta konfirmasi
   eksplisit sebelum mutasi eksternal/shared. Permintaan umum seperti "catat" bukan
   izin untuk mengubah schema atau mengarsipkan data yang tidak disebutkan.
6. Setelah disetujui, tulis melalui REST API Notion menggunakan credential dari
   environment/secret manager lokal. Jangan menaruh credential literal di command,
   output, log, chat, atau file repo.
7. Baca ulang record hasilnya: cek destination, judul, ID, status, field penting,
   URL, dan relasi Trello. Laporkan yang berhasil dan yang belum terverifikasi.

## Aturan Wajib

- REST API resmi adalah default. Gunakan MCP hanya sebagai fallback sesuai
  kriteria di atas; jangan memilih transport berdasarkan kemudahan semata.
- Jangan menebak database ID, page ID, data source ID, atau nama property.
- Ambil nama dan schema property dari hasil read aktual. Pastikan database yang
  dipilih cocok dengan judul dan konteks project sebelum write.
- Jangan membuat database, property, atau template baru otomatis.
- Jangan menulis API key, token, password, cookie, private key, atau log mentah.
- Jangan menghapus permanen; gunakan archive/obsolete bila tersedia.
- Bulk create/update/archive harus menyebut jumlah, record scope, dan payload
  dalam konfirmasi tersendiri sebelum mutasi.
- Jika request timeout atau hasil mutasi ambigu, query state dahulu sebelum retry
  untuk mencegah duplikasi.
- Jangan menandai test case `Pass` kecuali langkah uji benar-benar dijalankan dan
  hasilnya diverifikasi. Jika belum dijalankan, gunakan status belum diuji yang
  tersedia atau jelaskan statusnya di QA Notes; jangan mengarang Actual Result.

## Integrasi Workflow

- `security-audit` → security findings dan hardening notes.
- `bug-investigation` → bug report, root cause, dan verification.
- `ui-design-system` → research, design brief, dan screen spec.
- `basic-development` → decision, progress, dan completion summary.
- `release-readiness` → checklist, evidence, dan release decision.

## Output

Laporkan status mutation, destination, record URL, property yang diubah,
relasi Trello bila ada, dan bagian yang belum terverifikasi.

Untuk test case, bedakan test plan dari test execution: jangan set `Pass` hanya
karena implementasi terlihat ada di commit. Catat evidence test aktual atau
gunakan status belum diuji yang disediakan database.

## Referensi

- [QA Bug Report](QA%20Bug%20Report.md)
- [Trello Manager Safe](Trello%20Manager%20Safe.md)
