# Herdr TUI

> Catatan penggunaan Herdr terminal workspace manager di Windows.

## Fungsi

Herdr TUI mengelompokkan terminal dan coding agent dalam satu antarmuka terminal. Gunakan satu **space/workspace** per repo atau project, lalu jalankan CLI agent di pane PowerShell workspace tersebut. Tab cocok untuk membedakan task; pane menampung terminal terpisah.

Herdr TUI dan Herdr App adalah program serta session server terpisah. Session dari salah satunya tidak muncul otomatis di yang lain.

## Alur kerja Windows

Jalankan `herdr` dari direktori project untuk membuka atau menyambungkan ke session TUI. Terminal awal memakai PowerShell. Di workspace baru, pindah ke folder repo lalu jalankan agent seperti `codex`, `claude`, `opencode`, `omp`, atau `hermes`.

- **New** di sidebar membuat workspace/space baru untuk project lain.
- `+` di bar atas membuat tab dalam workspace terpilih.
- `Ctrl+B`, lalu `?` menampilkan keybindings. `Ctrl+B`, lalu `Q` melepas client; server dan pane tetap berjalan. Jalankan `herdr` lagi untuk menyambung.
- Menutup client/detach tidak menghentikan agent. Jika server Herdr atau komputer berhenti, proses terminal berhenti; pemulihan percakapan agent memerlukan integrasi agent yang mendukung resume.

Di Windows, Herdr bisa membuka pane di direktori yang ditentukan. Setelah `Set-Location`/`cd` di PowerShell, pelacakan live working directory belum selalu akurat untuk pemulihan layout. Perintah agent tetap berjalan di folder aktif shell, tetapi Herdr mungkin tidak menyimpan perubahan folder terakhir dengan benar setelah server restart.

## Konfigurasi

Menu **Settings** mengatur tema, indikator agent, bunyi, toast/notifikasi, dan integrasi. Pengaturan lanjutan berada di `%APPDATA%\herdr\config.toml`. Contohnya shell default, folder awal pane baru, keybindings, sidebar, dan lokasi Git worktree. Herdr tetap bisa dipakai tanpa file konfigurasi khusus.

## Agent integrations

Integrasi bersifat opsional. Tanpanya, Herdr tetap dapat menjalankan agent dan mengenali agent yang didukung dari terminal. Integrasi dapat memberi status yang lebih baik dan membantu membuka kembali percakapan setelah server Herdr berhenti.

Memasang integrasi akan menambahkan hook/plugin Herdr ke konfigurasi agent terkait. Penggunaan Herdr tanpa memasang integrasi tidak mengubah konfigurasi model/provider, MCP, atau skills. Pasang hanya untuk agent yang memang ingin diintegrasikan; periksa perubahan konfigurasi jika melakukan install/uninstall.

## Rujukan resmi

- [Quick start](https://herdr.dev/tui/docs/quick-start/)
- [Konfigurasi](https://herdr.dev/tui/docs/configuration/)
- [Agent dan status](https://herdr.dev/tui/docs/agents/)
- [Integrasi agent](https://herdr.dev/tui/docs/integrations/)
- [Dukungan Windows](https://herdr.dev/tui/docs/windows-beta/)
