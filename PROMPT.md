# Prompt: restyle the existing app

Copy everything in the box and give it to the agent along with this repo.

```
Restyle our existing internal web app using the design system in this repo
(tokens.css, DESIGN-RULES.md, screenshots/). This is a visual refresh only.
The screenshots are an admin dashboard from another product: copy its look,
layout and components, not its content.

The app: an internal tool for our Oracle database engineering team. Dashboards for
database health, RMAN backups, Active Data Guard sync and GoldenGate replication, plus
tools that run scripts on the Linux servers that host the databases.

Keep exactly as they are:
- Every page, route, feature, data source and API call
- What every button and form does
- Page structure, unless a change is needed to follow the rules below
If a rule would force a change in behaviour, stop and ask me instead of changing it.

How to work:
1. Find the app's stack and where its theme lives (CSS variables, Tailwind config,
   component library). Plug tokens.css in there. The bottom of tokens.css shows how to
   map it to Tailwind v4 and shadcn/ui.
2. Restyle ONE page first: the main dashboard. Screenshot it at 1440px and 390px in
   both themes, show me, and wait for my OK.
3. After my OK, restyle the shared parts (sidebar/navigation, header, buttons, tables,
   forms, panels), then the remaining pages one at a time.
4. For each page, tell me which button (if any) you made the main action.

Design rules (full detail in DESIGN-RULES.md):
1. Use only tokens.css role variables (--bg, --surface, --surface-2, --rule, --ink,
   --muted, --open, --warn, --error, etc.). Remove the old theme's colours.
2. Dark is default; light must work via data-theme="light".
3. Instrument Sans for all interface text, 15px body. SQL, commands, script output and
   logs use the system monospace stack (ui-monospace, SFMono-Regular, Menlo, monospace).
   No other fonts, no all-caps, no eyebrow labels above headings.
4. Colour means status only: green = healthy / in sync / succeeded, amber = lag,
   warning, failing, and risky actions; grey = off. Red only for form error messages.
   Always pair a colour with a word. No purple, no gradients, no orange on black.
5. At most one main button per screen (--ink fill, --bg text). Other buttons are
   --surface-2 filled pills with no outline.
6. Panels: --surface, 18px corners, 1px inset --rule outline, no drop shadow, 12px apart.
   Buttons, chips and segmented switches are pills; inputs and search are 10px corners.
7. Layout like the screenshots: 232px sidebar with grouped nav on desktop, a scrolling
   top nav on phones; page title 28px bold; stat tiles, panels, tables with 12px muted
   headers and 1px row lines; problems sorted first; every reading shows when it was
   last checked.
8. Numbers use tabular-nums and right-align in tables.
9. Hover effects only inside @media (hover: hover) and (pointer: fine). Buttons scale to
   0.97 on press. UI motion under 250ms with --ease-out; side drawers 360ms.
   prefers-reduced-motion: no movement.
10. Visible 2px focus ring (--focus). Text contrast 4.5:1. 44px tap targets on touch.
11. Don't rewrite labels or copy unless I ask. Only fix all-caps text.

When done, screenshot every page at 390px and 1440px in both themes, and list anywhere
you broke a rule above and why.
```
