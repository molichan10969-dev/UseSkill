# Vercel design detail

Detail for `references/brands/vercel.md`, whose front matter holds the token values and component properties. This file holds per-token uses, responsive behaviour, exact elevation treatments, and component nuances beyond that file's summary. It is an inspired interpretation of Vercel's design language, not an official Vercel document.

## Colour usage

### Brand and accent

- Ink (`{colors.primary}`, `#171717`, resolved from `--ds-gray-1000`) is the single primary CTA colour: every Sign Up pill, footer CTA, and dark polarity-flipped band. The same value is `{colors.ink}`, the heading and body text colour on light surfaces; it is one colour doing both jobs, not two near-blacks.
- Cyan (`{colors.cyan}`, `#50e3c2`) is the mint-cyan in the brand gradient and Geist-system spotlight tokens, visible in the hero gradient stops. `{colors.cyan-soft}` and `{colors.cyan-deep}` are its soft and deep variants.
- Highlight Pink (`{colors.highlight-pink}`, `#ff0080`) is the high-saturation stop of the preview gradient. `{colors.highlight-magenta}` (`#eb367f`) is the related magenta token.
- Violet (`{colors.violet}`, `#7928ca`) starts the preview gradient and appears in developer-console highlights, with `{colors.violet-soft}` and `{colors.violet-deep}` variants.
- Link Blue (`{colors.link}`, `#0070f3`) is the primary link colour and the legacy `--geist-success` semantic, so success reads blue here, not green.

### Surfaces and text

- `{colors.canvas}` (`#ffffff`) is the pure-white card, dialog, and modal surface.
- `{colors.canvas-soft}` (`#fafafa`, 98% white) is the default page background; almost every section sits on it.
- `{colors.canvas-soft-2}` (`#f5f5f5`, 95% white) is the deeper inset for code-editor inner backgrounds, template-card hover states, and dropdown menus.
- `{colors.hairline}` (`#ebebeb`) draws 1px dividers: table rows, card borders, input borders.
- `{colors.hairline-strong}` (`#a1a1a1`, the 500-level gray) is the stronger divider on light bands and a deemphasised text colour.
- `{colors.body}` (`#4d4d4d`) is secondary text: sub-headings, captions, inactive nav links, footer column body.
- `{colors.mute}` (`#888888`) is lowest-priority text: placeholders, fine print, low-key labels.
- `{colors.on-primary}` (`#ffffff`) is all text on `{colors.primary}` surfaces.
- Selection is inverted ink: `{colors.selection-bg}` `#171717` behind `{colors.selection-fg}` `#f2f2f2`.

### Semantic

- `{colors.success}` equals `{colors.link}` (`#0070f3`); inline body links underline on hover.
- `{colors.link-deep}` (`#0761d1`) is the pressed or visited link tone. `{colors.link-bg-soft}` (`#d3e5ff`) fills "what's new" pill banners and informational badges.
- Error: `{colors.error}` `#ee0000` for destructive actions and form errors, `{colors.error-soft}` `#f7d4d6` for destructive-state backgrounds, `{colors.error-deep}` `#c50000` for pressed or deep states.
- Warning: `{colors.warning}` `#f5a623` for caution or pending status, `{colors.warning-soft}` `#ffefcf` for its background, `{colors.warning-deep}` `#ab570a` for pressed states.

### Gradient pairs

- Develop: `{colors.gradient-develop-start}` `#007cf0` to `{colors.gradient-develop-end}` `#00dfd8`, blue to teal, marking the develop/deploy rhythm.
- Preview: `{colors.gradient-preview-start}` `#7928ca` to `{colors.gradient-preview-end}` `#ff0080`, violet to pink, for preview surfaces.
- Ship: `{colors.gradient-ship-start}` `#ff4d4d` to `{colors.gradient-ship-end}` `#f9cb28`, coral to amber, for ship surfaces.
- At hero scale the three pairs collapse into one multi-colour mesh (cyan, blue, magenta, amber). Treat it as one object: do not crop to a single colour, reorder stops, or miniaturise it.

