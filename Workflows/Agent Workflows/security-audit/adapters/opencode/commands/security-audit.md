---
description: Run a read-only security audit of the current project
agent: security-aegis
subtask: true
---

Jalankan security-audit universal pada scope berikut:

$ARGUMENTS

Baca `WORKFLOW.md` dan `SECURITY-ADAPTER.md`. Audit harus mencakup secret,
environment, Git exposure, code/config, dependency, dan runtime bila diizinkan.
Tulis report baru ke `.opencode/reports/` tanpa membocorkan nilai secret.
