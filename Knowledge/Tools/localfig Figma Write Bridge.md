# localfig — Figma Write Bridge Lokal

> Catatan operasional untuk menghubungkan AI agent ke Figma Desktop melalui MCP lokal dan Figma Plugin API.

## Ringkasan

`localfig` adalah server MCP lokal yang meneruskan tool AI agent ke plugin Figma yang sedang berjalan pada file terbuka. Plugin memakai Figma Plugin API untuk membaca dan mengubah canvas. Jalur ini berbeda dari Figma REST API: REST tetap berguna untuk file metadata, konten, gambar, komentar, dan resource yang didukung, sedangkan `localfig` dapat membuat, memindahkan, memperbarui, dan menghapus node pada file terbuka.

Arsitektur:

```text
AI agent (MCP stdio) → localfig server (Node.js) → HTTP loopback → plugin Figma → Figma Plugin API
```

Plugin harus dijalankan di Figma Desktop pada file yang ingin dikerjakan. Plugin tidak dapat diluncurkan dari luar Figma; file dan canvas yang terhubung ditentukan oleh tempat plugin dijalankan.

| Jalur | Kegunaan | Ketergantungan utama |
|---|---|---|
| Figma REST API | Metadata/file content, node reads, gambar, komentar, versi, dan resource API lain yang didukung | Token Figma, permission/scope, rate limit REST; tidak menyediakan operasi umum untuk mengedit node canvas |
| Figma Remote MCP | Workflow MCP resmi, design context, dan fitur write-to-canvas yang didukung Figma | Endpoint cloud Figma, koneksi akun, seat/plan/kuota Figma yang berlaku |
| `localfig` | Operasi Plugin API langsung pada dokumen terbuka, termasuk create/move/update/delete | Figma Desktop, plugin development lokal berjalan, Node.js, dan MCP client lokal |

`localfig` menghindari kuota panggilan cloud untuk operasi plugin lokal. Batas akun, seat, izin file, kemampuan Plugin API, dan performa tetap berlaku.

## Instalasi lokal

| Item | Nilai |
|---|---|
| Source | `path/ke/localfig` |
| Versi diuji | `0.4.1` |
| License | MIT |
| Server MCP | `node path/ke/localfig/server.mjs` |
| Folder runtime | `%USERPROFILE%\.localfig\` |
| Manifest plugin | `%USERPROFILE%\.localfig\plugin\manifest.json` |
| Token lokal | `%USERPROFILE%\.localfig\token` — jangan salin nilainya ke chat atau repository |
| Folder export | `%USERPROFILE%\.localfig\exports\` |
| Bridge default | `http://localhost:8765` pada loopback lokal |

`node server.mjs --setup` membuat token lokal, menyalin plugin ke folder runtime, dan mendaftarkan MCP pada client yang didukung dan terdeteksi. `node server.mjs --setup --dry-run` hanya menampilkan rencana perubahan. Installer tidak mengubah konfigurasi Antigravity pada versi yang diuji; Antigravity ditambahkan manual seperti di bawah.

## Konfigurasi Antigravity

File konfigurasi global Antigravity:

```text
%USERPROFILE%\.gemini\config\mcp_config.json
```

Di bawah object `mcpServers`, tambahkan entri ini. Pertahankan semua server lain yang sudah ada:

```json
"localfig": {
  "command": "node",
  "args": ["path/ke/localfig/server.mjs"]
}
```

Setelah menyimpan konfigurasi, refresh atau mulai ulang Antigravity. Verifikasi melalui **Additional Options (…) → MCP Servers**. Keberadaan entri config saja tidak membuktikan server aktif; cek tool `figma_status` dari sesi Antigravity.

Jika membuat backup config sebelum mengubah (mis. `mcp_config.json.localfig.bak`), ingat backup dapat berisi konfigurasi sensitif; jangan salin ke chat atau repository.

## Setup plugin Figma pertama kali

1. Jalankan `node server.mjs --setup` dari folder checkout localfig jika folder runtime/token belum dibuat. Gunakan `--dry-run` dulu untuk melihat client yang akan diubah.
2. Di Figma **Desktop**, buka file desain.
3. Pilih **Plugins → Development → Import plugin from manifest…** lalu pilih:
   `%USERPROFILE%\.localfig\plugin\manifest.json`.
