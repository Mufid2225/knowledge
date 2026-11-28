# Figma REST Safe

> Claude Code skill untuk memakai Figma REST API saat Figma MCP tidak tersedia.

## Urutan transport

1. Gunakan Figma MCP untuk design context/workflow. Untuk edit canvas native dari agent lokal, gunakan `localfig` melalui Figma Plugin API; lihat [localfig Figma Write Bridge](../Knowledge/Tools/localfig%20Figma%20Write%20Bridge.md).
2. Jika MCP tidak tersedia atau task cocok untuk endpoint resmi, gunakan REST API dengan `FIGMA_ACCESS_TOKEN`.
3. REST API tidak menyediakan operasi umum untuk membuat/memindahkan node canvas. Jangan anggap REST sebagai pengganti Figma Plugin API atau tool canvas MCP.

## Kegunaan

- Membaca file, node, gambar, komentar, dan resource Figma melalui REST API resmi.
- Token dibaca dari environment variable `FIGMA_ACCESS_TOKEN`; jangan tulis token ke chat, log, atau repository.
- Endpoint REST umum: `https://api.figma.com/v1`; header autentikasi `X-Figma-Token`.
- Baca skill lengkap di `~/.claude/skills/figma-rest-safe/SKILL.md` sebelum menggunakan API.
- Fitur khusus MCP, seperti workflow MCP design-to-code atau tool canvas, tidak otomatis tersedia lewat REST.
- `localfig` adalah bridge MCP lokal terpisah yang menjalankan Figma Plugin API pada file terbuka. `figma_eval` dapat mengubah atau menghapus node; gunakan prosedur persetujuan dan verifikasi pada panduan localfig.

## Contoh scope PAT

Personal Access Token dapat diberi scope berikut. Scope menyatakan kemampuan yang diminta token; akses aktual tetap dibatasi oleh file, team, plan, dan izin akun Figma.

| Area | Scope | Kemampuan |
|---|---|---|
| Users | `current_user:read` | Membaca nama, email, dan gambar profil pengguna saat ini |
| Files | `file_comments:read` | Membaca komentar pada file yang dapat diakses |
| Files | `file_comments:write` | Membuat, mengubah, dan menghapus komentar |
| Files | `file_content:read` | Membaca isi file dan merender gambar |
| Files | `file_metadata:read` | Membaca metadata file |
| Files | `file_versions:read` | Membaca riwayat versi file |
| Design systems | `library_assets:read` | Membaca data komponen dan style individual |
| Design systems | `library_content:read` | Membaca komponen dan style yang dipublikasikan dari file individual |
| Design systems | `team_library_content:read` | Membaca komponen dan style library team |
| Development | `file_dev_resources:read` | Membaca dan mencantumkan dev resources pada file yang dapat diakses |
| Development | `file_dev_resources_write` | Membuat dan mengubah dev resources |
| Development | `private_sandbox:connect` | Mendaftarkan private sandbox dan menghubungkannya ke Figma |
| Folders | `folders:read` | Membaca struktur folder team |
| Webhooks | `webhooks:read` | Membaca dan mencantumkan webhooks |
| Webhooks | `webhooks:write` | Membuat, mengubah, dan menghapus webhooks |

Token dibaca melalui `FIGMA_ACCESS_TOKEN`; jangan mencatat nilainya di knowledge base. Jika tidak memerlukan write operations, gunakan token baru dengan scope read-only seminimal mungkin.

## Referensi

- https://developers.figma.com/docs/rest-api/
- https://developers.figma.com/docs/rest-api/authentication/
