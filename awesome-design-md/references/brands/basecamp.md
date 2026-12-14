---
version: "DESIGN.md Pro"
name: Basecamp Analysis
analyzedBy: getdesign.md
source: "https://getdesign.md/design-md/basecamp"
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Basecamp. Keep the analyzedBy, source and license lines when copying or sharing this file.
description: An analysis of Basecamp's design language — a plain-spoken, document-like marketing system built on a rotating pastel canvas, a single blue action colour, and a yellow marker-pen highlight that does the work most brands hand to headlines. Type is a fully fluid Graphik scale with no fixed steps, surfaces are white sheets floating on tinted paper, and depth comes from stacked low-opacity shadow rings rather than borders. Two monospace faces handle attribution and controls, and the whole system carries a first-class dark mode in which the yellow marker flips to purple.

colors:
  primary: "#2377d2"
  on-primary: "#ffffff"
  highlight: "#ffdc74"
  highlight-dark: "#5d4186"
  orange: "#ff5229"
  red: "#dd5942"
  green: "#19874d"
  canvas: "#f5faf6"
  canvas-lilac: "#fcf7ff"
  canvas-peach: "#fff9f5"
  canvas-sky: "#f5f9ff"
  canvas-rose: "#fef3f3"
  canvas-grey: "#f6f6f6"
  surface: "#ffffff"
  surface-tint: "#f4f5f5"
  surface-selected: "#eff5fc"
  surface-flag: "#e4eef9"
  off-white: "#e1e5e8"
  hairline: "#eaebec"
  ring: "#f0f0f0"
  ink: "#29353c"
  ink-muted: "#6d767b"
  ink-deep: "#1b2930"
  ink-deeper: "#131f25"
  ink-deepest: "#0b151b"
  black: "#000000"
  error: "#dd5942"

typography:
  display:
    fontFamily: Graphik
    fontSize: 41.9054px
    fontWeight: 600
    lineHeight: 48.1913px
    letterSpacing: -0.942872px
  heading:
    fontFamily: Graphik
    fontSize: 38.0952px
    fontWeight: 600
    lineHeight: 43.8095px
    letterSpacing: -0.857142px
  subheading:
    fontFamily: Graphik
    fontSize: 26.6674px
    fontWeight: 600
    lineHeight: 34.6676px
    letterSpacing: -0.600016px
  title:
    fontFamily: Graphik
    fontSize: 19.0483px
    fontWeight: 600
    lineHeight: 28.5725px
    letterSpacing: -0.357156px
  body-lg:
    fontFamily: Graphik
    fontSize: 19.0483px
    fontWeight: 400
    lineHeight: 28.5725px
    letterSpacing: -0.357156px
  body-md:
    fontFamily: Graphik
    fontSize: 17.1432px
    fontWeight: 400
    lineHeight: 25.7148px
    letterSpacing: -0.321435px
  body:
    fontFamily: Graphik
    fontSize: 15.2381px
    fontWeight: 400
    lineHeight: 22.8571px
    letterSpacing: -0.285714px
  body-strong:
    fontFamily: Graphik
    fontSize: 15.2381px
    fontWeight: 600
    lineHeight: 22.8571px
    letterSpacing: -0.285714px
  button-md:
    fontFamily: Graphik
    fontSize: 17.1432px
    fontWeight: 500
    lineHeight: 25.7148px
    letterSpacing: -0.321435px
  button-sm:
    fontFamily: Graphik
    fontSize: 15.2381px
    fontWeight: 500
    lineHeight: 22.8571px
    letterSpacing: -0.285714px
  label:
    fontFamily: Graphik
    fontSize: 13.333px
    fontWeight: 500
    lineHeight: 19.9994px
    letterSpacing: -0.149996px
  caption:
    fontFamily: Graphik
    fontSize: 13.333px
    fontWeight: 600
    lineHeight: 17.3328px
    letterSpacing: -0.149996px
  micro:
    fontFamily: Graphik
    fontSize: 12.9524px
    fontWeight: 600
    lineHeight: 12.9524px
    letterSpacing: -0.145714px
  numeral:
    fontFamily: Graphik
    fontSize: 27.4285px
    fontWeight: 400
    lineHeight: 27.4285px
    letterSpacing: 0
  mono-caps:
    fontFamily: Monaspace
    fontSize: 13.333px
    fontWeight: 400
    lineHeight: 13.333px
    letterSpacing: 0
  mono-sm:
    fontFamily: Monaspace
    fontSize: 11.4293px
    fontWeight: 400
    lineHeight: 11.4293px
    letterSpacing: 0
  mono-control:
    fontFamily: Berkeley Mono
    fontSize: 19.0483px
    fontWeight: 400
    lineHeight: 19.0483px
    letterSpacing: 0

