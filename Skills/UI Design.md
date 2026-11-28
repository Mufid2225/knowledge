# 🎨 UI Design

> *Framework untuk mendesain, mengaudit, dan memperbaiki antarmuka frontend dengan standar profesional.*

## Prasyarat
- Project harus punya konteks produk (`PRODUCT.md`) dan desain (`DESIGN.md`)
- Gunakan token desain yang sudah ada (warna, spacing, tipografi)
- Jangan ganti design system yang koheren tanpa approval eksplisit

## Mode Desain

| Mode | Tujuan | Contoh Surface |
|------|--------|----------------|
| **Persuade** | Visitor decide & act | Landing page, pricing, marketing |
| **Operate** | Visitor complete task | Dashboard, editor, settings, admin |
| **Read** | Visitor understand | Docs, articles, guides, help |
| **Experience** | Visitor inside the work | Portfolio, gallery, showcase |

**Pilih mode dari surface, bukan product.**

## Commands Utama

| Command | Kategori | Deskripsi |
|---------|----------|-----------|
| `shape [fitur]` | Build | Plan UX/UI sebelum nulis kode |
| `init` | Build | Capture konteks produk di PRODUCT.md |
| `document` | Build | Generate DESIGN.md dari kode existing |
| `extract [target]` | Build | Pull token & component ke design system |
| `critique [target]` | Evaluate | UX review dengan heuristic scoring |
| `audit [target]` | Evaluate | Technical checks (a11y, perf, responsive) |
| `polish [target]` | Refine | Final quality pass sebelum ship |
| `bolder [target]` | Refine | Amplify desain bland/safe |
| `quieter [target]` | Refine | Tone down desain aggressive |
| `distill [target]` | Refine | Strip to essence, remove complexity |
| `harden [target]` | Refine | Production-ready: errors, i18n, edge cases |
| `onboard [target]` | Refine | Design first-run flows, empty states |
| `animate [target]` | Enhance | Add purposeful animations |
| `colorize [target]` | Enhance | Add strategic color ke monochromatic UI |
| `typeset [target]` | Enhance | Improve typography hierarchy |
| `layout [target]` | Enhance | Fix spacing, rhythm, visual hierarchy |
| `delight [target]` | Enhance | Add personality & memorable touches |
| `overdrive [target]` | Enhance | Push past conventional limits |

## Workflow Standar

1. **Analyze Requirements** — Extract: product type, audience, style keywords, stack
2. **Generate Design System** — Selalu mulai dengan `--design-system` untuk rekomendasi lengkap
3. **Supplement Searches** — Domain searches untuk detail (style, color, typography, ux, chart)
4. **Stack Guidelines** — Implementation-specific best practices

## Design Dials (Optional)

```bash
--variance <1-10>   # Centered → Bold/asymmetric
--motion <1-10>     # Subtle → Complex choreography
--density <1-10>    # Spacious → Dense/dashboard
```

## Quality Floor (Non-Negotiable)

- ✅ No emoji as structural icons (use Phosphor/Heroicons SVG)
- ✅ Vector-only assets, scalable, themable
- ✅ Stable interaction states (no layout shift on press)
- ✅ Correct brand logos dengan clear space
- ✅ Consistent icon sizing via design tokens
- ✅ Stroke consistency within visual layer
- ✅ Filled vs outline discipline per hierarchy
- ✅ Touch target minimum 44×44pt
- ✅ Icon alignment to text baseline
- ✅ WCAG contrast: 4.5:1 small, 3:1 large

## Interaction Standards (App)

- Tap feedback dalam 80-150ms (ripple/opacity/elevation)
- Micro-interactions 150-300ms dengan native easing
- Screen reader focus order = visual order
- Disabled states: visual clarity + no tap action
- Touch targets ≥44×44pt iOS / ≥48×48dp Android
- One primary gesture per region
- Native semantic controls (Button, Pressable)

## Light/Dark Mode

- Surface readability: clear separation bg/surface
- Text contrast ≥4.5:1 primary, ≥3:1 secondary (both modes)
- Borders/dividers visible in both themes
- State contrast parity (pressed/focused/disabled)
- Token-driven theming (no hardcoded hex per-screen)
- Modal scrim 40-60% black

## Layout & Spacing

- Safe-area compliance (notch, status bar, home indicator)
- System bar clearance untuk fixed UI
- Consistent content width per device class
- 4/8dp spacing rhythm
- Readable text measure (no edge-to-edge paragraphs on tablet)
- Section spacing hierarchy (16/24/32/48 tiers)
- Adaptive gutters by breakpoint
- Scroll content not hidden behind fixed bars

## Accessibility

- All meaningful images/icons have accessibility labels
- Form fields: labels, hints, clear error messages
- Color not the only indicator
- Reduced motion & dynamic text size supported
- Accessibility traits/roles/states announced correctly

## Pre-Delivery Checklist

### Visual Quality
- [ ] No emoji icons
- [ ] Consistent icon family/style
- [ ] Official brand assets correct
- [ ] Pressed state no layout shift
- [ ] Semantic theme tokens used

### Interaction
- [ ] All tappable: clear pressed feedback
- [ ] Touch targets meet minimum
- [ ] Micro-interaction timing 150-300ms
- [ ] Disabled states clear & non-interactive
- [ ] Screen reader focus order matches visual
- [ ] Gesture regions avoid conflicts

### Light/Dark Mode
- [ ] Primary text ≥4.5:1 both modes
- [ ] Secondary text ≥3:1 both modes
- [ ] Dividers/borders distinguishable both modes
- [ ] Modal scrim strong enough
- [ ] Both themes tested

### Layout
- [ ] Safe areas respected
- [ ] Scroll not hidden behind fixed bars
- [ ] Verified: small phone, large phone, tablet (portrait + landscape)
- [ ] Horizontal insets adapt by device/orientation
- [ ] 4/8dp rhythm maintained
- [ ] Long-form text readable on large devices

### Accessibility
- [ ] Images/icons have a11y labels
- [ ] Form fields: labels, hints, errors
- [ ] Color not sole indicator
- [ ] Reduced motion & dynamic text work
- [ ] A11y traits/roles/states announced

---

*Referensi: ui-ux-pro-max skill, impeccable skill, web-design-guidelines skill*