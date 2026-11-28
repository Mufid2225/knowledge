# 💻 Code Generation Prompt

> **Fokus:** Generate kode dari spesifikasi (component, function, API).

## Template

Tolong buat kode berikut.

### Requirements
- **Context:** [penjelasan apa yang perlu dibangun]
- **Stack:** [teknologi yang digunakan]
- **Patterns:** [design patterns, coding style]
- **Output Format:** [file, snippet, component]

### Constraints
- Ikuti coding standards yang ada
- Gunakan libraries yang sudah ada di project
- Include error handling
- Buat tests jika applicable

### Output
- Kode yang lengkap (bukan pseudocode)
- Type definitions / interfaces
- Error handling
- Contoh penggunaan

## Contoh

```
Tolong buat React component untuk UserAvatar:
- Context: tampilkan avatar user dengan fallback initials
- Stack: React + TypeScript + Tailwind + shadcn/ui
- Props: user object (name, email, avatarUrl)
- Output: TypeScript component file

Include:
- Loading state
- Error handling untuk broken image
- Responsive sizes
- Accessibility labels
```

---

*Related: [UI Design](../Skills/UI%20Design.md), [React Best Practices](../Skills/React%20Best%20Practices.md), [React Composition Patterns](../Skills/React%20Composition%20Patterns.md), [COMPONENT](../Agents/Frontend/COMPONENT.md)*
