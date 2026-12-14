# Design rules

How sites built on this system look and behave. Exact values live in `tokens.css`;
use its role variables, never raw colours. Screenshots of approved screens are in
`screenshots/`.

## The idea in one line

Dark, quiet and clean. Images (photos, flyers, artwork) bring the colour; the interface
stays black, white and one green. Public pages can be loud (big type, images, motion).
Signed-in pages are calm and quick to scan.

## Rules

1. **One main action per screen, filled with `--btn`.** `--btn` is white in dark theme and
   near-black in light theme, so always use the variable, never hard-coded white. Every
   other button is dark with an outline.
2. **Green means live or good** (`--open`). Amber means needs attention (`--warn`). Red
   means error or destructive (`--error`), such as Sign out or Remove. Nothing else gets colour.
3. **No purple. No gradients.** Avoid orange on black.
4. **One typeface:** Instrument Sans. No second display font, no all-caps labels, no
   eyebrow text above headings.
5. **One card shape:** 16px corners (`--radius-card`), flat `--surface` fill, no border,
   no shadow. Sheets and big panels use 24px (`--radius-sheet`). Buttons, fields, tabs,
   chips and switches are pills (`--radius-pill`).
6. **Real content only.** Show real images. Never invent events, counts, testimonials,
   reviews or logos.
7. **Phone first.** Design at 390px, check at 320px and 1440px. Nothing cut off, nothing
   scrolls sideways, every tap target at least 44px. Page side padding is `--gutter`
   (16px on phones, 32px from 720px).
8. **Both themes.** Dark is default; light must work (`<html data-theme="light">`).

## Words

- Say less. Every line must carry information.
- Buttons name the action: "Create account", "Add item", not "Submit" or "Continue".
- Links that leave the site end with ↗.
- A middle dot (·) may separate short pieces of text on one line, like "Sat, Dec 5 · Venue".

## Type

| Use | Size / weight | Notes |
|---|---|---|
| Landing hero | clamp(48px, 12vw, 112px) / 700 | letter-spacing -0.045em, balanced wrap, centred |
| Section heading (public) | clamp(34px, 6vw, 60px) / 700 | -0.035em, centred |
| Page title (app) | clamp(32px, 8vw, 44px) / 700 | -0.04em |
| Sign-in / sign-up heading | clamp(40px, 9vw, 56px) / 700 | balanced, two even lines |
| Card title | 16px / 600 | wraps fully, never truncated |
| Body | 15–16px / 400 | line-height 1.45–1.5 |
| Meta, timestamps, hints | 13–14px / 400–500 | `--muted` |
| Group label | 14px / 600 | `--muted`, sentence case |

Numbers that change or line up in columns use `font-variant-numeric: tabular-nums`.

## Components

Hover effects only on devices with a mouse: `@media (hover: hover) and (pointer: fine)`.

**Button (main):** `--btn` pill with `--btn-ink` text, 48–52px tall, 600 weight.
Press: scale 0.97. Disabled: 50% opacity. Only one per screen.

**Button (secondary):** dark pill with a 1px `--field-edge` outline. Hover: `--surface-2` fill.

**Text link:** underlined, 600 weight, with ↗ when it leaves the site. Tap area still 44px.

**Email field + button:** one pill on desktop (button inside the right end); field then a
full-width button on phones. Label hidden visually but present for screen readers.
Focus: outline turns `--ink`.

**Fields (forms):** pill, 52px, `--field` fill, `--field-edge` outline, visible label above.
Hints sit under the field, never as placeholder. Error: red outline plus a red line under
the field naming the fix. Page-level error: a `--surface` banner with a red icon.

**Tabs:** a pill track (`--surface`) holding the tabs; the current tab is filled `--ink`
with `--bg` text. A count can sit in a lighter tone: "Items (18)". Top of the page on
every size. No bottom tab bar.

**Account menu:** the user's initial in a circle at the top right. Opens a small menu that
grows from the top-right corner in 160ms: "Signed in as …", Settings, Sign out (red).
Closes on outside tap and Escape.

**Switch:** 44×24 track, green (`--open`) when on. `role="switch"` and `aria-checked`.

**Chips (filters):** outline pills; selected is filled `--ink` with `--bg` text.

**Status line:** a small dot plus text in `--muted`, such as "● Checked 2 min ago".
The dot is green when live, amber when something needs attention.

**List rows:** quiet rows rather than cards for logs and history: icon or logo, one line
of text with the key word in `--ink` 600, time on the right in `--muted`.
Rows are divided by a 1px `--rule` line.

**Image ribbon / wall (public pages):** real images with 16px corners. One row drifting
sideways (90s loop, pauses on hover), or a full-screen tilted wall dimmed 88% behind
sign-in and sign-up.

**Sheets and dialogs:** `--surface`, 24px corners, `--scrim` behind. Bottom sheet on phones.

## Motion

- Only where it shows something happening: press feedback, a state change, the product
  working.
- Enter and press: `--ease-out`, under 200ms for UI, up to 500ms for one page-load rise.
  Things moving across the screen: `--ease-in-out`.
- Popovers and menus grow from their trigger, not from the centre. Never from scale(0);
  start at scale(0.95) with opacity 0.
- Loops that explain the product run about 4s and restart on hover. No pause button needed.
- Nothing moves because the page scrolled. No fade-in on every section.
- `prefers-reduced-motion: reduce`: no movement at all; show the end state.

## Accessibility

Visible 2px focus ring on every control (`--focus`, offset 2px). Text contrast at least
4.5:1. Real labels on every field. Status changes that matter (sent, errors) use
`role="status"` or `role="alert"`.