rounded:
  none: 0px
  xxs: 2.66659px
  xs: 4.95238px
  sm: 5.71428px
  md: 6.4287px
  lg: 7.61904px
  xl: 8.5716px
  xxl: 11.4286px
  xxxl: 12.8574px
  full: 9999px

spacing:
  xs: 9.14px
  sm: 12.19px
  md: 15.24px
  neutral: 22.86px
  lg: 30.48px
  xl: 45.71px
  xxl: 91.43px
  xxxl: 121.9px
  section: 182.86px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    height: 76
    padding: "{spacing.xxl}"

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 12.1905px 14.4762px
    height: 36

  button-page:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 13.7146px 16.286px

  button-signup:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xl}"
    padding: 21.429px 21.429px 21.429px 62.1441px
    height: 50

  button-text:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 12.1905px 14.4762px
    height: 36

  carousel-control:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-control}"
    rounded: "{rounded.none}"
    padding: 1.9px

  highlight-mark:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"

  link-inline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.title}"

  link-intro:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"

  product-figure:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.sm}"

  video-trigger:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.xxl}"
    padding: 0

  cta-panel:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xxxl}"
    padding: 25.71px
    width: 286
    height: 96

  date-badge:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.numeral}"
    rounded: "{rounded.lg}"

  date-badge-header:
    backgroundColor: "{colors.red}"
    textColor: "{colors.on-primary}"
    typography: "{typography.micro}"
    rounded: "{rounded.none}"
    padding: 5.18095px 0px

  testimonial-cell:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    width: 286

  quote-card:
    backgroundColor: "{colors.surface-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xxl}"
    padding: 36.5714px

  plan-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 15.2381px 15.2381px 15.2381px 40.7619px

  plan-row-selected:
    backgroundColor: "{colors.surface-selected}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 15.2381px 15.2381px 15.2381px 40.7619px

  plan-panel:
    backgroundColor: "{colors.off-white}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xxl}"

  plan-badge:
    backgroundColor: "{colors.orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xxs}"
    padding: 0.333324px 5.16652px

  plan-badge-dim:
    backgroundColor: "{colors.surface-flag}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xxs}"
    padding: 0.333324px 5.16652px

  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"

  path-thumb:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-caps}"
    rounded: "{rounded.none}"
    padding: 0px 0px 45.7142px

  path-sheet:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xxl}"

  status-dot:
    backgroundColor: "{colors.green}"
    size: 8

  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    padding: "{spacing.xxl}"

  # ─── Examples (illustrative) ───
  ex-pricing-tier:
    description: "Default pricing tier card — a white sheet on the page tint, taking quote-card chrome."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Promoted tier — polarity-flipped to an ink fill with light text, inverting in dark mode."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's-included summary card, since the brand sells subscriptions rather than variant goods."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary with hairline-ruled line items, not a literal cart."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row; the active state is marked by a primary-coloured indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Data-table header and cell chrome — caption-weight headers over default body cells."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in card reusing plan-row chrome for its fields and button-page for its action."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface on quote-card chrome, lifted to elevation level 3."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame on a white sheet."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast surface at quote-card shape with the level-3 shadow ramp."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.md} {spacing.neutral}"
    typography: "{typography.body}"

