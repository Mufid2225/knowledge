# Trello Manager Safe

> Skill untuk inspeksi dan pengelolaan Trello dengan prinsip aman.

## Kegunaan

- Melihat board, list, card, label, dan checklist.
- Membuat atau memperbarui item Trello.
- Memindahkan card dan mengelola checklist.
- Archive dan restore card atau list.

## Aturan

- Prioritaskan Trello MCP saat terhubung; jika tidak tersedia atau error, gunakan REST API melalui helper `trello_api.py` (membaca `TRELLO_API_KEY` dan `TRELLO_API_TOKEN` dari environment lokal).
- Jangan menghapus data Trello secara permanen; gunakan operasi archive.
- Selalu minta konfirmasi eksplisit sebelum mutasi (`--confirm`).

## Sumber Skill & Script

- OpenCode: `~/.config/opencode/skills/trello-manager-safe/SKILL.md`
- Antigravity / Gemini: `~/.gemini/config/skills/trello-manager-safe/SKILL.md`
- Helper Python: `scripts/trello_api.py`
