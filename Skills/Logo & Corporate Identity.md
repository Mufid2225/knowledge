# 🖼️ Logo & Corporate Identity

> *Framework design logo (55 styles, AI generation), Corporate Identity Program (50 deliverables), social photos, icon sets.*

## Sub-skill Routing

| Task | Sub-skill | Details |
|------|-----------|---------|
| Logo creation, AI generation | Logo (built-in) | `references/logo-design.md` |
| CIP mockups, deliverables | CIP (built-in) | `references/cip-design.md` |
| Social media images/photos | Social Photos (built-in) | `references/social-photos-design.md` |
| SVG icons, icon sets | Icon (built-in) | `references/icon-design.md` |

## When to Use
- Logo design & AI generation
- Corporate identity program (CIP)
- Social media images/photos
- Icon design & icon sets
- Brand identity development

## Logo Design (Built-in)

55+ styles, 30 color palettes, 25 industry guides. Gemini Nano Banana models.

### Logo: Generate Design Brief

```bash
python3 ~/.opencode/skills/design/scripts/logo/search.py "tech startup modern" --design-brief -p "BrandName"
```

### Logo: Search Styles/Colors/Industries

```bash
# Search 55+ logo styles
python3 ~/.opencode/skills/design/scripts/logo/search.py "minimal" --domain style -n 10

# Search 30 color palettes
python3 ~/.opencode/skills/design/scripts/logo/search.py "vibrant" --domain color

# Search 25 industry guides
python3 ~/.opencode/skills/design/scripts/logo/search.py "tech" --domain industry
```

### Logo: Generate Image

```bash
# Generate with specific style
python3 ~/.opencode/skills/design/scripts/logo/generate.py \
  --style "modern tech" \
  --color "blue gradient" \
  --industry "SaaS" \
  --name "YourBrand" \
  --output ./logos
```

**Logo Output Format:**
- Primary: horizontal
- Stacked: vertical
- Icon: symbol only
- All: light, dark, mono versions

## Corporate Identity Program (CIP)

50 deliverables, mockups, style guide.

### CIP Components

1. **Logo System**
   - Primary logo
   - Secondary logos (stacked, icon, wordmark)
   - Minimum size
   - Clear space rules
   - Color variations

2. **Color System**
   - Primary palette (2-3 colors)
   - Secondary palette (3-5 colors)
   - Neutral palette
   - Accent colors
   - Color usage rules

3. **Typography System**
   - Primary typeface
   - Secondary typeface
   - Scale/weights
   - Hierarchy
   - Digital vs print usage

4. **Iconography**
   - Style (outlined, filled, rounded)
   - Grid system
   - Icon sizing
   - Icon usage

5. **Photography/Illustration**
   - Photography style
   - Photo treatment
   - Illustration style
   - Subject matter

6. **Layout Grid**
   - Column system
   - Gutter sizes
   - Margins
   - Page templates

7. **Collateral Templates**
   - Business cards
   - Letterhead
   - Envelopes
   - Email signatures
   - Social templates
   - Presentations

### CIP Workflow

1. **Discovery**
   - Brand values
   - Target audience
   - Competitor analysis
   - Industry context

2. **Concept Development**
   - Mood boards
   - Design direction
   - Initial sketches
   - Client presentation

3. **Design Development**
   - Logo refinement
   - Color selection
   - Typography selection
   - System development

4. **Delivery**
   - Final files (all formats)
   - Style guide
   - Asset library
   - Training docs

## Social Photos

HTML → screenshot, multi-platform support.

### Supported Platforms

- Instagram: 1080x1080 (square), 1080x1920 (stories)
- Facebook: 1200x630
- LinkedIn: 1200x627
- Twitter: 1200x675
- Pinterest: 1000x1500
- TikTok: 1080x1920
- Threads: 1080x1080

### Social Photos Workflow

1. Generate photo composition
2. Add branding elements
3. Generate platform-specific sizes
4. Export optimized PNGs

## Icon Design

15+ styles, SVG generation, Gemini 3.1 Pro.

### Icon Styles

1. Outlined
2. Filled
3. Rounded
4. Two-tone
5. Duotone
6. Gradient
7. Isometric
8. 3D
9. Flat
10. Hand-drawn
11. Geometric
12. Abstract
13. Minimal
14. Detailed
15. Custom

### Icon System Specification

```yaml
grid: 24x24
padding: 2px
stroke-width: 1.5px
cap: round
join: round
corners: square
size-variants:
  - sm: 16x16
  - md: 24x24
  - lg: 32x32
  - xl: 48x48
```

## Logo Best Practices

### Design Principles
- Simplicity (scales down to favicon)
- Timelessness (5-10 year lifespan)
- Versatility (print, digital, embroidery)
- Distinctiveness (stand out in competitors)
- Appropriateness (match brand personality)
- Memorability (easy to recognize & recall)

### Common Mistakes
- Too detailed (unreadable at small sizes)
- Too trendy (outdated quickly)
- Inconsistent usage (different colors/sizes everywhere)
- Poor contrast (fails on light/dark backgrounds)
- Weak concept (doesn't communicate brand values)
- Poor proportions (looks amateurish)

### Testing Checklist
- [ ] Works at 16x16 (favicon)
- [ ] Works at 48x48 (app icon)
- [ ] Works in single color
- [ ] Works reversed (white on dark)
- [ ] No text dependency (symbol alone works)
- [ ] Legible in small sizes
- [ ] No color-only meaning
- [ ] Appropriate for all media

---

*Referensi: design skill, ui-ux-pro-max, brand skill*