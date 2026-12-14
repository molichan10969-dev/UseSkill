---
version: alpha
name: Oracle Analysis
description: An analysis of Oracle's design language — an enterprise system built on a warm neutral ladder rather than a colour palette. Six numbered greys carry almost every surface, a single dark charcoal carries every action, and the famous red is held back for the wordmark alone. Two display registers coexist, being a very light sans on the corporate index and a Georgia serif across the product pages, and the only chromatic moments are a thin gold rule under a headline and the occasional full-width band of teal or forest green.

colors:
  primary: "#312d2a"
  primary-pressed: "#47423e"
  on-primary: "#ffffff"
  brand-mark: "#c74634"
  ink: "#161513"
  ink-deep: "#211e1c"
  canvas: "#ffffff"
  canvas-soft: "#fbf9f8"
  canvas-tint: "#f5f4f2"
  canvas-warm: "#f1efed"
  hairline: "#e4e1dd"
  divider: "#e9e7e4"
  field-border: "#d4cfca"
  link: "#006b8f"
  accent-gold: "#f0cc71"
  accent-gold-soft: "#f7e0a1"
  band-teal: "#d6e5e5"
  band-forest: "#33553c"
  focus: "#227e9e"
  error: "#d63b25"
  disabled-ink: "#aea8a2"

typography:
  display-serif-xl:
    fontFamily: Georgia
    fontSize: 56px
    fontWeight: 400
    lineHeight: 67.2px
    letterSpacing: 0
  display-serif-lg:
    fontFamily: Georgia
    fontSize: 40px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: 0
  display-serif-md:
    fontFamily: Georgia
    fontSize: 36px
    fontWeight: 400
    lineHeight: 43.2px
    letterSpacing: 0
  display-sans-lg:
    fontFamily: Oracle Sans
    fontSize: 40px
    fontWeight: 300
    lineHeight: 52px
    letterSpacing: 0
  display-sans-md:
    fontFamily: Oracle Sans
    fontSize: 32px
    fontWeight: 300
    lineHeight: 44px
    letterSpacing: 0
  heading-xl:
    fontFamily: Oracle Sans
    fontSize: 28px
    fontWeight: 800
    lineHeight: 33.6px
    letterSpacing: 0
  heading-lg:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 800
    lineHeight: 28.8px
    letterSpacing: 0
  heading-md:
    fontFamily: Oracle Sans
    fontSize: 20px
    fontWeight: 800
    lineHeight: 24px
    letterSpacing: 0
  heading-sm:
    fontFamily: Oracle Sans
    fontSize: 18px
    fontWeight: 800
    lineHeight: 21.6px
    letterSpacing: 0
  heading-card:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0
  lead:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 33.6px
    letterSpacing: 0
  body:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 22.4px
    letterSpacing: 0
  body-loose:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 350
    lineHeight: 24px
    letterSpacing: 0
  body-strong:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22.4px
    letterSpacing: 0
  label:
    fontFamily: Oracle Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 16.8px
    letterSpacing: 0
  label-strong:
    fontFamily: Oracle Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0
  caption:
    fontFamily: Oracle Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 15px
  full: 9999px

spacing:
  xs: 10px
  sm: 12px
  md: 16px
  lg: 18px
  xl: 20px
  xxl: 24px
  xxxl: 32px
  section: 48px
  gutter: 72px

