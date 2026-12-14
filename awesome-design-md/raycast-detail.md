# Raycast design detail

Detail for `references/brands/raycast.md`, whose front matter holds the token values and component properties. This file holds source provenance, per-token uses, component anatomy, responsive behaviour, and exceptions beyond that file's summary.

## Provenance and resolved values

- Source pages: `/` (home), `/store` (extension marketplace), `/core-features/ai` (feature page), `/pricing` (plan tiers), `/thomas/hacker-news` (single extension detail). The chrome palette is identical across all five: dark surface ladder, hairline borders, white CTA, and ss03-enabled Inter on every page.
- The primary CTA is sometimes called a white "pill", but `{components.button-primary}` uses `{rounded.md}` (8px) at 36px height. Fully rounded (`{rounded.full}`) belongs to `{components.pill-tab}` and avatars. Follow the token; "pill" is loose naming.
- Keycap radius is `{rounded.xs}` (4px) per the front matter, not `{rounded.sm}` (6px); sm belongs to command-palette rows.
- Hero stripe frequency: the red stripe gradient's one full use is the top hero band, with a faint repeat at the very top of the footer as a smaller echo of the motif. Add it nowhere else.
- Display typography features: front-matter display tokens carry the standard `"calt", "kern", "liga", "ss03"`, but at display sizes additionally enable `ss02` and `ss08` and disable standard `liga`, rendering the hero "Raycast Pro" wordmark with its distinctive geometric construction.
- `{components.command-palette-card}` is `{rounded.lg}` (10px), or `{rounded.xl}` (16px) for the large hero mockup container, sized by hero scale.
- `{colors.button-fg}` (`#18191a`) is a rare deep-card variant used inside featured pricing tier card backgrounds, although `{components.pricing-tier-card-featured}` itself resolves to `{colors.surface-elevated}`. The elevated fill is the tier cue; button-fg is an inner element colour.
- Borders absent from the front matter: `{components.install-button}` has a 1px solid `{colors.hairline-strong}` border; `{components.text-input}` a 1px solid `{colors.hairline}` border, brightening to `{colors.hairline-strong}` when focused; `{components.primary-nav}` a 1px `{colors.hairline}` bottom rule; `{components.footer-section}` a 1px `{colors.hairline}` top rule; cards (palette, feature, store, pricing) 1px solid `{colors.hairline}`.
- `{components.keycap}` resolves to `{colors.surface-card}` in the front matter, rendered as a subtle linear gradient from `{colors.key-bg-start}` (`#121212`) to `{colors.key-bg-end}` (`#0d0d0d`) for a slight physical-key feel.
- Inline links are `{colors.on-dark}` (full white, no underline by default, underline on focus) via `{components.link-inline}`, not `{colors.body}`, so the dark canvas stays tonally pure.
- Accent green is also named Linear green and Mac green; all name the same `{colors.accent-green}` category accent inside illustrations.
- Touch targets: most interactive elements are 36px+, but `{components.pill-tab}` is about 24-28px high (36-40px tappable via inline padding, above AA but below AAA, intentionally compact) and `{components.install-button}` about 32px. Preserve those compact sizes when matching Raycast.
- Footer collapse: 6 columns to 3-up at tablet, 2-up at mobile-landscape, 1-up at mobile.
- Store grid collapses to 1-up at tablet.
- Ultrawide gutters grow from about 48px to about 80px at 1920px+, content max-width holding at about 1240px.

## Colour uses

### Brand and accent

- White (`{colors.primary}` `#ffffff`): universal primary CTA background. "Download", "Install Extension", "Get Pro": every primary action carries it. White Pressed (`{colors.primary-pressed}` `#e8e8e8`): pressed state, a single notch dimmer. On Primary (`{colors.on-primary}` `#000000`): pure black text on the white CTA, the only place black appears as text.

### Surface

- Canvas (`{colors.canvas}` `#07080a`): pure-near-black page background, dominant on every page. Surface (`{colors.surface}` `#0d0d0d`): card and elevated panel, one notch lighter. Surface Elevated (`{colors.surface-elevated}` `#101111`): button-tertiary, text-input, store-search-bar, and pill-tab-active fills. Surface Card (`{colors.surface-card}` `#121212`): app-icon-tile background, keycap fill, command-palette row hover/active. Button FG (`{colors.button-fg}` `#18191a`): see resolved values. Hairline (`{colors.hairline}` `#242728`): universal 1px card border. Hairline Soft (`rgba(255,255,255,0.08)`): fainter border on translucent over-image overlays. Hairline Strong (`rgba(255,255,255,0.16)`): stronger divider where a regular hairline reads too soft.

