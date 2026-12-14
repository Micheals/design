# Design rules: admin dashboard

How an internal admin / monitoring dashboard built on this system looks and behaves.
Exact values live in `tokens.css`; use its role variables, never raw colours.
Screenshots in `screenshots/` show the real thing: an overview dashboard and a status table.

## The idea in one line

Dark, quiet and dense. Black and white, with one green for "good" and amber for "needs
attention". Built to be scanned fast: numbers line up, problems sort to the top, and
nothing moves unless something changed.

## Rules

1. **Colour means status, nothing else.** Green (`--open`) = working, healthy, good change.
   Amber (`--warn`) = problem, warning, bad change, and risky actions (Disable, Remove).
   Grey (`--muted`) = off, not running, no data. Red (`--error`) only for form error text.
   No purple, no gradients, no orange on black.
2. **Never colour alone.** Every coloured dot or tint has a word next to it ("Working",
   "Failing", "Rate limited", "Off").
3. **One main button per screen at most,** filled `--ink` with `--bg` text (light on dark,
   dark on light). All other buttons are `--surface-2` filled pills with no outline.
   Many pages have no main button at all; that's fine.
4. **One typeface:** Instrument Sans, 15px body. No second font, no all-caps, no eyebrow
   text. Code, SQL and log output may use the system monospace stack.
5. **Numbers use `font-variant-numeric: tabular-nums`** everywhere, right-aligned in tables.
6. **Problems first.** Lists and tables that show status sort problems to the top and say
   how many there are in the page summary ("85 of 88 working. **2 have problems**, 1 is off.").
7. **Every reading says how fresh it is:** "Last check 2 min ago", "2m", "Yesterday".
8. **Both themes.** Dark is default; light via `data-theme="light"`.
9. **Touch:** every control is at least 44px tall on touch screens (`@media (pointer: coarse)`).
   Hover effects only inside `@media (hover: hover) and (pointer: fine)`.

## Layout

- **Sidebar (900px and up):** 232px wide, sticky, full height, 1px `--rule` line on its
  right, padding 20px 14px. From the top: wordmark + small "Admin" badge, search field with
  a `/` key hint, nav groups, then footer links pinned to the bottom (Back to app, Sign out).
- **Nav groups:** a 12px / 600 `--muted` sentence-case label ("People", "Watching",
  "Business"), then items. Items: 18px icon + 14px / 500 label, 40px tall, 10px corners,
  `--muted`. Current page: `--surface-2` fill, `--ink` text. An optional count badge sits
  at the right end.
- **Phones (under 900px):** the sidebar becomes a top bar: wordmark row, then the nav as
  one horizontally scrolling row. Group labels and footer are hidden.
- **Main area:** padding 32px 40px 64px (phones 24px 16px 48px), content up to 1440px wide.
- **Grid:** panels sit 12px apart. Rows of 2–3 panels at desktop collapse to one column.

## Type

| Use | Size / weight | Notes |
|---|---|---|
| Page title | 28px / 700 | line-height 1.1, letter-spacing -0.03em |
| Page subtitle / summary | 14px / 400 | `--muted`; key numbers in `--ink` 600 |
| Big stat number | 26–28px / 700 | -0.03em, tabular |
| Panel title | 14–15px / 600 | |
| Body, table cells | 14–15px / 400 | line-height 1.5 |
| Table header, small labels | 12px / 600 | `--muted`, sentence case |
| Meta, timestamps, hints | 12–13px / 400–500 | `--muted` |

## Components

**Page header:** title + one-line subtitle on the left; on the right, the page's controls
(time-range switch, status pill, "Last check 2 min ago", or the main button).

**Panel:** `--surface` fill, 18px corners, 1px inset `--rule` outline
(`box-shadow: inset 0 0 0 1px var(--rule)`), no drop shadow. Header row: title left,
a 13px `--muted` link or count right ("All 88", "All activity"), padding 16px 20px.

**Stat tiles:** a row of tiles inside one panel, split by 1px `--rule` lines; 2 across on
phones, 4 from 1000px. Each: 13px `--muted` label, big number, then a change badge
(12px / 600 pill: green tint for good, amber tint for bad, grey for flat). Tiles can be
buttons that switch the chart below; the selected one gets a faint fill and a 2px `--ink`
underline that grows in (220ms).

**Charts:** plain SVG. Bars: grey (`--ink` at 18%) for the total, green for the good part
stacked inside it. Lines: 2px `--ink`. Grid lines `--ink` at 7%. Legend: 10px squares with
3px corners. X axis shows only the first and last label, 12px `--muted`. Height 180–220px.

**Breakdown bars:** label left, number right (600, tabular), a 4px bar underneath on a
`--surface-2` track. Grey fill normally, green for the good row, amber for the bad row.

**Segmented switch** (24 hours / 14 days / 30 days): pill track, `--surface` with inset
`--rule`, 3px padding; options 32px, 13px / 600 `--muted`; selected `--surface-2` + `--ink`.

**Status pill:** green-tinted pill with a dot and a word ("● Live"); grey when off.