components:
  masthead:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 85px
  logo-wordmark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.brand-mark}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.field-border}"
    rounded: "{rounded.sm}"
    padding: 12px 18px
  product-subnav:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 64px
  product-subnav-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 64px
  subnav-active-bar:
    backgroundColor: "{colors.accent-gold-soft}"
    rounded: "{rounded.none}"
    height: 5px
    width: 67px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-disabled:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.disabled-ink}"
    typography: "{typography.label}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-secondary:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    borderColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-tertiary:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-inverse:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-secondary-inverse:
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    borderColor: "{colors.on-primary}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  hero-band:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.display-serif-md}"
    rounded: "{rounded.none}"
    padding: 48px
  hero-eyebrow-rule:
    backgroundColor: "{colors.accent-gold}"
    rounded: "{rounded.none}"
    width: 40px
    height: 4px
  section-band-white:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-soft:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-tint:
    backgroundColor: "{colors.canvas-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-warm:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-teal:
    backgroundColor: "{colors.band-teal}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-forest:
    backgroundColor: "{colors.band-forest}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  content-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-loose}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  stat-panel:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body-loose}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  product-card-warm:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  nav-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label-strong}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  media-frame:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
  play-button-circular:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 40px
  channel-column:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-lg}"
    borderColor: "{colors.divider}"
    rounded: "{rounded.none}"
    padding: "{spacing.xxl}"
  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 105px
  footer-link:
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative) — kit-mirror demonstration surfaces ───
  ex-pricing-tier:
    description: "Default pricing tier card. Product-card chrome with a hairline border, since the system separates same-rung surfaces with a rule rather than a shadow."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to the action charcoal with white text, the same inversion the dark bands perform."
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-product-selector:
    description: "What's-included summary card, one rung up the neutral ladder. Rows borrow the navigation-tile chrome."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-cart-drawer:
    description: "Subscription summary. Line items are separated by the same warm rule the contact page uses between columns."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
    item-divider: "{colors.divider}"
  ex-app-shell-row:
    description: "Sidebar nav row at the product-card radius. Active state is marked by the action charcoal, the system's only emphasis fill."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Data-table header and body chrome. The header sits one rung up the ladder and rows are divided by a hairline."
    headerBackground: "{colors.canvas-tint}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in card. Product-card chrome with the masthead search field's input treatment inside."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-modal-card:
    description: "Modal dialog surface — product-card chrome with a hairline border and no shadow, because the system has none."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-empty-state-card:
    description: "Empty-state frame one rung up the ladder, padded to the section rhythm."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.section}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification — the product-card radius on a white surface, bounded by a hairline instead of an elevation."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.xl}"
    typography: "{typography.body}"

---


## Overview

Oracle barely uses colour. Structure is a six-rung warm neutral ladder, `{colors.canvas}` → `{colors.canvas-soft}` → `{colors.canvas-tint}` → `{colors.canvas-warm}` → `{colors.hairline}` → `{colors.ink-deep}`, stacked as full-bleed square bands: tonal shifts, not containers. Rung, not cards/rules/shadows (none exist), separates sections.

Red `{colors.brand-mark}` appears once per page, in the masthead wordmark, nowhere else. Every action is `{colors.primary}`, warm dark charcoal, in a small `{rounded.xs}` button; no coloured CTA, accent card, or gradient. Colour arrives only at full-band scale (`{colors.band-teal}`, `{colors.band-forest}`), then neutral resumes. The one ornament is a 40 × 4px `{colors.accent-gold}` rule under the hero headline.

Character comes from type, in two registers that never cross templates: Oracle Sans 300 on the corporate index, Georgia on product pages. Copy runs 350/400, headings jump to 800; weight, not size, carries hierarchy.

## Colors

Values in the front matter; per-token usage in the detail file.

- `{colors.brand-mark}`: wordmark only; elsewhere red is only in photography and hardware logos.
- `{colors.primary}`/`{colors.primary-pressed}`: every primary action and its pressed state, lighter than ink so a button reads as an object. `{colors.on-primary}` labels filled actions and inverted surfaces.
- `{colors.accent-gold}`: 40 × 4px hero rule. `{colors.accent-gold-soft}`: paler 5px selected-tab bar in the dark subnav.
- Surfaces: canvas (masthead, footer, cards, brightest bands), soft (common product section), tint (supporting sections, contact hero), warm (corporate index, product heroes), hairline (tile/disabled borders), `{colors.divider}` (2px contact-column rule), `{colors.field-border}` (darker than hairline so inputs read as interactive), ink-deep (dark subnav band). Rungs are close enough that a band change reads as a shift in light; add no tints between them.
- `{colors.ink}`: all heading/body text, warm near-black, never pure black. `{colors.link}`: deep teal-blue inline links, no underline, same size/weight as copy. Dark bands invert to on-primary, no intermediate tone.
- `{colors.focus}`: one ring, identical light and dark. `{colors.error}`: validation. `{colors.disabled-ink}` pairs with canvas-soft fill and hairline border.
- `{colors.band-teal}`: pale strip ~120–160px breaking neutral runs. `{colors.band-forest}`: deep green ~390px, white text, multi-column links. Neither ever on a control, card, or border.

## Typography

**Oracle Sans** (variable humanist) is the workhorse: base 350, copy 350/400, headings 800, corporate display 300. **Georgia**, in an explicit Georgia-led stack, carries product h1–h3 at 36–56px regular. **Consolas** is declared for monospace, never in page chrome. Token metrics in the front matter; use map in the detail file.

Letter-spacing is zero on every role. Line-height: headings/display 1.2, body 1.4 (`{typography.body}`) or 1.5 (`{typography.body-loose}`). Almost nothing sits between 400 and 800, so a 24px 800 heading over 16px 400 body breaks sharper than size alone suggests; 300 display runs opposite, lighter than the body under it.

