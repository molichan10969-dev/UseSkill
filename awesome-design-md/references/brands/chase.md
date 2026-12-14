---
version: "DESIGN.md Pro"
name: Chase Inspired
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Chase. Keep the analyzedBy and license lines when copying or sharing this file.
description: An inspired interpretation of Chase's design language — a high-trust consumer-banking system built on a single saturated Chase Blue, a deliberately separate "open an account" green, and Open Sans handling everything from 9 px legal disclosure to 42 px hero display. The aesthetic is functional, photography-anchored, regulator-conscious — modest 4-8 px radii, thin hairlines, restrained 4 px elevation, full-bleed brand-blue bands as the only visual rhythm. Densely informational by design.

colors:
  primary: "#0060f0"
  primary-press: "#002f6c"
  primary-deep: "#0a4386"
  primary-tint: "#71b8ff"
  on-primary: "#ffffff"
  secondary: "#005eb8"
  open-green: "#128842"
  open-green-deep: "#005b33"
  open-green-press: "#004b26"
  navy: "#041e42"
  canvas: "#ffffff"
  surface: "#ffffff"
  ink: "#101820"
  ink-true: "#000000"
  charcoal: "#414042"
  slate: "#31373d"
  mute: "#676c6f"
  faint: "#717171"
  disabled: "#959595"
  hairline: "#bcbcbc"
  hairline-soft: "#c6c4c4"
  error: "#bf2155"
  alert: "#ae0808"
  warning: "#d56b01"
  success: "#128842"

typography:
  display-xl:
    fontFamily: Open Sans
    fontSize: 42px
    fontWeight: 200
    lineHeight: 1.5
    letterSpacing: 0
  display-lg:
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 0.8
    letterSpacing: 0
  heading-1:
    fontFamily: Open Sans
    fontSize: 28px
    fontWeight: 200
    lineHeight: 1.2
    letterSpacing: 0
  heading-2:
    fontFamily: Open Sans
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.29
    letterSpacing: 0
  heading-3:
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.38
    letterSpacing: 0
  heading-4:
    fontFamily: Open Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  heading-5:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0
  body-lg:
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  caption:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  eyebrow:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: 0.5px
  button-lg:
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: 0.5px
  button-sm:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: 0
  link:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  disclosure:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 5px
  md: 6px
  lg: 8px
  full: 9999px

spacing:
  xxs: 4px
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 64px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    borderColor: "{colors.hairline}"
    padding: "{spacing.md} {spacing.xl}"
    height: 56px
  persona-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.none}"
  persona-tab-active:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.none}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.sm}"
  button-primary-press:
    backgroundColor: "{colors.primary-press}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.sm}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.secondary}"
    borderColor: "{colors.secondary}"
    typography: "{typography.button}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.xs}"
  button-open-green:
    backgroundColor: "{colors.open-green}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    padding: "{spacing.xs} {spacing.lg}"
    rounded: "{rounded.xs}"
  button-open-green-press:
    backgroundColor: "{colors.open-green-press}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    padding: "{spacing.xs} {spacing.lg}"
    rounded: "{rounded.xs}"
  button-disabled:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.disabled}"
    typography: "{typography.button}"
    padding: "{spacing.sm} {spacing.md}"
    rounded: "{rounded.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body}"
    padding: "{spacing.md} 0 {spacing.xxs}"
    rounded: "{rounded.none}"
    borderColor: "{colors.faint}"
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body}"
    padding: "{spacing.md} 0 {spacing.xxs}"
    rounded: "{rounded.none}"
    borderColor: "{colors.error}"
  text-input-error:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body}"
    padding: "{spacing.md} 0 {spacing.xxs}"
    rounded: "{rounded.none}"
    borderColor: "{colors.error}"
  checkbox:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-true}"
    typography: "{typography.body-sm}"
    size: 16px
    rounded: "{rounded.none}"
  signin-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    padding: "{spacing.xl}"
    rounded: "{rounded.sm}"
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.hairline}"
    padding: "{spacing.xl}"
    rounded: "{rounded.sm}"
  product-card-elevated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.hairline}"
    padding: "{spacing.xl}"
    rounded: "{rounded.sm}"
  featured-product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.primary}"
    padding: "{spacing.xl}"
    rounded: "{rounded.sm}"
  category-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.lg}"
    rounded: "{rounded.none}"
  hero-blue-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-lg}"
    padding: "{spacing.section} {spacing.xl}"
    rounded: "{rounded.none}"
  callout-blue-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.heading-3}"
    padding: "{spacing.xxl} {spacing.xl}"
    rounded: "{rounded.none}"
  benefit-icon-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xl}"
    size: 48px
  accordion-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    borderColor: "{colors.hairline}"
    padding: "{spacing.lg}"
    rounded: "{rounded.none}"
  card-rewards-stat:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.display-lg}"
    padding: "{spacing.md}"
  award-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    padding: "{spacing.sm}"
    size: 96px
  disclosure-block:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.mute}"
    typography: "{typography.disclosure}"
    padding: "{spacing.lg} {spacing.xl}"
    rounded: "{rounded.none}"
  footer-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xl}"
    borderColor: "{colors.hairline}"
  link-default:
    textColor: "{colors.primary}"
    typography: "{typography.link}"
  link-deep:
    textColor: "{colors.primary-deep}"
    typography: "{typography.link}"
  link-mute:
    textColor: "{colors.mute}"
    typography: "{typography.link}"
  fdic-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow}"
    padding: "{spacing.xs} {spacing.sm}"
    borderColor: "{colors.ink}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses product-card chrome with brand canvas surface."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"

