# PRD — Security Audit Agent Workflow

## 1. 🎯 Ringkasan

Workflow read-only untuk menemukan risiko keamanan pada codebase, konfigurasi,
Git tracking/history, dependency, dan runtime aplikasi. Workflow bersifat
universal; detail stack dan command ditentukan oleh project adapter.

## 2. ✅ Tujuan & Non-Tujuan

### Tujuan

- Mendeteksi secret, konfigurasi berbahaya, dan celah umum secara sistematis.
- Menghasilkan temuan berbasis bukti tanpa membocorkan nilai secret.
- Memisahkan audit, perencanaan perbaikan, implementasi, dan verifikasi.

### Non-Tujuan

- Bukan pengganti penetration test profesional atau security assessment dengan
  izin formal.
- Tidak menguji sistem pihak lain tanpa otorisasi.
- Tidak mengubah source code saat audit.

## 3. 👤 User Stories

- Sebagai pemilik project, saya ingin tahu apakah secret masuk source code atau
  Git agar bisa segera merotasi credential.
- Sebagai developer, saya ingin temuan security memiliki bukti, severity, dan
  plan perbaikan yang bisa dieksekusi.

## 4. 📌 Requirements

- Memeriksa source, environment files, `.gitignore`, tracked files, dan history.
- Memeriksa risiko code dan konfigurasi sesuai stack project.
- Mendukung runtime check menggunakan browser automation jika tersedia.
- Tidak pernah menulis nilai secret ke chat atau report.
- Menulis report hanya ke lokasi report yang diizinkan.
- Memiliki adapter khusus client dan project.

## 5. ✔️ Acceptance Criteria (Definisi Selesai)

- [ ] Audit mencakup secret, Git exposure, code/config, dependency, dan runtime.
- [ ] Temuan memiliki ID, severity, path/baris, bukti aman, dampak, dan arah fix.
- [ ] Audit dan verifikasi read-only; implementasi menunggu plan disetujui.
- [ ] Workflow dapat diadaptasi tanpa asumsi Electron, Next.js, atau package manager.

## 6. 🛠 Tech Stack

- Markdown universal.
- `rg` dan Git read-only bila tersedia.
- Playwright, Context7, Sequential Thinking, dan MCP lain secara kondisional.

## 7. ✨ Fitur

- Secret dan environment audit.
- Git exposure audit.
- Code/config security review.
- Dependency review.
- Runtime security check.
- Security hardening plan dan verification.

## 8. 📄 Dokumen Terkait

- [WORKFLOW](WORKFLOW.md)
- [README](../../../Knowledge/Security/README.md)
- [Code Review](../../../Skills/Code%20Review.md)

## 9. ❓ Open Questions

- Tool SAST/secret scanner dedicated dapat ditambahkan per project jika sudah
  disetujui dan tersedia.
