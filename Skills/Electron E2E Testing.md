# 🖥️ Electron E2E Testing

> *Safely test native Electron applications dengan Playwright's `_electron.launch()`.*

## When to Use
- Launch Electron app untuk testing
- Inspect BrowserWindows
- Exercise renderer UI
- Validate IPC-backed workflows
- Test persistence, i18n, startup, native app behavior

## Execution Modes

| Mode | Kapan | Perubahan Codebase |
|------|-------|-------------------|
| **Isolated (Default)** | User gak mau ubah codebase | Tidak — semua di `%TEMP%\opencode-electron-e2e-*` |
| **Project-local** | Butuh repeatable tests / CI | Ya — tambah playwright-core ke package.json |

## Runtime Location

```
~/.config/opencode/tools/electron-e2e
```

Hanya berisi `playwright-core` — tidak download browser. Gunakan Electron binary dari active project.

## Required Workflow

1. **Confirm target** — inspect `package.json`, Electron version, main entry, build scripts, framework
2. **Don't run install/build** saat diagnosing/planning
3. **Request approval** sebelum:
   - Installing dependencies
   - Running build/dev server
   - Launching native application
   - Executing tests yang mutate data
4. **Prefer existing** installed dependencies & build
5. **Create session** dengan `scripts/New-ElectronE2ESession.ps1`
6. **Resolve Electron executable** secara explicit — jangan substitute global binary
7. **Launch** dengan `_electron.launch()` + unique temporary user-data directory
8. **Use synthetic fixtures** — jangan operate di user's real workspace
9. **Wrap** dalam `try/finally` — close app, child processes, dev servers, file handles
10. **Report results** + artifact locations. Remove session hanya setelah processes stopped

## Safety Rules

- ❌ Jangan permanently delete real application data
- ❌ Jangan reuse normal Electron profile
- ❌ Jangan recursively remove path tanpa session marker
- ❌ Jangan capture passwords, tokens, cookies dalam screenshots/logs
- ❌ Jangan enable external network calls tanpa approval
- ❌ Jangan asumsikan `--user-data-dir` override `app.setPath('userData')`
- ✅ Treat `_electron` sebagai version-sensitive
- ✅ Playwright MCP ≠ `_electron.launch()` — jangan substitute

## Contoh Setup (Isolated Mode)

```powershell
# 1. Buat session baru
$session = scripts\New-ElectronE2ESession.ps1

# 2. Resolve Electron executable
$electronPath = "C:\path\to\project\node_modules\.bin\electron.cmd"
$mainEntry = "C:\path\to\project\dist\main.js"

# 3. Launch dengan Playwright
node -e "
const { _electron } = require('playwright-core');
(async () => {
  const app = await _electron.launch({
    executablePath: '$electronPath',
    args: ['$mainEntry'],
    env: { ...process.env, NODE_ENV: 'test' }
  });
  const window = await app.firstWindow();
  console.log(await window.title());
  await app.close();
})();
"
```

## Test Scope

Typical validation areas:
- Startup & window creation
- Navigation
- Workspace CRUD dengan disposable data
- Persistence after relaunch
- Locale switching
- IPC-backed settings
- Offline/error states
- Safe proxy configuration

---

*Referensi: electron-e2e skill, Playwright docs*