---


## Overview

Basecamp's marketing surface reads like a well-set memo, not a software landing page: no hero gradient, glassmorphism, or floating dashboard collage, just a tinted sheet of paper, a column of plain sentences, and a yellow marker under the words that matter. The page refuses to be fussy because the product is unfussy.

Exact tokens are in the front matter above; usage detail is in the detail file at the end.

**Key characteristics:**

- Six interchangeable near-white canvas tints (`{colors.canvas}` through `{colors.canvas-grey}`), all above 0.97 lightness, so mood shifts like paper stock without any component changing. White `{colors.surface}` sheets float on the tint, and that contrast is the first elevation cue.
- One action colour only: `{colors.primary}` carries every button, link, and CTA surface. `{colors.orange}`, `{colors.red}`, and `{colors.green}` are single-purpose signals (pricing badge, date cap and stars, status dot), never a secondary palette.
- The yellow `{highlight-mark}` on customer quotes at `{typography.body-strong}` is the loudest gesture, spent on other people's words, not Basecamp's headlines. In dark mode the canvas drops to `{colors.ink-deepest}` and the marker flips to purple `{colors.highlight-dark}`.

## Colors

Blue is for actions only. Ink (`{colors.ink}`) is a desaturated blue-black for headings and body, never pure black; `{colors.black}` is only the low-alpha shadow base. `{colors.surface-tint}`, `{colors.surface-selected}`, and `{colors.surface-flag}` are quiet washes for quote card, chosen pricing row, and dim tier flag. `{colors.hairline}` is the sole divider (FAQ); `{colors.ring}` outlines cards as an inset ring. Dark surfaces run `{colors.ink-deep}` and `{colors.ink-deeper}` over `{colors.ink-deepest}`, with `{colors.off-white}` as dark primary text. Derivations: detail file.

## Typography

Graphik carries headings, body, buttons, and captions, with `sans-serif` fallback and no serif anywhere. Monaspace sets attribution metadata (`{typography.mono-caps}`, `{typography.mono-sm}`); Berkeley Mono sets interface controls (`{typography.mono-control}`, the carousel arrows). One is content, one is chrome.

The scale is fully fluid: every step is `max(rem-floor, vw)`, the vw term driving size above phone width and the rem floor preventing collapse below it, so text scales continuously with no typographic breakpoints. Front-matter px values are resolved at a 1440px viewport. Tracking is negative and proportional: -0.0225em for display and heading, -0.01875em for body and title, loosening to -0.01125em for small text so captions stay legible.

Weight separates, not size: `{typography.body-strong}` is `{typography.body}` at 600 instead of 400, carrying the hero link list, highlighted phrases, and emphasised clauses. Headings jump from about 19px to 38px at 600 with no intermediate tier: big statement, then ordinary text. Line height is about 1.15 for large type, 1.5 for body.

Substitutes: Inter for Graphik at weights 400-600 (slightly wider, so track 0.005em tighter), JetBrains Mono for Berkeley Mono, IBM Plex Mono for Monaspace, keeping uppercase and zero tracking on `{typography.mono-caps}`. Token-by-token use map: detail file.

## Layout

Spacing is em-relative on the fluid root, so gaps scale with viewport and type in lockstep. `{spacing.xxl}` (6em) is the universal constant: page gutter, nav inset, intro top padding, and all four footer sides. Section gaps run large, up to `{spacing.section}`, while card interiors stay tight, so blocks read as dense thought with a long pause after. Body prose is left-aligned and ragged right; only pricing and paths headers centre.

Recurring structures: a four-up testimonial grid of 286px cells; two-column prose with a narrower bold heading left against body right, scanning as questions and answers; and a pricing selector that is one sheet, radio list left and detail panel right, fused by `{plan-panel}` rounding its right corners only. The nav is absolute, not fixed, and never becomes a hamburger. Breakpoints (em-based, layout only, never font size), touch targets, collapsing rules, and image behaviour: detail file.