Substitutes: **Inter** for Oracle Sans (variable axis with 350/800); **Source Sans 3** is warmer but drops 800 roles to 700. Georgia ships everywhere, **Gelasio** is its metric-compatible webfont; **JetBrains Mono** for Consolas. Keep the line-heights and zero tracking.

## Layout

Base unit 8px, finer at the small end, hard jumps at the large end; tokens in the front matter. `{spacing.section}` (48px) is the universal rhythm: every section padded `48px 0`, making small tonal steps legible. `{spacing.xxxl}` is grid gutter and corporate card interior, `{spacing.xxl}` product card interior. Buttons `10px 16px` everywhere; headings 18px bottom margin.

Outer container 1744px, 72px gutter; context container 1600px; minimum 272px; grid gap 32px. Masthead 85px, sticky subnav 64px, footer 105px, all full width. Bands are full-bleed and square; the container constrains content, never the band. Content packs tight inside, so outer rhythm reads as structure, not emptiness.

Breakpoints/touch/collapsing: detail file. Briefly, search collapses to an icon below tablet, subnav scrolls keeping its gold bar visible, grids step 4-3-2-1, stacked channel columns lose dividers, 48px padding compresses only at mobile. The 37px button misses the 44px WCAG AAA target; 14px vertical padding makes it 45px.

## Elevation, shapes, imagery

No shadows anywhere (cards, sticky subnav, masthead, modals) and no gradients in chrome. Depth is ladder position: white card on canvas-warm reads raised, ink-deep subnav as a plane; same-rung surfaces separate with a 1px hairline. Hero bands carry very low-contrast patterns (topographic contours, large swirls) as texture and some end on an angled diagonal; that diagonal and a cut-out hero photo's feathered edge belong to the image, not the surface.

Radius tells the template: `{rounded.none}` bands/chrome, `{rounded.xs}` buttons, `{rounded.sm}` fields, `{rounded.md}` product cards/media, `{rounded.lg}` corporate nav tiles, `{rounded.xl}` corporate content cards, `{rounded.full}` only the play control. Corporate 15px is deliberate, not 16px; never mix 15px and 8px card radii on one page. Photography: square full-band, `{rounded.md}` in product cards, `{rounded.xl}` filling half a corporate card; aspect ratios unfixed (video ~16:9), no circular crops except the play control.

## Components

Properties in the front matter, Default state each, variants separate; nuances and the illustrative `ex-*` kit mirrors (not brand-native) in the detail file.

Masthead (hamburger, wordmark, wide search, three icons) is identical everywhere; `text-input` insets its icon with 48px left padding. Dark subnav selection is the gold bar, light polarity an ink underline. Buttons share geometry; only fill/border change. Primary is often an anchor, secondary its outlined right-hand companion, tertiary an 8% ink wash; dark bands flip to `button-primary-inverse`. Bands differ only in fill; `hero-band` adds pattern/diagonal. `content-card` (corporate, nested `stat-panel`) versus 8px `product-card`/`product-card-warm` (warm on white). `nav-tile`: eight tiles under two light labels. `channel-column`: icon, 800 heading, paragraph, link between full-height rules. Footer: fine-print row over social icons, no rule/fill/columns; `footer-link` is ink, keeping it quiet.

## Do's and Don'ts

### Do

- Build structure from the ladder; one rung up or down says "new region".
- Keep `{colors.brand-mark}` on the wordmark only; scarcity gives it weight.
- Run every action through `{colors.primary}` at `{rounded.xs}`, `10px 16px`.
- Flip polarity on dark bands; hold 48px section padding on every band.
- Let the 400-to-800 weight jump carry hierarchy; letter-spacing zero everywhere.
- Deploy chromatic colour only as teal or forest section bands.

### Don't

- Don't add shadows, gradients, or pure black; don't round bands or chrome.
- Don't mix `{rounded.xl}` and `{rounded.md}` card radii on one page.
- Don't cross display registers between product and corporate templates.
- Don't underline `{components.link-inline}`; colour alone carries it.
- Don't add ladder tints, or a second colour/instance of the gold hero rule.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/oracle-detail.md`: per-token colour usage, typography use map, layout interiors, breakpoints, touch targets, collapsing, image behaviour, elevation levels, radius use map, component nuances, and illustrative `ex-*` examples. Open with `muse.read` when building or checking a specific Oracle-style screen, component, or responsive layout.
