# Prompt for a new build

Copy everything in the box, fill in the two [brackets], and give it to the agent
along with this repo.

```
Build [WHAT THE SITE IS AND WHO IT'S FOR] using the design system in this repo:
tokens.css, DESIGN-RULES.md and the screenshots in screenshots/.

Non-negotiables:
1. Paste tokens.css as-is. Use only its role variables (--bg, --surface, --ink, --muted,
   --btn, --open, --warn, --error, etc.). No new colours, no raw colour values in components.
2. Dark is default; light must work via <html data-theme="light">.
3. One font: Instrument Sans from Google Fonts. No second font, no all-caps, no eyebrow
   labels above headings.
4. One main button per screen, filled with var(--btn) (white in dark, near-black in light).
   Everything else is a dark pill with a 1px --field-edge outline.
5. Green = good/live, amber = needs attention, red = error/destructive. Nothing else
   gets colour. No purple, no gradients, no orange on black.
6. Cards: 16px radius, flat --surface, no border, no shadow. Sheets 24px. Buttons,
   fields, tabs, chips are pills.
7. Phone first: design at 390px, check 320px and 1440px. No sideways scroll, nothing
   cut off, tap targets 44px minimum.
8. Hover effects only inside @media (hover: hover) and (pointer: fine).
   Buttons scale to 0.97 on press. UI motion under 200ms with --ease-out.
   prefers-reduced-motion: no movement.
9. Visible 2px focus ring (--focus) on every control. Text contrast 4.5:1 minimum.
10. Say less. No filler copy. Never invent stats, testimonials, logos or counts.

The main action on each page is: [PAGE: ACTION, PAGE: ACTION, ...].

Match the look of the screenshots. When done, screenshot every page at 390px and 1440px
in both themes, and list anywhere you broke a rule above and why.
```
