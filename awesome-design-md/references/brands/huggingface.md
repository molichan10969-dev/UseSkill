---
version: "DESIGN.md Pro"
name: Hugging Face Analysis
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Hugging Face. Keep the analyzedBy and license lines when copying or sharing this file.
description: "An analysis of Hugging Face's design language — a white, developer-dense hub built from Tailwind grays, where black pill and rounded-rectangle buttons carry every action, repository names are set in IBM Plex Mono, one deep-night hero card and one gradient enterprise panel give the marketing pages weight, and the only loud color is the pink-mint-yellow PRO gradient."

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink-deep: "#101828"
  hero-night: "#0b0f19"
  slate: "#1e2939"
  night-chip: "#232730"
  pro-pink: "#fda5d5"
  pro-mint: "#5ee9b5"
  pro-yellow: "#ffd230"
  link-blue: "#155dfc"
  blue-deep: "#1447e6"
  canvas: "#ffffff"
  surface-soft: "#f9fafb"
  hairline-soft: "#f3f4f6"
  hairline: "#e5e7eb"
  hairline-grid: "#edeef1"
  ink: "#000000"
  ink-body: "#364153"
  ink-secondary: "#4a5565"
  ink-muted: "#6a7282"
  ink-subtle: "#99a1af"
  ink-on-dark: "#e5e7eb"
  ink-on-dark-muted: "#a9adb5"
  blue-wash: "#e9f2ff"
  blue-tint: "#dbeafe"
  blue-mist: "#eff6ff"
  amber-wash: "#fff8e6"
  amber: "#e17100"
  violet-wash: "#f6f2ff"
  violet: "#7f22fe"
  success-wash: "#d0fae5"
  success: "#007a55"

typography:
  display:
    fontFamily: Source Sans Pro
    fontSize: 48px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: 0
  display-tight:
    fontFamily: Source Sans Pro
    fontSize: 48px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -1.2px
  price:
    fontFamily: Source Sans Pro
    fontSize: 36px
    fontWeight: 900
    lineHeight: 40px
    letterSpacing: 0
  heading-lg:
    fontFamily: Source Sans Pro
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0
  heading-md:
    fontFamily: Source Sans Pro
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: 0
  heading-card:
    fontFamily: Source Sans Pro
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0
  heading-sm:
    fontFamily: Source Sans Pro
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0
  tier-name:
    fontFamily: Source Sans Pro
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0
  lead:
    fontFamily: Source Sans Pro
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  section-label:
    fontFamily: Source Sans Pro
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0
  body-lg:
    fontFamily: Source Sans Pro
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  body:
    fontFamily: Source Sans Pro
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  button-strong:
    fontFamily: Source Sans Pro
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0
  pill-label:
    fontFamily: Source Sans Pro
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22.5px
    letterSpacing: 0
  body-sm:
    fontFamily: Source Sans Pro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  label:
    fontFamily: Source Sans Pro
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0
  caption:
    fontFamily: Source Sans Pro
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0
  caption-plain:
    fontFamily: Source Sans Pro
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0
  repo-title:
    fontFamily: IBM Plex Mono
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0
  repo-name:
    fontFamily: IBM Plex Mono
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  mono-table:
    fontFamily: IBM Plex Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0
  mono-kbd:
    fontFamily: IBM Plex Mono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  hero: 25px
  xl: 25.6px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 64px

