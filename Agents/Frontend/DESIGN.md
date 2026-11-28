# 🎨 Frontend — Design Guide

> *Panduan UI/UX design untuk Frontend Agent. Gunakan sebagai referensi saat membuat atau mengevaluasi desain.*

## Design Principles

### 1. Visual Hierarchy
- **F-pattern** untuk konten bacaan (artikel, dokumentasi)
- **Z-pattern** untuk landing page & marketing
- Elemen terpenting di **top-left / center**
- Gunakan **size, color, spacing** untuk menunjukkan importance

### 2. Consistency
- Gunakan design tokens (warna, spacing, typography)
- Komponen serupa → behavior serupa
- Satu sumber truth: design system
- Pattern repetition untuk familiarity

### 3. Simplicity
- **Less is more** — jangan tambah elemen tanpa tujuan
- Setiap elemen punya fungsi jelas
- Hapus redundansi
- Cognitive load minimum

### 4. Feedback
- Setiap aksi user harus ada feedback
- Loading states untuk async ops
- Error states yang helpful (bukan cuma "Error!")
- Success confirmation untuk actions

### 5. Accessibility First
- **Bukan afterthought** — desain dari awal untuk semua user
- Color bukan satu-satunya indikator
- Touch targets ≥ 44×44px
- Focus indicators visible

---

## Design Process

### Step 1: Understand Context

Pertanyaan yang perlu dijawab:
- Siapa user? (target audience)
- Apa goal halaman/komponen ini?
- Device apa yang paling umum?
- Dimana user akan melihat ini?
- Apa state-nya? (loading, empty, error, success)

### Step 2: Define Layout Structure
1. **Wireframe** — susun layout, hierarchy, navigation
2. **Responsive breakpoints** — mobile-first
3. **Grid system** — konsisten (12-col / 8-col)
4. **Content priority** — apa yang paling penting?

### Step 3: Visual Design
1. Color scheme — sesuai brand guidelines
2. Typography scale — headings, body, caption
3. Spacing system — ikut design tokens
4. Visual style — shadows, borders, radius, glass effects

### Step 4: Validate
- Accessibility check (contrast, keyboard, screen reader)
- Responsive check (all breakpoints)
- Performance check (layout shift, bundle)
- Consistency check (bandingkan dengan komponen lain)

---

## Visual Design Standards

### Color
| Aspek | Standar | Referensi |
|-------|---------|-----------|
| Primary | Brand utama | [Brand](../../Skills/Brand.md) |
| Semantic | Success, warning, error, info | [Design System](../../Skills/Design%20System.md) |
| Neutral | Background, surface, border, text | [Design System](../../Skills/Design%20System.md) |
| Contrast | WCAG AA ≥ 4.5:1 (text), ≥ 3:1 (UI) | [Web Design Guidelines](../../Skills/Web%20Design%20Guidelines.md) |

### Typography
| Elemen | Size (rem) | Weight | Line Height |
|--------|------------|--------|-------------|
| h1 | 2.25rem (36px) | Bold (700) | 1.2 |
| h2 | 1.875rem (30px) | Bold (600) | 1.25 |
| h3 | 1.5rem (24px) | Semibold (600) | 1.3 |
| Body | 1rem (16px) | Regular (400) | 1.5 |
| Small | 0.875rem (14px) | Regular (400) | 1.5 |
| Caption | 0.75rem (12px) | Regular (400) | 1.5 |

### Spacing Scale
```css
/* Gunakan 4px base scale */
--space-1: 4px;    /* xs */
--space-2: 8px;    /* sm */
--space-3: 12px;   /* md */
--space-4: 16px;   /* lg */
--space-6: 24px;   /* xl */
--space-8: 32px;   /* 2xl */
--space-12: 48px;  /* 3xl */
--space-16: 64px;  /* 4xl */
```

---

## States & Micro-interactions

Setiap komponen harus handle states:

```tsx
// States yang wajib
type ComponentState = {
  default: UI
  hover: UI (visual feedback)
  focus: UI (visible outline)
  active: UI (pressed state)
  disabled: UI (reduced opacity, no interaction)
  loading: UI (skeleton / spinner)
  error: UI (error message + retry)
  empty: UI (empty state + CTA)
}
```

### Animation Principles
- **Duration:** 150-300ms untuk UI interactions
- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)` — smooth & natural
- **Purposeful:** Animasi harus punya tujuan (feedback, transition, attention)
- **Reduced motion:** Respect `prefers-reduced-motion`
- Referensi: [React Bits](../../Skills/React%20Bits.md), [UI Styling](../../Skills/UI%20Styling.md)

---

## Related Skills

| Skill | Digunakan Untuk |
|-------|----------------|
| [UI Design](../../Skills/UI%20Design.md) | Prinsip UI/UX, layout, visual design |
| [Design System](../../Skills/Design%20System.md) | Design tokens, komponen sistem, konsistensi |
| [UI Styling](../../Skills/UI%20Styling.md) | Tailwind CSS, shadcn/ui implementation |
| [Brand](../../Skills/Brand.md) | Warna brand, voice, visual identity |
| [Web Design Guidelines](../../Skills/Web%20Design%20Guidelines.md) | Accessibility, responsive, performance |
| [Banner Design](../../Skills/Banner%20Design.md) | Marketing banners, social media assets |
| [Logo & Corporate Identity](../../Skills/Logo%20&%20Corporate%20Identity.md) | Logo, icon, brand identity |
| [Slides](../../Skills/Slides.md) | Presentation design |

---

*Referensi: Impeccable design principles, UI Design skill, Design System skill*
