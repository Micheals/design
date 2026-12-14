# Design system

A dark, quiet design system: black, white and one green, with images bringing the colour.

| File | What it is |
|---|---|
| `tokens.css` | Every colour, radius, ease and spacing value, dark and light. Paste it in unchanged. |
| `DESIGN-RULES.md` | How to use the tokens: rules, type scale, components, motion, accessibility. |
| `PROMPT.md` | A ready-to-paste brief for an agent restyling an existing app with this system. |
| `screenshots/` | Approved screens at 1440px and 390px, for the look words can't describe. |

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
