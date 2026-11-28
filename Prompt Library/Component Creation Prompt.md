# ⚛️ Component Creation Prompt

> **Fokus:** Membuat komponen React yang reusable, accessible, dan well-structured.

## Template

```
Tolong buat React component berikut.

## Requirements
- **Component:** [nama komponen]
- **Fungsi:** [apa yang dilakukan komponen ini]
- **Stack:** React + TypeScript + [Tailwind/shadcn/ui]
- **Props:** [props yang diperlukan]

## States yang Wajib di-handle
- [ ] Default render
- [ ] Loading state (skeleton / spinner)
- [ ] Empty state (no data message + CTA)
- [ ] Error state (error message + retry)
- [ ] Edge cases (long text, rapid clicks)

## Constraints
- Component composition (bukan boolean props)
- Accessible (semantic HTML + ARIA jika perlu)
- Responsive (mobile-first)
- Keyboard navigable
- Dark mode support via CSS variables
- Export named component + displayName
```

## Contoh

```
Tolong buat komponen UserCard untuk menampilkan profil user:
- Stack: React 18 + TypeScript + Tailwind + shadcn/ui
- Props: user (name, email, avatar, role), variant (compact/full), onEdit?

States:
- Loading: skeleton card
- Error: broken avatar → fallback initials
- Empty: guest user card

Ikuti pattern di [COMPONENT](../Agents/Frontend/COMPONENT.md).
```

---

*Related: [COMPONENT](../Agents/Frontend/COMPONENT.md), [DESIGN](../Agents/Frontend/DESIGN.md), [STYLING](../Agents/Frontend/STYLING.md), [React Composition Patterns](../Skills/React%20Composition%20Patterns.md), [React Best Practices](../Skills/React%20Best%20Practices.md)*