### Text

- Ink (`{colors.ink}` `#f4f4f6`): primary headlines, slightly off-white for tonal coherence. Body (`{colors.body}` `#cdcdcd`): default paragraph text. Charcoal (`{colors.charcoal}` `#d3d3d4`): subtly brighter body where ink reads too soft. Mute (`{colors.mute}` `#9c9c9d`): metadata, footer links, secondary captions. Ash (`{colors.ash}` `#6a6b6c`): disabled text, lowest-emphasis utility. Stone (`{colors.stone}` `#434345`): least-emphasis captions, disabled icons. On Dark (`{colors.on-dark}` `#ffffff`): interactive-state primary text (button label, focused tab). On Dark Mute (`rgba(255,255,255,0.72)`): translucent secondary text on dark.

### Semantic and gradients

- Accent Blue (`{colors.accent-blue}` `#57c1ff`) + soft (`rgba(87,193,255,0.15)`): info, informational badge, rare "New" pill, feature illustrations. Accent Red (`{colors.accent-red}` `#ff6161`) + soft: destructive/error, Slack/Apple category accent. Accent Green (`{colors.accent-green}` `#59d499`) + soft: success, productivity category accent. Accent Yellow (`{colors.accent-yellow}` `#ffc533`) + soft: warning, and the Hacker News orange-yellow, the most prominent accent illustration on the home hero.
- Hero stripe gradient: three diagonal red stripes across the very top of the home hero, behind the headline, `{colors.hero-stripe-start}` (`#ff5757`) to `{colors.hero-stripe-end}` (`#a1131a`), a launch-banner / motion-blur motif. The only chromatic gradient on chrome.
- Keycap gradient: `{colors.key-bg-start}` to `{colors.key-bg-end}`, see resolved values.

## Typography use map

Sizes, weights, line heights, and tracking are in the main front matter.

| Token | Use |
|---|---|
| `{typography.display-xl}` | Hero headline ("Built for the perfect tools", "The new way to..."), with liga off, ss02, ss08 |
| `{typography.display-lg}` | Section headline ("Explore", "Pricing", store hero "Store"), pricing price numeral |
| `{typography.heading-xl}` | Sub-section heading, pricing-tier name |
| `{typography.heading-lg}` | Mid-section feature heading |
| `{typography.heading-md}` | Card group title, in-card heading |
| `{typography.heading-sm}` | Small heading, extension card title |
| `{typography.body-lg}` | Pricing tier description, hero subtitle |
| `{typography.body-md}` | Default body, paragraph text |
| `{typography.body-strong}` | Inline emphasis, primary nav link |
| `{typography.body-sm}` | Card description, secondary copy, footer links |
| `{typography.body-sm-strong}` | In-card label, table-header text, primary nav, footer column headers |
| `{typography.caption-md}` | Caption, metadata, keycap glyph |
| `{typography.caption-sm}` | Smallest utility text, badge label |
| `{typography.link-md}` | Inline body anchor link |
| `{typography.button-md}` | Standard button label |

Substitutes: Inter is open-source and Google-Fonts-hosted; load it directly and enable the feature settings on the body element, without which the type reads as plain Inter rather than Raycast. Fallback chain is `Inter Fallback` (self-hosted variant) to `system-ui`. JetBrains Mono or Geist Mono are acceptable for inline code chips, though marketing chrome rarely uses code-styled text.

## Layout, elevation, shape, and imagery detail

