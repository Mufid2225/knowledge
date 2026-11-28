# Secrets & Credential Leak Prevention

> **Status: Disetujui pemilik — pencegahan.** Ini panduan perilaku agent; hook, CI, scanner, dan aturan repository tetap perlu dipasang terpisah jika diinginkan.

Standar ini mengurangi risiko credential tertinggal di source, Git, prompt AI, log, dokumentasi, screenshot, build artifact, atau kanal publik. Berlaku untuk semua project dan AI coding agent setelah pemilik menyetujuinya.

## Prinsip

1. Anggap credential sebagai rahasia sampai pemilik/provider menyatakan nilainya memang publik.
2. Cegah secret masuk ke source control sejak awal; `.gitignore` saja tidak cukup.
3. Sebelum commit, push, pull request, release, deploy, atau upload artifact, lakukan pemeriksaan pencegahan yang sesuai scope.
4. Jika secret ditemukan, jangan tampilkan atau sebarkan nilainya. Laporkan lokasi dan status exposure secara redacted.
5. Menghapus secret dari file terbaru tidak menghapus salinannya dari Git history, log, cache, artifact, atau fork.
6. Ikuti approval gate project dan [Git Convention](Git%20Convention.md). Pemeriksaan bukan izin untuk commit, push, rotate key, mengubah remote, atau menulis ulang history.

## Cakupan secret

Perlakukan hal-hal ini sebagai sensitif:

- API key, access token, refresh token, OAuth code, webhook signing secret, dan session cookie.
- Password, recovery code, private SSH key, private certificate key, signing key, keystore, dan credential database.
- Cloud credentials, service-account JSON, kubeconfig/token, registry credential, package-manager token, serta file auth CLI.
- Connection string yang memuat password/token, URL internal yang memberi akses, dan credential untuk layanan berbayar.
- Data personal atau customer yang aksesnya dibatasi, walaupun bukan credential.

Public/publishable key yang memang dirancang untuk client tidak otomatis rahasia, tetapi tetap perlu pembatasan provider seperti domain, scope, quota, dan API yang boleh dipanggil. Jangan pernah mengirim server key atau credential berprivilege tinggi ke bundle browser/mobile atau variable publik seperti `NEXT_PUBLIC_*` dan `VITE_*`.

## Aturan untuk AI agent

- Jangan meminta user menempelkan nilai secret ke chat bila pemeriksaan dapat dilakukan lokal.
- Jangan menulis, mengulang, menyalin ke output, atau memasukkan nilai secret ke knowledge base, prompt, issue, PR, dokumentasi, fixture, command argument, atau log.
- Jangan mencetak isi `.env`, credential store, auth file, atau environment variable yang berisi credential. Untuk memeriksa keberadaan, tampilkan hanya nama variable dan status set/tidak set.
- Saat memeriksa kandidat secret, jangan menyalin raw diff atau baris sensitif ke transcript. Gunakan scanner lokal dengan redaction; laporkan jenis, file, nomor baris, status Git, dan kepastian tanpa nilai/prefix/suffix.
- Jangan mengirim kandidat secret ke layanan online, MCP, paste service, atau scanner yang melakukan validasi jaringan tanpa persetujuan spesifik pemilik.
- Jangan mencoba memakai credential yang ditemukan. Jangan melakukan revoke/rotate, mengubah provider billing, menghapus remote, force-push, atau rewrite history tanpa persetujuan spesifik.
- Jangan menganggap output model/agent, scanner, hook, `.gitignore`, atau GitHub push protection sebagai jaminan repository bersih.

## Penyimpanan dan pencegahan