A complete 100-1000 gray, blue, red, amber, green, teal, purple, and pink scale exists in the system tokens (the 200-step gray ramp alone gives every divider, border, and disabled state its own step), but the marketing surface uses only the 100, 1000, and 700-level tones; the rest serve in-product surfaces.

## Typography use map

Sizes, weights, line heights, and tracking are in the main front matter.

| Token | Use |
|---|---|
| `{typography.display-xl}` | Hero headline, e.g. "Build and deploy on the AI Cloud." |
| `{typography.display-lg}` | Section headlines, e.g. "Your frontend, delivered.", "A compute model for all workloads." |
| `{typography.display-md}` | Card-cluster headlines, pricing-tier names |
| `{typography.display-sm}` | Inline display micro-headings |
| `{typography.body-lg}` | Lead paragraphs under section headlines |
| `{typography.body-md}` | Default body paragraph |
| `{typography.body-md-strong}` | Bolded inline body (weight 500, same size) |
| `{typography.body-sm}` | Secondary body, nav-link text, button-md-scale labels |
| `{typography.body-sm-strong}` | Nav CTA labels, table-row emphasis |
| `{typography.caption}` | Footer secondary lines, badge labels |
| `{typography.caption-mono}` | Section eyebrows and label captions in the technical voice |
| `{typography.code}` | Inline code, terminal mockups, command snippets |
| `{typography.button-md}` | Small and nav-scale button labels |
| `{typography.button-lg}` | Marketing-scale pill button labels |

Geist (geometric sans) carries display, body, button, link, and label at weights 400, 500, and 600 only. Geist Mono carries terminal mockups, code, and mono captions at weight 400, 12-13px, neutral tracking. A condensed display sans, Space Grotesk, is loaded as a third face for occasional editorial moments but is not the primary face in the captured surfaces.

Both primary faces are proprietary, custom-cut for the brand. Substitutes: Inter 400/500/600 for Geist, with `font-feature-settings: "ss01", "ss02"` for the geometric alternates; Satoshi is a passable second choice. JetBrains Mono 400 at 12-13px for Geist Mono; IBM Plex Mono second.

## Layout detail

### Spacing interiors

Base unit 4px (the `--geist-space` token); every captured value is a multiple of 4. Marketing bands pad `{spacing.4xl}` to `{spacing.5xl}` top and bottom; hero bands stretch to `{spacing.section}` (192px) so the mesh gradient can breathe. Marketing card interiors are `{spacing.lg}` to `{spacing.xl}`; template-grid cards stay at `{spacing.md}` in their denser grid. Button, nav, and chip rows gap `{spacing.sm}` to `{spacing.md}` between siblings; `--geist-gap` is exactly 24px. Inside a card the headline/paragraph stack gaps only `{spacing.xs}` (8px), then a wider gap precedes the CTA cluster: large gaps between bands, tight interiors, never the reverse.

### Grid and container

Max width about 1400px (`--ds-page-width`); the legacy `--geist-page-width` of 1200px still appears on some marketing surfaces. Content centres with `{spacing.lg}` (24px) gutters on desktop and `{spacing.md}` (16px) on mobile. Recurring patterns: three-feature row 3-up to 1-up ("Web Apps / Composable Commerce / Multi-tenant Platforms"); tab pill row 5-up centred; template grid 5-up to 1-up; pricing 3-up with the middle tier polarity-flipped; logo strip about 5 logos in one row.

### Responsive breakpoints

| Name | Width | Key changes |
|---|---|---|
| Mobile | < 600px | Hero stacks; nav collapses to hamburger; 3-up grids drop to 1-up; tab pill row scrolls horizontally |
| Tablet | 600-959px | 3-up grids drop to 2-up; nav stays horizontal |
| Desktop | 960-1199px | Full 3-up grids; pricing 3-up |
| Wide | 1200-1399px | Container caps at 1400px content width |
| Ultra-wide | >= 1400px | Content stays centred at 1400px; band colour stretches edge to edge |

Touch targets: the primary pill renders about 32px tall in nav and about 48px tall in marketing contexts. Marketing CTAs meet WCAG AAA at all breakpoints; on mobile nav buttons inflate their touch area through `{spacing.xs}` padding to meet the 44x44px floor.

