---
version: "DESIGN.md Pro"
name: Palantir
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Palantir. Keep the analyzedBy and license lines when copying or sharing this file.
description: "Palantir is enterprise software for governments, defense organizations, and industrial operators that ship software with consequence. The visual system is unapologetically editorial — declarative manifesto headlines set in atmospheric light-gray Alliance No.2 at 80–180px, decimal-numbered section indices (`/0.1`, `/0.2`, `/0.3`) inherited from print, and a near-black ink (`#1e2124`) that anchors every CTA. Color is rationed: a single Forest Green accent appears only as the dot beside category labels and the chevron mark, and the rest of the palette is a long ink-to-stone gray ladder. The brand operates in two surface modes — a stark white marketing canvas and a near-black tactical canvas reserved for the Gotham defense platform — that share the same typography and rhythm."

colors:
  primary: "#1e2124"
  primary-deep: "#1e1f2b"
  accent: "#2b5945"
  ink: "#1e2124"
  ink-soft: "#1e1f2b"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  canvas: "#ffffff"
  canvas-soft: "#f7f7f7"
  surface-dark: "#1e2124"
  graphite: "#767676"
  silver: "#aaaaaa"
  hairline: "#aaaaaa"
  hairline-soft: "#f7f7f7"
  scrim-light: "rgba(170,170,170,0.20)"
  error: "#ff4136"

typography:
  display-marquee:
    fontFamily: Alliance No.2
    fontSize: 180px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -10px
    fontFeature: ss04
  display-xl:
    fontFamily: Alliance No.2
    fontSize: 80px
    fontWeight: 400
    lineHeight: 0.97
    letterSpacing: -3.4px
    fontFeature: ss04
  display-lg:
    fontFamily: Alliance No.2
    fontSize: 50px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -1px
  display-md:
    fontFamily: Alliance No.1
    fontSize: 68px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -2.72px
  display-sm:
    fontFamily: Alliance No.1
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: -2px
  heading-lg:
    fontFamily: Alliance No.1
    fontSize: 34px
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: -1.7px
  heading-md:
    fontFamily: Alliance No.1
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: -0.26px
  heading-sm:
    fontFamily: Alliance No.1
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.10
  body-lg:
    fontFamily: Alliance No.1
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.39
  body-md:
    fontFamily: Alliance No.1
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.43
  body-sm:
    fontFamily: Alliance No.1
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.40
  body-bold:
    fontFamily: Alliance No.1
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.30
  button-lg:
    fontFamily: Alliance No.1
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1.20
  button-md:
    fontFamily: Alliance No.1
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.43
    letterSpacing: 0.162px
  caption-mono:
    fontFamily: Alliance No.2
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.5px
    fontFeature: zero
  caption-uc:
    fontFamily: Alliance No.1
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.20
    letterSpacing: -0.26px
  index-decimal:
    fontFamily: Alliance No.1
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.40

rounded:
  xxs: 2px
  xs: 3px
  sm: 4px
  md: 6px
  pill: 60px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 15px
  base: 20px
  lg: 24px
  xl: 30px
  xxl: 42px
  section-sm: 72px
  section-md: 105px
  section-lg: 160px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 20px
    height: 64px
  nav-bar-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    padding: 20px
    height: 64px
  logo-wordmark:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    height: 20px
    width: 83px
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 14px
    height: 48px
  button-primary-active:
    backgroundColor: "#2c6415"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 14px
  button-outlined-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 40px
  button-outlined-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 40px
  button-overlay:
    backgroundColor: "{colors.scrim-light}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px
    height: 36px
  button-text-link:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 6px
  button-arrow-tab-light:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xxs}"
    padding: 32px
    height: 96px
  button-arrow-tab-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xxs}"
    padding: 32px
    height: 96px
  button-icon-circular:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 40px
  filter-pill:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px
    height: 32px
  filter-pill-active:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px
    height: 32px
  topic-tag:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uc}"
    rounded: "{rounded.full}"
    padding: 6px
    height: 28px
  category-marker:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-mono}"
    rounded: "{rounded.full}"
    size: 8px
  index-divider-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    padding: 30px
    height: 120px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px
    height: 48px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px
    height: 48px
  hero-headline-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.silver}"
    typography: "{typography.display-xl}"
    padding: 105px
  hero-headline-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.silver}"
    typography: "{typography.display-xl}"
    padding: 105px
  featured-product-card:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xxs}"
    padding: 30px
  featured-product-mark:
    backgroundColor: "rgba(30, 33, 36, 0.55)"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.sm}"
    padding: 24px
  marquee-card-dark:
    backgroundColor: "rgba(30, 33, 36, 0.85)"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-marquee}"
    rounded: "{rounded.xxs}"
    padding: 30px
  progress-bar:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-mono}"
    rounded: "{rounded.full}"
    height: 28px
  testimonial-card:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xxs}"
    padding: 30px
  feed-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 20px
  cta-split-band:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xxs}"
    padding: 32px
    height: 120px
  cta-split-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xxs}"
    padding: 32px
    height: 120px
  partner-logo-strip-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.silver}"
    typography: "{typography.caption-mono}"
    padding: 72px
  manifesto-paragraph:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-md}"
    padding: 105px
  roles-sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xxs}"
    padding: 20px
    width: 240px
  watch-demo-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 40px
  github-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uc}"
    rounded: "{rounded.pill}"
    padding: 12px
    height: 36px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-mono}"
    padding: 72px
