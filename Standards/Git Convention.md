# 🌿 Git Convention

> *Standar penggunaan Git untuk workflow yang rapi dan kolaboratif.*

## Branch Strategy

```
main          ← produksi (hanya dari merge)
  ├── develop       ← integrasi
  │     ├── feat/xxx    ← fitur baru
  │     ├── fix/xxx     ← perbaikan bug
  │     ├── refactor/xxx ← refactoring
  │     └── chore/xxx   ← maintenance
  └── hotfix/xxx  ← perbaikan darurat (langsung ke main)
```

## Branch Naming

| Tipe | Format | Contoh |
|------|--------|--------|
| Feature | `feat/<deskripsi-singkat>` | `feat/user-authentication` |
| Bug Fix | `fix/<deskripsi-singkat>` | `fix/login-error-handling` |
| Refactor | `refactor/<deskripsi>` | `refactor/api-service` |
| Chore | `chore/<deskripsi>` | `chore/update-dependencies` |
| Hotfix | `hotfix/<deskripsi>` | `hotfix/security-patch` |
| Docs | `docs/<deskripsi>` | `docs/api-guide` |

## Workflow

### Membuat Branch Baru
```bash
git checkout -b feat/fitur-baru
```
- Sebelum switch/create branch, periksa `git status --short`. Branch boleh dibuat/dipindah bila berguna.
- Jika working tree kotor, jangan diam-diam stash, commit, reset, clean, discard, atau overwrite. Jelaskan opsi dan minta persetujuan atas penanganan spesifik sebelum mengubah state.

### Commit
Gunakan [Commit Convention](Commit%20Convention.md) untuk pesan commit.
- Agent tidak boleh menjalankan commit sampai user telah meninjau diff dan memberi persetujuan eksplisit terhadap commit spesifik. Persetujuan umum atas task tidak cukup; prefer user sendiri menjalankan commit.

### Push & Pull Request
```bash
git push origin feat/fitur-baru
```
- Sebelum push/PR, baca [Secrets & Credential Leak Prevention](Secrets%20&%20Credential%20Leak%20Prevention.md) dan lakukan pemeriksaan pencegahan pada perubahan serta commit yang akan dibagikan. Jika scanner tidak tersedia, lakukan review manual yang aman dan laporkan keterbatasannya.
- Push/PR adalah operasi eksternal dan wajib menunggu review target/content serta persetujuan eksplisit user; prefer user sendiri menjalankan push.
- Buat PR ke branch `develop`
- Minta minimal 1 review
- Squash merge ke develop

## Aturan
- ❌ Jangan commit langsung ke `main` atau `develop`
- ❌ Jangan force push ke branch bersama
- ❌ Jangan lakukan commit/push oleh agent tanpa persetujuan eksplisit setelah review diff/target
- ❌ Jangan otomatis stash/clean/reset atau membuang perubahan awal yang belum dipahami
- ✅ Rebase sebelum merge untuk history yang bersih
- ✅ Hapus branch setelah di-merge

Penghapusan, install/uninstall, deploy, perubahan database/infrastruktur, serta
mutasi eksternal/shared juga memerlukan persetujuan spesifik. Permission Auto
client hanya mengurangi prompt rutin; tidak menggantikan approval gate ini.
