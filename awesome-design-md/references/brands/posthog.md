---
version: alpha
name: PostHog-design-analysis
description: |
  Playful developer-tools system on a warm cream canvas (#eeefe9) with hand-drawn hedgehog mascots as marginalia, olive ink, IBM Plex Sans Variable, and a single yellow-orange CTA (#f7a501). Bordered white cards, pastel doc callouts, and dark code blocks inside doc cards; rejects somber dark-tech styling.

colors:
  primary: "#f7a501"
  primary-pressed: "#dd9001"
  primary-active: "#b17816"
  on-primary: "#23251d"
  ink: "#23251d"
  body: "#4d4f46"
  charcoal: "#33342d"
  mute: "#6c6e63"
  ash: "#9b9c92"
  stone: "#b6b7af"
  hairline: "#bfc1b7"
  hairline-soft: "#dcdfd2"
  on-dark: "#ffffff"
  canvas: "#eeefe9"
  surface-soft: "#e5e7e0"
  surface-card: "#ffffff"
  surface-doc: "#fcfcfa"
  surface-dark: "#23251d"
  link-blue: "#1d4ed8"
  link-teal: "#1078a3"
  accent-blue: "#2c84e0"
  accent-blue-soft: "#dceaf6"
  accent-red: "#cd4239"
  accent-red-soft: "#f7d6d3"
  accent-green: "#2c8c66"
  accent-green-soft: "#d9eddf"
  accent-purple: "#7c44a6"
  accent-purple-soft: "#e7d8ee"
  focus-ring: "rgba(59,130,246,0.5)"

typography:
  display-xl:
    fontFamily: IBM Plex Sans Variable
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  display-lg:
    fontFamily: IBM Plex Sans Variable
    fontSize: 24px
    fontWeight: 800
    lineHeight: 1.33
    letterSpacing: -0.6px
  heading-lg:
    fontFamily: IBM Plex Sans Variable
    fontSize: 21px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: -0.5px
  heading-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  heading-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
    textTransform: uppercase
  heading-sm-mixed:
    fontFamily: IBM Plex Sans Variable
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
    letterSpacing: 0
  body-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.71
    letterSpacing: 0
  body-sm-strong:
    fontFamily: IBM Plex Sans Variable
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.71
    letterSpacing: 0
  body-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0
  caption-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.71
    letterSpacing: 0
  caption-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  caption-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0
    textTransform: uppercase
  utility-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: 0
    textTransform: uppercase
  link-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  button-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0
  code-sm:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  code-xs:
    fontFamily: Source Code Pro
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  button-tertiary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  button-disabled:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ash}"
    rounded: "{rounded.md}"
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  text-input-focused:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  search-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  product-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  doc-card:
    backgroundColor: "{colors.surface-doc}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  feature-tile:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-sm-mixed}"
    rounded: "{rounded.md}"
    padding: 20px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 32px
  hedgehog-mascot-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  product-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  product-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  pill-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
  badge-uppercase:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.utility-xs}"
    rounded: "{rounded.none}"
  badge-promo:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.link-blue}"
    typography: "{typography.caption-xs}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  banner-tip-blue:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-green:
    backgroundColor: "{colors.accent-green-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-red:
    backgroundColor: "{colors.accent-red-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-purple:
    backgroundColor: "{colors.accent-purple-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  code-block:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  inline-code:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code-xs}"
    rounded: "{rounded.xs}"
    padding: 2px 6px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 56px
  sub-nav-strip:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    height: 40px
  doc-sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    width: 240px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  link-inline:
    textColor: "{colors.link-teal}"
    typography: "{typography.link-md}"
---

## Overview

PostHog's marketing system renders a serious open-source product analytics platform as a friendly engineering sketchbook. The page runs on a warm cream canvas (`{colors.canvas}` `#eeefe9`), not white, end to end with no surface alternation, decorative gradients, mesh backgrounds, or full-bleed dark hero chapters. Hand-drawn hedgehog mascots in lab coats, lounge chairs, at terminals, and in reading glasses are scattered across the layout like textbook marginalia; they are the entire decorative system, and the wordmark is always paired with the hedgehog. IBM Plex Sans Variable carries every text role, olive-gray (`{colors.body}`) for body and deep olive-charcoal (`{colors.ink}`) for headlines, with hierarchy built from weight (400/500/600/700/800) more than size. The single saturated yellow-orange (`{colors.primary}` `#f7a501`) is the only loud colour and carries every primary CTA; everything else is cream, olive, white card, and occasional pastel callouts. The system deliberately rejects the somber dark-tech look of its genre.

