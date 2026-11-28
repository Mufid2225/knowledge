# Security Audit — Universal Agent Workflow

## Tujuan

Melakukan audit keamanan read-only terhadap codebase, konfigurasi, Git,
dependency, dan runtime aplikasi, lalu menghasilkan temuan berbasis bukti dan
plan hardening yang dapat diverifikasi.

## Pipeline

```text
Security Scope
  ↓
Secret & Environment Audit
  ↓
Git Exposure Audit
  ↓
Code & Configuration Review
  ↓
Dependency Review
  ↓
Runtime Security Check
  ↓
Security Report
  ↓
Hardening Plan
  ↓
Approved Implementation
  ↓
Security Verification
```

## Role Agent

| Role | Tanggung jawab | Boleh mengubah source? |
|---|---|---|
| Aegis | Menentukan scope dan menggabungkan audit | Tidak |
| Bastion | Secret, environment, Git tracking/history | Tidak |
| Citadel | Code, config, dependency, auth, input boundary | Tidak |
| Defender | Runtime website/API/Electron/mobile bila tersedia | Tidak |
| Engineer | Mengubah temuan menjadi plan hardening | Tidak; report saja |
| Fortress | Memeriksa fix dan acceptance criteria | Tidak; report saja |

## Aturan Secret

- Jangan membaca atau mencetak nilai secret secara utuh.
- Report hanya boleh menyebutkan jenis secret, path, nomor baris, dan fingerprint
  yang aman bila diperlukan.
- Jangan menyalin isi `.env`, private key, token, cookie, atau database credential.
- Jika credential terindikasi bocor, rekomendasikan rotasi; jangan mencoba memakai
  credential tersebut.

## Area Audit

### Secret & Environment

- Hardcoded API key, token, password, credential, private key, dan internal URL.
- `.env*`, `.env.example`, CI/CD config, test fixture, mock, log, docs, dan build.
- Variable public seperti `NEXT_PUBLIC_*` atau `VITE_*` yang berisi secret.
- Kesesuaian environment variable source dengan `.env.example`.

### Git Exposure

- Tracked secret files.
- `.gitignore` yang hilang atau terlalu longgar.
- Secret pada commit/history/diff.
- Build artifact atau generated file yang ikut terlacak.

### Code & Configuration

- XSS, unsafe HTML, injection, SSRF, path traversal, command injection.
- Auth, authorization, IDOR, CSRF, CORS, session, cookie, rate limiting.
- Error leakage, sensitive logging, unsafe upload, deserialization.
- Dependency dan konfigurasi security framework.

### Runtime

- Akses tanpa auth dan broken authorization.
- Response error, redirect, cookie, security headers, dan input handling.
- Electron: preload, IPC, `contextIsolation`, `nodeIntegration`, sandbox,
  navigation, external URL, dan filesystem boundary.
- Mobile: hanya bila project adapter mendefinisikan tool dan scope yang aman.

## Tool Routing

- `sequential-thinking`: threat model dan temuan kompleks.
- `context7`: dokumentasi resmi framework/library.
- `playwright`: browser/Electron runtime check dan screenshot evidence.
- `filesystem`: inspeksi file bila client membutuhkannya.
- `firecrawl`/`fetch`: riset dokumentasi atau security reference publik.
- `ponytail-review`: opsional setelah plan untuk mengurangi hardening yang
  over-engineered; bukan security scanner.

## Severity

- `CRITICAL`: credential aktif bocor, remote code execution, data loss, auth bypass.
- `HIGH`: exploit realistis, broken authorization, secret tracked, gate gagal.
- `MEDIUM`: defense-in-depth hilang atau risiko yang membutuhkan kondisi tertentu.
- `LOW`: hygiene, dokumentasi, atau hardening minor.

## Approval Gate

Audit → report → plan → persetujuan manusia → implementasi → verify.
Audit tidak boleh memperbaiki source. Jangan melakukan penetration test aktif
terhadap sistem eksternal tanpa scope dan otorisasi eksplisit.
Security report dan hardening decision dapat dicatat ke Notion setelah
konfirmasi; Trello opsional untuk remediation task.
