---
version: alpha
name: Vercel-Inspired-design-analysis
description: An inspired interpretation of Vercel's design language — a developer-platform brand whose surface is a stark black-and-ink duet on near-white canvas, broken at hero scale by a multi-color mesh gradient (cyan / blue / magenta / amber) that acts as the entire decorative system, paired with a custom geometric sans for headlines and a monospaced caption face for technical labels.

colors:
  primary: "#171717"
  on-primary: "#ffffff"
  ink: "#171717"
  body: "#4d4d4d"
  mute: "#888888"
  hairline: "#ebebeb"
  hairline-strong: "#a1a1a1"
  canvas: "#ffffff"
  canvas-soft: "#fafafa"
  canvas-soft-2: "#f5f5f5"
  link: "#0070f3"
  link-deep: "#0761d1"
  link-bg-soft: "#d3e5ff"
  success: "#0070f3"
  error: "#ee0000"
  error-soft: "#f7d4d6"
  error-deep: "#c50000"
  warning: "#f5a623"
  warning-soft: "#ffefcf"
  warning-deep: "#ab570a"
  violet: "#7928ca"
  violet-soft: "#d8ccf1"
  violet-deep: "#4c2889"
  cyan: "#50e3c2"
  cyan-soft: "#aaffec"
  cyan-deep: "#29bc9b"
  highlight-pink: "#ff0080"
  highlight-magenta: "#eb367f"
  gradient-develop-start: "#007cf0"
  gradient-develop-end: "#00dfd8"
  gradient-preview-start: "#7928ca"
  gradient-preview-end: "#ff0080"
  gradient-ship-start: "#ff4d4d"
  gradient-ship-end: "#f9cb28"
  selection-bg: "#171717"
  selection-fg: "#f2f2f2"

typography:
  display-xl:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 48px
    fontWeight: 600
    lineHeight: 48px
    letterSpacing: -2.4px
  display-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -1.28px
  display-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.96px
  display-sm:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.6px
  body-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
  body-sm:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: -0.28px
  body-sm-strong:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: -0.28px
  caption:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  caption-mono:
    fontFamily: Geist Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  code:
    fontFamily: Geist Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
  button-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  button-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  pill-sm: 64px
  pill: 100px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 40px
  3xl: 48px
  4xl: 64px
  5xl: 96px
  6xl: 128px
  section: 192px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    height: 64px
    padding: "{spacing.sm} {spacing.lg}"
  nav-link:
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.sm}"
  nav-cta-signup:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  nav-cta-login:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  nav-cta-ask-ai:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.sm}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.sm}"
  button-primary-sm:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.xs}"
  button-secondary-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.xs}"
  tab-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill-sm}"
    padding: "0px {spacing.md}"
  icon-button-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
  card-marketing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  card-marketing-large:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  card-soft:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  template-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  code-editor-mockup:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  form-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 40px
  form-input-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 32px
  form-input-lg:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 48px
  badge-secondary:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: "0px {spacing.xs}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  pricing-card-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.lg} {spacing.xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.4xl} {spacing.lg}"
  feature-mesh-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  showcase-band-light:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  showcase-band-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.4xl} {spacing.lg}"
  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  banner-marketing:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.sm}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default tier card. Mirrors pricing-card chrome on canvas-soft surface with a hairline border."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to ink primary with white text and white CTA."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — repurposed for the brand's GPU / inference / Pro feature tiers."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — line items per add-on (NOT a literal e-commerce cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row. Active state uses brand primary as a left-edge indicator bar."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  ex-data-table-cell:
    description: "Mirrors the brand's table chrome. Header uses caption-mono uppercase mono; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption-mono}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.xs} {spacing.sm}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Mirrors card-marketing-large chrome with form-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as card-marketing-large with Level 5 modal shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame. Generous padding on canvas-soft."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — flat-cornered card-marketing chrome with Level 4 shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"

---

## Overview