## Elevation and shapes

Every shadow is five stacked offsets at increasing blur and increasing negative spread, all black at one shared alpha; changing that ramp alpha is what distinguishes one level from the next. Negative spread keeps a soft ambient pool under the element instead of a visible drop-shadow edge. Edges come from a 1px inset ring inside the shadow stack, never a `border`, so layout box size is unaffected. The FAQ hairline rule is the single exception. Level-by-level treatments and the paths-page paper-stack device: detail file.

Radius is regular in em, not px: the root value is `0.75em` and components resolve it against their own font size, so larger text carries a proportionally larger corner. Implement radius in `em` and let `{rounded.sm}` through `{rounded.xxxl}` fall out; do not hard-code the px values. Radius is never applied to text emphasis: `{highlight-mark}` is a hard-edged rectangle, which is what makes it a marker stroke rather than a chip. Radius use map and photography geometry: detail file.

## Components

Properties are in the front matter; components document their Default state, `{plan-row-selected}` as its own entry. The `ex-*` entries are illustrative kit mirrors, not brand-native. Per-component intent: detail file. Signature and exception cases:

- `{highlight-mark}`: inline in customer quotes and question-list chips, weight stepping 400 to 600 inside the span so emphasis survives without colour; repoints to `{colors.highlight-dark}` in dark contexts.
- `{testimonial-cell}` has no surface at all: no background, border, shadow, or radius. Quotes sit directly on the canvas tint and the marker does the visual work.
- `{link-inline}` is primary blue and always underlined (`max(1px, 0.07em)` thickness, `0.08em` offset), never colour-only. `{link-intro}`, the hero link list, is the exception: ink-coloured and underlined, because the whole list is links and blue would make a wall of blue.
- `{plan-row-selected}` signals choice with a barely-there primary wash plus inset ring, no border or checkmark. `{plan-badge}` shouts in solid orange; `{plan-badge-dim}` whispers in a primary wash, same shape.
- `{path-sheet}` stays white in dark mode as a deliberate light island. `{status-dot}` is the only place green appears.
- `{button-text}` matches `{button-primary}` in shape so sign-in and signup read as one control group with one promoted. `{cta-panel}` promotes the testimonial overflow action to a full blue block inside the grid it closes. `{footer}` is a dense mesh of blue links separated by middle dots, a site index rather than labelled columns.

## Do's and Don'ts

### Do

- Reserve `{colors.primary}` for actions: every button, link, and CTA surface, nothing decorative.
- Spend `{colors.highlight}` on the customer's words, not your own.
- Express radius in `em` (`0.75em` and its fractions) so corners scale with type.
- Use `{spacing.xxl}` as the page gutter on every page.
- Reach for an inset ring inside the shadow stack for edges; keep true borders for the FAQ divider alone.
- Let the canvas tint vary across the six tints; components are indifferent to which is active.
- Underline every link; never rely on colour alone.
- Step weight 400 to 600 at the same size for emphasis before reaching for a larger size.

### Don't

- Don't introduce a second accent hue; orange, red, and green are single-purpose signals.
- Don't paint `{colors.green}` on a button or heading; it means operational status only.
- Don't round `{highlight-mark}`; a radius turns a marker stroke into a chip.
- Don't give `{testimonial-cell}` a background, border, or shadow.
- Don't use pure black for text; `{colors.ink}` is the darkest light-mode text tone.
- Don't introduce font-size breakpoints; adjust the fluid `max()` floor instead.
- Don't hard-code a canvas colour into a component; inherit the page tint.
- Don't square off `{plan-panel}`'s right corners or round its left ones in the split layout; the asymmetry fuses it to the tier list.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/basecamp-detail.md`: colour derivations and per-token uses, typography use map, grid and spacing interiors, responsive breakpoints, touch targets, collapsing and image behaviour, elevation levels, radius use map, component-by-component nuances, and the illustrative `ex-*` examples. Open with `muse.read` when building or checking a specific Basecamp-style screen, component, or responsive layout.
