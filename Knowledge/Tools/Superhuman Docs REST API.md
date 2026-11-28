# Superhuman Docs REST API

> Catatan operasional lokal untuk memakai REST API resmi Superhuman Docs (API kompatibel Coda) melalui Python, terutama saat MCP sedang tidak tersedia atau kuotanya tercapai.

## Endpoint dan autentikasi

- Base URL: `https://coda.io/apis/v1`.
- Auth: header `Authorization: Bearer <token>`.
- Token environment: `SUPERHUMAN_API_TOKEN`.
- Pakai Python `urllib` bawaan bila cukup; tidak perlu menambahkan dependency.
- Browser doc ID dapat berbeda dari API doc ID. Contoh: browser `_dXXXX`, API `XXXX`. Temukan ID aktual dari MCP atau API dan uji GET; jangan mengasumsikan prefiks untuk semua ID.

## Penyimpanan token

- User-scoped environment variable bukan secret manager: nilainya tersimpan untuk akun Windows dan dapat diwariskan ke proses anak. Batasi token ke satu doc/table dan rotasi/revoke jika terekspos.
- Setelah mengubah environment variable persisten, buka ulang terminal/agent agar proses baru mewarisi nilainya.
- Jangan meminta user mengirim nilai token melalui chat.

Untuk menyimpannya permanen pada environment user Windows tanpa menuliskan token ke command history, jalankan di PowerShell:

```powershell
$secure = Read-Host "Superhuman API token" -AsSecureString
$ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
try {
    $token = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
    [Environment]::SetEnvironmentVariable("SUPERHUMAN_API_TOKEN", $token, "User")
    $env:SUPERHUMAN_API_TOKEN = $token
    "SUPERHUMAN_API_TOKEN tersimpan untuk user dan sesi PowerShell ini."
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
    Remove-Variable token, secure, ptr -ErrorAction SilentlyContinue
}
```

Tutup dan buka ulang aplikasi/terminal agent agar proses baru mewarisi environment variable. Variabel user-scoped tidak dienkripsi sebagai secret manager; lindungi akun Windows dan batasi scope token.

## Alur baca

1. Gunakan MCP dahulu bila aktif dan kuota tersedia; MCP lebih nyaman untuk resolusi resource dan typed cells.
2. Jika MCP terbatas, lakukan REST GET dengan Python, token dari `os.environ`, dan timeout.
3. Untuk rows: `GET /docs/{docId}/tables/{tableIdOrName}/rows?limit=...`; pagination melalui `nextPageToken`.
4. Jangan cetak token/header/request lengkap. Error cukup dilaporkan sebagai status HTTP dan pesan yang sudah aman.

```python
import json
import os
import urllib.request

token = os.environ["SUPERHUMAN_API_TOKEN"]
req = urllib.request.Request(
    "https://coda.io/apis/v1/docs/<docId>/tables/<tableId>/rows?limit=100",
    headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
)
with urllib.request.urlopen(req, timeout=30) as response:
    data = json.load(response)
```

## Alur tulis row

Endpoint resmi: `POST /docs/{docId}/tables/{tableIdOrName}/rows`, body berbentuk `{"rows":[{"cells":[{"column":"<columnId>","value":"..."}]}]}`.

- Baca schema tabel terlebih dahulu; gunakan column ID dan nilai SelectList yang tepat.
- Untuk cell opsional yang kosong, lebih aman menghilangkan cell dari `cells` daripada mengirim `null` (request null pernah ditolak 400).
- Mutasi asynchronous: respons normal HTTP 202 dengan `requestId`. Poll `GET /mutationStatus/{requestId}` secara terbatas, lalu GET rows untuk verifikasi.
- Kalau timeout/hasil tidak jelas, baca tabel dulu sebelum retry agar tidak menggandakan baris.
- Jangan set `keyColumns` (upsert) kecuali memang diminta dan key-nya sudah dipastikan.
- Minta konfirmasi pengguna sebelum menulis; minta konfirmasi baru untuk operasi bulk/destruktif.
- REST mutation sudah diuji: setelah optional due-date cell dihilangkan (bukan `null`), POST mengembalikan HTTP 202, mutation status menjadi `completed=true`, dan GET berikutnya memverifikasi seluruh task baru. Tetap uji dengan perubahan kecil yang disetujui sebelum operasi bulk lain.

## Rate limit

Dokumentasi resmi saat dicatat menyebut general read 100 request/6 detik, write 10 request/6 detik, dan doc-content write 5 request/10 detik. Batas dapat berubah, berlaku per user/IP lintas dokumen, dan 429 harus ditangani dengan backoff terbatas. REST API bukan tanpa batas; hanya transport alternatif dari MCP.

## Hasil uji lokal

- Superhuman Docs MCP: GET/read berhasil untuk dokumen dan task table; setelah beberapa operasi, MCP menolak request karena weekly quota.
- REST API Python: GET document dan GET task rows berhasil HTTP 200 menggunakan env token; API doc ID yang benar tanpa prefiks `_d`.
- REST insert: beberapa row task ditambahkan via endpoint row API; HTTP 202, status mutasi selesai, dan hasil terverifikasi melalui GET.

## Referensi

- [Superhuman Docs API basics](https://help.superhuman.com/hc/en-us/articles/46210310809613-Superhuman-Docs-API-basics)
- [API reference](https://coda.io/developers/apis/v1)
- [Superhuman Docs Safe](../../Skills/Superhuman%20Docs%20Safe.md)