4. Import hanya dilakukan sekali per instalasi plugin.
5. Pada setiap sesi/file yang akan dipakai, jalankan plugin **localfig** lewat menu plugin atau pencarian cepat `Ctrl+/`.
6. Biarkan panel plugin terbuka. Panel harus menunjukkan **Connected to localfig** dan nama file yang benar.
7. Di Antigravity, pastikan server muncul di MCP Servers dan jalankan `figma_status` sebelum membaca atau mengedit.

Melampirkan `manifest.json` ke chat Figma Agents tidak memasang plugin. Manifest harus di-import melalui menu Development Figma.

## Client yang didukung

Setup `localfig` mendaftarkan server untuk client yang terdeteksi, antara lain:

- Claude Code
- Cursor
- VS Code
- Cline
- Gemini CLI
- Codex
- OpenCode
- Antigravity — ditambahkan manual ke `mcp_config.json`

Antigravity dan Gemini CLI memakai file konfigurasi yang berbeda. Client MCP lain dapat memakai server `stdio` ini dengan menambahkan konfigurasi `command` dan `args` yang sama ke format MCP masing-masing.

Setelah konfigurasi berubah, restart/refresh client terkait. Konfigurasi per client berdiri sendiri; keberhasilan di satu client tidak otomatis mengaktifkan client lain. Verifikasi runtime tiap client secara terpisah.

## Tool yang tersedia

| Tool | Kegunaan | Jenis |
|---|---|---|
| `figma_status` | Status bridge, file, page, selection, layer tingkat atas, dan dukungan code execution | Baca |
| `figma_metadata` | Membaca layer tree, ukuran, posisi, teks, style, dan CSS node | Baca |
| `figma_find` | Mencari node berdasarkan nama, tipe, atau teks | Baca |
| `figma_tokens` | Membaca variables, modes, dan style lokal | Baca |
| `figma_changes` | Membaca perubahan yang tertangkap selama bridge aktif | Baca |
| `figma_eval` | Menjalankan JavaScript dengan akses Figma Plugin API pada file terbuka | **Write-capable; sangat kuat** |
| `figma_export` | Export node terpilih/tertentu ke file | Menulis file export lokal |
| `figma_history` | Menyimpan restore point atau membatalkan edit localfig terakhir | Mutasi/restore |
| `figma_library` | Membaca library atau mengimpor komponen/style/variable | Import mengubah file |
| `figma_place_image` | Mengisi node dengan image lokal | Mengubah file |

`figma_eval` adalah jalan umum untuk operasi Plugin API yang belum punya tool khusus. Kode yang dikirim dapat mengubah atau menghapus bagian mana pun pada file terbuka. Gunakan kode sesempit mungkin dan batasi target node/page secara eksplisit.

## Alur kerja aman

### Sebelum membaca

1. Pastikan panel plugin menunjukkan koneksi aktif.
2. Jalankan `figma_status`; cocokkan nama file, page, dan selection dengan target.
3. Gunakan `figma_find` untuk mendapatkan ID node, kemudian `figma_metadata` untuk memeriksa konteks, posisi, dan ukuran sebelum mengedit.
4. Jangan mengandalkan ID atau posisi dari percakapan lama tanpa membaca state aktual.

### Sebelum menulis

1. Pastikan file/page/node target dan perubahan yang dimaksud secara spesifik.
2. Baca state sebelum perubahan. Untuk edit besar, gunakan `figma_history` dengan action snapshot sebagai restore point.
3. Minta persetujuan eksplisit untuk perubahan pada file Figma bersama/eksternal, dengan menyebut target, operasi, dan dampaknya.
4. Sesudah menulis, baca ulang node/posisi/properti dan pastikan hasil sesuai. Untuk penghapusan node uji, cari kembali nama uji dan pastikan tidak tersisa.
5. Jika hasil mutasi ambigu, baca state sebelum mengulangi operasi agar tidak membuat duplikat.

