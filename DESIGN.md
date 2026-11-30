---
version: alpha
name: Motiftree
description: B2B catalogue and inquiry site for decorative LED motif lights and LED light trees. A paper-and-night system - warm off-white pages, near-black photography bands, one amber glow accent, serif display over a neutral grotesk.
colors:
  canvas: "#F7F6F3"
  surface: "#FFFFFF"
  surface-sunken: "#F0EEE9"
  ink: "#16171A"
  ink-muted: "#6B6E72"
  hairline: "#E3E1DC"
  hairline-strong: "#CFCCC4"
  night: "#0E0F10"
  night-raised: "#17181A"
  night-line: "#2B2C2E"
  on-night: "#F4F3EF"
  on-night-muted: "#A8A6A0"
  accent: "#C8892B"
  accent-hover: "#DDA24D"
  accent-ink: "#8A5A14"
  accent-soft: "#F4E8D3"
  danger: "#9A2A1E"
typography:
  display:
    fontFamily: Newsreader
    fontSize: 3.25rem
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.02em
  h1:
    fontFamily: Newsreader
    fontSize: 2.5rem
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.018em
  h2:
    fontFamily: Newsreader
    fontSize: 2rem
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.012em
  h3:
    fontFamily: Newsreader
    fontSize: 1.375rem
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.005em
  quote:
    fontFamily: Newsreader
    fontSize: 1.75rem
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.01em
  stat:
    fontFamily: Newsreader
    fontSize: 2.75rem
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Public Sans
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0em
  body:
    fontFamily: Public Sans
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body-sm:
    fontFamily: Public Sans
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.005em
  caption:
    fontFamily: Public Sans
    fontSize: 0.8125rem
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.005em
  label:
    fontFamily: Public Sans
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.01em
  eyebrow:
    fontFamily: Public Sans
    fontSize: 0.75rem
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.1em
  spec-key:
    fontFamily: Public Sans
    fontSize: 0.8125rem
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.06em
  spec-value:
    fontFamily: Public Sans
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
    fontFeature: '"tnum" 1, "lnum" 1'
rounded:
  xs: 2px
  sm: 4px
  md: 6px
spacing:
  3xs: 4px
  2xs: 8px
  xs: 12px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  2xl: 64px
  3xl: 96px
  4xl: 128px
  header-h: 72px
  container-sm: 720px
  container-md: 960px
  container-lg: 1200px
  container-max: 1280px
  gutter-mobile: 16px
  gutter-tablet: 24px
  gutter-desktop: 32px
  section-mobile: 48px
  section-tablet: 64px
  section-desktop: 96px
  bp-sm: 480px
  bp-md: 768px
  bp-lg: 1024px
  bp-xl: 1280px
components:
  header:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    height: "{spacing.header-h}"
  header-link:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    padding: "{spacing.xs}"
  header-link-hover:
    textColor: "{colors.accent-ink}"
  eyebrow:
    textColor: "{colors.accent-ink}"
    typography: "{typography.eyebrow}"
  eyebrow-on-dark:
    textColor: "{colors.accent}"
    typography: "{typography.eyebrow}"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    typography: "{typography.label}"
    height: "{spacing.xl}"
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    typography: "{typography.label}"
    height: "{spacing.xl}"
  button-secondary-on-dark:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.on-night}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    typography: "{typography.label}"
    height: "{spacing.xl}"
  chip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    typography: "{typography.label}"
  chip-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-night}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  card-dark:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.on-night}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    height: "{spacing.xl}"
  breadcrumb:
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
  cta-band:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-night}"
    padding: "{spacing.2xl}"
  footer:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-night}"
    padding: "{spacing.2xl}"
---

# Motiftree — Design Specification

## Overview

Motiftree sells decorative LED motif lights and LED light trees to people who buy them by the container: importers and wholesalers, event and landscape contractors, retail chain buyers, and Christmas-decoration distributors across the EU and US. They are not browsing for a gift. They are judging whether this factory can hold a specification, hit a sampling date, and land a certified product on time. The interface should read like a well-made trade catalogue from a company that has done this for years — calm, exact, and completely free of festive kitsch.