- Spacing base unit 8px, with 2/4/12px steps for tight inline gaps. Section rhythm `{spacing.section}` (96px) between major blocks on every page; card grid gutters `{spacing.lg}` (16px); in-card padding `{spacing.xl}` (24px) feature/pricing cards, `{spacing.lg}` (16px) store extension cards. Never pad cards 32px+ on all sides.
- Inside a section, content is left-aligned in a tight column. The canvas is uninterrupted and monochrome from the second section down; whitespace is generous.
- Grids: store extension grid 2-up in stacked rows of 2; featured extension row 3-up at the top of the store page; comparison table full-width below the pricing tiers, columns Free / Pro / Advanced AI / Custom for Teams / Enterprise with feature rows.
- Elevation levels: 0 flat (no border or shadow; canvas-on-canvas blocks, hero text, footer body), 1 hairline border (every card on `{colors.surface}`), 2 hairline-strong (stronger inline divider, comparison-table row separator), 3 surface ladder (`{colors.canvas}` to `{colors.surface}` to `{colors.surface-elevated}` to `{colors.surface-card}`). No drop shadows at all; each notch lighter reads as one step closer.
- Decorative depth is product imagery plus the stripe band: full-fidelity command-palette mockups (Spotlight-style overlay, rounded keycaps, command rows, accent glyphs) in hero and feature rows; app icon tiles showing real icons (Slack, Spotify, Figma, Notion, Linear, Hacker News); keycap glyphs inline for shortcuts such as `⌘ K`.
- Radius uses: `{rounded.none}` hero band, primary nav, footer, full-bleed structure; `{rounded.xs}` (4px) keycaps, badge chips, small inline tags; `{rounded.sm}` (6px) command-palette row, inline buttons, micro chips; `{rounded.md}` (8px) buttons, inputs, store search bar, app-icon tiles, store extension card; `{rounded.lg}` (10px) feature card, palette mockup card, pricing tier card; `{rounded.xl}` (16px) large hero palette container, oversized feature panel; `{rounded.full}` pill-tab chips, avatar circles. The vocabulary clusters 4-16px, most chrome 6-10px; cards never flat, nothing above 16px except full pills.
- No traditional photography. Command-palette mockups are full-fidelity UI screenshots at 16:9 or 4:3 inside `{rounded.xl}` containers; app icon tiles 48-64px square at `{rounded.md}`; avatar circles 32-40px at `{rounded.full}` for in-extension author attribution; hero stripe gradient a full-bleed wash with no aspect ratio.

## Component anatomy

Properties are in the main front matter.

### Buttons

- `{components.button-primary}`: white background, black text, `{typography.button-md}`, 8px 16px padding, about 36px height, `{rounded.md}`. "Download" sticky top-nav CTA, "Get Pro", "Install": every primary action. `{components.button-primary-pressed}` dims the background to `{colors.primary-pressed}`.
- `{components.button-secondary}`: transparent, `{colors.on-dark}` text, same type/padding/height/radius. Lower emphasis: "Sign in" top nav, "Learn more →", "View on GitHub".
- `{components.button-tertiary}`: `{colors.surface-elevated}` fill, `{colors.on-dark}` text. Mid emphasis inside cards: "Watch demo", "View extension", "Manage".
- `{components.button-disabled}`: `{colors.surface-elevated}` background, `{colors.ash}` text.
- `{components.install-button}`: transparent with 1px `{colors.hairline-strong}` border, `{colors.on-dark}` text, 6px 14px padding, `{rounded.md}`, labelled "Install Extension" at the right edge of every store extension card.

### Chips and badges

- `{components.pill-tab}`: transparent, `{colors.body}` text, `{typography.body-sm}`, 4px 10px, `{rounded.full}`; `{components.pill-tab-active}` flips background to `{colors.surface-elevated}` and text to `{colors.on-dark}`, lifting one surface notch. Store filter row ("All Extensions", "Recently Added", "Most Popular") and similar segmented controls.
- `{components.badge-pro}`: `{colors.surface-elevated}`, `{colors.on-dark-mute}`, `{typography.caption-sm}`, 2px 6px, `{rounded.xs}`; inline "Pro" / "Pro+" / "Free" tier indicators.
- `{components.badge-info-soft}`: `{colors.accent-blue-soft}` background, `{colors.accent-blue}` text, `{typography.caption-sm}`, 2px 8px, `{rounded.xs}`; rare "New" / "Beta" tag.

### Inputs

- `{components.text-input}`: `{colors.surface-elevated}`, `{colors.on-dark}`, 1px `{colors.hairline}` border, `{typography.body-md}`, 8px 12px, about 36px, `{rounded.md}`. `{components.text-input-focused}` keeps the surface and brightens the border to `{colors.hairline-strong}`, a subtle brightening rather than a coloured ring.
- `{components.store-search-bar}`: same surface and type, 10px 16px, about 44px, magnifier icon left, "Search the store..." placeholder, at the top of the store hero. Slightly taller than the standard input.

### Cards and containers

