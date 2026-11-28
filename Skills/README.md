# 🛠️ Skills

> Indeks masuk untuk skill panduan yang dipelihara di repo ini.

## Peta skill

Buka [🧭 MOC Skills](MOC%20Skills.md) untuk melihat skill berdasarkan area kerja:
core development, UI/design/brand, integrasi, React, dan testing.

## Cara menggunakan

1. Identifikasi jenis pekerjaan.
2. Buka dan baca skill yang relevan sebelum mengikuti workflow-nya.
3. Patuhi approval gate dalam skill integrasi; konfirmasi mutasi eksternal secara
   spesifik sebelum menjalankannya.

## Batas katalog

Peta ini hanya mencakup skill yang dipelihara di `Skills/`.
Skill global/vendor Claude Code, OpenCode, Codex, OMP, plugin, dan skill khusus repository
tidak termasuk dalam katalog ini. Baca dokumentasi client
dan periksa runtime untuk mengetahui apa yang benar-benar tersedia.

## Skill global eksternal

Skill berikut dipasang sebagai sumber bersama di `~/.agents/skills/` dan ditautkan
ke `~/.claude/skills/`. OpenCode dan OMP membaca lokasi kompatibel `.agents/skills`;
Codex membacanya langsung. File runtime tidak disalin ke repo ini.

| Skill | Sumber | Catatan |
|---|---|---|
| `security-audit` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Lisensi MIT. Jalankan kode target hanya dalam sandbox OS-enforced sesuai instruksi skill. |
| `unslop` | [heydamir/unslop](https://github.com/heydamir/unslop) | Lisensi CC BY 4.0. Pertahankan atribusi Damir Sokolovsky dan tautan repo jika menyalin atau mengadaptasi. |
| `antislop` dan lima skill terkait | [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | Lisensi MIT. Terpasang di Antigravity `%USERPROFILE%\.gemini\config\skills\` dan OpenCode `%USERPROFILE%\.config\opencode\skills\`. |

Enam skill Anti Slop (`antislop`, `antislop-ui`, `antislop-copywriting`,
`antislop-human`, `antislop-layoutmobile`, `antislop-code`) adalah salinan runtime;
file skill tidak diduplikasi ke repo ini.
