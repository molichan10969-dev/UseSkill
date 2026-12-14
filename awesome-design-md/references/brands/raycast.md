---
version: alpha
name: Raycast-design-analysis
description: |
  Dark-canvas developer-tools system that treats the marketing page like an extended product screenshot: near-black canvas (#07080a), command-palette mockups as hero, Inter with ss03 enabled, a single white CTA, hairline borders, and saturated accents reserved for extension illustrations. One continuous dark mode, 96px section rhythm, red diagonal-stripe hero band.

colors:
  primary: "#ffffff"
  primary-pressed: "#e8e8e8"
  on-primary: "#000000"
  ink: "#f4f4f6"
  body: "#cdcdcd"
  charcoal: "#d3d3d4"
  mute: "#9c9c9d"
  ash: "#6a6b6c"
  stone: "#434345"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.72)"
  canvas: "#07080a"
  surface: "#0d0d0d"
  surface-elevated: "#101111"
  surface-card: "#121212"
  button-fg: "#18191a"
  hairline: "#242728"
  hairline-soft: "rgba(255,255,255,0.08)"
  hairline-strong: "rgba(255,255,255,0.16)"
  accent-blue: "#57c1ff"
  accent-blue-soft: "rgba(87,193,255,0.15)"
  accent-red: "#ff6161"
  accent-red-soft: "rgba(255,97,97,0.15)"
  accent-green: "#59d499"
  accent-green-soft: "rgba(89,212,153,0.15)"
  accent-yellow: "#ffc533"
  accent-yellow-soft: "rgba(255,197,51,0.15)"
  hero-stripe-start: "#ff5757"
  hero-stripe-end: "#a1131a"
  key-bg-start: "#121212"
  key-bg-end: "#0d0d0d"

typography:
  display-xl:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  display-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-xl:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-lg:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-strong:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-sm-strong:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  caption-md:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.1px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  caption-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.4px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  link-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.3px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  button-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 16px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-tertiary:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-disabled:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.ash}"
    rounded: "{rounded.md}"
  install-button:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 6px 14px
  text-input:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  text-input-focused:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.md}"
  store-search-bar:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 44px
  command-palette-row:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
  command-palette-row-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  pill-tab-active:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
  badge-pro:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark-mute}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.xs}"
    padding: 2px 6px
  badge-info-soft:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.accent-blue}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.xs}"
    padding: 2px 8px
  keycap:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.xs}"
    padding: 1px 6px
    height: 20px
  command-palette-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  feature-card-dark:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card-elevated:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  store-extension-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px
  pricing-tier-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-tier-card-featured:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  hero-stripe-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 96px 48px
  app-icon-tile:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.md}"
    size: 48px
  app-icon-tile-large:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.md}"
    size: 64px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.none}"
    height: 56px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 48px
  link-inline:
    textColor: "{colors.on-dark}"
    typography: "{typography.link-md}"
---

## Overview

Raycast's marketing site reads like an extended product screenshot: the chrome is the in-product command palette at marketing scale. Pure near-black canvas (`{colors.canvas}` `#07080a`), hairline 1px borders (`{colors.hairline}` `#242728`), command-palette-style cards, Inter with the **ss03 stylistic set enabled site-wide** (the alternate `g` is the signature typographic detail), a single white CTA for every primary action, and saturated accents reserved for category illustrations. Full-bleed screenshots show the actual command palette, store, and AI chat surfaces; type settings are inherited from the app: "the marketing page is the product."

One dark mode only, with a four-step ladder (`{colors.canvas}` → `{colors.surface}` → `{colors.surface-elevated}` → `{colors.surface-card}`) for cards, in-card panels, and keycaps; elevation is that ladder plus hairlines, never shadows. Sections sit 96px apart with no dividers and no tonal break, hero to footer. The signature moment is a **red diagonal-stripe gradient band** across the top of the home hero, a launch-banner motif and the only saturated red on chrome (faint footer echo aside; see detail file). Elsewhere colour lives only inside illustrations: Hacker News yellow, Slack red, productivity green, info blue.

Key points:

- White (`{colors.primary}`) is the universal primary action; everything else is monochrome dark. Prose calls it a pill, but the token is `{rounded.md}` (8px, 36px high); full radius belongs to pill tabs and avatars.
- Radius clusters 4-16px, most chrome 6-10px: `{rounded.xs}` keycaps/badges, `{rounded.sm}` palette rows, `{rounded.md}` buttons/inputs/icon tiles, `{rounded.lg}` feature and pricing cards, `{rounded.xl}` large hero mockup container.
- Accents (`{colors.accent-yellow}`, `{colors.accent-red}`, `{colors.accent-green}`, `{colors.accent-blue}`, each with a soft tint) appear only inside extension tile imagery, never on chrome buttons or text.

