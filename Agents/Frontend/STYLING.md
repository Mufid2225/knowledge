# 💅 Frontend — Styling Guide

> *Panduan styling untuk Frontend Agent. Fokus pada Tailwind CSS, shadcn/ui, responsive design, dan animations.*

## Styling Stack

| Layer | Tool | Fungsi |
|-------|------|--------|
| **Tokens** | CSS Variables | Colors, spacing, typography, shadows |
| **Framework** | Tailwind CSS | Utility-first styling |
| **Components** | shadcn/ui | Pre-built accessible components |
| **Animations** | Framer Motion / CSS | Micro-interactions & transitions |
| **Variants** | clsx + tailwind-merge | Conditional styling & class merging |

---

## CSS Variables (Design Tokens)

```css
/* ✅ Wajib: Define tokens sebagai CSS variables */
/* (contoh pakai naming shadcn/ui untuk konsistensi) */
:root {
  /* Colors — shadcn/ui naming convention */
  --primary: #6366f1;
  --primary-foreground: #ffffff;
  --secondary: #f1f5f9;
  --secondary-foreground: #1e293b;
  --background: #ffffff;
  --foreground: #0f172a;
  --muted: #f8fafc;
  --muted-foreground: #64748b;
  --border: #e2e8f0;
  --ring: #6366f1;
  
  /* Spacing (4px base) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  
  /* Radius */
  --radius: 8px;
  --radius-sm: 6px;
  --radius-lg: 12px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
}

/* Dark mode */
.dark {
  --background: #0f172a;
  --foreground: #f8fafc;
  --border: #334155;
}
```

---

## Tailwind CSS Conventions

### Class Ordering (rekomendasi)
```tsx
// ✅ Urutan: layout → flex/grid → spacing → size → visual → typography → state
<div className={cn(
  "relative flex items-center gap-2 px-4 py-2",    // layout + spacing
  "w-full h-10",                                      // size
  "bg-primary text-primary-foreground rounded-md",    // visual
  "text-sm font-medium",                              // typography
  "hover:opacity-90 disabled:opacity-50",             // states
  className                                           // custom
)} />
```

### Use cn() Utility
```tsx
// ✅ Always gunakan cn() (clsx + tailwind-merge) untuk conditional classes
import { cn } from '@/lib/utils'

function Button({ variant, className }: Props) {
  return (
    <button className={cn(
      "inline-flex items-center justify-center rounded-md text-sm",
      "transition-colors focus-visible:outline-none focus-visible:ring-2",
      {
        "bg-primary text-primary-foreground hover:bg-primary/90": variant === 'primary',
        "bg-secondary text-secondary-foreground hover:bg-secondary/80": variant === 'secondary',
        "hover:bg-accent hover:text-accent-foreground": variant === 'ghost',
      },
      className
    )} />
  )
}
```

---

## Responsive Design

### Mobile-First dengan Tailwind
```tsx
// ✅ Mobile-first: sm → md → lg → xl
<div className={cn(
  "grid grid-cols-1",           // Mobile: 1 column
  "sm:grid-cols-2",             // ≥640px: 2 columns
  "md:grid-cols-3",             // ≥768px: 3 columns
  "lg:grid-cols-4",             // ≥1024px: 4 columns
)} />
```

### Typography Responsive
```tsx
// ✅ Fluid typography dengan clamp()
<h1 className={cn(
  "text-2xl sm:text-3xl md:text-4xl lg:text-5xl",
  "font-bold tracking-tight"
)} />
```

### Container
```tsx
// ✅ Max width container
<div className="mx-auto w-full max-w-7xl px-4 sm:px-6 lg:px-8">
  {/* content */}
</div>
```

---

## Animations & Transitions

### CSS Transitions (dasar)
```tsx
// ✅ Smooth transitions
<button className={cn(
  "transition-all duration-200 ease-in-out",
  "hover:scale-105 active:scale-95"
)} />
```

### Framer Motion (kompleks)
```tsx
// ✅ Entry animations
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.3, ease: "easeOut" }}
>
  {children}
</motion.div>

// ✅ Stagger children
<motion.div variants={containerVariants} initial="hidden" animate="visible">
  {items.map(item => (
    <motion.div key={item.id} variants={itemVariants}>
      {item.name}
    </motion.div>
  ))}
</motion.div>
```

### React Bits (advanced)
Untuk advanced animations (text effects, backgrounds, cursor effects):
```tsx
// ✅ Install via shadcn
// npx shadcn@latest add https://reactbits.dev/r/SplitText-TS-TW

import SplitText from '@/components/SplitText'

<SplitText text="Hello World" />
```

**Referensi:** [React Bits](../../Skills/React%20Bits.md)

---

## Dark Mode

### Implementation
```tsx
// ✅ CSS Variables + Tailwind dark:
// 1. Define di :root dan .dark
// 2. Gunakan dark: prefix di Tailwind

<div className={cn(
  "bg-white dark:bg-gray-900",
  "text-gray-900 dark:text-gray-100",
  "border-gray-200 dark:border-gray-700"
)} />
```

### Checklist Dark Mode
- [ ] Background colors: `bg-white dark:bg-gray-900`
- [ ] Text colors: `text-gray-900 dark:text-gray-100`
- [ ] Border colors: `border-gray-200 dark:border-gray-700`
- [ ] Shadows: lebih subtle di dark mode
- [ ] Images: consider dark mode variants
- [ ] Test di kedua mode

---

## shadcn/ui Best Practices

```tsx
// ✅ Extend shadcn/ui components jangan override
import { Button } from '@/components/ui/button'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'

// ✅ Custom variants via className
<Button className="bg-gradient-to-r from-blue-500 to-purple-500">
  Gradient Button
</Button>

// ❌ Jangan: Buat ulang component dari nol kalau shadcn sudah punya
```

---

## Common Patterns

### Loading State
```tsx
// ✅ Skeleton loading
<div className="animate-pulse space-y-4">
  <div className="h-4 w-3/4 rounded bg-gray-200 dark:bg-gray-700" />
  <div className="h-4 w-1/2 rounded bg-gray-200 dark:bg-gray-700" />
  <div className="h-10 w-full rounded-md bg-gray-200 dark:bg-gray-700" />
</div>
```

### Empty State
```tsx
// ✅ Empty state dengan ilustrasi + CTA
<div className="flex flex-col items-center gap-4 py-12 text-center">
  <InboxIcon className="h-12 w-12 text-muted-foreground" />
  <h3 className="text-lg font-semibold">No items yet</h3>
  <p className="text-sm text-muted-foreground">Get started by creating your first item.</p>
  <Button>Create Item</Button>
</div>
```

---

## Related Skills

| Skill | Digunakan Untuk |
|-------|----------------|
| [UI Styling](../../Skills/UI%20Styling.md) | Tailwind CSS + shadcn/ui styling |
| [UI Design](../../Skills/UI%20Design.md) | Visual design principles |
| [Design System](../../Skills/Design%20System.md) | Design tokens & component specs |
| [React Bits](../../Skills/React%20Bits.md) | Animated components |
| [Web Design Guidelines](../../Skills/Web%20Design%20Guidelines.md) | Responsive, accessibility, performance |

---

*Referensi: UI Styling skill, Tailwind CSS docs, shadcn/ui docs*