Two body modes share the chrome. Marketing pages (home, workflows, pricing) use white tiles and cards on cream. Docs add a sticky 240px sidebar (`{components.doc-sidebar}`) with outline-icon section nav and "Ask PostHog AI" search, beside an about 720px article. Code samples are dark `{colors.surface-dark}` blocks (body ink inverted) inside white doc cards, often with a hedgehog in the margin. Sections stack at `{spacing.section}` (80px); only pastel doc callouts interrupt the cream. Code samples and data-dense product analytics charts sit in white-on-cream cards with thin olive borders, and that contrast with the playful illustration is the signature voice. The primary button token rounds at 6px; only the sticky nav CTA and pill chips are fully rounded (see detail file).

## Colours

Token values are in the front matter; per-token uses are in the detail file.

- Brand: `{colors.primary}` every primary CTA, `-pressed`/`-active` its pressed states and rare gold rules, `{colors.on-primary}` olive text on yellow.
- Surfaces: `{colors.canvas}` cream page, `{colors.surface-soft}` secondary buttons/sub-nav/inline code, `{colors.surface-card}` white cards, `{colors.surface-doc}` warm doc cards, `{colors.surface-dark}` code. `{colors.hairline}` borders; `{colors.hairline-soft}` in-card dividers.
- Text: `{colors.ink}` headlines/nav, `{colors.body}` prose, `{colors.charcoal}` emphasised body, `{colors.mute}` metadata/footer, `{colors.ash}` disabled, `{colors.stone}` faintest captions, `{colors.on-dark}` white on code.
- Semantic: `{colors.link-blue}` prose links, `{colors.link-teal}` doc links (inline-link component is teal). Blue/red/green/purple accent pairs with soft tints carry doc tip/warning/success/note callouts. `{colors.focus-ring}` is the focus outline.

## Typography

IBM Plex Sans Variable at weights 400-800 covers display, headings, body, captions, and buttons; weight 800 with -0.6px tracking is reserved for larger display headlines on home and pricing, and body settles at `{typography.body-md}` (16px/400/1.5), with `{typography.body-strong}` for emphasis and `{typography.body-sm}` for doc articles and card descriptions. Section eyebrows render uppercase, giving the doc layout its textbook-chapter feel; uppercase is reserved for eyebrows and footer category headers. There is no italic or decorative display variant. Load Plex directly from Google Fonts; Inter is the fallback substitute, JetBrains Mono for Source Code Pro. The full token-to-use map is in the detail file.

## Layout, elevation, and shape

Content maxes at about 1280px, 24px gutters; marketing grids 4-up to 1-up, pricing 3-up with left plan rail, docs sidebar plus article plus optional 200px TOC. Card gutters 16px; padding 24px standard, 20px feature tiles, 32px pricing only. Marketing whitespace is generous, docs tight (12px paragraphs). Elevation is borders and colour, never shadow; the dark code surface is the only elevated moment. Radius is mostly 6px, 2-4px chips/inputs, 8px rare containers, full only pills. No photography: hedgehogs (80px in-card to 240px hero, native aspect), 20-24px sidebar icons, 14-16px callout emoji. Tables are in the detail file.

## Components

No hover states are documented; specs cover default and active/pressed. Properties are in the front matter, full anatomy in the detail file.

- Buttons: `{components.button-primary}` yellow for every primary action, pressed via `{components.button-primary-pressed}`; `{components.button-secondary}` soft cream for second-tier actions; `{components.button-tertiary}` ghost for "See all docs" links; `{components.button-disabled}` soft with ash text.
- Tabs and chips: `{components.product-tab}` activates by flipping to a white card on cream; `{components.pill-tab}` activates by inverting to ink with white text. `{components.badge-uppercase}` is a text-only category prefix; `{components.badge-promo}` is the soft-blue "New/Beta" pill.
- Inputs: `{components.text-input}` white with hairline border, focused state swapping in a 2px accent-blue border plus focus ring; `{components.search-input}` adds a mute magnifier, used for doc search and "Ask PostHog AI".
- Cards: `{components.product-card}` (hedgehog top-left, title, description, optional learn-more), `{components.doc-card}` (article body, code, banners, tables), `{components.feature-tile}` (small grid tile), `{components.pricing-tier-card}` (display-lg tier name, price, check list, CTA), and `{components.hedgehog-mascot-card}` (product card with the hedgehog anchored in the margin, the signature variant).
- Callouts and code: `{components.banner-tip-blue}`, `-green`, `-red`, and `-purple` are emoji-prefixed pastel panels inside doc articles only. `{components.code-block}` is the dark olive panel with muted syntax colours; `{components.inline-code}` is the soft-cream chip in prose.
- Navigation and footer: `{components.primary-nav}` is a 56px cream bar with wordmark and hedgehog left, menu centre, search, login, and the yellow CTA right; on mobile it becomes a hamburger drawer with the CTA still visible. `{components.sub-nav-strip}` sits under it on product pages. `{components.doc-sidebar}` is the sticky docs rail. `{components.footer-section}` is a 6-column cream link grid under a hairline rule, closing with wordmark, hedgehog, copyright, and social icons. `{components.link-inline}` is teal, underlined only on focus.