The brand impression is **quiet workshop confidence**. No sparkle graphics, no Santa red, no snowflake motifs drawn in CSS. The festive feeling comes from the photography: illuminated light trees shot at night, standing in near-black air so the LEDs are the only bright thing on the page. The interface stays deliberately grey, cream, and ink so it never competes with the product.

The system runs on two surfaces and alternates between them:

- **Paper** — `colors.canvas` (#F7F6F3), `colors.surface` (#FFFFFF), `colors.surface-sunken` (#F0EEE9). This is the default page. Generous white space, 1px hairlines, small uppercase eyebrows, tables, and body copy.
- **Night** — `colors.night` (#0E0F10), `colors.night-raised` (#17181A). Used for the home hero, the CTA band that closes most pages, the footer, and any product image plate. Here the accent is allowed to glow.

The rhythm is a showroom, not a landing page: light, light, light, then a dark band that restages the product, then light again. Every page opens light except the home page, and every page closes with one dark band before the footer. Depth is carried by surface contrast and hairlines, never by drop shadows. Type is a single serif for display — `typography.display` through `typography.stat` — against one neutral grotesk for everything that has to be read as information.

Restraint rules that apply everywhere: one accent (`colors.accent`, a warm amber), at most two visible uses per screen; maximum two typefaces; maximum three weights in active use per family; no gradients, no glass, no emoji, no decorative icon badges, no rounded pills, no stock-photo people shaking hands.

## Colors

The palette is intentionally narrow: warm paper, near-black night, one amber. Neutrals should occupy roughly 85% of any screen, amber no more than 7%, and semantic color should appear only inside form errors.

- **Canvas (#F7F6F3)** — the page ground. Warm enough to feel like paper stock, not a white void. Never replace it with pure white.
- **Surface (#FFFFFF)** — cards, product tiles, table panels, the header. The one step of lightness above canvas that creates separation without a shadow.
- **Surface-sunken (#F0EEE9)** — alternating section bands, table header rows, image placeholders before load. One step below canvas; never use it for cards on top of canvas.
- **Ink (#16171A)** — headings, body copy, primary interface text. Deliberately not pure black: #000 on cream reads harsh and cheap.
- **Ink-muted (#6B6E72)** — captions, metadata, spec labels, breadcrumb, secondary body copy. Also the border color for form controls, because it is the lightest neutral that still clears 3:1 against white.
- **Hairline (#E3E1DC)** — 1px dividers, card edges, table rules. Decorative only; never the sole signal of a control boundary.
- **Hairline-strong (#CFCCC4)** — secondary button borders, chip borders, emphasized dividers.
- **Night (#0E0F10)** — hero, CTA band, footer. Near-black with a trace of warmth so amber sits naturally on it.
- **Night-raised (#17181A)** — dark cards, spec panels on dark, the mobile nav panel. One visible step above night.
- **Night-line (#2B2C2E)** — 1px dividers and button borders on dark surfaces. Never use a white border on dark; use this.
- **On-night (#F4F3EF)** — all text on dark. Warm white, not #FFF.
- **On-night-muted (#A8A6A0)** — supporting copy, footer links, captions on dark. 8.9:1 against night.
- **Accent (#C8892B)** — the LED glow. Warm amber-gold.
- **Accent-hover (#DDA24D)** — hover and focus fill for the amber button only.
- **Accent-ink (#8A5A14)** — the amber that is legible as small text on paper. Use this, never `colors.accent`, for text on light surfaces.
- **Accent-soft (#F4E8D3)** — badge and callout tint behind `colors.accent-ink` text.
- **Danger (#9A2A1E)** — form errors and destructive notes only.

**The accent is surface-dependent.** Amber at #C8892B reaches 2.97:1 on white — fine for a fill, a 2px rule, or a focus ring on dark, but a failure as body text on paper. So: on paper, amber text is always `colors.accent-ink` (5.6:1); on night, `colors.accent` is used freely (6.5:1). Amber never carries a sentence longer than a few words. The primary button is amber fill with ink text (6.2:1) — that is the single loudest element on any page, and it appears once per screen region.

Verified pairings — do not go below these:

| Foreground | Background | Ratio | Use |
|---|---|---|---|
| `colors.ink` | `colors.canvas` | 17.0:1 | Body and headings |
| `colors.ink` | `colors.surface` | 18.4:1 | Card body text |
| `colors.ink-muted` | `colors.canvas` | 4.8:1 | Captions, meta (14px+) |
| `colors.ink-muted` | `colors.surface` | 5.1:1 | Spec labels, input borders |
| `colors.on-night` | `colors.night` | 17.5:1 | Hero and footer text |
| `colors.on-night-muted` | `colors.night` | 8.9:1 | Dark-band support text |
| `colors.accent` | `colors.night` | 6.5:1 | Eyebrows and links on dark |
| `colors.accent-ink` | `colors.canvas` | 5.6:1 | Eyebrows and link hover on paper |
| `colors.ink` | `colors.accent` | 6.2:1 | Primary button label |
| `colors.danger` | `colors.canvas` | 7.2:1 | Form error text |

Do not introduce new hues. No blue links, no green success states, no red sale badges. If a state needs a color that is not on this list, it needs a different design, not a new token.

## Typography

Two families, both free and both loaded from Google Fonts with `display=swap`. If the webfonts fail, the fallbacks below are chosen so the layout still holds.

```css
--font-display: "Newsreader", "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Times New Roman", serif;
--font-body: "Public Sans", "Helvetica Neue", Helvetica, Arial, "Segoe UI", Roboto, sans-serif;
```

Load exactly: Newsreader 400 and 500 (plus 400 italic for pull quotes); Public Sans 400, 500, 600. Latin subset, `font-display: swap`, preconnect to `fonts.gstatic.com`. Nothing else.

**Display — Newsreader.** A high-contrast transitional serif with real thick-thin modulation at large sizes. It gives the catalogue its editorial calm and keeps the brand away from generic industrial sans. Used for `typography.display` (home H1), `typography.h1` (page titles), `typography.h2` (section headings), `typography.h3` (card and product names), `typography.quote` (testimonials), `typography.stat` (factory numbers). Weight 400 everywhere except `h3` at 500. Never bold, never italic except the pull quote.

**Body — Public Sans.** A neutral, slightly institutional grotesk. Reads as specification text, which is exactly the job. Used for `typography.body-lg` (hero subhead, section intros), `typography.body`, `typography.body-sm`, `typography.caption`, `typography.label`, `typography.eyebrow`, `typography.spec-key`, `typography.spec-value`.

Scale in use (desktop values; the mobile floor is listed after):

| Token | Size / line-height | Where |
|---|---|---|
| `typography.display` | 3.25rem / 1.05 / -0.02em | Home hero H1 only |
| `typography.h1` | 2.5rem / 1.1 / -0.018em | Page titles, product detail title |
| `typography.h2` | 2rem / 1.15 / -0.012em | Section headings |
| `typography.h3` | 1.375rem / 1.25 / 500 | Card titles, product names |
| `typography.quote` | 1.75rem / 1.3 italic 400 | Testimonial, single instance per page |
| `typography.stat` | 2.75rem / 1 / -0.02em | 3–4 factory or trust numbers |
| `typography.body-lg` | 1.125rem / 1.55 | Hero subhead, section lead |
| `typography.body` | 1rem / 1.6 | Default paragraph |
| `typography.body-sm` | 0.875rem / 1.55 | Card specs, footer links |
| `typography.caption` | 0.8125rem / 1.5 | Image captions, breadcrumb, meta |
| `typography.label` | 0.875rem / 1.2 / 500 | Buttons, nav, chips |
| `typography.eyebrow` | 0.75rem / 1 / 600 / 0.1em caps | Section eyebrows |
| `typography.spec-key` | 0.8125rem / 1.4 / 500 / 0.06em caps | Spec table labels |
| `typography.spec-value` | 0.875rem / 1.45 tabular | Spec table values |

Rules:

- **Eyebrows.** Every section heading gets one sibling eyebrow above it: 12px, uppercase, `letter-spacing: 0.1em`, weight 600, `colors.accent-ink` on paper and `colors.accent` on night. Uppercase is permitted only for eyebrows, spec keys, table headers, certification labels, and chip-group labels — never for headings, buttons, or body copy. Any uppercase string must carry at least 0.06em tracking.
- **Heading case.** Headings, buttons, nav, chips, and product names are sentence case. Never title-case or all-caps a serif heading.
- **Tracking.** Display and H1 are negative (−0.02em, −0.018em) because serif capitals at 40px+ look loose by default. H2 is −0.012em. Body is neutral.
- **Measure.** Body paragraphs `max-width: 65ch`; leads `max-width: 52ch`; hero subhead `max-width: 46ch`. Never `text-align: justify`.
- **Hierarchy.** One dominant element per region, carried by at least two vectors at once — scale plus space, or scale plus tracking. A section eyebrow carries weight and tracking; the H2 carries scale and negative tracking; the lead carries color and measure. Do not rely on size alone, and do not stair-step weights 400→500→600→700 on adjacent elements.
- **Numbers.** Spec values and stat figures use `font-variant-numeric: tabular-nums lining-nums` (`typography.spec-value` sets it). Numerals in body copy stay proportional.
- **Mobile floors.** Below 768px: `display` 2.25rem, `h1` 2rem, `h2` 1.625rem, `quote` 1.375rem, `stat` 2rem, `body-lg` 1.0625rem. Implement each heading as `clamp()` between the floor and the token value so no breakpoint jump is visible.

## Layout

**Container.** `spacing.container-max` (1280px) with `spacing.gutter-desktop` (32px) inline padding; 24px at tablet, 16px at mobile. Long-form prose is further constrained to `spacing.container-sm` (720px). The 1280px container is the widest anything may go — no full-bleed text.

**Grid.** A 12-column grid with 24px gutters, used loosely. What actually matters:

- Card grids: 3 columns at ≥1024px, 2 at 768–1023px, 1 below.
- Product detail hero: 7/5 split (image / information) at ≥1024px, stacked below with the image first.
- Form page: 7/5 split (form / contact panel), stacked with the form first.
- Feature and application blocks: 4-up at ≥1024px, 2-up at 768–1023px, 1-up below.
- Process timeline: 6 columns horizontal at ≥1024px, 2-up at 768–1023px, vertical rail below 768px.
- Text blocks never sit alone in a 12-column grid wider than `spacing.container-sm`.

**Section rhythm.** Vertical padding is `spacing.section-desktop` (96px) top and bottom at ≥1024px, 64px at 768–1023px, 48px below. This is the default, not a constant: the hero uses 128px above / 96px below on desktop, the trust strip uses 32px and reads as a band rather than a section, and the CTA band uses 96px of dark space. Varying the rhythm is what keeps a long catalogue page from flattening out.

**Internal rhythm.** Within a group — a label and its value, an icon and its caption, a heading and its lead — use 8–12px (`spacing.2xs` to `spacing.xs`). Between groups inside a card, 24px (`spacing.md`). Between a card's body and its action, 16–24px. Between major blocks, 48–64px. Card padding is `spacing.md` (24px) on all sides; never less than 16px.

**Rules of composition.** A decision screen shows 3–5 options: the category filter has four chips, the catalog shows six cards, the detail page offers two actions. Primary actions anchor at the natural extremes — the quote CTA is the last thing in the header and the last thing in the hero, and the contact link closes the footer. Every page has exactly one H1.

**Responsive behavior.**

| Range | Grid | Header | Rhythm | Type floor |
|---|---|---|---|---|
| 0–479px | 1 column, no exceptions | 60px tall, hamburger only, logo left, quote icon-button right | 48px sections, 16px gutters | display 2.25rem |
| 480–767px | 1 column; product cards may go 2-up only in the catalog grid | 60px, hamburger | 48px, 16px gutters | same |
| 768–1023px | 2 columns; detail page stacked; timeline 2-up | 64px, hamburger | 64px, 24px gutters | display 2.75rem |
| 1024–1279px | 3 columns; detail 7/5; timeline horizontal | 72px, full nav visible | 96px, 32px gutters | full tokens |
| ≥1280px | Same as above inside a 1280px container | 72px | 96px | full tokens |

Mobile-first specifics, all mandatory:

- Everything is single-column and stacks in DOM order. No side-by-side text/image hero on phones.
- The sticky header collapses to the wordmark, a hamburger, and the quote CTA (icon or short label); the nav becomes a full-height panel on `colors.night` opened by the hamburger, closable by the close button, `Escape`, or a scrim tap.
- Spec tables reflow below 768px into stacked label/value rows: label above value, 16px row padding, 1px `colors.hairline` between rows, label in `typography.spec-key` and value in `typography.spec-value`. Never allow a spec table to scroll horizontally.
- Filter chips wrap onto multiple lines rather than scrolling off-screen; the row may become a 2-column grid below 480px.
- Every touch target is at least 44×44 CSS px, including nav links in the mobile panel, footer links, chip controls, the consent checkbox hit area, and icon-only buttons.
- `overflow-x: hidden` is a bandage; the real rule is no fixed widths, `max-width: 100%` on media, and `overflow-wrap: anywhere` on long spec strings and email addresses.
- Tap targets keep at least 8px of dead space between them so adjacent links are not mis-tapped.

## Elevation & Depth

**There are no drop shadows in this system.** Shadows would read as app chrome on a catalogue page and they fight the dark photography. Depth is expressed four ways:

1. **Surface step.** `canvas` → `surface` → `surface-sunken` are three subtle lightness steps. A white card on warm canvas at 1px separation is enough. On night, `night` → `night-raised` is the equivalent step.
2. **Hairlines.** Every raised element is bounded by a 1px border: `colors.hairline` on paper, `colors.night-line` on dark. This is the elevation ring — functionally `0 0 0 1px` — and it is the only chrome a card gets.
3. **Photography.** The product image is the light source. Its near-black plate lifts off the paper page without any help from CSS.
4. **Type weight and space.** A stat or a heading separated by 96px of air is "higher" than a bordered card.

Hover does not lift anything. Hover darkens a border from `colors.hairline` to `colors.hairline-strong`, changes text to `colors.accent-ink`, or brightens an amber fill to `colors.accent-hover`.

Permitted shadow exceptions — two, both structural, neither decorative:

- The mobile navigation panel: `0 8px 24px rgba(14, 15, 16, 0.16)` on its leading edge so it separates from page content underneath.
- The scrim behind that panel: `rgba(14, 15, 16, 0.55)`, no blur.

No inner shadows, no glow effects, no blurred colored auras behind buttons or images. If an element needs to feel important, give it more space or a darker surface — not a glow.

## Shapes

Shape language is **engineered restraint**: rectangles, hairline borders, and radii small enough to read as machined edges.

Radii:

- `rounded.xs` (2px) — inputs, selects, textareas, filter chips, badges, table containers.
- `rounded.sm` (4px) — all buttons, the sticky header's CTA, icon buttons.
- `rounded.md` (6px) — cards, product tiles, image frames, the dark CTA panel.

Nothing is a pill. There are no 9999px radii, no circular avatar clusters, no floating rounded search bars. The only fully round element permitted is a 44px circular icon button in the compact mobile header, and only if the quote CTA is rendered as an icon there.

Images follow fixed aspect ratios so grids stay level: home hero 21:9 desktop and 4:5 mobile; product card images 4:5 portrait (light trees are tall); product detail hero 1:1; application and project imagery 3:2; workshop and team imagery 3:2; related-product thumbnails 4:5. Crop with `object-fit: cover` and `object-position: center`. A product image is never letterboxed with a visible background gap — the plate fills the frame edge to edge.

Borders are always 1px, never 2px, except the focus ring which is 2px by definition. Divider rules span the full width of their container, not a centered fraction of it, and never use a colored left border as an accent on cards.

## Components

### Sticky header

`colors.surface` background, 72px tall on desktop (`spacing.header-h`) with nav links at `typography.label`, 60px on mobile. Layout: wordmark left, primary nav center-left, quote CTA right. A single 1px `colors.hairline` bottom border is the only separation; when the page scrolls, keep the same border and add a subtle `colors.canvas` tint at 92% opacity if the browser supports it — never a shadow. Nav links use `colors.ink`, hover to `colors.accent-ink` with a 1px underline offset 6px. The current page link carries a 2px `colors.accent` underline and `aria-current="page"`. The header is the only place the quote CTA is allowed to repeat, and on mobile it becomes a compact icon button at 44×44px.

### Navigation

Desktop: 4–5 items, `typography.label`, 32px apart. Do not add dropdowns for six products — the catalog page carries that job. Mobile: a full-height panel on `colors.night` with links at `typography.h2` (serif, 32px) stacked with 16px padding and 44px minimum height, a close button top-right, and the quote CTA pinned at the bottom. Panel opens with a 200ms opacity fade; no slide-in bounce.

### Buttons

Three variants, two sizes.

- **Primary** — `colors.accent` fill, `colors.ink` label, `rounded.sm`, 16px vertical / 28px horizontal padding, 48px minimum height (`spacing.xl`), `typography.label`. On paper it carries a 1px `colors.accent-ink` inset border so the control boundary clears 3:1; on night it needs none. Hover: `colors.accent-hover`. Active: 1px translate down, no color change. Labels are sentence case and verb-led: "Request a Quote", "Explore Products", "Download Catalogue".
- **Secondary** — `colors.surface` fill, `colors.ink` label, 1px `colors.hairline-strong` border, same geometry. On dark, `colors.night-raised` fill with a 1px `colors.night-line` border and `colors.on-night` label.
- **Tertiary / text link** — no container, `colors.ink` with a 1px underline at 40% opacity that goes to 100% on hover and `colors.accent-ink` on hover. Used for "View details" and in-paragraph links.

Never two primary buttons adjacent. Hero pairs primary (amber) with secondary (outline). Button labels never wrap to two lines; if they do, shorten the label.

### Chips (catalog filter)

Height 44px, `rounded.xs`, `typography.label`, 12px horizontal padding plus 12px vertical hit padding. Unselected: `colors.surface` fill, 1px `colors.hairline-strong` border, `colors.ink` label. Selected: `colors.ink` fill, `colors.on-night` label, no border. Hover on unselected: border to `colors.ink-muted`. The selected chip is signaled by fill and by `aria-pressed="true"` — never by color alone. Four chips only: All / LED Light Tree / Motif Light / Garden & Street Motif.

### Cards

`colors.surface`, 1px `colors.hairline`, `rounded.md`, `spacing.md` padding, no shadow. Structure: image plate (4:5, full-bleed to the card's inner edge, `colors.night` plate), then 16px gap, then category eyebrow (`typography.eyebrow`, `colors.accent-ink`), then `typography.h3` product name, then three spec lines at `typography.body-sm` with `colors.ink-muted` keys and `colors.ink` values, then a "View details" text link. Hover: border to `colors.hairline-strong`, product name to `colors.accent-ink`, image `opacity` 1 → 0.96. No lift, no scale.

- **Category cards (3):** image-led, dark plate 3:2, title and a one-line scope note, plus a small "12 product families" style count only if the count is real.
- **Feature cards (4):** no image, 32px monoline icon, `typography.h3` title, one paragraph at `typography.body-sm`. Separate them by space, not by four heavy bordered boxes — border only the outer group if needed.
- **Dark cards:** `colors.night-raised` fill, `colors.night-line` border, `colors.on-night` text. Used inside night sections only.

### Spec table

Two-column table, `colors.surface` panel with 1px `colors.hairline` and `rounded.xs`. Header row: `colors.surface-sunken` fill, `typography.spec-key`, uppercase, 0.06em tracking, `colors.ink-muted`. Rows: 12px vertical padding, 1px `colors.hairline` divider, label at `typography.spec-key` in `colors.ink-muted`, value at `typography.spec-value` in `colors.ink` with tabular numerals. Label column 40% width. Below 768px the table becomes a definition list: label above value, 4px gap, 16px row padding, no table scrolling. Numbers always carry units (mm, m, W, V, IP rating, kg) — never a bare figure.

### Form fields

Inputs are 48px tall, `colors.surface` fill, 1px `colors.ink-muted` border (5.1:1 against white — the boundary must clear 3:1, which `colors.hairline` does not), `rounded.xs`, 12px horizontal padding, `typography.body`. Labels sit above the field at `typography.label` with 6px gap, always visible, never placeholder-only. Helper text at `typography.caption` in `colors.ink-muted` with 4px gap. Textarea minimum 6 rows. Field width caps at 520px even inside a wide column.

Focus: 2px `colors.ink` outline with 2px offset on paper; 2px `colors.accent` with 2px offset on night. Use `:focus-visible`, and never remove the outline without a replacement of equal contrast.

Errors: 1px `colors.danger` border, message at `typography.caption` in `colors.danger` with a 16px monoline alert icon, wired with `aria-describedby`, `aria-invalid="true"` and `role="alert"`. Validate on first blur after edit, then re-validate on every `input`; style with `:user-invalid`, not `:invalid`. On submit, run `requestSubmit()` and move focus to the first invalid field.

Selects use the same box as inputs with a 16px chevron in `colors.ink-muted`. The consent checkbox is a 20px box with a 24px gap to its label and a full 44px hit area; its label wraps at `typography.body-sm` and includes the privacy link. Submit is the primary amber button, full width below 480px.

### Breadcrumb

Above the product title, `typography.caption`, `colors.ink-muted`. Separator is a 12px chevron icon in `colors.hairline-strong`, 8px either side. The last item is `colors.ink` at weight 500 with `aria-current="page"` and is not a link. Each crumb has 44px of vertical hit area on mobile. No breadcrumb on the home page.

### CTA band

A full-width `colors.night` block with 96px vertical padding (64px tablet, 48px mobile), 1px `colors.night-line` top border, centred content at `spacing.container-md`. Contents: eyebrow in `colors.accent`, `typography.h2` heading in `colors.on-night`, one supporting line in `colors.on-night-muted` at `typography.body-lg` capped at 52ch, then one primary amber button and optionally one secondary-on-dark button. The amber button is one of the two permitted accent uses on that screen. No background image behind the text — the band is a quiet rest, not another photograph.

### Footer

`colors.night`, 64px top padding, 32px bottom. Four columns at ≥1024px: Products (category links), Company (About, Contact, Catalogue), Contact (email, phone, address, business hours with an explicit timezone), Certifications (CE, RoHS, UL option stated as "available on request" unless genuinely held). Column headings are `typography.eyebrow` in `colors.on-night-muted`. Links at `typography.body-sm` in `colors.on-night-muted`, hover to `colors.accent-hover` with a 1px underline, 44px minimum row height on mobile. A 1px `colors.night-line` rule separates the bottom bar: wordmark, copyright with the current year, and 2–3 legal links. Certifications are text and thin monoline icons only — never fake badge graphics.

### Trust strip and process timeline

The trust strip is a 4-up band directly under the hero on `colors.surface-sunken`: label in `typography.eyebrow`, value in `typography.body-sm` weight 500, separated by 1px vertical `colors.hairline` rules on desktop and horizontal rules when stacked. No icons here — the copy is the content: "OEM / ODM", "CE · RoHS · UL option", "15-day sampling", "Container-load capacity".

The process timeline is six steps: Inquiry → Design → Sampling → Production → QC → Shipping. Each step is a 24px monoline icon, a 16px step number in `typography.eyebrow` with `colors.accent-ink`, the step name at `typography.h3`, and one line at `typography.body-sm`. Connect them with a 1px `colors.hairline` horizontal rule at desktop and a 1px vertical rule on mobile; the connector never becomes a thick colored bar.

### Product imagery

The rule that defines the brand: **product photography is shot or supplied on a near-black plate, and the page never sits a product on white.** Compose images so the LEDs are the only bright element, with 8–12% breathing room around the silhouette. Where a supplied image is not on a dark plate, place it inside a `colors.night` frame rather than dropping it straight onto paper.

- Never simulate a product image with CSS gradients, SVG shapes, or emoji. If an image is missing, use the `colors.surface-sunken` plate with the product name set in `typography.caption` — a text placeholder, never a fake illustration.
- Always set `width` and `height` (or `aspect-ratio`) to prevent layout shift; lazy-load everything below the fold.
- Captions at `typography.caption` in `colors.ink-muted`, 8px below the image, describing the scene and the specification ("6m LED light tree, warm white, IP65, mall atrium install"). Captions sit outside the dark plate on paper, inside it on night.
- Alt text is factual and specific: product family, height, color temperature, setting. "Illuminated 6 m warm-white LED light tree in a mall atrium" — not "beautiful festive lights" and never a filename.
- Application imagery (mall atrium, city plaza, garden, retail window) is 3:2, documentary, no visible stock-photo branding, no watermarks, no recognizable faces without a release.

### Icons

One family only: monoline SVG, 24×24 grid, 1.5px stroke, round joins, no fill, `stroke="currentColor"`, sized 20/24/32px. Icons inherit text color and never carry their own accent. Use them for the four "Why Motiftree" features, the five key-feature bullets, the six process steps, form errors, the breadcrumb chevron, the select chevron, and the mobile menu/close controls. Each icon sits with 12px of space to its label and is `aria-hidden="true"` when a text label is present.

No emoji anywhere. No filled festive motifs, no snowflakes, no stars, no lightbulb cartoons, no icon inside a colored circle, no duotone.

### Motion

Motion is confirmation, not decoration. Two durations and one curve: 160ms for color, border, and opacity; 240ms for panel and overlay fades; `cubic-bezier(0.2, 0, 0, 1)`. Nothing moves on load except a single optional 240ms opacity fade on a section entering the viewport, triggered once by `IntersectionObserver` from the one small JS file.

No parallax, no image zoom on hover, no carousels that auto-advance, no marquees, no bounce or spring easing, no animated counters, no scroll-jacking. Under `prefers-reduced-motion: reduce`, all transitions collapse to 0ms and any reveal is immediately visible. Every hover state must also exist as a focus state, since touch devices never hover.

## Do's and Don'ts

- **Do** hold body and interface text to at least 4.5:1 and large text, icons, and control boundaries to at least 3:1. The pairing table in Colors is the approved set; do not invent new foreground/background combinations.
- **Do** keep every interactive target at least 44×44 CSS px with 8px of separation, including footer links, chips, and the checkbox.
- **Do** keep the focus ring — 2px, 2px offset, `colors.ink` on paper and `colors.accent` on night. Removing it is a hard failure.
- **Do** use `colors.accent-ink` for amber text on paper and `colors.accent` only on night. Amber #C8892B as small text on white fails 4.5:1.
- **Do** limit the accent to two visible uses per screen: one primary button and one eyebrow/rule/link-hover. Everything else is ink, grey, or night.
- **Do** separate dark and light: hero, CTA band, footer, and product plates are night; everything else is paper. Never place half a section on dark and half on light without a full-width edge.
- **Do** let white space carry hierarchy. Vary section padding deliberately (32 / 48 / 64 / 96 / 128) rather than using one value everywhere.
- **Do** keep copy factual and English-only: specifications, lead times, certification status, MOQ, container capacity. State certifications as "available on request" unless they are actually held.
- **Don't** use gradients as decoration, glassmorphism, blurred glows, neon outlines, or colored auras.
- **Don't** use emoji, festive clip-art, Santa red, or snowflake patterns. The product photography supplies the season; the interface does not.
- **Don't** use pill-shaped buttons, pill chips, or radii above 6px.
- **Don't** add drop shadows to cards, buttons, or images — hairlines and surface steps only, with the two documented mobile-nav exceptions.
- **Don't** use a colored left border on cards, badge stacks, or "recommended" ribbons. The catalog is a catalog, not a pricing page.
- **Don't** repeat the accent on every card, every icon, and every heading. If amber appears more than twice on a screen, remove it from the least important instance.
- **Don't** use all-caps for headings, buttons, product names, or sentences — uppercase is reserved for eyebrows, spec keys, table headers, and certification labels, always with at least 0.06em tracking.
- **Don't** set body copy wider than 65ch, justify text, or center long paragraphs.
- **Don't** invent stats, certifications, client logos, testimonials, or "trusted by" marks. Ship placeholders only when they are visibly labeled as placeholders for the client to replace.
- **Don't** let spec tables scroll sideways on mobile — reflow them to stacked label/value rows below 768px, and never allow horizontal page overflow at any width.
- **Don't** use lorem ipsum, "Learn more" as a lone label, or exclamation marks. Name the action: "Request a Quote", "Download Catalogue", "View details".