## Colours

Token values are in the front matter; per-token uses are in the detail file.

- Brand: `{colors.primary}` white for every primary CTA, `{colors.primary-pressed}` pressed, `{colors.on-primary}` black text on white (the only black text).
- Surfaces: `{colors.canvas}` page, `{colors.surface}` cards, `{colors.surface-elevated}` tertiary buttons/inputs/search/active pill tab, `{colors.surface-card}` icon tiles/keycaps/active palette row, `{colors.button-fg}` rare deep-card inner colour. `{colors.hairline}` borders every card; `{colors.hairline-soft}` for translucent over-image overlays, `{colors.hairline-strong}` where the regular hairline is too soft.
- Text: `{colors.ink}` headlines, `{colors.body}` paragraphs, `{colors.charcoal}` brighter body, `{colors.mute}` metadata/footer, `{colors.ash}` disabled, `{colors.stone}` faintest, `{colors.on-dark}` interactive, `{colors.on-dark-mute}` translucent secondary.
- Semantic: blue info/"New", red destructive and Slack/Apple category, green success and productivity category, yellow warning and Hacker News, each with its `-soft` tint for badges. The hero stripe gradient `{colors.hero-stripe-start}` → `{colors.hero-stripe-end}` is the only chromatic gradient on chrome; the keycap gradient `{colors.key-bg-start}` → `{colors.key-bg-end}` gives shortcut glyphs a slight physical-key feel.

## Typography

Inter (fallback `Inter Fallback`, then `system-ui`) carries every role; there is no monospace outside inline code chips in docs. Enable `font-feature-settings: "calt", "kern", "liga", "ss03"` on the body: ss03 swaps in the single-story open `g`, and without it the type reads as plain Inter, not Raycast. At display sizes, additionally enable `ss02` and `ss08` and disable `liga` (the geometric "Raycast Pro" wordmark construction), which the front-matter display tokens do not show. Body defaults to `{typography.body-md}` (16px/400/1.6), `{typography.body-strong}` for emphasis/nav, `{typography.display-xl}` (64px/600) strictly hero, `{typography.display-lg}` (56px/500) section headlines. Line height 1.6 body, 1.1-1.4 display/heading; tracking consistently +0.1-0.4px, keeping the dark chrome airy. Load Inter directly from Google Fonts; JetBrains Mono or Geist Mono only for code chips.

## Layout, elevation, and shape

Content maxes at about 1240px, 24px gutters; hero mockups run about 1080px over full-bleed background, home feature rows copy left and mockup right 50-60%. Grid gutters 16px; in-card padding 24px feature/pricing, 16px store cards, never 32px+. Store extensions 2-up (icon left, copy and Install right), featured 3-up, pricing 3-up (Free / Pro / Pro+Advanced AI) over a 5-column comparison table, footer 6 columns. Elevation: flat, hairline, hairline-strong divider, ladder steps. No photography; imagery is product UI screenshots (16:9 or 4:3), 48-64px app-icon tiles, 32-40px avatars, keycaps, and the stripe band.

## Components

No hover states are documented; specs cover default and active/pressed. Properties are in the front matter, full anatomy in the detail file.

