# PRD — Library Workflow Agent Universal

## 1. 🎯 Ringkasan

Menyediakan library workflow agent yang bersifat universal dan dapat diambil
oleh AI agent dari knowledge base, lalu dipasang atau disesuaikan ke project
lokal. Workflow pertama yang disediakan adalah `basic-development`.

## 2. ✅ Tujuan & Non-Tujuan

### Tujuan

- Menjadi sumber template workflow yang reusable lintas AI client.
- Memisahkan definisi role agent dari adapter client seperti OpenCode.
- Memberikan alur development dengan approval gate dan verifikasi.

### Non-Tujuan

- Tidak mengubah project sumber ketika template dibaca.
- Tidak menyimpan secret, konfigurasi provider, atau API key.
- Tidak mengunci workflow pada stack, package manager, atau framework tertentu.

## 3. 👤 User Stories

- Sebagai pemilik project, saya ingin AI agent membaca workflow dari path repo
  agar setup kerja project baru konsisten.
- Sebagai pengguna beberapa AI client, saya ingin workflow yang sama memiliki
  adapter sesuai format client yang digunakan.

## 4. 📌 Requirements

- Definisi universal disimpan di `Workflows/Agent Workflows/`.
- Workflow memiliki dokumentasi tujuan, role, urutan, input, output, dan aturan.
- Adapter OpenCode menyediakan file yang dapat disalin ke `.opencode/` project.
- Template tidak mengasumsikan command verifikasi tertentu.
- Dokumentasi ditulis dalam Bahasa Indonesia.

## 5. ✔️ Acceptance Criteria (Definisi Selesai)

- [ ] AI agent dapat menemukan workflow `basic-development` dari README index.
- [ ] Workflow universal dapat dipahami tanpa bergantung pada OpenCode.
- [ ] Adapter OpenCode memiliki command audit, plan, implement, dan verify.
- [ ] Adapter memiliki batasan permission dan approval gate yang jelas.

## 6. 🛠 Tech Stack

- Markdown sebagai format definisi dan template.
- OpenCode Markdown frontmatter untuk adapter OpenCode.

## 7. ✨ Fitur

- Workflow `basic-development`.
- Role Analyst, Planner, Builder, Reviewer, dan Verifier.
- Template laporan, plan, dan project adapter.
- Adapter OpenCode yang dapat disalin ke project.

## 8. 📄 Dokumen Terkait

- [README](README.md)
- [WORKFLOW](basic-development/WORKFLOW.md)
- [README](../README.md)

## 9. ❓ Open Questions

- Adapter client selain OpenCode dapat ditambahkan ketika workflow pertama sudah
  dipakai dan pola integrasinya tervalidasi.
