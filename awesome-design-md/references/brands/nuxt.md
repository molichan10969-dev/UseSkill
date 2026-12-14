---
version: "DESIGN.md Pro"
name: Nuxt Analysis
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Nuxt. Keep the analyzedBy and license lines when copying or sharing this file.
description: "An analysis of Nuxt's design language — a dark-native developer site on near-black neutrals, where Outfit display headlines, a single mint-green accent and hairline-ringed panels frame code windows, module and template catalogues, and long-form documentation in one consistent Nuxt UI kit."

colors:
  primary: "#00dc82"
  on-primary: "#171717"
  primary-light: "#75edae"
  primary-tint: "#091f16"
  primary-ring: "#083e28"
  glow: "#083723"
  violet: "#a684ff"
  violet-tint: "#201c29"
  violet-ring: "#372d4c"
  vue-green: "#42b883"
  vite-purple: "#a156fe"
  nitro-pink: "#fb848e"
  canvas: "#0a0a0a"
  surface-band: "#0f0f0f"
  surface-card: "#111111"
  surface-raised: "#171717"
  surface-inverse: "#ffffff"
  hairline: "#262626"
  hairline-strong: "#404040"
  ink: "#e5e5e5"
  ink-strong: "#ffffff"
  ink-soft: "#d4d4d4"
  ink-muted: "#a1a1a1"
  ink-subtle: "#737373"
  success: "#00dc82"
  error: "#ff6467"
  warning: "#fdc700"

typography:
  display:
    fontFamily: Outfit
    fontSize: 72px
    fontWeight: 500
    lineHeight: 72px
    letterSpacing: -1.8px
  heading-xl:
    fontFamily: Outfit
    fontSize: 48px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: -1.2px
  heading-lg:
    fontFamily: Outfit
    fontSize: 36px
    fontWeight: 500
    lineHeight: 40px
    letterSpacing: 0
  heading-md:
    fontFamily: Outfit
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: 0
  eyebrow:
    fontFamily: Outfit
    fontSize: 18px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0
  footer-heading:
    fontFamily: Outfit
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0
  lead:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0
  lead-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  card-title:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0
  title:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0
  body:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  prose:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  body-sm:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22.5px
    letterSpacing: 0
  button-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0
  caption:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0
  micro:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: 500
    lineHeight: 12px
    letterSpacing: 0
  code:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 40px
  button-primary-sm:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
    height: 32px
  button-subtle-lg:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 40px
  button-white:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 36px
  button-white-sm:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
    height: 32px
  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 36px
  button-outline-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
    height: 32px
  button-subtle:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
    height: 40px
  button-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 4px 12px
    height: 32px
  button-icon-xs:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
    height: 24px
    width: 32px
  button-subscribe:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 36px
  badge-announcement:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: 4px 12px
    height: 28px
  badge-version:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 4px 6px
    height: 20px
  badge-official:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
    height: 24px
  badge-official-pill:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary}"
    typography: "{typography.micro}"
    rounded: "{rounded.full}"
    padding: 4px 6px
    height: 20px
  badge-sponsor:
    backgroundColor: "{colors.violet-tint}"
    textColor: "{colors.violet}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
    height: 24px
  badge-tier:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
    height: 24px
  chip-category:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
    height: 28px
  chip-filter-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 6px 10px
    height: 28px
  chip-filter:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 6px 10px
    height: 28px
  chip-feedback:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 4px 10px
    height: 26px
  card-feature:
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
  card-docs-cta:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.none}"
    padding: 16px
  card-tool:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    height: 228px
  card-stat:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    height: 96px
  card-open-source:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 208px
  module-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    height: 207px
  card-showcase:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
    height: 436px
  card-template:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 16px 16px 12px
    height: 337px
  card-share-template:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.lead-sm}"
    rounded: "{rounded.lg}"
    height: 372px
  card-pager:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 32px 24px
    height: 181px
  testimonial-band:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 220px
  sponsor-grid:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
  callout-tip:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary-light}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
  inline-code:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: 2px 6px
  input-command:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 8px 44px
    height: 40px
  input-search-module:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 8px 40px
    height: 36px
  select-sort:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 8px 40px 8px 12px
    height: 36px
  select-filter-xs:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 6px 32px
    height: 28px
  input-search-xs:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 6px 10px 6px 32px
    height: 28px
  input-newsletter:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 36px
  input-ask-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"
    padding: 8px 40px 8px 12px
    height: 36px
  command-bar:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    height: 40px
  kbd:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 0px 4px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    height: 64px
  top-nav-link:
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    padding: 6px 10px
    height: 32px
  top-nav-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    padding: 6px 10px
    height: 32px
  docs-tab:
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    padding: 6px 10px
    height: 32px
  docs-tab-active:
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    padding: 6px 10px
    height: 32px
  docs-sidebar-link:
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    padding: 6px 10px
    height: 32px
  docs-sidebar-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
  docs-toc-link:
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 4px 0px
    height: 28px
  docs-toc-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 4px 0px
    height: 28px
  segmented-tab-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 32px
  segmented-tab:
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0px 12px
    height: 32px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    padding: 48px 0px
  hero-code-window:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.code}"
    rounded: "{rounded.xl}"
    height: 540px
  hero-glow-band:
    backgroundColor: "{colors.glow}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.display}"
  logo-strip:
    textColor: "{colors.ink-muted}"
    typography: "{typography.eyebrow}"
  module-icon-wall:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.display}"
  carousel-dot-active:
    backgroundColor: "{colors.surface-inverse}"
    rounded: "{rounded.full}"
    size: 12px
