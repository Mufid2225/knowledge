# 🎯 Design System

> *Framework token architecture, component specifications, dan slide generation.*

## When to Use
- Design token creation
- Component state definitions
- CSS variable systems
- Spacing & typography scales
- Design-to-code handoff
- Tailwind theme configuration
- Slide/presentation generation

## Token Architecture (3-Layer)

### 1. Primitive Tokens
Base values tanpa context.

```css
:root {
  --color-blue-50: #eff6ff;
  --color-blue-100: #dbeafe;
  --color-blue-900: #1e3a5f;
  --spacing-4: 1rem;
  --font-size-base: 1rem;
}
```

### 2. Semantic Tokens
Intent-based tokens yang consume primitives.

```css
:root {
  --color-primary: var(--color-blue-600);
  --color-danger: var(--color-red-500);
  --spacing-section: var(--spacing-8);
  --font-body: var(--font-size-base);
}
```

### 3. Component Tokens
Scoped ke specific components.

```css
.btn-primary-bg: var(--color-primary);
btn-padding: var(--spacing-button);
```

## CSS Variable System

```css
/* Color */
--color-primary: #3b82f6;
--color-success: #10b981;
--color-error: #ef4444;

/* Spacing */
--space-xs: 0.25rem;
--space-sm: 0.5rem;
--space-md: 1rem;
--space-lg: 1.5rem;
--space-xl: 2rem;

/* Typography */
--text-xs: 0.75rem;
--text-sm: 0.875rem;
--text-base: 1rem;
--text-lg: 1.125rem;
--text-xl: 1.25rem;

/* Border Radius */
--radius-sm: 0.25rem;
--radius-md: 0.375rem;
--radius-lg: 0.5rem;

/* Shadows */
--shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
--shadow-md: 0 4px 6px rgba(0,0,0,0.1);
```

## Spacing Scale

| Token | Value | Use Case |
|-------|-------|----------|
| `--space-xs` | 4px | Tight padding, icon gaps |
| `--space-sm` | 8px | Small padding, inline gaps |
| `--space-md` | 16px | Default padding, component gaps |
| `--space-lg` | 24px | Section padding |
| `--space-xl` | 32px | Large section spacing |
| `--space-2xl` | 48px | Page-level spacing |
| `--space-3xl` | 64px | Hero/major section breaks |

## Typography Scale

| Token | Size | Weight | Use |
|-------|------|--------|-----|
| `--text-xs` | 12px | 400 | Labels, badges |
| `--text-sm` | 14px | 400 | Secondary text, captions |
| `--text-base` | 16px | 400 | Body text |
| `--text-lg` | 18px | 500 | Lead paragraphs |
| `--text-xl` | 20px | 600 | Subheadings |
| `--text-2xl` | 24px | 600 | Section titles |
| `--text-3xl` | 30px | 700 | Page titles |

## Component Specification Template

```yaml
component: Button
description: Action trigger with visual feedback

states:
  - default: 
      bg: var(--color-primary)
      text: white
      border: none
  - hover:
      bg: var(--color-primary-dark)
  - active:
      bg: var(--color-primary-darker)
      transform: scale(0.98)
  - disabled:
      opacity: 0.5
      cursor: not-allowed
  - loading:
      spinner: true
      text: "Loading..."

variants:
  - primary: filled with primary color
  - secondary: outlined
  - ghost: transparent
  - danger: red variant

sizes:
  - sm: h-8 px-3 text-sm
  - md: h-10 px-4 text-base
  - lg: h-12 px-6 text-lg
```

## Tailwind Integration

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: {
          50: 'var(--color-primary-50)',
          100: 'var(--color-primary-100)',
          // ...
          600: 'var(--color-primary)',
        },
        success: 'var(--color-success)',
        error: 'var(--color-error)',
      },
      spacing: {
        'section': 'var(--spacing-section)',
        'component': 'var(--spacing-component)',
      },
      fontSize: {
        'body': ['var(--font-body)', { lineHeight: '1.5' }],
      },
    },
  },
}
```

## Design Token JSON Format

```json
{
  "color": {
    "primary": {
      "value": "#3b82f6",
      "type": "color",
      "description": "Primary brand color"
    }
  },
  "spacing": {
    "md": {
      "value": "16px",
      "type": "spacing",
      "description": "Default component spacing"
    }
  }
}
```

## Validation

- [ ] Primitive tokens defined untuk semua base values
- [ ] Semantic tokens consume primitives correctly
- [ ] Component tokens scoped per component
- [ ] CSS variables available in :root
- [ ] Tailwind theme extended with tokens
- [ ] Dark mode: semantic tokens remapped
- [ ] Spacing scale consistent across components
- [ ] Typography scale follows hierarchy

---

*Referensi: design-system skill, ui-styling skill, vercel-react-best-practices*