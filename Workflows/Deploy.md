# 🌐 Deploy

> *Workflow untuk deployment aplikasi.*

## Prinsip
- **Otomatis** — deploy harus trigger dari CI/CD, bukan manual
- **Repeatable** — environment yang konsisten
- **Rollback-ready** — harus bisa rollback kapan saja

## Langkah-langkah

### Sebelum Deploy
- [ ] Semua test lulus di CI
- [ ] Code review selesai
- [ ] Merge ke branch yang sesuai
- [ ] Tag version (semantic versioning)

### Deploy ke Staging
- Deploy otomatis dari branch `develop`
- Jalankan integration test
- Lakukan smoke test manual

### Deploy ke Production
- Deploy dari branch `main` / `release`
- Gunakan **rolling update** / **blue-green**
- Monitor setelah deploy (logs, metrics, alerts)

### Rollback Plan
- Jika terjadi issue, rollback ke version sebelumnya
- Fix bug di branch terpisah
- Jangan fix langsung di production

## Checklist Post-Deploy

- [ ] Aplikasi berjalan normal
- [ ] Tidak ada error rate meningkat
- [ ] Semua fitur working
- [ ] Monitor menunjukkan health status OK
