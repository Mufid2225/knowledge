---
description: Scan project for secrets and Git exposure without printing values
agent: security-bastion
subtask: true
---

Audit secret dan Git exposure pada scope berikut:

$ARGUMENTS

Periksa source, `.env*`, `.gitignore`, tracked files, diff/history, CI/CD,
fixture, log, docs, dan artifact. Nilai secret tidak boleh dicetak. Simpan
report ke `.opencode/reports/`.
