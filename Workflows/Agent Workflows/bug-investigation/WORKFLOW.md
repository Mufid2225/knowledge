# Bug Investigation — Universal Agent Workflow

## Tujuan

Menyelesaikan bug berdasarkan bukti: reproduksi, pengumpulan evidence, root
cause, fix plan, implementasi terkontrol, dan regression verification.

## Pipeline

```text
Investigation-Aperture → Investigation-Blueprint → Investigation-Causeway
→ Investigation-Debugger → Investigation-Executor → Investigation-Firewall
```

## Role Agent

| Role | Tanggung jawab | Boleh mengubah source? |
|---|---|---|
| Aperture | Intake, klarifikasi, dan scope bug | Tidak |
| Blueprint | Reproduksi dan kumpulkan evidence | Tidak |
| Causeway | Analisis root cause dan regression surface | Tidak |
| Debugger | Menulis fix plan dan test strategy | Tidak; report/plan saja |
| Executor | Implementasi sesuai plan yang disetujui | Ya, sesuai scope |
| Firewall | Regression test dan verification | Tidak |

## Aturan

1. Baca `AGENTS.md`, `CONTEXT.md`, PRD, dan dokumentasi project.
2. Reproduksi bug sebelum menyimpulkan root cause jika memungkinkan.
3. Bedakan gejala, trigger, root cause, dan dampak.
4. Gunakan test yang gagal atau langkah reproduksi sebagai evidence.
5. Jangan mengubah source selama investigasi dan planning.
6. Executor hanya menyentuh file di plan yang sudah disetujui.
7. Verification harus mencakup regression dan acceptance criteria.

## Tool Routing

- `sequential-thinking`: root cause dan bug multi-layer.
- `playwright`: bug UI/browser/Electron.
- `context7`: perilaku library/framework.
- Superpowers `systematic-debugging`, `test-driven-development`, dan
  `verification-before-completion` bila tersedia.
- `ponytail-review`: cek solusi agar tidak over-engineered setelah fix.
- React Best Practices/Composition Patterns untuk bug React.

## Output

```text
BUG-REPORT-NNN.md
BUG-PLAN-NNN.md
BUG-VERIFY-NNN.md
```

## Approval Gate

Investigasi → report → plan → human approval → implement → verify.
Report, root cause, dan verification notes dapat dicatat ke Notion setelah
konfirmasi; Trello opsional untuk task perbaikannya.