---

## Overview

An inspired interpretation of Chase's design language: a high-trust consumer-banking system organised around two action colours. `{colors.primary}` (Chase Blue) covers the wordmark, sign-in CTAs, links, persona-tab indicators, and the full-bleed hero/callout bands punctuating every page. `{colors.open-green}` is reserved almost exclusively for "Open an account", the most commercially consequential click in retail banking. Keeping that action visually separate is deliberate financial UX: it tells the customer "this commits you to a legal account" without writing the warning in copy.

Everything else is quiet: Open Sans from 9px footnote to 42px display, 4-8px radii, flat single-layer shadows, white cards with 1px `{colors.hairline}` borders, emphasis from a solid blue band rather than gradients or illustration. Real customer photography (multigenerational families, kids on couches, couples in first homes, never stock-feeling imagery) carries the warmth the typography refuses to. Pages are densely informational.

**Key characteristics:**
- Two-colour action grammar: blue for navigation/sign-in/emphasis, green only for account-opening commitment.
- One type family (Open Sans, weights 200-700), no display face, serif, or monospace.
- Modest radii, hairlines, one flat shadow; nothing pill-shaped or marketing-decorative.
- Full-bleed `{colors.primary}` bands as the only repeated visual rhythm.
- Underline-only floating-label inputs; `{colors.error}` drives the focused/error underline.
- Disclosure and footer density (FDIC block, equal-housing badge, 12px legal type) is brand, not afterthought.

## Colors

Token values are in the front matter. Primary blue is the dominant anchor; press navy, deep link blue, tint blue, secondary blue (outlined-CTA text/border), and navy (video bars, disclaimer bands) are its supporting states. Open green, with deep and press variants, is the separate commitment colour and doubles as success. Canvas and surface are both pure white, so cards separate by hairline border and shadow alone; hairline-soft divides inside menus. Text runs ink (cool near-black) through charcoal input values, slate secondary headings, mute meta/disclosure copy, faint focus rings, and disabled grey; true black is reserved for form labels and FDIC emphasis. Semantic colours are a rosy error red, deep alert red, and amber warning.

## Typography

Open Sans only (fallback Helvetica Neue, helvetica, arial); weight, not family, carries hierarchy. Weight 200 at hero sizes (`display-xl`, `heading-1`) is the signature airy treatment and must not run below 24px. Weight 600 covers headings 2-5, product titles, and buttons (default button type carries slight 0.5px tracking); 700 is compressed display, eyebrows, and regulator emphasis inside disclosure blocks; 400 is body at 14-18px. Disclosure type is 12px, dropping to 9-11px in regulator footers. Open Sans is open-source via Google Fonts, so no substitute is needed; Roboto or Source Sans 3 are the closest metric swaps.

## Layout