**Filter chips:** 36px pills, `--surface` with inset `--rule`, 14px / 500 `--muted`, with a
count badge (12px / 600 pill, `--surface-2`). Selected: `--ink` fill, `--bg` text.
A problem count is amber.

**Search field:** 40px, 10px corners, `--surface`, inset `--rule`, search icon, `--muted`
placeholder. Focus: outline turns `--ink`.

**Inputs and selects:** 40px (44px on touch), 10px corners, `--bg` or `--field` fill,
1px inset `--rule`/`--field-edge`. Focus: inset `--ink`. Invalid: amber outline, with a
13px red message under the field naming the fix.

**Buttons:** pills, 600 / 14px, 40px tall (44px on touch).
- Main: `--ink` fill, `--bg` text (48px in forms and drawers).
- Normal: `--surface-2` fill, `--ink` text, no outline ("Check now", "Check all now").
- Small: 32px, 13px. Ghost: no fill, `--muted` text.
- Risky: amber text on amber at 16%.
- Disabled: 45–50% opacity. Press: scale 0.97.

**Icon buttons:** 32px square, 8px corners, `--muted` (44px on touch). Close button: 36px,
10px corners, `--surface-2`. Press: scale 0.94.

**Tables:**
- Full width, 14px.
- Header row 40px, 12px / 600 `--muted`, sticky, 1px `--rule` under it. Sortable headers
  show a small up-down arrow.
- Cells: padding 10px 16–20px, 1px `--rule` between rows, none after the last.
- First column: a 28–32px round logo or initials (`--surface-2`, 12px / 600 `--muted`),
  then the name (600) with a 12px `--muted` line under it.
- Status column: 7px dot + word.
- Row actions: a small normal button or a ⋯ icon button at the far right.
- Row hover: `--ink` at 3%. Selected row: `--ink` at 5%.
- Footer line inside the panel: "Showing 10 of 88, problems first" left, a link right,
  13px `--muted`.
- Wide tables scroll inside their own box. On phones, hide less important columns and
  stack the rest into rows.

**Status in rows:** working = green dot + "Working" in `--muted`; problem = amber dot +
amber 600 word ("Failing", "Rate limited"), and the sub-line turns amber and says what's
wrong and since when ("returns an error, since 3 hours ago"); off = grey dot + "Off".

**Tags:** 11–12px / 600 pills on `--surface-2`, `--muted` text; green-tint and amber-tint
variants ("New", "Past due").

**Meters** (usage like 19 / 25): number above, 4px bar below on `--surface-2`, fill `--ink`
at 55%; amber when full.

**"Needs you" list:** one row per problem: amber or grey dot, a title, a `--muted`
sub-line with detail, a chevron on the right. The panel header shows the count.

**Live / activity feed:** 30px round icon (`--surface-2`, green tint for good events),
text 14px `--muted` with the key part in `--ink` 600, a sub-line, and a short time on the
right (12px, tabular: "2m", "1h").

**Quick-look drawer:** opens from the right over a 40% black scrim, 8px in from the screen
edges, up to 440px wide, 20px corners, `--surface`. Header: 44px avatar, title, close
button. Body: key–value rows (label `--muted` left, value right, 1px `--rule` between),
section labels 12px / 600 `--muted`. Footer: equal-width pill buttons, the main one `--ink`.
Outline: 1px `--rule` ring plus a soft shadow (0 24px 64px -12px black at 60%).
Slides in from the right over 360ms on `cubic-bezier(0.32, 0.72, 0, 1)`; the scrim fades 240ms.

**Menus (⋯):** 236–260px wide, 14px corners, `--surface-2`, 1px `--rule` ring and a soft
shadow (0 16px 40px -8px black at 60%). Items 40px, 9px corners, 14px / 500; hover `--ink`
at 8%. Risky items amber, after a 1px separator. Grows from the corner nearest the trigger
(scale 0.96 → 1).

**Tooltips:** `--ink` fill, `--bg` text, 13px / 600, 8px corners, fade in 125ms.

**Toast:** pill at the bottom centre, `--ink` fill, `--bg` text, 14px / 600; slides up 16px.

**Empty state:** centred, a 16px bold line saying what's missing, one `--muted` sentence,
then the action button if there is one.

## Motion

- Only to show something changed: press feedback, a selection moving, a drawer or menu opening.
- Hover colour changes 120–150ms `ease`. Press 140ms `--ease-out`. Menus 150ms and
  toasts 240ms on `--ease-out`. Drawers 360ms on `cubic-bezier(0.32, 0.72, 0, 1)`.
- Menus and tooltips grow from their trigger, never from the centre, never from scale(0).
- Nothing moves because the page scrolled. No looping animations on a dashboard.
- `prefers-reduced-motion: reduce`: no movement; fades only, or nothing.

## Accessibility

Visible 2px focus ring on every control (`--focus`, offset 2px). Text contrast at least
4.5:1. Real labels on every field. Toggles use `role="switch"` and `aria-checked`.
Selected chips and segments use `aria-pressed`; tabs use `aria-selected`. Status changes
that matter use `role="status"` or `role="alert"`.