- Simpan secret runtime di environment variable atau secret manager yang disetujui, bukan literal di source/config yang dikomit.
- Simpan file `.env` lokal di luar Git. Komit hanya `.env.example` dengan placeholder palsu dan dokumentasi nama variable tanpa nilai nyata.
- Setiap repo harus memiliki aturan ignore yang sesuai, misalnya `.env`, `.env.*`, credential lokal, private key, dan output scanner. Pertahankan allowlist eksplisit untuk contoh aman seperti `.env.example`; jangan meng-ignore seluruh file konfigurasi secara membabi buta.
- Sebelum mengandalkan ignore rule, periksa apakah file sudah tracked. Menambah pola ke `.gitignore` tidak menghapus file dari index atau history.
- Gunakan secret berbeda per aplikasi, project, environment, dan developer bila memungkinkan. Beri scope/permission minimum, masa berlaku pendek, dan nonaktifkan credential yang tidak dipakai.
- Batasi risiko billing dengan budget/spending cap, quota, rate limit, alert pemakaian, serta pembatasan IP/domain/API jika provider mendukungnya. Ini lapisan pengurang dampak, bukan pengganti secret scanning.
- Gunakan data palsu pada test, contoh, screenshot, demo, dan rekaman layar. Hindari dump database atau log production.
- Jangan simpan nilai credential atau salinan file `.env` di knowledge base. Catat nama variable, lokasi secret manager, owner, rotasi, dan prosedur akses saja.

## Pemeriksaan sebelum perubahan dibagikan

Jalankan preflight ini ketika diminta commit/push/PR/release/deploy/upload, atau ketika task menyentuh credential, `.env`, auth, config, log, fixture, atau artifact:

1. **Pastikan target.** Identifikasi repository, branch aktif, remote/branch tujuan, dan perubahan yang akan dibagikan. Periksa `git status --short`; jangan mengubah state Git sebagai bagian pemeriksaan.
2. **Tinjau daftar file dahulu.** Gunakan `git diff --name-only`, `git diff --cached --name-only`, `git ls-files -- <pola-file-secret>`, dan `git check-ignore -v <file>` untuk menemukan scope. Hindari mencetak isi file yang mungkin berisi credential.
3. **Periksa working tree dan staging.** Pastikan file secret tidak ikut staged atau tracked. Ingat bahwa unstage/delete dari tip tidak membersihkan commit sebelumnya.
4. **Pindai perubahan lokal.** Gunakan secret scanner lokal yang tersedia untuk working tree dan staged changes; aktifkan redaction. Jangan instal tool atau hook tanpa approval.
5. **Pindai outgoing commits/history sesuai target.** Sebelum push, cakup commit yang akan dikirim dan riwayat yang relevan, bukan hanya working tree. Jangan menggunakan output raw `git show`/`git log -p` bila berisiko menampilkan secret.
6. **Periksa pertahanan remote.** Bila tersedia, pastikan secret scanning dan push protection di Git host aktif. Status konfigurasi saja bukan bukti semua secret terdeteksi.
7. **Tindaklanjuti temuan.** Jika ada credential nyata atau indikasi kuat secret, jeda publikasi, jangan tampilkan nilainya, lalu beri tahu pemilik. Jika scanner tidak tersedia, lakukan review manual yang aman dan sebutkan keterbatasannya; ketiadaan scanner sendiri bukan alasan otomatis untuk memblokir perubahan.
8. **Laporkan secara redacted.** Sebutkan scope yang diperiksa, alat dan hasil, file/baris kandidat, false-positive yang belum terselesaikan, serta gap pemeriksaan. Jangan tampilkan nilainya.

### Tooling scanner

- Prioritaskan scanner secret lokal yang sudah tersedia, misalnya Gitleaks. Sintaks berbeda antarversi; periksa `gitleaks --help`, gunakan mode direktori untuk working tree dan mode Git/staged untuk index/history, serta atur redaction penuh sebelum menampilkan output.
- Periksa exit code scanner. Catat nama tool dan versinya, bukan nilai credential.
- Jika scanner belum tersedia, jangan instal otomatis. Lakukan review manual scoped pada nama file, status tracked/staged, dan perubahan yang akan dibagikan tanpa mencetak nilai sensitif. Sebutkan bahwa pemeriksaan scanner belum dilakukan dan tawarkan setup scanner sebagai langkah lanjutan.
- Secret scanning hanya melengkapi review perubahan. Ia dapat melewatkan format yang belum dikenal dan dapat menghasilkan false positive; periksa temuan secara lokal tanpa menyalin nilai ke chat.

## Git ignore, hooks, dan CI