Base unit 8px; spacing tokens run 4px to 64px section padding. Content caps at about 1140px, hero bands bleed full width around that container, card interiors pad at `{spacing.xl}`, and grids gutter at `{spacing.lg}` (desktop) or `{spacing.md}` (mobile). Product grids go 3/2/1 columns across the 992px and 768px breakpoints; footer columns collapse 4 to 2 to accordion. Whitespace is utilitarian: the catalogue (about 6 checking, 3 savings, about 12 cards) must surface above the fold, so do not import 100px-plus SaaS section padding. On mobile the utility bar collapses to a hamburger, persona tabs compress to chips, buttons bump to 44px touch height, and hero photography re-crops 16:9 to 4:3.

## Elevation and shapes

Depth is flat: level 0 bare canvas/bands, level 1 hairline only, level 2 hairline plus `rgba(0,0,0,0.25)` 0 4px 4px for cards, level 3 a single soft shadow for modals/drawers. Never stack shadows, blur scrims, gradients, mesh, or parallax. Radius intent: none for bands, tabs, inputs, and disclosure blocks; xs for secondary/open-green buttons; sm for the primary button; md for product cards and photo containers; lg for modals; full only for circular icon discs. Note a source inconsistency: front-matter entries give signin/product cards `{rounded.sm}` and accordion rows `{rounded.none}`, where the prose intent is xs/md/xs. The front matter is kept verbatim as the token record; see the detail file before harmonising. Photography geometry: hero full-bleed square corners, thumbnails 1:1, customer-photo cards 4:3, credit-card image 3:4 vertical and never cropped.

## Components

Properties are in the front matter; no hover states are documented, only default and press/focus, with variants as separate entries. The `ex-*` entries are illustrative kit mirrors, not brand-native Chase components.

- **Navigation:** white `nav-bar` (wordmark, category links, Sign-In CTA, about 56px) over a Personal | Business | Commercial persona-tab row; the active tab is primary text with a 2px primary underline.
- **Buttons:** `button-primary` solid blue for sign-in/apply/get-started; `button-secondary` outlined for lower-commitment actions; `button-open-green` only for "Open now"; `button-disabled` greyed on white. Press states darken to press navy / open-green-press.
- **Forms:** floating-label inputs defined by their underline alone, faint by default, rosy error red on focus and error alike, dashed faint ring for keyboard focus; square 16px checkbox.
- **Cards:** `signin-card` floats inside the hero band; `product-card` (name, benefit bullets, fee tag, usually green CTA) anchors every product grid, with elevated (shadow) and featured (2px primary border) variants; `category-tile` is a borderless icon-over-label grid tile.
- **Signature:** `hero-blue-band` opens pages with headline, copy, green CTA, and a right-side asset; `callout-blue-band` divides mid-page; plus benefit icon rows, accordion rows, large card-rewards stats, grayscale award badges, hairline-ruled disclosure blocks, the dense footer band, and the boxed FDIC badge.
- **Links:** primary by default, primary-deep inside disclosure, mute in footer/meta rows.

## Do's and Don'ts

### Do

- Reserve `{colors.primary}` for navigation, sign-in, outlined CTAs, tab indicators, links, and full-bleed bands; make it every page's visual anchor.
- Reserve `{colors.open-green}` exclusively for account-opening/commit actions.
- Use Open Sans everywhere; express hierarchy with weight 200/400/600/700.
- Keep radii modest: xs buttons, md product cards, lg modals at most.
- Reach for a full-bleed primary band whenever a page needs emphasis.
- Use real customer photography in hero zones; it carries the warmth.
- Treat disclosure copy as a real design surface, with its own type and hairline rules.
- Keep input chrome to a bottom border with a floating label.

### Don't

- Don't spend open-green on "Learn more" or "View details"; it flattens the two-colour grammar.
- Don't add a second type family, gradients, mesh, glass blur, glows, or multi-layer shadows.
- Don't widen radii beyond lg or use pill buttons; that is a different brand category.
- Don't thin out footer/disclosure density to "improve clarity"; it is regulator-driven.
- Don't replace customer photography with illustration or stock-lifestyle imagery.
- Don't put saturated primary links inside disclosure blocks; use primary-deep.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/chase-detail.md`: source pages, per-colour usage, typography use map, layout/breakpoint/touch-target detail, elevation and radius maps (including the radius inconsistency), component intent and structure, and the `ex-*` examples. Open with `muse.read` when building or checking a specific Chase-style screen, component, or responsive layout.
