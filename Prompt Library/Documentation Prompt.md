# 📖 Documentation Prompt

> **Fokus:** Menulis dokumentasi teknis yang jelas, terstruktur, dan mudah dipahami.

## Template

Tolong buat dokumentasi untuk berikut.

### Requirements
- **Context:** [apa yang didokumentasikan]
- **Audience:** [developer / user / stakeholder]
- **Format:** [README / API doc / ADR / code comments]
- **Scope:** [batasan dokumentasi]

### Content Checklist
- [ ] Penjelasan singkat (apa, kenapa, bagaimana)
- [ ] Cara setup / instalasi (jika relevan)
- [ ] Contoh penggunaan / code snippets
- [ ] API reference (endpoints, params, responses)
- [ ] Error handling & troubleshooting
- [ ] Referensi & related links

### Constraints
- Bahasa yang jelas dan mudah dipahami
- Sertakan contoh kode yang bisa di-copy
- Update jika ada yang berubah dari implementasi

## Contoh

```
Tolong buat API documentation untuk endpoint /api/users:
- Audience: frontend developer yang akan consume API ini
- Format: Markdown
- Scope: semua endpoints user (CRUD)

Include:
- Base URL, auth method
- Setiap endpoint: method, path, request body, response
- Success & error response examples
- Example curl + JavaScript
```

---

*Related: [Documentation](../Skills/Documentation.md), [Write Documentation](../Workflows/Write%20Documentation.md), [API Style Guide](../Standards/API%20Style%20Guide.md), [Skills](../Agents/James/Skills.md)*
