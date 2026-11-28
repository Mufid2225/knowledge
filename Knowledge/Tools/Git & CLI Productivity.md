# 🔧 Git & CLI Productivity — Panduan Global

> *Alur kerja Git yang aman + CLI tools yang mempercepat development harian. Ditulis generik — berlaku di semua project, OS Windows maupun Linux.*

---

## 🌿 1. Git — Alur Kerja yang Aman

### Commit atomic & descriptive

```
fix(ui): resolve pending item assignment race condition
feat(layout): implement multi-item grid layout
docs: document BUG-001 fix
```

- **Satu commit = satu masalah** — memudahkan bisect, revert, review.
- **Conventional prefix**: `fix:`, `feat:`, `docs:`, `refactor:`, `style:`, `perf:`, `test:`, `chore:`.
- Detail format: [Commit Convention](../../Standards/Commit%20Convention.md).

### Merge tanpa rewrite history (kerja tim)

- **Jangan rebase push branch publik** yang sudah dipakai tim.
- Merge dengan konflik yang benar-benar diselesaikan — verifikasi tidak ada perubahan hilang:
  ```
  git merge <branch>          # conflict → resolve → commit
  git log --oneline --graph   # verifikasi riwayat
  git diff <base>..HEAD       # pastikan perubahan lain tidak tertimpa
  ```
- Sebelum push: `git status` bersih → lint/typecheck/test → build.

### Investigasi bug dengan git

| Perintah | Kapan |
|----------|-------|
| `git log -p -- <file>` | Riwayat perubahan file tertentu |
| `git log --author="X"` | Kontribusi per orang |
| `git blame <file>` | Siapa & commit mana yang mengubah baris |
| `git bisect start` | Cari commit pertama yang memperkenalkan bug (binary search otomatis) |
| `git stash` | Simpan pekerjaan belum selesai saat switch task |
| `git cherry-pick <sha>` | Ambil satu commit spesifik ke branch lain |

---

## 🚀 2. CLI Tools — Paling Sering Dipakai

| Kategori | Tool | Fungsi Cepat |
|----------|------|--------------|
| Cari file/kode | **ripgrep (`rg`)** | Grep super cepat, hormati .gitignore |
| Cari file by name | **fd** | Alternatif `find` yang cepat & ergonomis |
| Fuzzy find | **fzf** | Pilih file/history/commit interaktif |
| JSON | **jq** | Parse/filter/transform JSON di terminal |
| HTTP | **curl / httpie** | Tes API cepat |
| Terminal multipel | **tmux** | Split screen, sesi persisten, detach/attach |
| Process | **htop / task manager** | Monitor CPU/memory |
| File ops | **rsync / robocopy** | Sinkronisasi folder |

### Contoh cepat yang sering dipakai

```bash
# Cari semua file yang menyebut X, kecuali node_modules
rg "authenticate" -g '*.ts' -g '!node_modules'

# Ambil satu field dari JSON API
curl -s https://api.example.com/users | jq '.data[0].name'

# Cari baris yang mengubah file di semua riwayat
git log -S "functionName" --oneline -- src/
```

---

## 🧰 3. Package Manager & Scripts

- **pnpm** — cepat, deterministik (lockfile), hemat disk; pin via `packageManager`.
- **npm run <script>** — pusatkan perintah di `package.json`:
  ```
  lint / typecheck / test / build / dev
  ```
- **npx** untuk tool sekali pakai (shadcn, playwright) — tanpa global install.

---

## 🖥️ 4. Editor & Shortcut yang Meningkatkan Kecepatan

- **VS Code / Cursor**: Command Palette (Ctrl+Shift+P), multi-cursor (Alt+Click), search by symbol (Ctrl+T).
- **Keybindings konsisten** di semua editor — muscle memory lebih berharga daripada fitur baru.
- **Git integrasi di editor**: stage/hunk, view diff, resolve conflict visual — tapi tetap kuasai CLI untuk kasus darurat.

---

## 📜 5. Otomasi & Dotfiles

- **Scripts repo** (`scripts/`): transform data, generator, satu-kali migrasi — dokumentasikan cara jalan.
- **`.editorconfig`** — konsistensi indent/end-of-line antar editor & OS.
- **Pre-commit hooks** (husky/lint-staged): format + lint hanya file yang diubah.
- **GitHub Actions** untuk regenerate otomatis (mis. contribution grid tiap hari via cron).

---

## 🧠 6. Kebiasaan yang Terbukti Menghindari Masalah

1. **Cek `git status` sebelum & sesudah** — tahu persis apa yang berubah.
2. **`git diff` sebelum commit** — pastikan tidak ada yang tidak sengaja masuk.
3. **Jangan commit `.env` / secret** — selalu `.gitignore` + `.env.example`.
4. **Cache/artefak build di gitignore** (`.next/`, `out/`, `node_modules/`, `dist/`).
5. **Verifikasi remote** (`git remote -v`) sebelum push ke repo yang benar.

---

## 🔗 Terkait

- [🔧 Tools Knowledge](README.md)
- [🌿 Git Convention](../../Standards/Git%20Convention.md)
- [✅ Commit Convention](../../Standards/Commit%20Convention.md)
- [🚀 Setup Project](../../Workflows/Setup%20Project.md)
- [🌐 Deploy](../../Workflows/Deploy.md)

---
