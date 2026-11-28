# ✨ Banner Design (Multi-Format Creative Banners)

> *Framework generates banners untuk social media, ads, website heroes, creative assets, print dengan art direction options.*

## Kapan Diaktifkan
- User requests banner, cover, atau header design
- Social media cover/header creation
- Ad banner atau display ad design
- Website hero section visual design
- Event/print banner design
- Creative asset generation untuk campaigns

## Prasyarat
**Python:** Skill ini menggunakan Python scripts. Di Windows, gunakan `python` bukan `python3` (contoh: `python scripts/search.py` bukan `python3 scripts/search.py`).

## Workflow

### Step 1: Gather Requirements (AskUserQuestion)

Collect via AskUserQuestion:
1. **Purpose** — social cover, ad banner, website hero, print, atau creative asset?
2. **Platform/size** — which platform atau custom dimensions?
3. **Content** — headline, subtext, CTA, logo placement?
4. **Brand** — existing brand guidelines? (check `docs/brand-guidelines.md`)
5. **Style preference** — art direction apapun? (show style options jika unsure)
6. **Quantity** — how many options to generate? (default: 3)

### Step 2: Research & Art Direction

1. Activate `ui-ux-pro-max` skill untuk design intelligence
2. Use Chrome untuk research Pinterest:
   ```
   Navigate to pinterest.com → search "[purpose] banner design [style]"
   Screenshot 3-5 reference pins untuk art direction inspiration
   ```
3. Select 2-3 complementary art direction styles dari references:
   `references/banner-sizes-and-styles.md`

### Step 3: Generate Banners

1. Prepare parameters:
   - Include content, CTA, brand guidelines
   - Define platform-specific requirements (header ratio, ad specs)
   - Choose 2-3 complementary art styles

2. Generate 3 options:
   ```bash
   python3 ~/.opencode/skills/banner-design/scripts/generate.py \
     --art-style [style1,style2,style3] \
     --content "[headline]||[subtext]||[CTA]" \
     --brand-guidelines [path/to/brand-guide] \
     --output-dir [output-folder]
   ```

### Step 4: Quality Check

Review each banner:
- ✅ Visual hierarchy correct
- ✅ CTA clear & prominent
- ✅ Brand consistency maintained
- ✅ Platform specs met
- ✅ Text readable at target size
- ✅ No design glitches

## Banner Sizing & Formats

### Social Media (Header/Cover)
| Platform | Ratio | Dimensions | Notes |
|----------|--------|------------|-------|
| Facebook | 1:1 | 1200x1200px | Square cover |
| Instagram | 1:1 | 1080x1080px | Square post |
| Instagram | 16:9 | 1080x608px | Story/Reels |
| LinkedIn | 16:9 | 1200x627px | Professional |
| Twitter/X | 16:9 | 1200x675px | Large preview |

### Display Ads
| Size | Ratio | Dimensions | Use |
|------|--------|------------|-----|
| Leaderboard | 8:1 | 728x90px | Top banner |
| Rectangle | 1:1 | 300x300px | Sidebar |
| Half-page | 1:2 | 300x600px | Side panel |
| Skyscraper | 1:3 | 120x600px | Vertical |

### Web Hero
- Typical: 1920x1080px
- Content-aware: persentase viewport
- No text below fold
- Above-the-fold complete

### Print
- CMYK color mode
- 300 DPI minimum
- Bleed: 0.25" all sides
- Safe zone: 0.5" center

## Art Direction Styles

### 1. Minimalist
- Clean whitespace
- Simple typography
- Limited color palette
- Flexible layout
- Timeless aesthetic

### 2. Gradient
- Bold color transitions
- Modern feel
- Depth & dimension
- Dynamic background

### 3. Bold Typography
- Large, statement type
- Custom fonts
- Text as visual element
- Strong hierarchy

### 4. Photo-Based
- High-quality imagery
- Storytelling focus
- Lifestyle/editable photos
- Context-relevant

### 5. Illustrated
- Custom graphics
- Brand personality
- Consistent style
- Scalable vector

### 6. Geometric
- Shapes & patterns
- Angular design
- Grid-based layout
- Precise alignment

### 7. Retro
- Vintage aesthetics
- 80s/90s references
- Grunge textures
- Classic typography

### 8. Glassmorphism
- Blur effects
- Overlay design
- Modern frosted glass
- Depth layers

### 9. 3D
- Perspective views
- Depth perception
- Interactive elements
- Environmental context

### 10. Neon
- High contrast
- Glowing effects
- Cyberpunk feel
- Vibrant colors

## Quick Template System

### Frame Template
```
┌─────────────────────────────────┐
│ [LOGO]           [Right Side]   │
│                                 │
│        [MAIN HEADLINE]          │
│                                 │
│    [SUPPORTING TEXT LINE 1]     │
│    [SUPPORTING TEXT LINE 2]     │
│                                 │
│  [CTA BUTTON]   [PRICE/DATE]   │
└─────────────────────────────────┘
```

### Rule of Thirds Layout
- Grid berdasarkan golden ratio
- Key elements di intersection points
- Visual balance & harmony
- Dynamic composition

## Platform-Specific Rules

### Facebook/LinkedIn
- Professional tone
- Clear value proposition
- Business formatting

### Instagram/Twitter
- Mobile-first
- Impactful visuals
- Concise copy
- Trending hashtags

### Google Display
- Brand-safe colors
- Clear CTA
- Mobile optimized
- Fast loading

### Print
- CMYK colors only
- Vector assets
- No web-only colors
- Proper bleed margins

## Design Workflow Script

```bash
#!/bin/bash
# banner-design-workflow.sh

# Step 1: Collect requirements
python3 ~/scripts/banner/brief.py

# Step 2: Generate design briefs
python3 ~/scripts/banner/generate-briefs.py

# Step 3: Activate ui-ux-pro-max
python3 ~/skills/ui-ux-pro-max/scripts/search.py "banner design [style]" --design-system

# Step 4: Generate banners
python3 ~/scripts/banner/generate.py

# Step 5: Review & select
python3 ~/scripts/banner/review.py
```

## Quality Checklist

### Visual Quality
- [ ] Design trends up-to-date
- [ ] Visual hierarchy correct
- [ ] Typography readable
- [ ] Color contrast adequate
- [ ] Brand guidelines followed

### Technical
- [ ] Platform specs met
- [ ] File format correct
- [ ] Resolution appropriate
- [ ] File size optimized
- [ ] Export settings correct

### Content
- [ ] CTA compelling
- [ ] Message clear
- [ ] Brand voice consistent
- [ ] Key info prominent
- [ ] Legal/copyright clear

### Testing
- [ ] Different screen sizes
- [ ] Multiple devices
- [ ] Print preview
- [ ] Email client test
- [ ] Final approval

---

*Referensi: design skill, ui-ux-pro-max skill, canvas-design-system*