Vercel's surface is a developer platform's marketing page for engineers: near-white `{colors.canvas-soft}` page, ink-near-black `{colors.ink}` text, and one decorative system, a multi-colour mesh gradient (cyan, blue, magenta, amber) at hero scale. Geist, a custom geometric sans, carries display, body, and buttons; Geist Mono carries technical labels and code.

Surfaces form a four-step ladder: `{colors.canvas}` white cards, `{colors.canvas-soft}` `#fafafa` page body, `{colors.canvas-soft-2}` `#f5f5f5` insets, and `{colors.primary}` `#171717` as the polarity-flipped dark band. That flip, not shadow, is the chief depth cue between sections.

Key characteristics:

- One black primary CTA carries every conversion target, paired with a white secondary: 100px pills in marketing, tight 6px squares in nav and in-app, coexisting by context.
- The mesh gradient is the brand, at hero and feature-band scale only, never miniaturised.
- Every eyebrow and technical label is mono; everything narrative is the sans.
- A full 100-1000 colour scale exists in the system tokens, but marketing uses only the 100, 1000, and 700-level tones.
- Pricing lays out 3-up with the featured Pro tier polarity-flipped to `{colors.primary}` against white siblings.

## Colors

`{colors.primary}` and `{colors.ink}` are the same `#171717`: primary CTA fill, dark band, and all heading and body text on light surfaces. `{colors.body}` `#4d4d4d` is secondary text, `{colors.mute}` `#888888` placeholders and fine print, `{colors.on-primary}` white on ink. `{colors.hairline}` `#ebebeb` draws 1px dividers, card borders, and input borders; `{colors.hairline-strong}` `#a1a1a1` is the stronger divider.

Accent colour lives almost entirely in the gradient's three pairs, Develop (`#007cf0` to `#00dfd8`), Preview (`#7928ca` to `#ff0080`), and Ship (`#ff4d4d` to `#f9cb28`), collapsing into one mesh at hero scale. Treat it as one object: never crop to one colour, reorder stops, or shrink it. Standalone accents (`{colors.cyan}`, `{colors.violet}`, `{colors.highlight-pink}`, with soft and deep variants) serve gradient stops and in-product highlights.

Semantic colour is legacy Geist: `{colors.success}` is the same blue as `{colors.link}` `#0070f3`, so success reads blue, not green. `{colors.link-deep}` is the pressed link tone and `{colors.link-bg-soft}` fills informational pills. Error and warning each have base, soft background, and deep pressed tones in the front matter. Per-token uses: detail file.

## Typography

Geist runs 400 (body), 500 (buttons, strong inline), and 600 (display), never 700; the calm ceiling is part of the voice. Headlines are sentence-case, often period-terminated ("Build and deploy on the AI Cloud."), tracked aggressively negative (-2.4px at 48px, -0.6px at 20px). Tracking is never positive, and uppercase appears only in mono labels.

Geist Mono (400 only, 12-13px) is reserved for the technical layer: eyebrows, code, terminal mockups, filename captions. Body paragraphs never set in mono. Space Grotesk is loaded as a third face for occasional editorial moments but is not primary anywhere captured.

Substitutes: Inter 400/500/600 with `font-feature-settings: "ss01", "ss02"` for Geist (Satoshi second); JetBrains Mono 400 for Geist Mono (IBM Plex Mono second). Token-by-token use map: detail file.

## Layout

Spacing is a 4px base (`--geist-space`). Bands pad `{spacing.4xl}` to `{spacing.5xl}` vertically, heroes to `{spacing.section}` (192px). Card interiors are `{spacing.lg}` to `{spacing.xl}`, template cards `{spacing.md}`. Row gaps are `{spacing.sm}` to `{spacing.md}`; `--geist-gap` is 24px.

