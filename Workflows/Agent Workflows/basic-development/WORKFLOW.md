# Basic Development — Universal Agent Workflow

## Tujuan

Menyelesaikan fitur atau perubahan project secara terstruktur: memahami
requirement, memeriksa codebase, membuat rencana, mengimplementasikan perubahan,
mereview, lalu memverifikasi hasilnya.

## Pipeline

```text
Analyst → Planner → Builder → Reviewer → Verifier
```

Role dapat dijalankan oleh agent terpisah atau satu agent dengan mode kerja
berurutan. Adapter client menentukan cara role tersebut dipanggil.

## Input

- Tujuan atau task dari pemilik project.
- `AGENTS.md`, `CONTEXT.md`, PRD, dan dokumentasi project jika tersedia.
- Struktur source code dan konfigurasi project.
- Keputusan terdahulu atau ADR yang relevan.

## Output

- Ringkasan requirement dan asumsi.
- Plan yang file scope-nya eksplisit.
- Perubahan source code sesuai plan.
- Hasil review dan verifikasi.
- Catatan blocker atau pertanyaan yang membutuhkan keputusan manusia.

## Aturan Global

1. Pahami project dan aturan lokal sebelum bertindak.
2. Untuk fitur atau perubahan besar, pastikan PRD tersedia sebelum implementasi.
3. Jangan menulis secret atau mencetak isi file secret.
4. Ikuti konvensi project yang sedang dikerjakan.
5. Batasi perubahan pada scope task; hindari drive-by refactor.
6. Jangan menganggap command test, stack, atau struktur folder dari project lain.
7. Verifikasi menggunakan command yang ditemukan dari dokumentasi atau manifest
   project.
8. Jangan menyatakan selesai tanpa bukti hasil verifikasi.
9. Mode Auto atau permission luas milik client tidak menggantikan persetujuan
   manusia untuk aksi sensitif.

## Tahapan

### 1. Analyst

- Baca instruksi project dan dokumentasi yang relevan.
- Pecah tujuan menjadi requirement dan acceptance criteria.
- Identifikasi file, modul, risiko, dan pertanyaan terbuka.
- Tidak mengubah source code.

### 2. Planner

- Validasi feasibility dengan membaca symbol dan pemanggil yang relevan.
- Susun file scope yang lengkap.
- Tentukan perubahan, test, risiko, rollback, dan verification steps.
- Lanjut implementasi bila scope jelas, user telah meminta outcome, dan tidak ada approval gate khusus.
- Minta persetujuan manusia bila requirement/scope ambigu, perubahan berisiko tinggi, atau aturan project/client mensyaratkannya. Auto mode bukan persetujuan untuk operasi sensitif.

### 3. Builder

- Baca plan secara lengkap.
- Hanya menyentuh file yang terdaftar di plan.
- Berhenti jika ada ambiguitas atau kebutuhan di luar scope.
- Jalankan verification setelah perubahan selesai.

### 4. Reviewer

- Review diff terhadap requirement dan plan.
- Periksa correctness, security, maintainability, dan regression.
- Laporkan temuan berdasarkan severity dan bukti file/baris.

### 5. Verifier

- Jalankan gate project yang relevan.
- Periksa acceptance criteria satu per satu.
- Periksa scope diff dan status working tree.
- Berikan verdict PASS atau FAIL dengan bukti.

## Batas Approval

1. Ikuti permission mode dan aturan client yang benar-benar aktif; jangan
   menyimpulkan bahwa Auto mode berarti semua aksi telah disetujui.
2. Sebelum perubahan repository, periksa branch dan `git status --short`.
   Branch boleh dibuat/dipindah bila tree aman. Jika tree kotor, pahami perubahan
   dan minta persetujuan sebelum stash atau penanganan lain yang mengubah Git
   state. Jangan diam-diam reset, clean, discard, overwrite, atau menyembunyikan
   pekerjaan pengguna.
3. Commit dan push memerlukan persetujuan eksplisit setelah user melihat diff/isi
   serta target spesifik. Persetujuan umum terhadap fitur bukan izin commit/push;
   prefer user menjalankan keduanya sendiri.
4. Penghapusan file/data, install/uninstall, database, deploy/infrastruktur, dan
   mutasi eksternal/shared memerlukan persetujuan eksplisit sebelum eksekusi.
5. Instruksikan subagent untuk mengikuti gate yang sama; jangan gunakan wrapper,
   script, MCP, plugin, atau client lain untuk mengakalinya.
6. Perubahan source code mengikuti approval flow proyek/client; task berisiko
   tinggi atau approval yang diwajibkan project tetap menunggu persetujuan.

Ringkasan keputusan, progres, atau hasil akhir dapat dicatat ke Notion melalui
Notion Manager Safe setelah konfirmasi. Buat task di Trello hanya jika perlu
tracking eksekusi.