- `{components.command-palette-card}`: `{colors.surface}`, 1px `{colors.hairline}`, padding 0 (mockup fills the card), `{rounded.lg}` or `{rounded.xl}` by hero size. Top header strip with macOS traffic-light dots and a search input row, vertical stack of rows, bottom-right keycap hint cluster.
- `{components.command-palette-row}`: transparent, `{colors.on-dark}`, `{typography.body-md}`, 6px 10px, `{rounded.sm}`; small app-icon tile, label, optional keycap shortcut at the right edge. `{components.command-palette-row-active}`: `{colors.surface-card}` background, one notch lighter than the palette card, the selection state.
- `{components.feature-card-dark}`: `{colors.surface}`, 1px `{colors.hairline}`, 24px padding, `{rounded.lg}`; 2- or 3-up grids on home and feature pages, small product mockup or app-icon row with body copy and a "Learn more →" secondary button. `{components.feature-card-elevated}`: same chrome on `{colors.surface-elevated}`, breaking rhythm in alternating feature rows.
- `{components.store-extension-card}`: `{colors.surface}`, 1px `{colors.hairline}`, 16px padding, `{rounded.md}`; 48px app-icon tile left, name, by-author metadata, and 1-line description centre, install button right.
- `{components.pricing-tier-card}`: `{colors.surface}`, 1px `{colors.hairline}`, 24px padding, `{rounded.lg}`; tier name `{typography.heading-xl}`, price in `{typography.display-lg}`, description `{typography.body-lg}`, primary CTA (secondary for the free tier), feature checklist with `✓` glyphs. `{components.pricing-tier-card-featured}`: background `{colors.surface-elevated}`, the only cue distinguishing the featured middle "Pro" tier.
- `{components.hero-stripe-band}`: `{colors.canvas}` with three diagonal red stripes layered across the top half, 96px vertical / 48px horizontal padding, `{rounded.none}`; hero headline in `{typography.display-xl}` and a single primary "Download" CTA.

### Decorative, navigation, footer, inline

- `{components.app-icon-tile}`: `{colors.surface-card}`, padding 0, `{rounded.md}`, 48x48, in palette rows and store cards. `{components.app-icon-tile-large}`: 64x64, featured store cards and home hero illustration rows.
- `{components.keycap}`: gradient fill (see resolved values), `{colors.body}` text in `{typography.caption-md}`, 1px 6px, about 20px height, `{rounded.xs}`; renders `⌘ K`, `⏎`, `Esc` shortcut hints.
- `{components.primary-nav}`: sticky `{colors.canvas}` bar, `{colors.on-dark}`, about 56px, `{typography.body-sm-strong}`, `{rounded.none}`, 1px `{colors.hairline}` bottom rule. Desktop: wordmark left, centred cluster "Pro · AI · Store · Manual · Changelog · Blog · Pricing", right Sign in link plus the always-white Download CTA. Mobile: hamburger left, wordmark centre, Download right; nav collapses into a full-screen drawer sliding from the left.
- `{components.footer-section}`: `{colors.canvas}`, `{colors.body}` in `{typography.body-sm}`, 64px 48px padding, 1px `{colors.hairline}` top rule. Six link columns (Product, Core Features, Top Extensions, Company, Community, By Raycast), headers `{typography.body-sm-strong}` in `{colors.on-dark}`, link lists `{typography.body-sm}` in `{colors.body}`; bottom row small wordmark plus newsletter input with primary "Subscribe" at the right; faint red stripe echo at the very top.
- `{components.link-inline}`: `{colors.on-dark}` in `{typography.link-md}`, no underline by default, underline on focus.

## Responsive detail

| Name | Width | Key changes |
|---|---|---|
| ultrawide | 1920px+ | Content max-width holds at 1240px; outer gutters grow to about 80px |
| desktop-large | 1440px | Default: 3-up pricing grid, 2-up store extension grid |
| desktop | 1280px | Same with narrower outer gutters |
| desktop-small | 1024px | 3-up pricing collapses to 2+1; primary nav remains horizontal |
| tablet | 768px | Pricing 1-up stacked; primary nav becomes hamburger drawer |
| mobile | 480px | Single-column everything; hero display-xl scales 64px to about 36px |
| mobile-narrow | 320px | Section padding tightens to 48px |

- Touch targets: primary and tertiary buttons and text input 36px; store search bar 44px (above AAA); pill-tab and install-button compact sizes are in resolved values above.
- Collapsing: primary nav horizontal to hamburger drawer at 768px, white Download CTA visible at every breakpoint. Hero palette mockup 2-column (copy left, mockup right) to stacked at tablet (mockup below copy) to about 80% width on mobile. Store grid 2-up to 1-up at tablet. Pricing 3-up to 2+1 at desktop-small to 1-up at tablet. Comparison table 5-column to horizontal scroll at tablet to vertical card stack, one tier per card, on mobile. Footer 6 to 3 to 2 to 1 columns. Section padding 96px desktop to 64px tablet to 48px mobile. Hero headline 64px scaling 56px / 44px / 36px down the stack.
- Imagery: command-palette mockups scale fluidly and the in-product UI re-renders per breakpoint; app-icon tiles stay 48-64px fixed and wrap in flexible rows; hero stripe gradient stays at the top of the hero band with stripe angle preserved.
