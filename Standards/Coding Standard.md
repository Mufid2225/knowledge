# 📏 Coding Standard

> *Standar penulisan kode yang konsisten di seluruh project.*

## Prinsip Umum
- **Konsistensi** lebih penting daripada preferensi pribadi
- **Kode adalah untuk manusia**, kompiler hanya kebetulan menjalankannya
- **DRY** (Don't Repeat Yourself) — tapi tidak dengan mengorbankan readability
- **YAGNI** (You Ain't Gonna Need It) — jangan tambahkan yang belum diperlukan

## Naming Convention

| Entitas | Convention | Contoh |
|---------|------------|--------|
| Class / Type | PascalCase | `UserService` |
| Function / Method | camelCase | `getUserById()` |
| Variable | camelCase | `userName` |
| Constant | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| File Name | kebab-case | `user-service.ts` |
| Directory | kebab-case | `src/services/` |

## Formatting
- Gunakan linter & formatter otomatis (ESLint, Prettier, dll)
- 2 spaces indentation (kecuali kontrak project menentukan lain)
- Hapus trailing whitespace
- Akhiri file dengan newline

## Best Practices

### Error Handling
- Jangan swallow errors silently
- Gunakan custom error classes
- Log error dengan konteks yang cukup

### Testing
- Tulis test untuk kode baru
- Minimal: unit test untuk logic
- Integration test untuk flow penting

### Security
- Jangan hardcode credentials
- Validasi semua input
- Gunakan parameterized queries
