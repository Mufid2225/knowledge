# ⚛️ Electron App Development — Panduan Global

> *Alur & best practice pengembangan aplikasi desktop Electron (main/preload/renderer, IPC, WebContentsView, keamanan, performa, testing). Disusun dari pola yang terbukti di project nyata, tetapi ditulis generik — berlaku untuk project Electron apa pun.*

---

## 🧱 1. Arsitektur Dasar — 3 Proses

Electron punya **3 lapisan proses** yang wajib dipahami sebelum menulis kode:

| Lapisan | Peran | Larangan |
|---------|-------|----------|
| **Main process** (`src/main/`) | Window, lifecycle, database, native views, tray, IPC handlers | Jangan letakkan logika UI di sini |
| **Preload** (`src/preload/`) | Jembatan aman via `contextBridge` — expose `window.api` | Jangan expose seluruh Node.js |
| **Renderer** (`src/renderer/`) | UI (React/Vue/Svelte) | Jangan akses `fs`/DB langsung |

```
┌─────────────────────────────────────────────┐
│  Main Process                               │
│  ├─ BrowserWindow                          │
│  ├─ WebContentsView (native, multi-tab)    │
│  ├─ SQLite / repository layer              │
│  └─ IPC handlers                           │
└──────────────┬──────────────────────────────┘
               │ ipcMain.handle / ipcRenderer.invoke (typed!)
┌──────────────▼──────────────────────────────┐
│  Preload (contextBridge)                    │
│  window.api = { addTab, removeTab, ... }    │
└──────────────┬──────────────────────────────┘
┌──────────────▼──────────────────────────────┐
│  Renderer (React)                           │
└─────────────────────────────────────────────┘
```

### ✅ Struktur folder yang terbukti bagus

```
src/
├── main/
│   ├── index.ts                    # Entry tipis — wiring saja
│   ├── migrations/                 # Semua skema DB di sini (Knex/Prisma/Drizzle)
│   └── modules/
│       ├── services/               # Service class (BrowserViewService, dll)
│       │   ├── repositories/       # Clean architecture layer — testable
│       │   └── ipc/                # 1 file per domain (tabs.ts, workspaces.ts...)
│       ├── models/ · interfaces/   # DTO eksplisit (jangan `any`)
│       └── lifecycle/              # Bootstrap DI tanpa side-effect saat import
├── preload/                        # index.ts + (opsional) preload kedua per view
└── renderer/src/                   # UI + locales/ (i18n)
```

---

## 🔒 2. Keamanan (Non-Negotiable)

1. **`contextIsolation: true`** (default sejak Electron 12) — jangan pernah matikan.
2. **`sandbox: false` hanya jika perlu** — pertimbangkan implikasinya.
3. **Preload tipis**: expose method spesifik via `contextBridge.exposeInMainWorld()`, bukan `ipcRenderer` mentah.
4. **Validasi input IPC di main** — jangan percaya payload dari renderer (asumsikan compromised).
5. **External URL** → selalu `shell.openExternal` setelah validasi, bukan navigasi window:
   ```ts
   mainWindow.webContents.setWindowOpenHandler(({ url }) => {
     if (isSafeExternalUrl(url)) shell.openExternal(url)
     return { action: 'deny' }
   })
   ```
6. **Jangan hardcode secret** di renderer; simpan di main + secure storage.
7. **Session partition untuk isolasi** — multi-account/multi-profile pakai `persist:profile-*` biar login tidak tercampur.

---

## 🖼️ 3. WebContentsView vs iframe vs BrowserWindow

Untuk app "multi-app dalam satu window" (messaging hub, browser, dashboard):

- **iframe** → banyak batasan: permission, session, performa. Hindari untuk konten web eksternal.
- **WebContentsView** (pengganti BrowserView) → view native terpisah per konten:
  - Session isolasi per view (`persist:ws-{id}-tab-{id}`)
  - User-agent per view (beberapa web app menolak UA Electron)
  - Lifecycle penuh: create → show/hide → setBounds → destroy
- **BrowserWindow** → untuk window terpisah (settings portal, popup).

### Pola lifecycle yang keras (anti-bug)

- **Dual preload**: window utama + satu preload khusus untuk WebContentsView (`bvPreload.ts`) — event load/URL/audio dibroadcast ke renderer.
- **Destroy vs hide**: hibernasi = destroy + recreate (bukan hide) → bebaskan memory, tidak ada stale state CDP.
- **Bounds sync**: satu sumber kebenaran (root collector), normalisasi integer, dedup payload sebelum IPC — jangan kirim bounds yang sama berulang kali.
- **Guard destroyed view**: sebelum akses `webContents`, cek `!view.isDestroyed()` — error "Cannot read properties of undefined (reading 'isDestroyed')" adalah bug klasik timer/async setelah tab ditutup.
- **Fokus deterministik**: saat switch tab, eksplisit fokuskan view aktif; saat hide semua, kembalikan fokus ke renderer utama (kalau tidak: input butuh Alt+Tab dulu).

### ID unik global (bug kritis yang sering terjadi)

Kalau ID tab dihitung **lokal per container**, operasi (close, hibernate, duplicate) bisa **mengenai tab yang salah**. **Selalu pakai identitas gabungan** `{ workspaceId, tabId }` di seluruh aksi — context menu, shortcut, search, notifikasi, event URL/loading.

---

## 🗄️ 4. Database & Persistence

