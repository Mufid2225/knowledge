# 👀 Code Review Prompt

> **Fokus:** Review kode secara efektif — cari bugs, security issues, performance problems, dan perbaikan kualitas.

## Template

Tolong review kode berikut.

### Review Areas
1. **Bug potential** — logic errors, edge cases, race conditions
2. **Security** — injection, XSS, exposed secrets, auth flaws
3. **Performance** — N+1 queries, unnecessary re-renders, memory leaks
4. **Code quality** — naming, structure, DRY, complexity
5. **Best practices** — patterns, error handling, testing

### Code to Review
[paste kode atau file path]

### Output Format
```
File:line - [Severity] - [Issue] - [Suggestion]
```

**Severity levels:** 🔴 Critical / 🟡 Major / 🟢 Minor / 💡 Suggestion

### Constraints
- Fokus ke functional issues dulu, style issues belakangan
- Kasih reasoning untuk setiap temuan
- Sertakan contoh fix untuk critical issues

## Contoh

```
Tolong review kode login endpoint berikut:
- Cari potensi bugs, security issues, dan performance problems
- Format: File:line - Severity - Issue - Suggestion

Kode:
app.post('/login', async (req, res) => {
  const { email, password } = req.body
  const user = await db.query(`SELECT * FROM users WHERE email = '${email}'`)
  if (user && user.password === password) {
    res.json({ token: generateToken(user.id) })
  }
})
```

---

*Related: [Code Review](../Skills/Code%20Review.md), [Review PR](../Workflows/Review%20PR.md), [Coding Standard](../Standards/Coding%20Standard.md), [API Style Guide](../Standards/API%20Style%20Guide.md)*