## Do's and Don'ts

### Do

- Use `{colors.canvas}` cream as the page body and let it run uninterrupted between 80px sections.
- Reserve `{colors.primary}` for the primary CTA only, one per fold.
- Render the wordmark with the hedgehog alongside it; the character is the identity.
- Use IBM Plex Sans Variable for every role: body 400, emphasis 600/700, display 800.
- Keep the four pastel callout banners inside doc article body for tips, warnings, and notes.
- Pair code samples with the dark `{components.code-block}`; inline code uses the soft chip.
- Anchor hedgehog mascots in feature tile margins on home and workflows pages.

### Don't

- Don't add drop shadows; cards sit flat on cream with thin olive borders.
- Don't add a second saturated CTA colour, a white canvas, or dark hero bands.
- Don't use callout pastels as marketing card backgrounds.
- Don't substitute a generic icon set for the hedgehog illustrations.
- Don't uppercase outside the eyebrow and caption tokens.
- Don't pad standard cards beyond 24px; 32px is pricing tiers only.

## Responsive behaviour

Breakpoints, touch targets, and collapsing detail are in the detail file. In short: feature tiles go 4-up to 3-up at 1024px, 2-up at 768px, 1-up at 480px; at 768px the primary nav becomes a hamburger drawer (yellow CTA always visible) and the doc sidebar collapses to a top accordion, fully collapsed on mobile. Pricing goes 3-up to 2+1 to stacked; the footer 6 to 3 to 2 columns; section padding steps 80px to 64px to 48px; the hero headline scales 36px to about 28px. Hedgehog SVGs keep native aspect and scale fluidly. Mobile behaviour is synthesized from desktop evidence, not captured screenshots.

## Iteration guide

1. Focus on one component at a time; pull its front-matter entry and verify every property resolves.
2. Reference tokens and component names directly (`{colors.primary}`, `{components.button-primary-pressed}`, `{rounded.md}`); do not paraphrase.
3. Run `npx @google/design.md lint DESIGN.md` after edits; `broken-ref`, `contrast-ratio`, and `orphaned-tokens` warnings flag issues.
4. Add variants as separate component entries (`-pressed`, `-disabled`, `-focused`), not buried in prose.
5. Default body to `{typography.body-md}`, emphasis to `{typography.body-strong}`, and reserve `{typography.display-lg}` (24px/800) for marketing display moments.
6. Keep `{colors.primary}` scarce: at most one yellow-orange CTA per fold.
7. Before adding tokens for a new component, check whether the existing card plus 6px radius plus cream canvas vocabulary expresses it.

## Known gaps

- Mobile screenshots were not captured; responsive behaviour is synthesized from desktop evidence and the breakpoint stack.
- Hover states are not documented, by system policy.
- In-product app chrome (dashboard, charts, session replay player) is not covered; this is the marketing site, not the analytics interface.
- Authenticated chrome (login modal, account dashboard, billing) is not in the captured pages.
- Form validation states beyond the focused input are not present in the captured surfaces.
- The full hedgehog pose library is not enumerated; poses noted (lab coat, terminal, hammock) are those visible in screenshots, and the asset set is page-specific.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/posthog-detail.md`: source pages, resolved contradictions (CTA pill vs 6px token, link colour split, feature-tile padding), per-token colour uses, typography use map and substitutes, layout/elevation/radius/imagery detail, component-by-component anatomy, and responsive breakpoints, touch targets, and collapsing behaviour. Open with `muse.read` when building or checking a specific PostHog-style screen, component, or responsive layout.
