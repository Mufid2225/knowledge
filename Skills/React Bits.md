# ✨ React Bits

> *Select & integrate distinctive animated components, backgrounds, text effects, dan interactions untuk React UI yang memorable.*

## When to Use
- Design terasa plain, repetitive, generic
- Butuh purposeful motion & visual character
- React UI work yang butuh animated elements
- Bukan untuk non-React projects

## Prasyarat
- React project (JS atau TS)
- Plain CSS atau Tailwind
- Setuju install dependencies (dengan approval user)

## Variant Selection

```
JavaScript + CSS      -> JS-CSS
JavaScript + Tailwind -> JS-TW
TypeScript + CSS      -> TS-CSS
TypeScript + Tailwind -> TS-TW
```

## Install

```powershell
npx shadcn@latest add https://reactbits.dev/r/<Component>-<VARIANT>.json
```

Contoh:
```powershell
npx shadcn@latest add https://reactbits.dev/r/SplitText-TS-TW
```

## Catalog

### Text Animations (23)
| Component | Deskripsi |
|-----------|-----------|
| `ASCIIText` | Animated ASCII background untuk retro feel |
| `BlurText` | Text blur → crisp resolve |
| `CircularText` | Characters di sekitar circle |
| `CountUp` | Animated number counter |
| `CurvedLoop` | Flowing looping text path |
| `DecryptedText` | Hacker-style decryption |
| `FallingText` | Characters fall dengan gravity + bounce |
| `FuzzyText` | Vibrating fuzzy text |
| `GlitchText` | RGB split & distortion glitch |
| `GradientText` | Animated gradient sweep |
| `RotatingText` | Cycles phrases dengan 3D rotate |
| `ScrollReveal` | Text unblurs & reveals on scroll |
| `ScrollVelocity` | Marquee speed ikut scroll velocity |
| `ShinyText` | Metallic sheen sweep |
| `SplitText` | Staggered entrance per character/word |
| `TextType` | Typewriter effect |
| `TrueFocus` | Dynamic blur/clarity berurutan |

### Animations (33)
| Component | Deskripsi |
|-----------|-----------|
| `AnimatedContent` | Animate children on scroll/mount |
| `BlobCursor` | Organic blob cursor |
| `ClickSpark` | Particle spark bursts on click |
| `ElectricBorder` | Jittery electric energy border |
| `FadeContent` | Directional fade/slide entrance |
| `GlareHover` | Moving glare highlight on hover |
| `GradualBlur` | Scroll-triggered blur reveal |
| `ImageTrail` | Cursor-based image trail |
| `Logo Loop` | Continuously looping marquee logos |
| `Magnet` | Elements magnetically ease toward cursor |
| `PixelTrail` | Pixelated cursor trail |
| `SplashCursor` | Liquid splash burst at cursor |
| `StarBorder` | Animated sparkle border |
| `TargetCursor` | Cursor follow dengan 4 corner lock |

### Components (40)
| Component | Deskripsi |
|-----------|-----------|
| `AnimatedList` | Staggered motion list items |
| `BounceCards` | Cards bounce in on mount |
| `Bubble Menu` | Floating expanding circular menu |
| `Card Nav` | Expandable nav dengan card panels |
| `Carousel` | Responsive carousel + touch gestures |
| `Dock` | macOS style magnifying dock |
| `Flowing Menu` | Liquid active indicator |
| `Glass Surface` | Apple-style glass distortion |
| `Masonry` | Responsive masonry layout |
| `Spotlight Card` | Dynamic spotlight follows cursor |
| `Stepper` | Animated multi-step progress |

### Backgrounds (46)
| Component | Deskripsi |
|-----------|-----------|
| `Aurora` | Flowing aurora gradient |
| `Ballpit` | Physics ball pit simulation |
| `Beams` | Crossing animated ribbons |
| `Dot Field` | Interactive dot grid + cursor |
| `Faulty Terminal` | CRT scanline effect |
| `Galaxy` | Parallax starfield |
| `Grid Motion` | Perspective moving grid |
| `Hyperspeed` | Animated hyperspace lines |
| `Liquid Chrome` | Liquid metallic shader |
| `Particles` | Configurable particle system |
| `Silk` | Smooth waves background |
| `Waves` | Layered wave patterns |

## Design Constraints

1. **One primary motion language per screen**
2. **Max 2 React Bits components per page**
3. **Animation untuk hierarchy, state, causality** — bukan dekorasi
4. **Jangan gabung** multiple animated backgrounds + cursor effects + text effects + 3D
5. **Core navigation, forms, tables** = tetap predictable
6. **CSS/Motion first** sebelum GSAP, Three.js, WebGL
7. **WebGL/3D = opt-in** — explain GPU/memory/bundle implications
8. **Fallback** saat animation/WebGL unavailable
9. **Respect `prefers-reduced-motion`**
10. **Preserve:** semantic HTML, keyboard nav, focus, contrast, touch targets

## Safety Rules

- ❌ Jangan install entire React Bits repository
- ❌ Jangan install packages globally
- ❌ Jangan upgrade React/Tailwind/shadcn tanpa approval
- ✅ Install source & dependencies only di active project
- ✅ Review generated files sebelum commit
- ✅ Preserve unrelated local changes

## Key Dependencies
- [GSAP](https://gsap.com) — Animation engine
- [Motion (Framer)](https://www.framer.com/motion/) — Declarative motion primitives
- [Three.js](https://threejs.org) — 3D engine
- [OGL](https://github.com/oframe/ogl) — Lightweight WebGL

## Refresh Catalog
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "~/.config/opencode/skills/react-bits/scripts/refresh_catalog.ps1"
```

---

*Referensi: react-bits skill, reactbits.dev, catalog.md*