components:
  button-signup:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    padding: 4px 12px
    height: 30px
  button-hero-outline:
    backgroundColor: "{colors.hero-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    padding: 0px 21.6px
    height: 42px
  button-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 4px 14px
    height: 34px
  button-light-on-dark:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 4px 14px
    height: 34px
  button-pricing-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-strong}"
    rounded: "{rounded.lg}"
    padding: 10px 20px
    height: 48px
  button-pro-gradient:
    backgroundColor: "{colors.pro-mint}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-strong}"
    rounded: "{rounded.lg}"
    padding: 10px 20px
    height: 48px
  button-arrow-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 6px 12px
    height: 32px
  button-use-model:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 4px 12px
    height: 30px
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.slate}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 4px 12px
    height: 30px
  button-secondary-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.slate}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 4px 12px
    height: 30px
  button-secondary-xs:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.slate}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    height: 26px
  button-send:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 4px 20px
    height: 40px
  button-feature-chip:
    backgroundColor: "{colors.night-chip}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 38px
  button-more-tags:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 28px
  button-meta-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 24px
  button-like:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 4px 6px
    height: 24px
  button-theme-toggle:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 4px 10px 4px 8px
    height: 30px
  hero-card:
    backgroundColor: "{colors.hero-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display}"
    rounded: "{rounded.hero}"
    padding: 80px
    height: 620px
  trending-panel:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: 12px
  repo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.repo-name}"
    rounded: "{rounded.md}"
    padding: 8px
    height: 62px
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-sm}"
    rounded: "{rounded.lg}"
    padding: 32px
  enterprise-panel:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.ink-on-dark}"
    typography: "{typography.heading-card}"
    rounded: "{rounded.lg}"
    height: 450px
  org-card:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 56px
  library-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-sm}"
    rounded: "{rounded.xl}"
    padding: 24px
  pricing-tier-column:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.tier-name}"
    rounded: "{rounded.none}"
    padding: 24px 32px
  storage-price-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 20px
  hub-feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-sm}"
    rounded: "{rounded.lg}"
    padding: 20px
  hardware-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.mono-table}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  pro-feature-grid:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
  repo-header:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.repo-title}"
    rounded: "{rounded.none}"
  repo-sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 32px 0px 96px 24px
  badge-popular:
    backgroundColor: "{colors.blue-wash}"
    textColor: "{colors.link-blue}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 2px 10px
    height: 20px
  badge-pro:
    backgroundColor: "{colors.pro-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 0px 6px
    height: 18px
  badge-enterprise:
    backgroundColor: "{colors.slate}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 2px 6px
    height: 18px
  badge-discount-green:
    backgroundColor: "{colors.success-wash}"
    textColor: "{colors.success}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 2px 8px
    height: 20px
  badge-discount-blue:
    backgroundColor: "{colors.blue-tint}"
    textColor: "{colors.blue-deep}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 2px 8px
    height: 20px
  badge-new:
    backgroundColor: "{colors.blue-wash}"
    textColor: "{colors.blue-deep}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 2px 6px
    height: 16px
  badge-count:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 0px 4px
    height: 16px
  chip-leaderboard:
    backgroundColor: "{colors.blue-mist}"
    textColor: "{colors.blue-deep}"
    typography: "{typography.caption-plain}"
    rounded: "{rounded.xs}"
    padding: 0px 4px
    height: 19px
  section-pill-storage:
    backgroundColor: "{colors.blue-wash}"
    textColor: "{colors.link-blue}"
    typography: "{typography.pill-label}"
    rounded: "{rounded.full}"
    padding: 4px 16px
    height: 31px
  section-pill-hub:
    backgroundColor: "{colors.amber-wash}"
    textColor: "{colors.amber}"
    typography: "{typography.pill-label}"
    rounded: "{rounded.full}"
    padding: 4px 16px
    height: 31px
  section-pill-hardware:
    backgroundColor: "{colors.violet-wash}"
    textColor: "{colors.violet}"
    typography: "{typography.pill-label}"
    rounded: "{rounded.full}"
    padding: 4px 16px
    height: 31px
  tag-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 28px
  tag-chip-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 0px 8px
    height: 28px
  search-trigger:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 0px 12px
    height: 36px
    width: 360px
  kbd-hint:
    backgroundColor: "{colors.hairline-soft}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.mono-kbd}"
    rounded: "{rounded.xs}"
    padding: 0px 6px
    height: 16px
  input-filter:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 8px 12px 8px 28px
    height: 28px
    width: 224px
  input-prompt:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 8px 12px
    height: 40px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    height: 65px
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    padding: 2px 8px
    height: 28px
  filter-tab-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 20px
  filter-tab:
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px 8px
    height: 20px
  repo-tab-active:
    textColor: "{colors.slate}"
    typography: "{typography.button-strong}"
    padding: 0px 14px
    height: 48px
  repo-tab:
    textColor: "{colors.ink-secondary}"
    typography: "{typography.body}"
    padding: 0px 14px
    height: 48px
  pagination-active:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink-body}"
    typography: "{typography.button-strong}"
    rounded: "{rounded.md}"
    padding: 4px 10px
    height: 28px
  pagination-link:
    textColor: "{colors.ink-body}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 4px 10px
    height: 32px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.body}"
    height: 405px
  footer-compact:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    height: 56px
---

## Overview

