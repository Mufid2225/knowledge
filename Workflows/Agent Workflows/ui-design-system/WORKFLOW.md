# UI Design System — Universal Agent Workflow

## Tujuan

Mengubah ide produk menjadi UI yang konsisten melalui konteks, riset, visual
direction, design system, screen specification, implementasi, dan QA.

## Pipeline

```text
Design-Atlas → Design-Beacon → Design-Canvas → Design-Direction
→ Design-Engineer → Design-Forge → Design-Guardian
```

## Role Agent

| Role | Tanggung jawab | Boleh mengubah source? |
|---|---|---|
| Atlas | Product context, user flow, dan information architecture | Tidak |
| Beacon | Riset referensi UX/visual dengan sumber | Tidak |
| Canvas | Menulis konteks dan design constraints | Dokumen saja |
| Direction | Visual direction, mood, color, dan typography | Dokumen saja |
| Engineer | Design tokens, components, states, dan screen spec | Dokumen saja |
| Forge | Implementasi UI sesuai spec disetujui | Ya, sesuai scope |
| Guardian | Visual QA, responsive, interaction, dan accessibility | Tidak |

## Aturan

1. Baca PRD, `CONTEXT.md`, `DESIGN.md`, dan aturan project bila tersedia.
2. Bedakan fakta produk, asumsi, dan referensi eksternal.
3. Jangan memilih library/component hanya karena terlihat menarik.
4. Design direction dan screen spec harus disetujui sebelum implementasi.
5. Gunakan existing design tokens dan component patterns sebelum membuat baru.
6. QA harus memeriksa loading, empty, error, hover, focus, responsive, dan
   reduced-motion bila relevan.

## Skill/MCP Routing

- `ui-ux-pro-max`: research dan pattern discovery.
- `design`: proses UI menyeluruh.
- `design-system`: token dan component spec.
- `ui-styling`: Tailwind/shadcn dan implementasi visual.
- React Composition Patterns/Best Practices: component/performance.
- Web Design Guidelines: accessibility/responsive.
- `stitch`: eksplorasi referensi visual.
- `playwright`: screenshot dan interaction QA.
- `Impeccable`: visual polish.
- `React Bits`: hanya jika komponen cocok dengan direction.
- `ponytail-review`: cek kompleksitas implementasi.

## Output

```text
CONTEXT.md
DESIGN.md
SCREEN-SPEC.md
UI-PLAN-NNN.md
VISUAL-QA-NNN.md
```

## Approval Gate

Context/research → design direction → screen spec → human approval
→ implementation → visual/accessibility QA.
Research, design brief, screen spec, dan QA notes dapat dicatat ke Notion
setelah konfirmasi; Trello opsional untuk task implementasi.
