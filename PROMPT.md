# Prompt: restyle the existing app

Copy everything in the box and give it to the agent along with this repo.

```
Restyle our existing internal web app using the design system in this repo
(tokens.css, DESIGN-RULES.md, screenshots/). This is a visual refresh only.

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
3. After my OK, restyle the shared parts (navigation, header, buttons, tables, forms,
   cards), then the remaining pages one at a time.
4. For each page, tell me which button you made the main action, so I can correct it.

Design rules:
1. Use only tokens.css role variables (--bg, --surface, --ink, --muted, --btn, --open,
   --warn, --error, etc.). Remove the old theme's colours; no raw colour values left.
2. Dark is default; light must work via <html data-theme="light">.
3. Instrument Sans for all interface text. Exception: SQL, shell commands, script
   output and logs use the system monospace stack (ui-monospace, SFMono-Regular,
   Menlo, monospace). No other fonts, no all-caps, no eyebrow labels above headings.
4. At most one main button per screen, filled with var(--btn). Everything else is a
   dark pill with a 1px --field-edge outline.
5. Status colours: green = healthy / in sync / succeeded, amber = lag or warning,
   red = down / failed. Always pair the colour with a word, never colour alone.
   No purple, no gradients, no orange on black.
6. Cards: 16px radius, flat --surface, no border, no shadow. Sheets and dialogs 24px.
   Buttons, fields, tabs, chips are pills.
7. Desktop first at 1440px; must still work at 390px. No sideways page scroll (wide
   tables scroll inside their own box). Tap targets 44px minimum.
8. Hover effects only inside @media (hover: hover) and (pointer: fine). Buttons scale
   to 0.97 on press. UI motion under 200ms with --ease-out.
   prefers-reduced-motion: no movement.
9. Visible 2px focus ring (--focus) on every control. Text contrast 4.5:1 minimum.
10. Don't rewrite labels or copy unless I ask. Only fix all-caps text.

When done, screenshot every page at 390px and 1440px in both themes, and list anywhere
you broke a rule above and why.
```
