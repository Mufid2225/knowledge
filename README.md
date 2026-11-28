# Knowledge Base — Skills, Standards & Workflows untuk AI-Assisted Development

Kumpulan skill, standar kerja, workflow, prompt, dan catatan teknis untuk bekerja dengan AI coding agent (Claude Code, OpenCode, Cursor, Codex, dan sejenisnya). Disusun dari praktik nyata pengembangan web, desktop (Electron), bot, dan integrasi desain — ditulis generik agar bisa dipakai ulang di project apa pun.

**Untuk siapa:** developer yang memakai AI agent dalam kerja sehari-hari dan ingin aturan main yang konsisten: cara menganalisis requirement, menulis PRD, membangun fitur, investigasi bug, review, deploy, sampai mengelola integrasi (Trello, Notion, Figma, Superhuman Docs) dengan aman.

## Struktur

| Folder | Isi |
|---|---|
| `Skills/` | 30 dokumen skill panduan + MOC (peta skill): core development, UI/design/brand, integrasi, React, testing |
| `Standards/` | 6 standar: coding standard, API style guide, commit & git convention, pencegahan secret leak |
| `Workflows/` | 9 workflow utama (Build Feature, Fix Bug, Review PR, Deploy, dll.) |
| `Workflows/Agent Workflows/` | 88 file: 4 workflow agent lengkap (basic-development, bug-investigation, security-audit, ui-design-system) dengan role agent, command, template, dan adapter OpenCode |
| `Prompt Library/` | 12 prompt siap pakai + indeks, untuk task umum (code generation, UI design, API design, dokumentasi, dll.) |
| `Knowledge/` | 25 catatan teknis: architecture, backend (Go), frontend (Next.js/Electron), database, security, DevOps, AI/MCP, tools |
| `Agents/` | 15 file pola agent specialist (Backend, Frontend, James — general) tanpa memori personal |
| `Templates/` | Template project, PRD, dan ADR (log keputusan ringan) |

## Cara pakai

- **Baca langsung di GitHub** — pilih indeks sesuai kebutuhan dari peta di bawah, lalu ikuti tautan antar dokumen.
- **Clone dan buka di Obsidian** — seluruh tautan internal sudah dikonversi ke link Markdown relatif, tetapi struktur foldernya tetap nyaman dinavigasi sebagai vault Obsidian.
- **Adaptasi ke project Anda** — skill dan workflow bisa disalin atau dirujuk dari Claude Code (`.claude/`), OpenCode (`.opencode/`), atau client lain. Sesuaikan path, tool, dan approval gate dengan kebutuhan project; jangan menelan mentah-mentah aturan yang tidak cocok.
- Untuk workflow agent, lihat `Workflows/Agent Workflows/README.md` — ada adapter siap pakai untuk OpenCode.

### Peta indeks

| Area | Mulai dari |
|---|---|
| Skills | [Skills](Skills/README.md) |
| Standards | [Standards](Standards/README.md) |
| Workflows | [Workflows](Workflows/README.md) dan [Agent Workflows](Workflows/Agent%20Workflows/README.md) |
| Prompt Library | [Prompt Library](Prompt%20Library/README.md) |
| Knowledge | [Knowledge](Knowledge/README.md) |
| Agent patterns | [Agents](Agents/README.md) |
| Templates | [Project](Templates/PROJECT_TEMPLATE.md), [PRD](Templates/PRD_TEMPLATE.md), dan [ADR](Templates/ADR_TEMPLATE.md) |

## Catatan kurasi

Repo ini adalah pilihan materi teknis yang telah dikurasi dari knowledge base pribadi, bukan salinan lengkap. Konten profil, catatan project pribadi, konfigurasi client lokal, dan catatan operasional yang hanya relevan bagi pemilik tidak disertakan. Konten personal, kredensial, dan data project pada materi terpilih telah dihapus; contoh yang perlu konteks diganti dengan placeholder generik (nama project, ID, domain, dan path lokal). Angka dan hasil uji yang dipertahankan bersifat ilustratif — verifikasi ulang di lingkungan Anda sendiri.

Sebelum menambahkan materi dari sumber pribadi, periksa isi dan riwayat perubahannya untuk data personal, informasi internal, serta kredensial. Penghapusan dari versi terbaru tidak otomatis menghapus salinan yang pernah masuk ke riwayat Git.

Materi dipilih dan disalin secara selektif dari knowledge base; perubahan di vault asli tidak tersinkron otomatis ke repo ini. Setiap pembaruan perlu melalui kurasi dan pemeriksaan ulang sebelum dibagikan. Catatan kurasi ini terakhir diperbarui pada 28 November 2026.

## Atribusi

Sebagian skill merujuk karya pihak ketiga. Khususnya skill `unslop` ([heydamir/unslop](https://github.com/heydamir/unslop)) berlisensi **CC BY 4.0** — atribusi Damir Sokolovsky dan tautan repo wajib dipertahankan jika menyalin atau mengadaptasi; detail di `Skills/README.md`. Ringkasan skill React diturunkan dari [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (MIT). Konten pihak ketiga tetap mengikuti lisensi asalnya.

## Lisensi

Materi orisinal dalam repo ini ditawarkan berdasarkan MIT — lihat [LICENSE](LICENSE). Materi pihak ketiga dan adaptasinya tetap tunduk pada lisensi serta atribusi masing-masing; keterangan sumber yang diketahui dicatat di [Skills/README.md](Skills/README.md). Jangan menganggap LICENSE repo ini menggantikan atau memperluas izin atas karya pihak ketiga.
