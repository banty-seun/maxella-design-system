---
version: alpha
name: Maxella
description: AI marketing platform for institutions — confident, conversion-focused, and dual-themed (light marketing + dark dashboard).
colors:
  primary: "#6b21d4"
  primary-button: "#6d28d9"
  primary-accent: "#a78bfa"
  primary-light: "#cebdff"
  primary-background: "#e7e2ff"
  text-heading: "#0d1b2a"
  text-body: "#334155"
  text-secondary: "#4a5568"
  text-muted: "#718096"
  on-primary: "#ffffff"
  surface: "#ffffff"
  success: "#34d399"
  info: "#7dd3fc"
  pink: "#f9a8d4"
  warning: "#fcd34d"
  dark-darkest: "#0c0917"
  dark-base: "#0e0b1a"
  dark-surface: "#211c34"
  dark-elevated: "#27223d"
typography:
  h1:
    fontFamily: Poppins
    fontSize: 68px
    fontWeight: 700
  display-number:
    fontFamily: Poppins
    fontSize: 64px
    fontWeight: 700
  subheading:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 600
  button:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 700
  body-lg:
    fontFamily: DM Sans
    fontSize: 22px
    fontWeight: 400
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: 400
  label:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: 500
  caption:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: 400
  ui-text:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
  display-dark:
    fontFamily: Manrope
    fontSize: 64px
    fontWeight: 700
rounded:
  sm: 6px
  md: 10px
  lg: 16px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary-button}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  card-light:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-body}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-dark:
    backgroundColor: "{colors.dark-surface}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: 24px
  dashboard-surface:
    backgroundColor: "{colors.dark-base}"
    textColor: "{colors.on-primary}"
  heading-display:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-heading}"
    typography: "{typography.h1}"
  metric-display:
    backgroundColor: "{colors.dark-base}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-dark}"
  badge-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.text-heading}"
    rounded: "{rounded.sm}"
  badge-info:
    backgroundColor: "{colors.info}"
    textColor: "{colors.text-heading}"
    rounded: "{rounded.sm}"
  badge-warning:
    backgroundColor: "{colors.warning}"
    textColor: "{colors.text-heading}"
    rounded: "{rounded.sm}"
  badge-pink:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.text-heading}"
    rounded: "{rounded.sm}"
  highlight-tint:
    backgroundColor: "{colors.primary-light}"
    textColor: "{colors.text-heading}"
  marketing-section:
    backgroundColor: "{colors.primary-background}"
    textColor: "{colors.text-heading}"
  accent-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-accent}"
  caption-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.caption}"
  muted-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-muted}"
    typography: "{typography.label}"
  modal-dark:
    backgroundColor: "{colors.dark-elevated}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
  app-chrome:
    backgroundColor: "{colors.dark-darkest}"
    textColor: "{colors.on-primary}"
---

## Overview

Maxella is an AI marketing platform that sells *confidence*, not complexity. The system reads as a premium control panel: assertive Poppins headlines paired with measured DM Sans body copy, a single dominant purple that owns every primary action, and a family of deep near-blacks for data-dense dashboard views.

The brand operates across two complementary themes:

- **Light theme** — Marketing surfaces, conversion flows, public pages. White surface, dark ink, purple CTA.
- **Dark theme** — Analytics dashboards, data visualization, in-product views. Layered purples-on-black with white type.

The core promise: "the AI that handles targeting, content, conversion and analytics, as one connected system." Every visual choice should reinforce *one connected system* — unified type scale, single accent color, predictable surface hierarchy.

## Colors

The palette has four roles: **purple** for identity and action, **neutral inks** for text hierarchy, **soft accents** for status, and **four deep purples** for dark-theme surfaces.

### Primary Purple — Brand identity and primary actions

