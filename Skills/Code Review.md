# 👀 Code Review

> *Panduan melakukan code review yang efektif dan konstruktif.*

## Prinsip
- **Review kode, bukan penulisnya**
- **Ajukan pertanyaan, bukan perintah**
- **Puji hal yang baik** — jangan hanya kritik
- **Otomatiskan yang bisa diautomatisasi** (lint, format, test)

## Checklist Review

### Arsitektur & Desain
- [ ] Apakah perubahan sesuai dengan arsitektur yang ada?
- [ ] Apakah ada over-engineering?
- [ ] Apakah perubahan mudah di-test?

### Fungsionalitas
- [ ] Apakah kode melakukan apa yang dimaksud?
- [ ] Apakah ada edge case yang terlewat?
- [ ] Apakah ada side effect tak terduga?

### Kualitas Kode
- [ ] Apakah kode mudah dibaca?
- [ ] Apakah naming konsisten?
- [ ] Apakah ada kode mati / commented code?
- [ ] Apakah error handling memadai?

### Keamanan
- [ ] Apakah ada input validation?
- [ ] Apakah ada SQL injection / XSS risk?
- [ ] Apakah sensitive data terpapar?

### Performance
- [ ] Apakah ada N+1 query?
- [ ] Apakah ada bottleneck potensial?

## Cara Memberikan Feedback

| Jenis | Contoh |
|-------|--------|
| **Pertanyaan** | "What do you think about...?" |
| **Saran** | "Have you considered...?" |
| **Issue** | "This could cause X because..." |
| **Praise** | "Nice approach on Y!" |
