# 🌐 Web Design Guidelines

> *Accessibility, responsive design, dan compliance standards untuk web UI.*

## When to Use
- UI audit request
- Memastikan desain accessible
- Responsive design review
- Compliance check (WCAG, SEO, performance)

---

## 1. Accessibility (A11Y)

### WCAG 2.2 Compliance Levels

| Level | Kriteria | Target |
|-------|----------|--------|
| **A** | Minimum — essential accessibility | Wajib |
| **AA** | Standard — most common barrier removal | Target utama |
| **AAA** | Advanced — specialized needs | Optional |

### Color & Contrast

| Element | Minimum Ratio | Recommended |
|---------|---------------|-------------|
| Normal text (< 18px) | 4.5:1 | 7:1 |
| Large text (≥ 18px bold / ≥ 24px) | 3:1 | 4.5:1 |
| UI components & states | 3:1 | 4.5:1 |

**Tools:** WebAIM Contrast Checker, axe DevTools, Lighthouse

### Keyboard Navigation

```tsx
// ✅ Wajib: semua interactive element bisa di-focus & di-activate
<button onClick={handleClick} onKeyDown={(e) => e.key === 'Enter' && handleClick()}>
  Submit
</button>

// ✅ Focus visible indicator
*:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}
```

### Semantic HTML

```html
<!-- ❌ Salah: div soup -->
<div class="nav"><div class="nav-item">Home</div></div>
<div class="main"><div class="heading">Title</div></div>

<!-- ✅ Benar: semantic elements -->
<nav aria-label="Main navigation">
  <a href="/">Home</a>
</nav>
<main>
  <h1>Title</h1>
</main>
```

### ARIA Best Practices

- **First rule:** Jangan pakai ARIA kalau semantic HTML sudah cukup
- Gunakan `aria-label` hanya jika visible label tidak ada
- `role="button"` butuh `tabindex="0"` dan `onKeyDown`
- Test dengan screen reader (NVDA, VoiceOver, JAWS)

---

## 2. Responsive Design

### Breakpoints Reference

| Breakpoint | Width | Target |
|------------|-------|--------|
| **Base** | < 640px | Mobile first |
| **sm** | ≥ 640px | Large mobile |
| **md** | ≥ 768px | Tablet |
| **lg** | ≥ 1024px | Desktop |
| **xl** | ≥ 1280px | Large desktop |
| **2xl** | ≥ 1536px | Extra wide |

### Mobile-First Approach

```css
/* ❌ Salah: desktop-first */
.element {
  width: 960px;
}
@media (max-width: 768px) {
  .element { width: 100%; }
}

/* ✅ Benar: mobile-first */
.element {
  width: 100%;
}
@media (min-width: 768px) {
  .element { width: 720px; }
}
@media (min-width: 1024px) {
  .element { width: 960px; }
}
```

### Touch Targets

| Target | Minimum | Recommended |
|--------|---------|-------------|
| **Size** | 44×44px | 48×48px |
| **Spacing** | 8px gap | 12px gap |

---

## 3. Performance

### Core Web Vitals

| Metric | Good | Needs Work | Poor |
|--------|------|------------|------|
| **LCP** (Loading) | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **FID/INP** (Interactivity) | ≤ 100ms / ≤ 200ms | ≤ 300ms / ≤ 500ms | > 300ms / > 500ms |
| **CLS** (Visual Stability) | ≤ 0.1 | ≤ 0.25 | > 0.25 |

### Image Optimization

```html
<!-- ✅ Wajib: width, height, loading=lazy, alt -->
<img 
  src="photo.webp" 
  width="800" 
  height="600" 
  loading="lazy" 
  alt="Deskripsi foto"
  decoding="async"
/>

<!-- ✅ Better: responsive images -->
<picture>
  <source srcset="photo-xl.webp" media="(min-width: 1024px)" />
  <source srcset="photo-md.webp" media="(min-width: 768px)" />
  <img src="photo-sm.webp" alt="Deskripsi foto" loading="lazy" />
</picture>
```

---

## 4. SEO Basic

| Aspek | Requirement |
|-------|-------------|
| **Title tag** | Unique per page, ≤ 60 chars |
| **Meta description** | Unique per page, ≤ 160 chars |
| **Heading hierarchy** | Satu `<h1>`, h2 → h3 → h4 berurutan |
| **Canonical URL** | Setiap page punya canonical |
| **Open Graph** | `og:title`, `og:description`, `og:image` |
| **Alt text** | Semua `<img>` punya `alt` deskriptif |

---

## 5. Compliance Checklist

### HTML
- [ ] Semantic elements (`<nav>`, `<main>`, `<article>`, dll)
- [ ] Unique page titles
- [ ] Heading hierarchy (h1 → h6)
- [ ] Form labels associated via `for`/`id`
- [ ] `lang` attribute di `<html>`

### CSS
- [ ] Focus visible indicators
- [ ] Don't rely on color alone for state
- [ ] `prefers-reduced-motion` respected
- [ ] Fluid typography (clamp, rem)
- [ ] Touch targets ≥ 44×44px

### JavaScript
- [ ] All interactive elements keyboard-accessible
- [ ] Loading states untuk async operations
- [ ] Error messages associated via `aria-describedby`
- [ ] `role="alert"` untuk dynamic errors
- [ ] No console errors

### Testing
- [ ] Lighthouse score ≥ 90 (all categories)
- [ ] Tab through entire page
- [ ] Zoom to 200% — no broken layout
- [ ] Test with screen reader
- [ ] Test on mobile viewport (375px)

---

## 6. Audit Tools

| Tool | Use Case |
|------|----------|
| **axe DevTools** | Automated accessibility audit |
| **Lighthouse** | Performance + accessibility score |
| **WAVE** | Visual accessibility overlay |
| **WebAIM Contrast** | Color contrast checker |
| **NVDA / VoiceOver** | Screen reader testing |
| **Chrome DevTools** | Responsive mode, rendering, coverage |

---

## Reference

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Google Core Web Vitals](https://web.dev/vitals/)
- [Accessibility Checklist](https://www.a11yproject.com/checklist/)

---

*Referensi: UI audit skill, WCAG 2.2, Google Web Vitals, a11yproject.com*