- **primary (#6b21d4):** The brand color. Use for logos, focused states, key accents.
- **primary-button (#6d28d9):** The CTA fill — `Start 30-day pilot`, `Get Started`. Slightly brighter than `primary` for visual lift on buttons.
- **primary-accent (#a78bfa):** Inline emphasis on headings (e.g., the "AI" in *"Build your AI platform"*) and supporting illustration.
- **primary-light (#cebdff):** Highlight backgrounds, hover surfaces, tag fills.
- **primary-background (#e7e2ff):** Page-level tint for marketing sections.

### Text Colors — Hierarchy and readability

- **text-heading (#0d1b2a):** Display headings on light surfaces.
- **text-body (#334155):** Default paragraph color.
- **text-secondary (#4a5568):** Captions and supporting copy.
- **text-muted (#718096):** Metadata, disabled states, label text.

### Accent Colors — Status indicators and highlights

- **success (#34d399):** Positive metric deltas, completed states ("+12.5% vs last month").
- **info (#7dd3fc):** Informational badges and neutral callouts.
- **pink (#f9a8d4):** Soft highlight for campaign categorization.
- **warning (#fcd34d):** Caution states.

### Dark Backgrounds — Dashboard and data visualization

A four-step ladder of layered purples on near-black. Stack them in order to express depth.

- **dark-darkest (#0c0917):** App chrome, sidebars, the lowest layer.
- **dark-base (#0e0b1a):** Primary dashboard canvas.
- **dark-surface (#211c34):** Card surfaces on top of `dark-base`.
- **dark-elevated (#27223d):** Modal and popover surfaces above `dark-surface`.

## Typography

Two primary families do almost all of the work: **Poppins** for anything that should feel confident (headlines, numbers, buttons), and **DM Sans** for anything that should feel readable (body, labels, captions). **Inter** and **Manrope** appear only in specific UI contexts.

### Poppins — Headlines, numbers, buttons

- **h1** — Bold 68px. Marketing headlines (e.g., *"Your competitors are already using AI"*).
- **display-number** — Bold 64px. Hero metric figures (e.g., *"609k"*). Pair with `primary-accent` for a trailing unit suffix.
- **subheading** — SemiBold 16px. Product-name labels above body copy ("Maxella Marketing Platform").
- **button** — Bold 16px. CTA labels.

### DM Sans — Body, labels, UI

- **body-lg** — Regular 22px. Hero supporting text, value propositions.
- **body-md** — Regular 16px. Default paragraph.
- **label** — Medium 13px. Form labels, dashboard metric labels ("Monthly product page users").
- **caption** — Regular 14px. Inline footnotes ("No setup cost. No procurement committee.").

### Supporting families

- **Inter** — Data tables and dense analytics where Poppins/DM Sans become visually noisy at small sizes.
- **Manrope** — Display numerals inside dark-theme metric cards where slightly tighter optics read better against deep purple.

## Layout

The spacing scale is built on an 8-px grid:

- **xs (4px)** — Inline icon-to-text gaps.
- **sm (8px)** — Compact button padding, dense table cells.
- **md (16px)** — Default gap between paragraphs and form fields.
- **lg (24px)** — Card internal padding.
- **xl (32px)** — Gap between major sections on marketing pages.

Hero sections use generous vertical rhythm (`xl` between blocks). Dashboard cards drop to `md` to maximize information density.

## Shapes

- **rounded.sm (6px):** Inputs, chips, status badges.
- **rounded.md (10px):** Buttons and small surfaces — the standard interactive shape.
- **rounded.lg (16px):** Cards, modals, elevated containers.

The radius scale should feel *soft but precise* — never pill-shaped, never sharp-cornered.

## Components

### Buttons

- **button-primary** — Solid `primary-button` purple with white text and Poppins Bold 16. The single primary CTA per view.
- **button-primary-hover** — Shifts to the slightly deeper `primary` on hover.

### Cards

- **card-light** — White surface with body text. Default container on the light theme.
- **card-dark** — `dark-surface` background with white text. The dashboard tile.

### Dashboard

- **dashboard-surface** — `dark-base` canvas hosting `card-dark` tiles.
- **app-chrome** — `dark-darkest` for sidebars and persistent app navigation.
- **modal-dark** — `dark-elevated` for layered popovers and dialogs.
- **metric-display** — Manrope on `dark-base` for hero metric tiles.

### Status badges

Four parallel components — `badge-success`, `badge-info`, `badge-warning`, `badge-pink` — each pairing a soft accent fill with dark heading text. Use `rounded.sm` and inline `label` typography.

### Marketing surfaces

- **marketing-section** — `primary-background` tint, full-width hero sections.
- **highlight-tint** — `primary-light` callout backgrounds within marketing copy.
- **accent-text** — Used to apply `primary-accent` to a fragment of a heading (e.g., the "AI" in "Build your AI platform").

### Text utilities

- **heading-display** — H1 in `text-heading` on white.
- **caption-text** — Caption in `text-secondary`.
- **muted-text** — Label in `text-muted`.

## Do's and Don'ts

- ✅ **Do** keep purple reserved for primary action — one CTA per section keeps the eye trained.
- ✅ **Do** pair `display-number` with a colored unit suffix in `primary-accent` to direct attention to the metric (e.g., **609<span style="color:#a78bfa">k</span>**).
- ✅ **Do** switch to **Manrope** for metric numerals inside dark-theme cards — Poppins reads too wide at small sizes against deep purple.
- ✅ **Do** stack dark backgrounds in order — `darkest → base → surface → elevated` — to maintain a consistent sense of depth.
- ❌ **Don't** use `primary-accent` (#a78bfa) for primary button fills — it lacks contrast against white text.
- ❌ **Don't** introduce additional accent hues outside the four defined (`success`, `info`, `pink`, `warning`).
- ❌ **Don't** mix Poppins into body copy — it's reserved for headlines, numbers, and buttons. DM Sans handles paragraph text.
- ❌ **Don't** combine `primary-background` (light purple tint) with `dark-surface` in the same view — pick a theme and commit.
