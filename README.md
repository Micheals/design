# Design system: admin dashboard

A dark, quiet, dense design system for internal admin and monitoring dashboards:
black and white, green for good, amber for problems.

| File | What it is |
|---|---|
| `tokens.css` | Every colour, radius, ease and spacing value, dark and light. Paste it in unchanged. |
| `DESIGN-RULES.md` | How to use the tokens: layout, type, components, motion, accessibility. |
| `PROMPT.md` | A ready-to-paste brief for an agent restyling an existing app with this system. |
| `screenshots/` | A real admin dashboard at 1440px and 390px: an overview page and a status table. Sample values replace private data. |

## Font

Instrument Sans, the only typeface:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400..700&display=swap" rel="stylesheet">
```

## Using it with Tailwind or shadcn/ui

The bottom of `tokens.css` has the `@theme inline` block for Tailwind v4 and the variable
mapping for shadcn/ui, so classes like `bg-surface` and `text-muted` follow the tokens.