- Buttons: `{components.button-primary}` white for every primary action, pressed via `{components.button-primary-pressed}`; `{components.button-secondary}` transparent text button ("Sign in", "Learn more →"); `{components.button-tertiary}` soft elevated fill for in-card actions; `{components.button-disabled}` elevated with ash text; `{components.install-button}` transparent with a hairline-strong border at the right edge of store cards.
- Chips and badges: `{components.pill-tab}` activates by lifting to `{components.pill-tab-active}` (elevated fill, white text) in filter rows; `{components.badge-pro}` is the small tier label; `{components.badge-info-soft}` the rare translucent "New"/"Beta" tag.
- Inputs: `{components.text-input}` elevated fill with hairline border, focused state brightening the border to hairline-strong with no coloured ring; `{components.store-search-bar}` is the taller 44px store search field.
- Cards: `{components.command-palette-card}` is the hero mockup (traffic-light header, search row, stacked `{components.command-palette-row}` / `-active` items, keycap hints) and the load-bearing brand visual. `{components.feature-card-dark}` / `-elevated` carry feature grids; `{components.store-extension-card}` is the horizontal store card; `{components.pricing-tier-card-featured}` differs from `{components.pricing-tier-card}` only by elevated fill; `{components.hero-stripe-band}` carries hero headline and Download CTA.
- Decorative: `{components.app-icon-tile}` (48px) and `{components.app-icon-tile-large}` (64px) show real app icons; `{components.keycap}` renders shortcut glyphs like `⌘ K` inline.
- Navigation and footer: `{components.primary-nav}` 56px canvas bar, wordmark left, centred "Pro · AI · Store · Manual · Changelog · Blog · Pricing", Sign in and white Download right, hamburger drawer on mobile with CTA visible. `{components.footer-section}` 6-column grid under a hairline, closing wordmark, newsletter, Subscribe. `{components.link-inline}` full white, underline on focus only.

## Do's and Don'ts

### Do

- Render one continuous dark mode; there is no light variant.
- Use `{colors.primary}` white for every primary CTA, at most one per fold. White is the brand action.
- Build elevation from the surface ladder and hairlines, never drop shadows.
- Enable `"calt", "kern", "liga", "ss03"` on the body; the ss03 `g` is brand identity.
- Anchor a `{components.command-palette-card}` mockup as the hero visual. Real Raycast UI is the brand.
- Use `{components.keycap}` glyphs inline for keyboard shortcuts.
- Reserve the red stripe gradient for the top hero band (faint footer echo aside).
- Keep saturated accents inside extension and feature illustrations only.

### Don't

- Don't add drop shadows or a tinted accent CTA.
- Don't use accent colours on text, buttons, or chrome surfaces.
- Don't repeat the hero stripe gradient deeper in the page.
- Don't use Inter without ss03.
- Don't pad cards 32px+; the system runs tight at 16-24px.

## Responsive behaviour

Detail file has breakpoints and touch targets. In short: pricing 3-up to 2+1 at 1024px to stacked at 768px, where nav becomes a hamburger drawer (Download always visible) and store grid drops to 1-up; hero mockup stacks below copy at tablet, about 80% width on mobile; comparison table scrolls, then per-tier cards; footer 6 to 3 to 2 to 1 columns; section padding 96px to 64px to 48px; hero headline 64px to about 36px. Icon tiles stay 48-64px and wrap; stripe angle preserved.

## Iteration guide

1. Focus on one component at a time; pull its front-matter entry and verify every property resolves.
2. Reference tokens and component names directly (`{colors.primary}`, `{components.button-primary-pressed}`, `{rounded.md}`); do not paraphrase.
3. Run `npx @google/design.md lint DESIGN.md` after edits; `broken-ref`, `contrast-ratio`, and `orphaned-tokens` warnings flag issues.
4. Add variants as separate component entries (`-pressed`, `-disabled`, `-active`), not buried in prose.
5. Default body to `{typography.body-md}`, emphasis to `{typography.body-strong}`, and reserve `{typography.display-xl}` strictly for the hero band.
6. Keep `{colors.primary}` scarce: at most one solid white CTA per fold.
7. Before adding tokens for a new component, check whether the surface-ladder plus 8px-radius plus ss03-Inter vocabulary expresses it. The system almost never needs new tokens.

## Known gaps

- Mobile screenshots were not captured; responsive behaviour is synthesized from desktop evidence and the breakpoint stack.
- Hover states are not documented, by system policy; the in-product app has rich hover behaviour on palette rows that this document does not capture.
- In-product app chrome (the macOS launcher) is referenced in marketing screenshots but not documented as its own system; this is the marketing site.
- Dark mode is the only mode; no light variant exists in the captured surfaces.
- Form validation states beyond the focused-input border are not present in the captured surfaces.
- Authenticated chrome (account dashboard, billing, team management) is not in the captured pages.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/raycast-detail.md`: source pages, resolved contradictions (CTA "pill" vs 8px token, keycap radius, hero-stripe frequency vs footer echo, display font features, prose-only borders, link colour, touch-target and collapse conflicts), per-token colour uses, typography use map and substitutes, layout/elevation/radius/imagery detail, component-by-component anatomy, and responsive breakpoints, touch targets, and collapsing behaviour. Open with `muse.read` when building or checking a specific Raycast-style screen, component, or responsive layout.