---

## Overview

Palantir documents itself the way a serious operator briefs a serious counterpart: large, declarative, no decorative chrome between headline and reader. It is enterprise software for governments, defense organizations, and industrial operators, and the system maps to those audiences. Marketing and commercial pages sit on `{colors.canvas}` white; the Gotham defense platform sits on `{colors.surface-dark}` near-black. Typography and rhythm are identical across both polarities.

The signature elements are atmospheric hero declarations in `{colors.silver}` light-gray at 80-180px, decimal-numbered section indices (`/0.1`, `/0.2`, `/0.3`) inherited from print, and a single chromatic accent, `{colors.accent}` Forest Green, rationed to the dot beside category labels and the chevron mark. Everything else is a long ink-to-stone gray ladder anchored by `{colors.ink}` near-black, which is both darkest text and darkest surface.

Density is paradoxical: hero headlines run wide and slow, while body content is dense, monospaced-feeling, and packed into structured indexed rows. Numbers do semantic work throughout, from careers tiles (`Deltas 01`, `Echos 02`, `Devs 03`) to marquee progress (`PROGRESS: LOADING...` to `PROGRESS: 100%`) to footer version stamps. This is a system, not a brochure. Commercial page rhythm runs white hero, light-gray feed band, light-gray testimonial deck, ink-versus-canvas split closing CTA, white footer.

## Colors

Token values are in the front matter; per-token uses are in the detail file.

- `{colors.accent}` Forest Green (`#2b5945`) is the only chromatic brand colour: category-marker dot, chevron glyph, active marker on indexed lists. Never a button background, body text, link colour, or decoration. Named exceptions only: pressed-state green `#2c6415`, the lavender progress-bar fill, and `{colors.error}` inside product UI.
- `{colors.ink}` (`#1e2124`) is primary text, primary CTA fill, and dark canvas in one hex. `{colors.ink-soft}` (`#1e1f2b`) is the warmer, slightly purple-tinged variant for some headings and dark product UI.
- Surfaces: `{colors.canvas}` white for commercial pages, `{colors.canvas-soft}` `#f7f7f7` for alternating bands, cards, and the light half of the closing CTA, `{colors.surface-dark}` for Gotham and dark bands.
- `{colors.graphite}` is muted body and footer metadata; `{colors.silver}` is hero type and the partner-logo monochrome wash; `{colors.hairline}` draws the 1px dividers and outlined borders; `{colors.scrim-light}` backs overlay buttons on photography.
- No secondary chromatic accent. The system survives on forest green plus near-black ink.

## Typography

Alliance No.2 is the proprietary display face (50-180px); Alliance No.1 is UI and body (12-68px; 400 default, 600 button voice, 700 emphasized body). Times is fallback only. Token sizes and the use map are in the front matter and detail file.

- Hero copy is atmospheric, not assertive: set in `{colors.silver}`, never full `{colors.ink}` contrast, so the reader leans in. Setting the same headline in ink erases the brand feel.
- Letter-spacing crashes negative as size grows, roughly 5-6% of size: `-1px` at 50px, `-3.4px` at 80px, `-10px` at 180px.
- `ss04` is reserved for display-tier text; the slashed-zero `zero` feature belongs only to `{typography.caption-mono}`. Numbers are first-class typography, set in the same font as headlines.
- Italic is rare and earned: about one phrase per paragraph in the careers manifesto, never gratuitous.
- Substitutes for the proprietary Alliance faces: Inter for body and UI, Inter Display at 50px and up, or Sora for a more geometric flavour. Drop Inter display tracking by about 5% of size; `ss04` has no equivalent.

## Layout, elevation, and shapes

- Spacing tokens run 4px to `{spacing.section-lg}` 160px on an 8px base. `{spacing.section-md}` 105px is the universal rhythm constant: hero padding, gaps where canvas colour shifts, partner-strip padding. Same-canvas bands use 72px. Cards pad 30px; indexed rows stay tight while declarations breathe.
- Container caps at about 1480-1500px. Indexed rows are full-width with the decimal index right-aligned in a fixed gutter of about 80px. The closing CTA is a rigid 50/50 split with no gap.
- Elevation is background contrast plus 1px hairlines, not shadow: canvas-soft cards on canvas, surface-dark panels on canvas. The single soft shadow is reserved for floating product UI mockups inside dark cards. No gradients, glassmorphism, or mesh; depth outside photography is flat, and Gotham depth comes from low-contrast cinematic photography under a centered silver headline.
- Radius is narrow and serious: `{rounded.xxs}` 2px for editorial cards, `{rounded.sm}` 4px as the workhorse for buttons, inputs, and pills, `{rounded.md}` 6px maximum for rectangular surfaces. `{rounded.pill}` 60px belongs only to the GitHub footer link; `{rounded.full}` only to topic tags, the category dot, and circular icon buttons.
- Photography is rectangular: full-bleed heroes with no radius, 4px inline product tiles, 2px customer photos. No avatars or circular crops.

