# PRD — UI Design System Agent Workflow

## 1. 🎯 Ringkasan

Workflow universal untuk merancang UI dari konteks produk dan riset referensi
hingga design system, implementasi, visual QA, dan accessibility review.

## 2. ✅ Tujuan & Non-Tujuan

### Tujuan

- Membuat keputusan desain berbasis konteks dan referensi.
- Menjaga konsistensi tokens, components, states, dan responsive behavior.
- Memisahkan riset/desain dari implementasi.

### Non-Tujuan

- Tidak mengklaim referensi sebagai fakta produk.
- Tidak langsung mengubah UI tanpa design direction dan approval.
- Tidak mengaktifkan semua skill/MCP tanpa kebutuhan.

## 3. 👤 User Stories

- Sebagai developer, saya ingin agent membuat konteks dan design system sebelum
  implementasi UI.
- Sebagai pemilik project, saya ingin mereview arah visual sebelum source diubah.

## 4. 📌 Requirements

- Mendukung product context, UX research, visual direction, design system,
  screen specification, implementation, visual QA, dan accessibility.
- Dapat digunakan lintas frontend stack.
- Referensi eksternal dicatat sumber dan tidak disalin secara membabi buta.

## 5. ✔️ Acceptance Criteria

- [ ] Workflow memiliki role dari context sampai visual QA.
- [ ] Design decisions memiliki alasan dan constraint.
- [ ] Implementasi mengacu ke screen spec/design system.
- [ ] QA memeriksa responsive, interaction, dan accessibility.

## 6. 🛠 Tech Stack

Markdown universal; UI UX Pro Max, Design, Design System, UI Styling, Playwright,
Stitch, Impeccable, dan Web Design Guidelines dipakai secara kondisional.

## 7. ✨ Fitur

- Product/design context.
- UX reference research.
- Design tokens dan component specification.
- UI implementation plan.
- Visual dan accessibility QA.

## 8. 📄 Dokumen Terkait

- [WORKFLOW](WORKFLOW.md)
- [UI Design](../../../Skills/UI%20Design.md)
- [Design System](../../../Skills/Design%20System.md)
- [UI Styling](../../../Skills/UI%20Styling.md)

## 9. ❓ Open Questions

- Adapter selain OpenCode dibuat setelah kebutuhan client tersebut muncul.