Operasi pada canvas tersinkron ke file Figma yang terbuka. Membuat lalu menghapus node uji dapat tetap tercatat sebagai aktivitas/undo operation walaupun tidak ada node yang tersisa.

## Keamanan dan batasan

- Bridge mendengarkan loopback lokal; endpoint selain health check memerlukan token random lokal. Jangan menyalin isi `%USERPROFILE%\.localfig\token` atau `plugin\ui.html` ke chat, log, atau repo.
- Token di folder user adalah secret lokal, bukan secret manager. Lindungi akun Windows dan backup konfigurasi.
- Plugin meminta izin `teamlibrary` dan `currentuser`; akses aktual tetap dibatasi oleh file terbuka, izin akun, dan kemampuan Figma Plugin API.
- `figma_eval` mengeksekusi kode di sandbox plugin. Jangan jalankan kode dari sumber tidak tepercaya atau perintah yang ruang lingkupnya tidak jelas.
- Server lokal menghindari kuota panggilan cloud Figma MCP/REST untuk operasi canvas, tetapi bukan berarti tanpa batas performa, batas Plugin API, koneksi, atau izin akun.
- Plugin harus tetap terbuka di Figma Desktop; menutup panel/file memutus koneksi. Figma web tidak dapat mengimpor development plugin lokal melalui alur ini.
- Export membuat file lokal pada folder export yang dikonfigurasi.
- Tidak ada API token Figma yang dibutuhkan untuk bridge ini.

## Hasil verifikasi

- Tes simulasi bawaan `node test-e2e.mjs`: **55 lulus, 0 gagal**. Tes mencakup handshake MCP, schema 10 tool, route command, image/export, error handling, setup client simulasi, dan owner re-election.
- Harness memerlukan folder `exports\` pada root checkout; tanpa folder itu, test awal gagal dengan `ENOENT` saat menulis image uji. Folder tersebut di-ignore oleh Git. Setelah folder tersedia, tes penuh lulus.
- MCP live berhasil initialize, mendaftarkan 10 tool, dan `figma_status` melaporkan plugin terhubung ke file/page target.
- `figma_metadata` berhasil membaca hingga 20 node, `figma_find` menemukan node berdasarkan nama, dan `figma_eval` berhasil membaca nama file/page.
- Dengan persetujuan pemilik file, satu rectangle sementara dibuat, dipindah, lalu dihapus. Respons mengonfirmasi `removed: true`, dan pencarian setelahnya menghasilkan nol hit. Tidak ada node uji tersisa.

## Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| `localfig` tidak muncul di Antigravity | Pastikan entri ada pada `%USERPROFILE%\.gemini\config\mcp_config.json`, JSON valid, lalu refresh/restart Antigravity dan lihat **Additional Options → MCP Servers**. |
| MCP muncul tetapi `figma_status` menyatakan plugin belum tersambung | Buka file target di Figma Desktop, import manifest jika belum, jalankan plugin `localfig`, dan biarkan panel terbuka. |
| Plugin menunjukkan file yang salah | Jalankan ulang plugin dari file Figma yang benar; tool selalu bertindak pada file tempat plugin berjalan. |
| `figma_eval` tidak tersedia | Periksa `exec.available` pada `figma_status`; beberapa versi/build Figma dapat membatasi dynamic code execution. |
| Port sudah dipakai | localfig dapat berjalan sebagai client ke bridge owner yang sudah aktif. Periksa proses localfig/port sebelum menjalankan instance tambahan. |
| Test gagal `ENOENT` pada `exports\_test_image.bin` | Buat folder `exports\` di root checkout sebelum menjalankan harness; ini prasyarat test. |
| Server config ada tetapi tool belum dapat dipanggil | Restart client setelah menambahkan konfigurasi; konfigurasi saja tidak membuktikan koneksi runtime. |

## Referensi

- [Figma REST Safe](../../Skills/Figma%20REST%20Safe.md)
- [localfig source](https://github.com/LucasGorgal/localfig)
- [Figma Plugin API](https://developers.figma.com/docs/plugins/api/api-reference/)
- [Figma REST API](https://developers.figma.com/docs/rest-api/)
