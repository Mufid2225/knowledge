# ⚛️ Frontend — Component Standards

> *Standar pembuatan komponen React untuk Frontend Agent. Gunakan sebagai referensi saat membuat atau mengevaluasi komponen.*

## Component Architecture

### 1. Component Types

| Type | Deskripsi | Contoh |
|------|-----------|--------|
| **Primitive** | Basic building blocks | Button, Input, Badge, Icon |
| **Composite** | Gabungan primitives | Card, Form Field, Modal |
| **Feature** | Fitur spesifik | SearchBar, UserMenu, FileUploader |
| **Layout** | Struktur halaman | Container, Grid, Sidebar |
| **Page** | Full page | HomePage, SettingsPage |

### 2. Component Structure

```tsx
// ✅ Pattern yang benar
// 1. Types/Interfaces
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
  children: React.ReactNode
  onClick?: () => void
  disabled?: boolean
}

// 2. Component dengan forwardRef
const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = 'primary', size = 'md', children, ...props }, ref) => {
    return (
      <button ref={ref} className={buttonStyles({ variant, size })} {...props}>
        {children}
      </button>
    )
  }
)
Button.displayName = 'Button'
```

---

## Composition Pattern

### Prefer Compound Components

```tsx
// ✅ Good: Compound Component
<Card>
  <Card.Header>
    <Card.Title>User Info</Card.Title>
    <Card.Description>Manage your profile</Card.Description>
  </Card.Header>
  <Card.Content>
    <ProfileForm />
  </Card.Content>
  <Card.Footer>
    <Button>Save</Button>
  </Card.Footer>
</Card>

// ❌ Avoid: Boolean prop proliferation
<Card
  showHeader={true}
  title="User Info"
  description="Manage your profile"
  showFooter={true}
  footerContent={<Button>Save</Button>}
/>
```

### Shared Context

```tsx
// ✅ Good: Context untuk shared state antar sub-components
const CardContext = createContext<CardContextType | null>(null)

function Card({ children }: { children: React.ReactNode }) {
  return (
    <CardContext.Provider value={/* shared state */}>
      <div className="rounded-lg border p-4">{children}</div>
    </CardContext.Provider>
  )
}

Card.Header = CardHeader
Card.Title = CardTitle
Card.Content = CardContent
Card.Footer = CardFooter
```

---

## Props API Design

### Rules
1. **Minimal props** — jangan tambah props yang bisa di-compose
2. **Consistent naming** — `variant`, `size`, `disabled`, `loading`
3. **Sensible defaults** — variant='primary', size='md'
4. **Semantic props** — `isLoading` ⭢ `loading`, `onBtnClick` ⭢ `onClick`
5. **Extensible** — selalu include `className` + `...props`

### Props Convention

```tsx
// Naming convention
interface ComponentProps {
  // Visual variants
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  
  // States
  disabled?: boolean
  loading?: boolean
  readOnly?: boolean
  
  // Children & content
  children?: React.ReactNode
  placeholder?: string
  
  // Events — prefix dengan 'on'
  onClick?: (event: React.MouseEvent) => void
  onChange?: (value: string) => void
  
  // Extensibility
  className?: string
}
```

---

## State Management per Component

### Local State (useState)
- Form inputs
- Toggle / expand states
- Active tab / step

### Derived State (useMemo)
- Filtered/sorted lists
- Computed values dari props
- Jangan gunakan useState kalau bisa di-deduce

### Server State (TanStack Query / SWR)
- Data fetching & caching
- Loading / error / success states
- Optimistic updates

### Global State (Zustand / Context)
- User preferences (theme, language)
- Auth state
- App-wide notifications

---

## Component Checklist

### Structure
- [ ] Named export (default export only untuk pages)
- [ ] displayName assigned
- [ ] Props interface defined & exported
- [ ] Default props / default values
- [ ] `className` + rest props passthrough

### Accessibility
- [ ] Semantic HTML elements
- [ ] ARIA labels jika perlu
- [ ] Keyboard navigable (Enter/Space untuk buttons)
- [ ] Focus management (modals, dialogs)
- [ ] Screen reader friendly

### States
- [ ] Loading state
- [ ] Empty state
- [ ] Error state
- [ ] Disabled state (jika relevan)
- [ ] Edge cases (long text, special chars, rapid clicks)

### Performance
- [ ] No unnecessary re-renders
- [ ] useMemo / useCallback **hanya jika ada performance issue terukur** (jangan premature optimization)
- [ ] Dynamic imports untuk heavy components
- [ ] Image lazy loading

### Testing
- [ ] Renders correctly (smoke test)
- [ ] Handles all variants
- [ ] Handles all states
- [ ] User interactions work (click, type, focus)
- [ ] Accessibility tests passed

---

## Related Skills

| Skill | Digunakan Untuk |
|-------|----------------|
| [React Composition Patterns](../../Skills/React%20Composition%20Patterns.md) | Compound components, state management, React 19 |
| [React Best Practices](../../Skills/React%20Best%20Practices.md) | Performance, bundle optimization, re-renders |
| [Design System](../../Skills/Design%20System.md) | Design tokens, component spec |
| [UI Styling](../../Skills/UI%20Styling.md) | Styling implementation dengan Tailwind |
| [React Bits](../../Skills/React%20Bits.md) | Animated components & interactions |
| [Electron E2E Testing](../../Skills/Electron%20E2E%20Testing.md) | E2E testing untuk Electron apps |

---

*Referensi: React Composition Patterns skill, React Best Practices skill*