---

## Overview

Dark-native developer site built from Nuxt's own Nuxt UI kit: `{colors.canvas}` (#0a0a0a) page, sections separated by a `{colors.hairline}` rule rather than colour changes, panels in `{colors.surface-card}` with a 1px ring instead of a shadow. One mint accent, `{colors.primary}` (#00dc82), does the brand work: second hero headline line, "Get started", active nav and docs links, version badge, "Official" tags; a soft green glow fades down from the header on hero bands. Code is first-class: tabbed file-tree hero window, copyable `pnpm create` bar, ringed inline code. Home is spacious, one idea per tall band; modules and templates are dense three- and four-column ringed-card grids (stats, badges, icon actions) with search, sort, and chip filters; docs are three columns (sidebar, 16/28 reading column, right "On this page" rail). Tokens and component properties: front matter. Per-token usage and component intent: detail file.

## Colors

Near-black ladder canvas/band/card/raised, white `{colors.surface-inverse}` CTAs, `{colors.hairline}` card rings, `{colors.hairline-strong}` inset control rings. `{colors.primary}` with `{colors.on-primary}` labels, `{colors.primary-light}` callout text, 10% `{colors.primary-tint}` fills with 25% `{colors.primary-ring}` rings on badges and callouts, `{colors.glow}` hero-glow top stop. Sponsor: `{colors.violet}`/`{colors.violet-tint}`/`{colors.violet-ring}`. Tool colours `{colors.vue-green}`, `{colors.vite-purple}`, `{colors.nitro-pink}` only on their cards/links. Text steps ink/strong/soft/muted/subtle. `{colors.success}` (brand-green hex), `{colors.error}`, `{colors.warning}` only in template build-status lines. Gradients: glow to canvas (~170px), band to canvas, 10% diagonal tool tints.

## Typography

Outfit (rounded geometric) 500 only, negative tracking (-1.8px at 72px display, -1.2px at 48px), for headlines. Inter 400/500/600 functional text, 15px `{typography.body-sm}` descriptions to 12px `{typography.label}` chips; `{typography.prose}` 16/28 docs text. `ui-monospace` code/counts. Emphasis is colour, not weight (hero line, "372+"). Outfit/Inter are Google Fonts; JetBrains Mono substitutes for `ui-monospace`.

## Layout

4px base to `{spacing.section}` (80px bands). 1376px column, 32px side padding at 1440px: features 4 columns, modules 3, templates 4, proven-tools 3 joined, docs sidebar/reading/rail; catalogue gutters 24px. sm 640px single-column/stacked hero; lg 1024px hero splits and docs rails appear, below it menu/toggle collapse. Buttons 36-40px, chips/icon buttons 24-28px. Thumbnails 16:9, screenshots inset, module logos 32px.

## Elevation and shapes

Flat: level 1 card + `{colors.hairline}` ring, level 2 raised + inset `{colors.hairline-strong}` ring, level 3 shadow only under the floating ask bar. Depth is light (glow, gradients, tints); header canvas at 75%. Radius: none docs CTA/testimonial, xs version badge/kbd, sm controls/inline code, md cards, lg share panel/ask bar, xl code window, full announcement/chips/avatars/dots. Avatars circles, contributor photos rounded squares, thumbnails edge-to-edge square.

## Components

Properties: front matter; intent/contents/overrides: detail file. `button-primary` single green action, `button-white` most section CTAs (+ `button-outline`), quiet `button-subtle-lg`/`button-ghost`/`button-icon-xs`. Badges 10% tint/25% ring; `chip-category` square, `chip-filter` pill, never mixed. Ringed unshadowed cards (`card-feature`, `card-tool`, `card-stat`, `module-card`, `card-showcase`, `card-template`, `card-pager`, `sponsor-grid`), docs `callout-tip`/`inline-code`, inset-ring inputs/code lines (`input-command`, `command-bar`, `input-ask-bar`, `kbd`). `top-nav` 64px/75%; active nav/docs/sidebar/TOC in `{colors.primary}`. Identity: `hero-code-window`, `hero-glow-band`, `logo-strip`, `module-icon-wall`.

## Do's and Don'ts

- Do separate sections with a `{colors.hairline}` rule, not lighter bands; reserve `{colors.primary}` for the main path; use `button-white` for secondary CTAs on dark bands; inset `{colors.hairline-strong}` rings on controls, `{colors.hairline}` on cards; Outfit 500 headlines; 10% tint / 25% ring status tags; show real code; `{rounded.sm}` controls, `{rounded.md}` cards.
- Don't fill large areas with green (hero glow only), shadow cards (only `input-ask-bar`), set body text pure white (`{colors.ink}` body, `{colors.ink-strong}` headings/inputs), bold Outfit past 500 or use it for labels, use `{colors.error}`/`{colors.warning}` outside build status, mix pill and square chips, or put tool colours on buttons.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/nuxt-detail.md`: per-colour usage, typography use map, spacing uses, responsive/touch/collapsing/image behaviour, elevation table, radius map, and every component's intent, example copy, contents, and ring, icon, and weight overrides. Open with `muse.read` when building or checking a specific Nuxt-style screen, component, or responsive layout.