- `.gitignore` mencegah file untracked baru masuk secara tidak sengaja; ia tidak melindungi secret yang sudah tracked atau ada di history.
- Pre-commit hook memberi umpan balik cepat, tetapi bisa dilewati dengan `--no-verify`, tidak otomatis aktif di setiap clone, dan bukan kontrol server-side.
- Push protection/secret scanning di Git host atau CI memberi lapisan independen. Aktifkan per repository/organization setelah pemilik meninjau cakupan dan dampaknya.
- Jangan memasang hook, mengubah workflow CI, mengubah aturan branch, atau mengaktifkan integrasi pada semua repository tanpa persetujuan spesifik dan rencana rollback.
- Suppression/allowlist harus sesempit mungkin, menyertakan alasan dan lokasi, tidak pernah berisi nilai secret, serta ditinjau ulang. Jangan membuat pengecualian luas untuk seluruh folder, pola credential, atau provider.

## Respons jika secret terdeteksi

1. **Hentikan penyebaran.** Jangan commit/push/release/upload perubahan yang berisi credential nyata. Bila sudah ada di layanan publik/remote, anggap credential berpotensi telah diambil.
2. **Batasi laporan.** Catat jenis credential, provider, file/baris, commit/status (working tree, staged, committed, pushed), dan waktu penemuan. Jangan salin nilainya atau screenshot yang menampilkannya.
3. **Cabut/rotasi.** Rekomendasikan pencabutan atau rotasi segera. Lakukan hanya setelah pemilik memberi izin spesifik melalui kanal resmi provider; lalu perbarui consumer yang sah. Menghapus baris dari source saja tidak cukup.
4. **Periksa pemakaian dan dampak.** Pemilik/provider perlu memeriksa log aktivitas, penggunaan/billing, scope, dan sistem yang memakai credential tersebut. Terapkan quota, rate limit, atau suspend bila diizinkan.
5. **Bersihkan sumber dengan hati-hati.** Pindahkan secret ke secret manager/environment, perbaiki ignore rule, ganti fixture/log dengan data dummy, lalu pindai ulang.
6. **Tangani history bila perlu.** Jika credential pernah dikomit, menghapusnya dari commit terbaru tidak cukup. History rewrite dan force-push mengganggu kolaborator; jangan jalankan tanpa rencana dan persetujuan pemilik. Koordinasikan dengan tim dan periksa fork, cache, release artifact, log, serta backup.
7. **Verifikasi dan catat.** Pastikan credential lama sudah tidak berlaku (oleh pemilik/provider), versi aman sudah dipindai, dan catatan insiden tidak mengandung nilai sensitif.

## Kriteria preflight

Preflight dapat dilaporkan **Tidak menemukan secret pada scope yang diperiksa** jika:

- target repository dan outgoing changes jelas;
- staged/working changes dan file sensitif yang tracked telah diperiksa;
- scanner lokal yang tersedia berjalan dengan redaction pada cakupan relevan; jika tidak ada scanner, review manual dilakukan dan keterbatasannya dicatat;
- tidak ada temuan credential nyata yang belum ditangani;
- pengecualian false positive memiliki alasan dan scope sempit;
- keterbatasan history, remote protection, atau scanner dinyatakan dengan jujur.

“Tidak ditemukan” tidak berarti mustahil ada secret lain di luar scope, format yang belum dikenal, fork/cache pihak lain, atau nilai yang telah disalin sebelumnya.

## Referensi terkait

- [Git Convention](Git%20Convention.md) — approval gate dan workflow Git.
- [Coding Standard](Coding%20Standard.md) — larangan hardcode credential.
- [README](../Knowledge/Security/README.md) — indeks referensi keamanan.
- [WORKFLOW](../Workflows/Agent%20Workflows/security-audit/WORKFLOW.md) — audit keamanan menyeluruh; gunakan untuk permintaan audit yang sesuai.
- [GitHub secret scanning](https://docs.github.com/code-security/secret-scanning/introduction/about-secret-scanning)
- [GitHub push protection](https://docs.github.com/code-security/secret-scanning/push-protection-for-repositories-and-organizations)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
