# 📊 Slides & Presentations

> *Framework strategic HTML presentations dengan Chart.js, design tokens, responsive layouts, copywriting formulas.*

## When to Use
- Marketing presentations & pitch decks
- Data-driven slides dengan Chart.js
- Strategic slide design dengan layout patterns
- Copywriting-optimized presentation content

## Subcommands

| Subcommand | Description | Reference |
|------------|-------------|-----------|
| `create` | Create strategic presentation slides | `references/create.md` |

## References (Knowledge Base)

| Topic | File |
|-------|------|
| Layout Patterns | `references/layout-patterns.md` |
| HTML Template | `references/html-template.md` |
| Copywriting Formulas | `references/copywriting-formulas.md` |
| Slide Strategies | `references/slide-strategies.md` |

## Slide Strategies

### Hero Slide
- First slide: big visual + headline
- Purpose: capture attention
- Elements: title, subtitle, one image/graphic
- No bullet points

### Problem-Solution Flow
1. **Problem slide**: pain point + data
2. **Solution slide**: your approach
3. **Benefit slide**: why it matters

### Data Storytelling
1. **Context**: set the scene
2. **Insight**: what the data reveals
3. **Action**: what to do about it

### Closing Slide
- Clear CTA
- Contact info
- One memorable takeaway

## Copywriting Formulas

### AIDA (Attention-Interest-Desire-Action)
```
[Attention] Big, bold statement or question
[Interest] Surprising fact or statistic
[Desire] Benefits and value proposition
[Action] Clear call-to-action
```

### PAS (Problem-Agitate-Solve)
```
[Problem] Identify the pain
[Agitate] Make it feel urgent
[Solve] Present your solution
```

### Before-After-Bridge
```
[Before] Current state with problems
[After] Desired future state
[Bridge] How to get there (your solution)
```

## Layout Patterns

### 1. Title + Body
```
[Title Left]
[Content Right]
```

### 2. Two Column
```
[Column 1] [Column 2]
```

### 3. Feature Grid
```
[Feature 1] [Feature 2] [Feature 3]
[Feature 4] [Feature 5] [Feature 6]
```

### 4. Big Number
```
[Large Stat]
[Supporting text]
```

### 5. Image + Text
```
[Large Image] [Text overlay]
```

## HTML Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --color-primary: #3b82f6;
      --color-bg: #0f172a;
      --color-text: #f8fafc;
    }
    
    body {
      font-family: 'Inter', sans-serif;
      background: var(--color-bg);
      color: var(--color-text);
      margin: 0;
      padding: 0;
    }
    
    .slide {
      min-height: 100vh;
      padding: 4rem;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }
    
    h1 { font-size: 3rem; margin-bottom: 1rem; }
    h2 { font-size: 2rem; margin-bottom: 0.5rem; }
    p { font-size: 1.25rem; opacity: 0.9; }
  </style>
</head>
<body>
  <section class="slide">
    <h1>Headline</h1>
    <p>Subtitle or supporting text</p>
  </section>
  
  <section class="slide">
    <h2>Data Visualization</h2>
    <canvas id="chart"></canvas>
  </section>

  <script>
    new Chart(document.getElementById('chart'), {
      type: 'bar',
      data: {
        labels: ['Q1', 'Q2', 'Q3', 'Q4'],
        datasets: [{
          label: 'Revenue',
          data: [100, 150, 200, 250],
          backgroundColor: 'rgba(59, 130, 246, 0.5)',
          borderColor: 'rgba(59, 130, 246, 1)',
          borderWidth: 1
        }]
      },
      options: {
        responsive: true,
        scales: {
          y: { beginAtZero: true }
        }
      }
    });
  </script>
</body>
</html>
```

## Chart.js Examples

### Line Chart
```javascript
{
  type: 'line',
  data: {
    labels: ['Jan', 'Feb', 'Mar', 'Apr'],
    datasets: [{
      label: 'Growth',
      data: [10, 25, 40, 60],
      borderColor: '#3b82f6',
      tension: 0.4
    }]
  }
}
```

### Doughnut Chart
```javascript
{
  type: 'doughnut',
  data: {
    labels: ['Direct', 'Social', 'Referral'],
    datasets: [{
      data: [40, 30, 30],
      backgroundColor: ['#3b82f6', '#10b981', '#f59e0b']
    }]
  },
  options: {
    cutout: '60%'
  }
}
```

## Responsive Slides

- Mobile: stack vertically, larger text
- Tablet: 2-column where appropriate
- Desktop: full layout with animations
- Print: static version, page breaks

## Best Practices

1. **One idea per slide** - avoid clutter
2. **High contrast** - text readable on all backgrounds
3. **Visual hierarchy** - most important = biggest
4. **Consistent spacing** - use design tokens
5. **Minimal text** - slides aren't documents
6. **Big numbers** - data beats paragraphs
7. **Quality images** - no pixelated/blurry
8. **Rehearse** - know your timing

---

*Referensi: slides skill, chartjs, copywriting-formulas*