# 🤖 Agent Workflows

Library workflow agent universal yang bisa dibaca dan diambil oleh berbagai AI
client. Definisi utamanya tidak bergantung pada OpenCode, Claude Code, Codex,
atau client tertentu.

## Workflow Tersedia

| Workflow | Kegunaan | Status |
|---|---|---|
| [basic-development](basic-development/WORKFLOW.md) | Pengembangan fitur atau perubahan umum | Aktif |
| [security-audit](security-audit/WORKFLOW.md) | Audit security codebase, secret, Git, dependency, dan runtime | Aktif |
| [bug-investigation](bug-investigation/WORKFLOW.md) | Investigasi bug evidence-first sampai regression verification | Aktif |
| [ui-design-system](ui-design-system/WORKFLOW.md) | Context, riset, design system, implementasi UI, dan visual QA | Aktif |

## Cara Menggunakan

Berikan path workflow yang dipilih kepada AI agent di project. Contoh:

```text
Workflows/Agent Workflows/basic-development
# atau
Workflows/Agent Workflows/security-audit
```

Instruksi yang dapat digunakan:

> Baca workflow yang dipilih dari path tersebut. Sesuaikan adapter
> dengan AI client dan project ini. Jangan menyalin asumsi stack, command, atau
> permission dari project lain tanpa memeriksa konfigurasi project sekarang.

## Struktur

- `WORKFLOW.md` — definisi universal: tujuan, role, urutan, input, output, dan aturan.
- `agents/` — instruksi role agent yang client-agnostic.
- `templates/` — format dokumen dan project adapter.
- `adapters/opencode/` — implementasi khusus OpenCode yang dapat disalin ke `.opencode/`.

## Prinsip

- Workflow universal adalah sumber konsep dan kontrak kerja.
- Adapter client adalah detail teknis implementasi.
- Project tetap menjadi sumber kebenaran untuk stack, command, dan struktur kode.
- Human approval diperlukan sebelum implementasi yang mengubah source code.
- Hasil workflow dapat dicatat ke Notion melalui Notion MCP setelah konfirmasi;
  Trello digunakan bila hasilnya juga perlu menjadi task operasional.

## Menambah Workflow Baru

Buat folder baru dengan pola yang sama, misalnya `bug-fixing`, `code-review`,
atau `research-spike`. Jangan memasukkan aturan yang hanya berlaku untuk satu
project ke workflow universal.
