# PRD — Bug Investigation Agent Workflow

## 1. 🎯 Ringkasan

Workflow universal untuk menyelidiki bug secara evidence-first, menemukan root
cause, membuat rencana fix, dan memverifikasi regression setelah implementasi.

## 2. ✅ Tujuan & Non-Tujuan

### Tujuan

- Memisahkan reproduksi, analisis, planning, implementasi, dan verifikasi.
- Menghasilkan bukti dan root cause yang dapat diverifikasi.
- Dapat digunakan lintas stack dan AI client.

### Non-Tujuan

- Tidak langsung memperbaiki bug saat investigasi.
- Tidak mengarang root cause tanpa bukti.
- Tidak mengubah file di luar scope plan.

## 3. 👤 User Stories

- Sebagai developer, saya ingin agent mereproduksi dan memahami bug sebelum
  mengubah kode.
- Sebagai reviewer, saya ingin melihat hubungan antara root cause, fix, dan
  regression test.

## 4. 📌 Requirements

- Mendukung bug UI, backend, database, Electron, dan runtime.
- Menghasilkan report, plan, dan verification report.
- Memakai tool/skill hanya jika relevan dan tersedia.
- Menunggu approval manusia sebelum implementasi.

## 5. ✔️ Acceptance Criteria

- [ ] Workflow memiliki role dari intake sampai verification.
- [ ] Setiap temuan memiliki evidence path/baris atau langkah reproduksi.
- [ ] Plan memiliki file scope, test, rollback, dan acceptance criteria.
- [ ] Workflow tidak mengasumsikan stack tertentu.

## 6. 🛠 Tech Stack

Markdown universal; Playwright, Context7, Sequential Thinking, dan skill
debugging dipakai secara kondisional.

## 7. ✨ Fitur

- Reproduction dan evidence collection.
- Root cause analysis.
- Regression-aware fix plan.
- Verification gate.

## 8. 📄 Dokumen Terkait

- [WORKFLOW](WORKFLOW.md)
- [Bug Investigation](../../../Skills/Bug%20Investigation.md)
- [Fix Bug](../../Fix%20Bug.md)

## 9. ❓ Open Questions

- Adapter client tambahan dapat dibuat setelah pola OpenCode tervalidasi.