Collapsing: nav goes from full link row plus Ask AI / Log In / Sign Up cluster to logo plus hamburger opening a full overlay. The hero keeps the mesh gradient centred and stacks headline over body at every breakpoint; there is no split-hero pattern. Feature rows go 3-up, 2-up, 1-up, cards keeping `{rounded.md}` throughout. Pricing stacks vertically on mobile with `{pricing-card-featured}` always in the middle. The template grid goes 5-up, 3-up, 2-up, 1-up, thumbnails keeping 16:9.

Image behaviour: the mesh gradient is inline SVG or canvas-painted, scales fluidly with the hero container, and never crops or tiles. Customer logos are monochrome SVGs at a consistent 24px height. The code editor mockup is a dark `{colors.primary}` rectangle with mono text, treated as an image at layout level. Template thumbnails are 16:9 inside `{rounded.md}` chrome, lazy-loaded, grayscale in the placeholder state.

## Elevation levels

| Level | Treatment | Use |
|---|---|---|
| 0 Flat | No shadow, no border | Full-bleed hero bands, polarity-flipped dark sections |
| 1 Inset hairline | `0 0 0 1px #00000014` inset ring | Default card chrome, the universal "you can see this card" cue |
| 2 Subtle drop | `0px 1px 1px #00000005, 0px 2px 2px #0000000a` plus inset hairline | Template-grid and marketing cards |
| 3 Soft stack | `0px 2px 2px #0000000a, 0px 8px 8px -8px #0000000a` plus inset hairline | Feature-grid cards |
| 4 Float stack | `0px 2px 2px #0000000a, 0px 8px 16px -4px #0000000a` plus inset hairline | Pricing cards, callout panels |
| 5 Modal | `0px 1px 1px #00000005, 0px 8px 16px -4px #0000000a, 0px 24px 32px -8px #0000000f` plus inset hairline | Modals, dialogs, dropdown menus |

Shadows are always stacked small offsets at 4-12% black opacity with the inset ring keeping the edge crisp, never one heavy drop. The other two depth cues are the mesh gradient as flat atmospheric backdrop and the polarity flip from `{colors.canvas-soft}` to `{colors.primary}` between bands.

## Radius use map and image geometry

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | Full-bleed hero and footer bands |
| `{rounded.xs}` | 4px | Tightest inline radius |
| `{rounded.sm}` | 6px | `--geist-radius`: in-app buttons, form inputs, dropdowns, nav CTAs |
| `{rounded.md}` | 8px | `--geist-marketing-radius`: feature and template cards |
| `{rounded.lg}` | 12px | Larger card chrome, pricing cards |
| `{rounded.xl}` | 16px | Largest card chrome, cards hosting a hero image cap |
| `{rounded.pill-sm}` | 64px | Tab-ghost pills ("AI Apps / Web Apps / Ecommerce / Marketing / Platforms") |
| `{rounded.pill}` | 100px | Marketing CTA pills, e.g. "Start Deploying" |
| `{rounded.full}` | 9999px | Circular icon buttons, nav-link ghost pills, badges, banners |

Geometry: mesh gradient full-bleed and unframed; logos monochrome SVG at 24px height in a flex row; code mockup 16:10 with `{rounded.md}` corners; template thumbnails 16:9 in `{rounded.md}` chrome; showcase imagery 2:1 or 16:9 in `{rounded.lg}` to `{rounded.xl}` chrome with a stacked shadow.

## Component nuances

Properties are in the main front matter; this section adds what the properties do not say.

### Buttons and nav

