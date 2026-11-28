# ♻️ Refactoring Prompt

> **Fokus:** Refactor kode dengan aman — perbaiki struktur tanpa mengubah behavior.

## Template

Tolong refactor kode berikut.

### Code Smells to Address
- [ ] Long method / function
- [ ] Duplicated code
- [ ] Large class / god object
- [ ] Feature envy
- [ ] Primitive obsession
- [ ] Shotgun surgery

### Steps
1. **Persiapan** — pastikan test coverage cukup
2. **Identifikasi** — tentukan teknik refactoring yang tepat
3. **Eksekusi** — lakukan perubahan bertahap
4. **Validasi** — jalankan semua test

### Constraints
- ❌ Jangan mengubah behavior / output
- ✅ Pertahankan atau tingkatkan test coverage
- ✅ Boy Scout Rule — tinggalkan kode lebih bersih
- ✅ Commit setiap perubahan kecil (atomic commits)

## Contoh

```
Tolong refactor function processPayment yang terlalu panjang:
- 150+ lines, melakukan banyak hal (validation, payment, email, logging)
- Test coverage: 80%

Approach:
1. Extract validation logic ke fungsi terpisah
2. Extract email notification ke service
3. Gunakan early return pattern
4. Pastikan semua test passing setelah refactor
```

---

*Related: [Refactoring](../Skills/Refactoring.md), [Refactor Code](../Workflows/Refactor%20Code.md), [Coding Standard](../Standards/Coding%20Standard.md)*
