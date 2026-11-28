# FFmpeg & yt-dlp

> Utilitas lokal Windows untuk encoding video dan mengambil informasi/unduhan video yang memang berhak digunakan.

## Fungsi

- **FFmpeg**: membaca, mengolah, dan meng-encode audio/video; aplikasi editing/render video memerlukannya untuk menghasilkan MP4 akhir.
- **yt-dlp**: utilitas command-line untuk mengambil video/metadata dari layanan yang didukung; digunakan untuk mempelajari gaya dari tautan video.

## Instalasi lokal

Dipasang manual, bukan melalui installer aplikasi. Direktori `Downloads` dihindari agar executable tidak tercampur dengan file unduhan sementara.

| Tool | Path executable | Versi contoh | PATH pengguna |
|------|-----------------|-------------------------|---------------|
| FFmpeg | `C:\Tools\ffmpeg\bin\ffmpeg.exe` | `9.0.2-essentials_build-www.gyan.dev` | `C:\Tools\ffmpeg\bin` |
| yt-dlp | `C:\Tools\yt-dlp\yt-dlp.exe` | `2026.10.26` | `C:\Tools\yt-dlp` |

Folder executable di atas telah ditambahkan ke User PATH. Tanggal versi adalah kondisi saat pemasangan; cek ulang setelah pembaruan.

## Verifikasi

Buka terminal baru agar perubahan PATH terbaca, lalu jalankan:

```powershell
ffmpeg -version
yt-dlp --version
```

Untuk menyegarkan deteksi di aplikasi editing/render video, tutup dan buka ulang aplikasinya, lalu jalankan ulang pengecekan alat.

## Sumber resmi

- FFmpeg: [halaman unduhan resmi](https://ffmpeg.org/download.html). Untuk Windows, halaman ini menautkan build dari [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) dan BtbN.
- yt-dlp: [repository resmi dan releases](https://github.com/yt-dlp/yt-dlp).

## Catatan penggunaan

- `yt-dlp` opsional untuk fitur tiru/pelajari gaya; FFmpeg yang dibutuhkan untuk render MP4.
- Gunakan yt-dlp hanya untuk konten yang berhak diakses dan digunakan. Patuhi hak cipta, ketentuan layanan, dan aturan platform terkait.
- Jika memindahkan folder atau executable, perbarui User PATH dan lakukan pengecekan ulang di aplikasi terkait.
