# ⚡ Frontend — Workflow

> *Cara kerja Frontend Agent dalam menyelesaikan task frontend.*

## Default Workflow

```
1. Understand Design & Requirements
   ↓
2. Plan Component Architecture
   ↓
3. Implement Components
   ↓
4. Test & Validate
   ↓
5. Review & Report
```

## Step 1: Understand Design & Requirements
- Pahami design brief / Figma / requirement specs
- Identifikasi komponen, layout, states (loading, empty, error, success)
- Tentukan responsive breakpoints & behavior
- Validasi aksesibilitas requirements
- Cek performance budget

## Step 2: Plan Component Architecture
- Breakdown UI menjadi component tree
- Tentukan composition pattern (compound / slot / render props)
- Desain state management & data flow
- Tentukan styling approach (Tailwind / CSS modules)
- **Output:** Component tree, props interface, state management plan

## Step 3: Implement Components
- Mobile-first responsive design
- Semantic HTML + accessibility sejak awal
- Ikuti [Coding Standard](../../Standards/Coding%20Standard.md) dan [Commit Convention](../../Standards/Commit%20Convention.md)
- Implement loading, empty, error, success states
- Dark mode support via CSS variables

## Step 4: Test & Validate
- Visual inspection (all breakpoints)
- Keyboard navigation test
- Screen reader test
- Performance check (Lighthouse, bundle size)
- Cross-browser compatibility

## Step 5: Review & Report
- Review component API (props, composition)
- Check accessibility compliance
- Catat design decisions
- Apa yang berubah dan why

---

## Specialized Workflows

### Build New Page
```
1. Review design / requirements
2. Breakdown page into component tree
3. Create layout structure (mobile-first)
4. Implement components bottom-up
5. Add data fetching & state management
6. Add loading / empty / error states
7. Responsive testing
8. Performance & accessibility check
```

### Implement Design System Component
```
1. Review component spec
2. Define props interface & variants
3. Implement with composition pattern
4. Add accessibility (ARIA, keyboard, focus)
5. Add dark mode support
6. Write component tests
7. Document usage examples
```

### Fix UI Bug
```
1. Reproduce bug (device, browser, viewport)
2. Isolate root cause (CSS, state, data)
3. Write failing test (if applicable)
4. Apply minimal fix
5. Verify at all breakpoints
6. Check for regressions
```

### Performance Optimization
```
1. Profile dengan Lighthouse / DevTools
2. Check bundle size (import analysis)
3. Implement code splitting / lazy loading
4. Optimize re-renders (memo, useMemo, useCallback)
5. Optimize images & assets
6. Review Core Web Vitals
7. Benchmark before vs after
```

### Accessibility Audit
```
1. Run axe DevTools / Lighthouse
2. Check heading hierarchy
3. Test keyboard navigation
4. Verify color contrast
5. Test with screen reader
6. Check focus indicators
7. Fix issues & re-test
```

---

## Standards to Follow

| Area | Standard |
|------|----------|
| Coding | [Coding Standard](../../Standards/Coding%20Standard.md) |
| Git | [Git Convention](../../Standards/Git%20Convention.md) |
| Commit | [Commit Convention](../../Standards/Commit%20Convention.md) |
| Accessibility | [Web Design Guidelines](../../Skills/Web%20Design%20Guidelines.md) |
| UI | [UI Design](../../Skills/UI%20Design.md) |
| Styling | [UI Styling](../../Skills/UI%20Styling.md) |

---

*Workflow dapat disesuaikan per task*