Hugging Face looks like a tool before it looks like a brand: white `{colors.canvas}`, one cool Tailwind gray ramp, code-host density (65px nav, filter chips, 62px repo cards), repo names always IBM Plex Mono. Two dark objects only: 620px `{colors.hero-night}` hero (25px radius, browser mock right) and "Team & Enterprise" gradient (`{colors.ink-deep}` to night, translucent chips, grey 3D shapes); rest white hairline cards, faint shadows. Actions are black, so colour means something else: tinted pricing pills (blue "Storage", amber "Hub", violet "Spaces and Jobs Hardware") and the pink-mint-yellow gradient reserved for PRO. Home: dark hero, white trending/features, dark enterprise, white OSS grid, emoji-pile footer. Tokens: front matter; usage: detail file.

## Colors

Black acts, blue informs, washes label. `{colors.primary}`/`{colors.on-primary}` carry primary actions and labels; `{colors.ink-deep}`, `{colors.hero-night}`, `{colors.slate}`, `{colors.night-chip}` are dark surfaces and chips; `{colors.link-blue}`/`{colors.blue-deep}` are links and badges, never buttons. Surfaces `{colors.canvas}`/`{colors.surface-soft}` edged by the three hairlines; labels on blue/amber/violet/success washes (`{colors.amber}`, `{colors.violet}`, `{colors.success}`). Text steps `{colors.ink}` to `{colors.ink-subtle}`, with `{colors.ink-on-dark}`/`{colors.ink-on-dark-muted}` on night. PRO gradient: `{colors.pro-pink}` through `{colors.pro-mint}` to `{colors.pro-yellow}`, lower right, soft halo behind "Get Pro". Per-token uses: detail file.

## Typography

Source Sans Pro (400/600/700/900): all UI/marketing. IBM Plex Mono: copyable things (repo names, tables, "Ctrl K", code). Headlines short/heavy 700, 1.0 leading at display only; prices 900. Muted grays, not size, do hierarchy work. Both on Google Fonts; Source Sans 3 succeeds Source Sans Pro. Use map: detail file.

## Layout

4px spacing base, `{spacing.xxs}` in chips to `{spacing.section}` between pricing sections. 1280px container, 16px padding: trending three ~400px columns; feature cards pair 672px with narrow, swapping sides; pricing is a `{colors.hairline-grid}` blueprint grid, three 412px tiers; /models 375px sidebar + 824px list; model pages wide column + 506px sidebar. Marketing breathes (80px hero padding); hub pages stay compact (8px gaps, 28px chips). Breakpoints, touch, collapsing, images: detail file.

## Elevation and shapes

Flat hairlines default; level 1 repo/storage cards, level 2 library cards/count badge, level 3 hero outline button only, inset search/filter inputs. Depth is mostly gradients (fading buttons/org cards/repo header, grey 3D enterprise shapes, PRO halo). Radius: square tiers/tables/prompt; `{rounded.xs}`/`{rounded.sm}` badges and Like; `{rounded.md}` repo cards, tool buttons, tag chips; `{rounded.lg}` feature/storage cards, pricing buttons; `{rounded.hero}`/`{rounded.xl}` hero/library cards; `{rounded.full}` Sign Up, arrow/section pills, filter input. No chrome photography: org logos rounded squares, avatars circles, Space thumbnails rounded tiles in authors' gradients. Values: detail file.

## Components

Properties: front matter; intent: detail file. Signature: `button-secondary` (plus pill/xs variants) is the everyday white-gradient tool button; `button-pro-gradient`/`badge-pro` are the only gradient elements; `repo-card` is mono name over muted metadata; `pricing-tier-column`/`pro-feature-grid` stay square in the blueprint grid; `filter-tab-active` is a black lozenge same-box as inactive tabs; `tag-chip` stays 28px with tinted icon tile; section pills replace uppercase kickers on /pricing.

## Do's and Don'ts

- Do use black for every primary action, mono for every repo/dataset/Space id, 8px tool controls with pill marketing actions, white-gradient secondary buttons, wash-pill section labels (not uppercase kickers), at most one `hero-card` and one `enterprise-panel` per page, and hairlines with level 1 shadows.
- Don't use the PRO gradient beyond `button-pro-gradient`/`badge-pro`, add a brand-coloured CTA (blue is links/badges), set repo ids or GPU names in Source Sans, round the pricing grid, borrow colours from Space thumbnails/avatars/model logos (content brings its own), enlarge dense chips (`tag-chip` 28px, `filter-tab-active` 20px), or heavy-up the 1px `{colors.hairline-soft}` nav/footer rules.

## Detail Files

- `~/workspace/custom-skills/awesome-design-md/huggingface-detail.md`: per-colour usage, typography use map, spacing, grid, breakpoints, touch targets, collapsing, images, elevation, radius map, component intent. Open with `muse.read` when building or checking a specific Hugging Face-style screen, component, or responsive layout.
