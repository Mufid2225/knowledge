# Adapter OpenCode — security-audit

Salin adapter ini ke `.opencode/` project setelah mengisi security adapter
project. File universal tetap menjadi kontrak utama; command, permission, dan
verification gate harus disesuaikan dengan project.

## Role Mapping

| Universal | OpenCode |
|---|---|
| Aegis | `security-aegis` |
| Bastion | `security-bastion` |
| Citadel | `security-citadel` |
| Defender | `security-defender` |
| Engineer | `security-engineer` |
| Fortress | `security-fortress` |

## Commands

```text
/security-audit [scope]
/security-secrets [scope]
/security-plan [report]
/security-verify [plan]
```

Semua auditor dan verifier bersifat read-only. Hanya report di
`.opencode/reports/` yang boleh ditulis oleh agent audit/plan/verify.

## Skill dan MCP Routing

- `sequential-thinking`: threat model dan temuan kompleks.
- `context7`: dokumentasi security framework/library.
- `playwright`: runtime website/Electron check.
- `filesystem`: inspeksi file bila diperlukan.
- `firecrawl`/`fetch`: referensi security publik.
- `ponytail-review`: opsional setelah hardening untuk cek over-engineering.

MCP bersifat kondisional dan tidak boleh diaktifkan hanya karena workflow ini
dipasang. Jangan memasukkan API key atau nilai secret ke konfigurasi.