- `{button-primary}` renders about 48px tall in the marketing flex layout despite `0px {spacing.sm}` padding. `{button-secondary}` is its white pair in the same band. The `-sm` pair uses `{typography.button-md}` for nav and pricing-card CTAs.
- `{tab-ghost}` is the centred tab row pill. `{icon-button-circular}` holds a "?" or arrow behind a 1px hairline border.
- Nav CTAs are 28px tall at `{rounded.sm}`: `{nav-cta-signup}` black, `{nav-cta-login}` white, `{nav-cta-ask-ai}` white with a faint hairline border (extracted as `0px solid rgb(235, 235, 235)`, so treat the border as hairline-weight, not a strong outline).
- `{nav-bar}` is sticky, 64px (`--header-height`): logo left, link row centre, Ask AI / Log In / Sign Up right. `{nav-link}` is a ghost pill whose `{rounded.full}` shape shows only on hover or active.
- `{footer}` is a 4-column nav: eyebrow column labels in `{typography.caption-mono}` with an uppercase mono effect, link rows in `{typography.body-sm}`.

### Cards, pricing, inputs

- `{card-marketing}` carries the Level 3 soft-stack shadow; `{card-marketing-large}` (compute-model and AI Gateway callouts) carries Level 4. `{card-soft}` is the soft-tinted card inside cluster groups. `{template-card}` hosts a 16:9 thumbnail at its top.
- `{code-editor-mockup}` sets its body in `{typography.code}` (13px Geist Mono) on `{colors.primary}`.
- Pricing follows an "Active CPU" rhythm: three tiers, featured in the middle. `{pricing-card}` interiors: tier name `{typography.display-md}`, price `{typography.display-xl}`, feature rows `{typography.body-md}`, CTA at the bottom. `{pricing-card-featured}` is the Pro tier flipped to `{colors.primary}`, its CTA inverting to the white `{button-secondary-sm}`.
- Inputs: `{form-input}` 40px (`--geist-form-height`), `{form-input-sm}` 32px (`--geist-form-small-height`) for tight forms, `{form-input-lg}` 48px (`--geist-form-large-height`) for hero CTAs with `{typography.body-md}` text. All share the hairline border and `{rounded.sm}`.

### Signature bands and small pieces

- `{hero-band}` interior order: small mono badge, `{typography.display-xl}` sentence-case period-terminated headline, `{typography.body-lg}` lead, then `{button-primary}` plus `{button-secondary}`. The mesh gradient sits behind, occupying roughly the top half. Background is `{colors.canvas}`, or `{colors.canvas-soft}` on some surfaces.
- `{feature-mesh-band}` puts feature copy over a mesh backdrop with a `{typography.display-lg}` headline. `{showcase-band-light}` is the soft-canvas section ("Deploy your first app in seconds"); `{showcase-band-dark}` is the flipped dark band ("A compute model for all workloads"), often with a `{code-editor-mockup}` flush inside.
- `{logo-strip}` logos are monochrome SVGs at consistent height. `{badge-secondary}` is the "New / Beta / Live" metadata pill. `{banner-marketing}` is the "Introducing X" announcement pill. `{link-inline}` is `{colors.link}` and underlined.

### Illustrative examples (`ex-*`)

Auto-derived kit-mirror surfaces (`scripts/derive-examples-block.mjs`), not brand-native components. Each references brand primitives so downstream consumers (`/preview-design`, `/generate-kit`) re-skin the same ten surfaces consistently; their properties are in the main front matter, and any `TO_FILL` markers in a regenerated block need resolving against those primitives.

- `{ex-pricing-tier}`: default tier card on canvas-soft with hairline border. `{ex-pricing-tier-featured}`: featured tier flipped to ink with white text and CTA (in dark mode the flip inverts: light fill, dark text).
- `{ex-product-selector}`: "What's Included" summary card for GPU, inference, and Pro feature tiers, not a product gallery.
- `{ex-cart-drawer}`: subscription summary with per-add-on line items and hairline dividers, not a literal e-commerce cart.
- `{ex-app-shell-row}`: sidebar nav row, active state a `{colors.primary}` left-edge indicator bar.
- `{ex-data-table-cell}`: table chrome, header in uppercase `{typography.caption-mono}` on canvas-soft, body `{typography.body-sm}`, hairline row borders.
- `{ex-auth-form-card}`: sign-in/sign-up card mirroring large-card chrome with form inputs inside.
- `{ex-modal-card}`: modal surface with the Level 5 shadow. `{ex-toast}`: toast with Level 4 shadow. `{ex-empty-state-card}`: empty-state frame with generous canvas-soft padding.
