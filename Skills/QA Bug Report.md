# QA Bug Report

Skill global OpenCode: `qa-bug-report`

## Tujuan

Workflow umum untuk menyelidiki bug secara read-only, lalu—setelah konfirmasi—mencatatnya ke Trello dan Notion. Skill tidak terikat pada project tertentu atau ID board/database tertentu.

## Cara pakai

```text
/lapor bug Tombol Save tidak merespons setelah form diisi
```

Alias yang didukung: `lapor bug`, `report bug`, `/qa-bug-report`, dan `bug report`.

## Integrasi umum

Skill ini dapat mengisi Trello dan Notion untuk project apa pun setelah bug diverifikasi dan pengguna menyetujui tujuan serta isi data. Agent dapat membuat atau memperbarui Trello card, membuat atau memperbarui test case Notion, menambahkan severity dan langkah reproduksi, lalu menghubungkan kedua record tersebut. Integrasi tidak terikat pada ID board, list, label, database, atau project tertentu.

Notion juga dapat dipakai tanpa Trello untuk menyimpan bug report, test case,
root cause, atau verification notes. Gunakan [Notion Manager Safe](Notion%20Manager%20Safe.md) untuk
aturan pencatatan Notion umum.

Agent wajib memverifikasi tujuan berdasarkan nama dan schema aktual, mengecek record
duplikat, menampilkan draft/payload sebelum menulis, lalu meminta konfirmasi eksplisit.
Untuk Notion, gunakan REST API resmi sebagai jalur utama dengan credential yang sudah
tersedia secara aman di environment lokal. Gunakan Notion MCP hanya sebagai fallback
jika REST API tidak tersedia, gagal autentikasi/koneksi, atau endpoint/format yang
diperlukan tidak dapat ditangani dengan aman. Sebelum pindah jalur setelah kegagalan,
baca state terkini agar retry tidak membuat record duplikat.

## Alur aman

1. Agent membaca instruksi dan root project aktif.
2. Agent memverifikasi bug tanpa mengubah source code, dependency, lockfile, atau Git.
3. Agent melaporkan bukti, langkah reproduksi, expected/actual result, severity, dan root cause jika ditemukan.
4. Agent mencari board/list/label Trello dan database/data source Notion berdasarkan nama, lalu memverifikasi schema dan record yang mungkin sudah ada.
5. Agent menampilkan tujuan serta draft/payload yang akan ditulis dan meminta konfirmasi khusus sebelum mutasi eksternal.
6. Setelah disetujui, agent membuat atau memperbarui card/test case, lalu membaca ulang hasilnya melalui jalur yang digunakan.
7. Cleanup menggunakan archive/obsolete; tidak ada permanent delete.

## Kredensial

- Trello memakai environment `TRELLO_API_KEY` dan `TRELLO_API_TOKEN` melalui skill `trello-manager-safe`.
- Notion REST API memakai credential yang sudah tersedia aman di environment lokal; jangan mencetak atau menyimpan nilainya.
- Notion MCP adalah fallback jika REST API tidak tersedia atau tidak dapat menyelesaikan operasi dengan aman.
- API key/token tidak boleh dicetak, dikirim ke chat, atau ditulis ke card, Notion, log, maupun file.

## Guardrail

- Build, launch aplikasi native, server, dan test yang memutasi data perlu persetujuan.
- Board, list, label, database, atau property baru tidak boleh dibuat otomatis.
- Jangan menggunakan workspace/profile pengguna untuk test destruktif.
- Jangan menghapus data permanen; gunakan archive atau tandai obsolete.
- Status QA `Pass` hanya jika langkah uji benar-benar dijalankan dan hasilnya diverifikasi. Jika hanya dibuatkan test plan, gunakan status belum diuji yang tersedia atau jelaskan batas verifikasi di QA Notes.
- Jika Trello/Notion tidak tersedia, laporkan kegagalan dan jangan melakukan retry mutation diam-diam.

## Referensi

- Skill: `~/.config/opencode/skills/qa-bug-report/SKILL.md`
- Trello helper: `~/.config/opencode/skills/trello-manager-safe/scripts/trello_api.py`