- **SQLite (better-sqlite3) + Knex migrations** = kombinasi solid untuk desktop: relasional, migrasi versioned, zero-server.
- **1 migrasi per perubahan skema** dengan timestamp (`20260522_foundation_tables.ts`), jalankan otomatis saat startup.
- **JSON blob untuk struktur tree** (layout tiles) — kolom `layout_config` TEXT berisi JSON tree, di-parse di runtime.
- **Repository layer** memisahkan query dari service → unit-testable tanpa Electron runtime.
- Pisahkan file: `dev.db` (development) vs `prod.db` (production).

---

## 🌍 5. i18n — Multibahasa Tanpa Restart

- Pakai **i18next + react-i18next**: kamus `en.json` / `id.json`, key string.
- **Deteksi OS** saat first launch (`app.getLocale()` → `id` jika mulai "id", fallback `en`).
- **Sinkronkan locale ke main process juga** (bukan cuma renderer) — jangan hardcode string di komponen; ekstrak ke `t(...)`.
- Perubahan locale **tanpa restart** = publish state via IPC ke semua renderer/portal.

---

## 🚀 6. Performa & Memory (Desktop = sumber daya terbatas)

### Startup flags yang terbukti (hemat RAM/disk)

```ts
app.commandLine.appendSwitch('js-flags', '--expose-gc')        // izinkan window.gc() di renderer
app.commandLine.appendSwitch('disable-http-cache')              // hemat cache disk
app.commandLine.appendSwitch('disk-cache-size', '0')
app.commandLine.appendSwitch('disable-gpu-shader-disk-cache')
```

### Strategi hibernasi (hemat memory per tab/app)

| Strategi | Efek | Notifikasi? |
|----------|------|-------------|
| Full unload ke `about:blank` + reload saat wake | ✅ Hemat besar | ❌ Mati |
| **Light hibernate: DOM nuke + GC** (clear body/styles/media, sever React fiber, `window.gc()`, CPU throttling) | ✅ ~68MB/tab | ✅ Tetap jalan |

> 💡 Pelajaran riset: beberapa app (WhatsApp Web) kirim notifikasi via **page WebSocket**, bukan Service Worker push — jadi SW keepalive tidak cukup; perlu pertahankan halaman tetap hidup.

### Rendering smooth

- Frame-coalescing: jangan update state React > 1× per animation frame saat drag/resize.
- Dedup: jangan kirim snapshot yang identik via IPC (bandingkan dulu).
- Measurement terpusat di **satu root ResizeObserver** + scheduler rAF, bukan observer per komponen.
- Transparent WebContentsView (bukan white) → tanpa flash putih saat switch tab.

---

## 🧪 7. Testing — Quality Gate (pola terbukti)

| Jenis | Tools | Cakupan |
|-------|-------|---------|
| Unit test main process | **Vitest** (`ELECTRON_RUN_AS_NODE=1 electron vitest.mjs`) | Service, repository, migration, bounds, lifecycle |
| E2E Electron | **Playwright** `_electron.launch()` | Window, UI, profil disposable di `%TEMP%` |
| Lint + typecheck | ESLint + `tsc --noEmit` (node + web terpisah) | Sebelum setiap commit |

**Quality gate minimum sebelum commit/push:**

1. `lint` bersih
2. `typecheck` 0 error (node + web)
3. Semua unit test lulus
4. Build production sukses
5. Retest manual kasus bug asli (exact-bug check)

> 💡 Test main process **tanpa** membuka window = jauh lebih cepat. Isolasi logika ke service/repository yang tidak butuh Electron API.

---

## 📦 8. Packaging & Build (electron-builder)

- **electron-vite**: main/preload/renderer di-bundle terpisah; preload bisa multi-entry (window + view).
- **electron-builder.yml**: konfigurasi per-OS (win nsis, mac dmg, linux AppImage/snap/deb).
- `asarUnpack: resources/**` untuk file aset yang perlu diakses runtime.
- Auto-update: `electron-updater` (generic provider / GitHub releases).
- Jangan lupa `npmRebuild: false` + `postinstall: electron-builder install-app-deps` untuk native module (better-sqlite3).

---

## 🔄 9. Alur Kerja yang Bagus (dari bukti nyata)

```
Reproduksi bug → Root cause (telusuri model data, ID, IPC, lifecycle)
→ Solusi minimal lintas-layer → Acceptance criteria → Retest
→ lint + typecheck + unit test + E2E → Commit (atomic, descriptive)
→ Push → Update tracker (Trello/issue) → Dokumentasi singkat
```

- **Investigate root cause**, bukan fix permukaan — telusuri sampai model data & lifecycle.
- **Satu commit = satu masalah** dengan pesan deskriptif (`fix(ui): resolve ...`).
- **QA traceability**: setiap bug punya reproduksi → akar masalah → solusi → acceptance → hasil retest.
- **Merge tanpa rewrite history** — integrasi kerja tim tidak menghancurkan pekerjaan anggota lain.

---

## 🔗 Terkait

- [🎨 Frontend Knowledge](README.md)
- [🖥️ Skill: Electron E2E Testing](../../Skills/Electron%20E2E%20Testing.md)
- [🔄 Workflow: Fix Bug](../../Workflows/Fix%20Bug.md)
- [🐛 Skill: Bug Investigation](../../Skills/Bug%20Investigation.md)
- [🔒 Security: RBAC & Auth](../Security/RBAC%20&%20Auth.md)

---