Content caps at about 1400px (`--ds-page-width`; legacy 1200px still appears), centred with 24px desktop and 16px mobile gutters. Grids: features and pricing 3-up (pricing middle flipped), tabs and templates 5-up, logo strip about 5 wide, collapsing on mobile. Whitespace separates: generous band gaps, tight stacks inside cards, never the reverse. Breakpoints, touch targets, collapsing, image behaviour: detail file.

## Elevation and shapes

Elevation is stacked shadow: small offsets at 4-12% black plus a `0 0 0 1px #00000014` inset ring, so cards sit on the page rather than float. Six levels (0-5) run from flat bands to the modal treatment; exact values: detail file.

Radius splits by context. `{rounded.sm}` 6px (`--geist-radius`) is the in-app radius: nav buttons, inputs, dropdowns. `{rounded.md}` 8px (`--geist-marketing-radius`) shapes feature and template cards, `{rounded.lg}` 12px pricing and larger cards, `{rounded.xl}` 16px cards with a hero image cap. `{rounded.pill-sm}` 64px shapes tab pills, `{rounded.pill}` 100px marketing CTAs, and `{rounded.full}` circular icon buttons, nav-link ghost pills, badges, and banners. Full-bleed bands are square. Radius use map and image geometry: detail file.

## Components

Properties are in the front matter; per-component nuances and the illustrative `ex-*` kit mirrors are in the detail file. Signature cases:

- `{button-primary}` / `{button-secondary}`: the black and white 100px pill pair, about 48px tall in marketing bands; the `-sm` pair serves nav and pricing CTAs. Nav CTAs (`{nav-cta-signup}`, `{nav-cta-login}`, `{nav-cta-ask-ai}`) are 28px tall at 6px radius inside the sticky 64px `{nav-bar}`.
- `{card-marketing}` and `{card-marketing-large}` are white cards (8px, 12px radius); `{card-soft}` tints to canvas-soft; `{template-card}` hosts a 16:9 thumbnail. `{code-editor-mockup}` is the dark ink rectangle with 13px mono text.
- `{pricing-card}` stacks tier name, oversized price, feature rows, and bottom CTA; `{pricing-card-featured}` flips to ink with a white CTA.
- Inputs come in 32px, 40px, and 48px heights, all hairline-bordered at 6px radius.
- `{hero-band}` orders mono badge, headline, lead, and pill CTA pair over the mesh. `{feature-mesh-band}`, `{showcase-band-light}`, and `{showcase-band-dark}` cycle canvas, canvas-soft, and ink. `{logo-strip}` is monochrome logos at one height; `{badge-secondary}` and `{banner-marketing}` are soft pills; `{link-inline}` is blue and underlined; `{footer}` labels columns in uppercase mono.

## Do's and Don'ts

### Do

- Reserve `{colors.primary}` `#171717` for primary CTAs and the dark band. Black ink is the conversion target.
- Use 100px pills for marketing CTAs and 6px radius for nav and in-app buttons, each in its own context.
- Set headlines at weight 600, sentence-case, often period-terminated, with aggressive negative tracking.
- Use the mesh gradient as atmospheric decoration at hero scale only.
- Layer stacked shadows with an inset hairline ring instead of one heavy drop.
- Cycle surfaces canvas-soft to canvas to ink; the dark band is the depth cue.
- Set code and technical eyebrows in mono. Mono is the voice of the platform.

### Don't

- Don't introduce a new accent colour; ink, gray, and the three gradient pairs are the whole palette.
- Don't render headlines in all-caps, or promote the sans to weight 700.
- Don't drop a single heavy shadow on cards.
- Don't render the gradient at icon scale or reduce it to one colour.
- Don't mix the 100px marketing pill and the 6px nav radius within the same component scale.
- Don't set body paragraphs in mono.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/vercel-detail.md`: per-token colour uses and gradient pairs, typography use map, spacing interiors, grid patterns, responsive breakpoints, touch targets, collapsing and image behaviour, exact elevation levels, radius use map, component nuances, and the illustrative `ex-*` examples. Open with `muse.read` when building or checking a specific Vercel-style screen, component, or responsive layout.
