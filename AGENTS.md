# AGENTS.md

Panduan singkat untuk AI agent yang bekerja di repo ini.

## Tujuan repo

Knowledge base publik berisi skill, standar, workflow, prompt, dan catatan teknis untuk AI-assisted development. Bukan source code aplikasi.

## Struktur

- `Skills/` — skill panduan + MOC; mulai dari `Skills/README.md`.
- `Standards/` — standar coding, API, commit, git, dan pencegahan secret leak.
- `Workflows/` — workflow utama; `Workflows/Agent Workflows/` berisi workflow agent lengkap dengan adapter.
- `Prompt Library/` — prompt siap pakai.
- `Knowledge/` — catatan teknis per area.
- `Agents/` — pola agent specialist.
- `Templates/` — template project, PRD, ADR.

## Konvensi

1. Tulis dokumentasi dalam Bahasa Indonesia, kecuali dokumen yang memang berbahasa Inggris.
2. Jangan pernah menulis secret, token, atau kredensial ke file mana pun di repo ini.
3. Skill dan workflow di sini adalah referensi — adaptasi ke project masing-masing, jangan menyalin aturan yang tidak cocok.
4. Perubahan minimal dan tepat sasaran; jangan refactor atau menulis ulang konten di luar scope yang diminta.
5. Pertahankan atribusi pihak ketiga (mis. `unslop`, CC BY 4.0 — lihat `Skills/README.md`).
6. Verifikasi sebelum selesai: baca ulang file yang diubah, pastikan tautan relatif valid dan tidak ada data personal.