## Components

Properties for all components are in the front matter; anatomy, examples, and states are in the detail file. The signature cases:

- `{components.category-marker}`: the 8px accent dot beside uppercase category labels (`● ARTICLE`, `● PODCAST`). The most disciplined use of green in the system; pair it with `{typography.caption-uc}` whenever categorizing content.
- `{components.index-divider-row}`: editorial sentence left, `/0.1` index right, hairline rules top and bottom. Use it for any structured list: products, roles, sections, principles. Plain integers read as off-brand.
- `{components.hero-headline-light}` and `{components.hero-headline-dark}`: silver display-xl declarations on white or near-black, 105px padding, intentionally low contrast.
- `{components.button-primary}` is the default CTA (ink fill, white label, 48px). `{components.button-arrow-tab-light}` and `{components.button-arrow-tab-dark}` appear only as the closing 50/50 split, 30px labels, arrow right-aligned; the polarity inversion is the signature page-end move. Do not break the split.
- `{components.marquee-card-dark}`: 180px white marquee text bleeding past the card edges over a near-black field, with the `{components.progress-bar}` strip inside. Wide viewports only.
- `{components.testimonial-card}` has a clipped top-right corner, folded-paper style, on canvas-soft. `{components.featured-product-card}` stacks uppercase subhead, headline, arrow CTA. `{components.feed-row}` runs dot and category, topic pill, headline, optional date over a hairline.
- Nav is a 64px sticky bar, chevron and wordmark left, sections center, search, sign-in, and outlined CTA right; `{components.nav-bar-dark}` flips it for Gotham with a white chevron. The chevron glyph is accent green or white on dark, no other colour.
- `{components.partner-logo-strip-dark}` renders partner logos as silver monochrome, never native colours. `{components.github-pill}` is the only true pill. The footer is uppercase caption-mono columns in graphite, where the slashed zero reads.

## Do's and Don'ts

### Do

- Reserve `{colors.accent}` for the category dot and chevron only. If green appears anywhere else in a viewport, neutralize it.
- Set hero declarations in `{colors.silver}` and crash tracking negative with size.
- Use decimal-numbered index rows for structured lists, with dot plus uppercase label for categories.
- Default CTAs to `{components.button-primary}`; save arrow tabs for the closing split.
- Keep the two-surface system by audience: canvas for commercial, surface-dark for Gotham.
- Keep radius at 2-4px, partner logos silver, body at `{typography.body-md}`.

### Don't

- Don't use accent green on text, links, buttons, or decoration, and don't add a second chromatic accent.
- Don't set heroes at full ink contrast, soften radius to consumer 8px-plus rounding, or use circular avatars and thumbnails.
- Don't put drop shadows on cards; elevation is contrast and hairlines.
- Don't use the slashed zero outside caption-mono, break the 50/50 closing CTA, or recolour the chevron.

## Responsive behaviour

Breakpoints, touch targets, and collapsing detail are in the detail file. In short: under 640px the nav collapses to chevron, hamburger, and sign-in, indexed rows stack, filter pills scroll, and the closing CTA stacks light above dark. Hero type steps 180px to 80px to 50px with silver constant; the 180px marquee renders only at 1500px and above. Manifesto padding steps 105px to 72px to 24px. The extracted 27-tier breakpoint set suggests fluid micro-tuning rather than strict tiers, so match the target page instead of forcing a three-tier grid.

## Iteration guide

1. Change one component at a time; `button-primary` propagates across nav, hero, feed, and closing CTA.
2. Reference tokens and component names directly, and add variants as separate entries (`-active`, `-dark`), not prose.
3. Run `npx @google/design.md lint DESIGN.md` after edits and fix `broken-ref`, `contrast-ratio`, and `orphaned-tokens` warnings.
4. New heroes default to 80px silver display-xl; marquee only at 1500px and above inside the marquee card. Indexing always uses slash-decimal format. Body defaults to `{typography.body-md}`, with `{typography.body-bold}` for emphasis and `{typography.body-lg}` for indexed-list headlines.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/palantir-detail.md`: source pages, resolved values, per-token colour uses, typography use map, layout and elevation tables, radius and photography rules, component-by-component anatomy and states, responsive breakpoints, touch targets, and collapsing and image behaviour. Open with `muse.read` when building or checking a specific Palantir-style screen, component, or responsive layout.
