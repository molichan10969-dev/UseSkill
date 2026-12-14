# PostHog design detail

Detail for `references/brands/posthog.md`, whose front matter holds the token values and component properties. This file holds source provenance, per-token uses, component anatomy, responsive behaviour, and exceptions beyond that file's summary.

## Provenance and resolved values

- Source pages: `/` (home), `/pricing`, `/docs/product-analytics` (docs article), `/workflows` (product feature page). The chrome palette is identical across all four; callout-banner pastels and the code-block dark surface appear only inside docs.
- The primary CTA is called a pill in prose, but `{components.button-primary}` uses `{rounded.md}` (6px). Fully rounded (`{rounded.full}`) is specified for the sticky nav CTA and pill chips. Check the target surface before choosing.
- Body copy is `{typography.body-md}` at 1.5 line height; 1.43 belongs to `{typography.body-xs}` and code, despite looser prose suggesting 1.43 paragraphs.
- `{components.feature-tile}` padding is 20px from the front matter, not `{spacing.lg}` (16px).
- Link colour is context-split and slightly ambiguous in the source: `{colors.link-blue}` is the inline anchor in body prose, `{colors.link-teal}` the doc-article variant, and `{components.link-inline}` resolves to teal. Use teal in docs, blue elsewhere unless the target page shows otherwise.
- `{rounded.lg}` (8px) is described both for rare large containers and for tab top corners written as `6px 6px 0 0`; preserve the target's actual corner values.
- Pastel callouts are described once as alternating bands on marketing pages, but the component specs, source-page note, and do/don't rules all confine them to doc articles and forbid them as marketing card backgrounds. Follow the docs-only rule.
- Home/workflows feature tiles are described with 24px internal padding in the whitespace notes, while the `{components.feature-tile}` token is 20px. Follow the token unless matching a captured tile.

## Colour uses

### Brand and accent

- PostHog Yellow (`{colors.primary}` `#f7a501`): universal primary CTA - sticky "Get started - free" in the top-right nav, hero CTAs, pricing subscribe buttons, footer signup. The only saturated chromatic moment.
- Yellow Pressed (`{colors.primary-pressed}` `#dd9001`): pressed primary. Yellow Active (`{colors.primary-active}` `#b17816`): deeply pressed yellow and rare 1px gold rule on inline form elements.

### Surface

- Canvas (`{colors.canvas}` `#eeefe9`): warm cream page background, end to end on every page.
- Soft Surface (`{colors.surface-soft}` `#e5e7e0`): secondary button fill, sub-nav strip, inline-code chip.
- Surface Card (`{colors.surface-card}` `#ffffff`): white card/tile on cream, the dominant card surface.
- Surface Doc (`{colors.surface-doc}` `#fcfcfa`): faintly cream-warm white inside doc article cards, softer than pure white.
- Surface Dark (`{colors.surface-dark}` `#23251d`): code-block background; same hex as `{colors.ink}`, one olive-near-black for text and dark code.
- Hairline (`{colors.hairline}` `#bfc1b7`): 1px card border, table rule, footer dividers. Hairline Soft (`{colors.hairline-soft}` `#dcdfd2`): in-card row divider, soft inset rule.
- On Dark (`{colors.on-dark}` `#ffffff`): text on dark code blocks.

### Text

- Ink (`{colors.ink}` `#23251d`): headlines, button text on light, primary nav links.
- Body (`{colors.body}` `#4d4f46`): default paragraph and doc article text, inline link colour before hover, most-used text colour.
- Charcoal (`{colors.charcoal}` `#33342d`): emphasised body where body is too soft.
- Mute (`{colors.mute}` `#6c6e63`): metadata, footer links, secondary annotations.
- Ash (`{colors.ash}` `#9b9c92`): disabled text, lowest-emphasis utility. Stone (`{colors.stone}` `#b6b7af`): least-emphasis captions, disabled icons.

### Semantic

- Link Blue (`{colors.link-blue}` `#1d4ed8`) and Link Teal (`{colors.link-teal}` `#1078a3`): see resolved values above.
- Accent Blue (`{colors.accent-blue}` `#2c84e0`) + soft (`#dceaf6`): tip/info callout. Accent Red (`#cd4239`) + soft (`#f7d6d3`): warning/caution. Accent Green (`#2c8c66`) + soft (`#d9eddf`): success/positive. Accent Purple (`#7c44a6`) + soft (`#e7d8ee`): note/reference.
- Focus Ring (`rgba(59,130,246,0.5)`): translucent blue, browser-default-style focus ring around interactive elements.

## Typography use map

Sizes, weights, line heights, tracking, and transforms are in the main front matter.

| Token | Use |
|---|---|
| `{typography.display-xl}` | Hero headline ("The new way to build products") |
| `{typography.display-lg}` | Section headline, pricing tier name |
| `{typography.heading-lg}` | Sub-section heading, doc-article H2 |
| `{typography.heading-md}` | Card group title, in-grid heading |
| `{typography.heading-sm}` | Uppercase section eyebrow ("UNDERSTAND PRODUCT USAGE") |
| `{typography.heading-sm-mixed}` | Mixed-case card title, no uppercase transform |
| `{typography.body-md}` | Body copy, default paragraph |
| `{typography.body-strong}` | Inline emphasis, primary nav link, in-card label |
| `{typography.body-sm}` | Doc article body, marketing card description |
| `{typography.body-sm-strong}` | Sub-section emphasis inside doc article |
| `{typography.body-xs}` | Doc sidebar item, metadata, in-list caption |
| `{typography.caption-md}` | Card eyebrow, link cluster header |
| `{typography.caption-sm}` | Compact metadata caption |
| `{typography.caption-xs}` | Uppercase inline badge label |
| `{typography.utility-xs}` | Uppercase section eyebrow, footer category header |
| `{typography.link-md}` | Inline body anchor link |
| `{typography.button-md}` | Standard primary/secondary button label |
| `{typography.button-sm}` | Pill chip / compact CTA |
| `{typography.code-sm}` | Code block content |
| `{typography.code-xs}` | Inline code chip |

IBM Plex Sans Variable falls back through IBM Plex Sans, `-apple-system`, `system-ui`, then the broad sans stack. It is open-source and Google-Fonts-hosted, so load it directly; if a substitute is genuinely needed, Inter is the closest match at all five weights, with -0.5 to -0.6px letter-spacing on display sizes. JetBrains Mono substitutes for Source Code Pro. Source Code Pro is the explicit display monospace; ui-monospace handles inline code chips.

## Layout detail

- Base unit 8px, with finer 2/4/6px steps for tight inline gaps in callout banners and pill buttons. Token values are in the front matter.
- Every page uses `{spacing.section}` (80px) between major blocks. Card grids use 16px gutters; internal padding is 24px for product cards, 32px for pricing tiers, 20px for feature tiles.
- Max width about 1280px at desktop with 24px gutters (about 48px at ultrawide). Doc article body about 720px, pushed right of centre by the 240px sidebar.
- Marketing card grid: 4-up desktop, 3-up at 1024px, 2-up at 768px, 1-up at 480px; cards preserve a fixed 1:1 or 4:3 ratio.
- Pricing grid: 3-up at desktop with a left rail of plan info, 2-up plus 1 at tablet, 1-up at mobile.
- Doc layout: 240px sticky left sidebar + about 720px article + optional 200px right TOC rail, about 1160px total.
- Footer: 6-column link grid at desktop, 3-up at tablet, 2-up at mobile.
- Whitespace is generous on marketing pages and tight on doc pages: doc articles use 12px between paragraphs for density. No decorative dividers or shaded section bands; only the 1px hairline under section eyebrows and footer column rules separate blocks.

## Elevation and decorative depth

| Level | Treatment | Use |
|---|---|---|
| 0 flat | No border, no shadow | Canvas-on-canvas blocks, hero text, body sections |
| 1 hairline | 1px solid `{colors.hairline}` | Marketing and pricing cards, doc sidebar items, footer rules |
| 2 hairline soft | 1px solid `{colors.hairline-soft}` | In-card row dividers |
| 3 inverted dark | `{colors.surface-dark}` fill | Code samples inside doc cards; elevation by colour, not shadow |

No drop shadows in marketing or product chrome. Depth comes from illustration and pastel callouts: hand-drawn hedgehogs in costumes (lab coat, terminal, lounge chair, magnifying glass, hammock, hat) as flat colour, never photographs; pastel banner panels with soft tinted side rails prefixed with emoji; full-width dark code panels; and small rounded-square outline product icons (chart, funnel, session replay) in the doc sidebar.

## Shapes and imagery

Radius values are in the front matter; the vocabulary clusters at 4-6px for nearly everything, and the only fully rounded elements are the sticky nav CTA and pill chips. Uses: none for sub-nav, footer, doc sidebar, primary nav; xs (2px) for inline code chips and micro-rules; sm (4px) for inline buttons, form inputs, micro chips; md (6px) for marketing/pricing/doc cards, code blocks, and standard CTAs; lg (8px) for rare large containers and tab top corners; full for pill chips and the pill sticky nav CTA.

There is no photography. Hedgehog illustrations run from about 80px in-card to about 240px hero, always native aspect, never cropped to a frame. Doc sidebar outline icons are 20-24px. Inline emoji in callout banners are 14-16px functional iconography. Home feature rows pair small hedgehog vignettes with rows such as "Understand product usage", "Build sticky habits", and "Test before launch".

## Component anatomy

No hover states are documented, per system policy; specs cover default and active/pressed only. Token properties are in the main front matter.

### Buttons, tabs, chips

- `{components.button-primary}`: "Get started - free", "Sign up", "Try it free", "Subscribe" - every primary action. Pressed drops to `{colors.primary-pressed}` via `{components.button-primary-pressed}`.
- `{components.button-secondary}`: "Talk to sales", "Read docs", "Watch demo", paired with the yellow primary. `{components.button-tertiary}`: ghost, "See all docs", "Browse all features". `{components.button-disabled}`: soft fill, ash text.
- `{components.product-tab}` / `-active`: active tab flips to white card fill with ink text, lifting off the cream canvas as the selection signal.
- `{components.pill-tab}` / `-active`: compact filter pill; active flips fully inverted to ink fill, white text.
- `{components.badge-uppercase}`: text-only category prefix ("FEATURE FLAG", "EXPERIMENT", "HEATMAP"). `{components.badge-promo}`: "New", "Beta", "Coming soon" pill overlaid on cards.

### Inputs

- `{components.text-input}`: white fill, 1px hairline border. Focused (`{components.text-input-focused}`): 2px `{colors.accent-blue}` border plus translucent focus-ring outline.
- `{components.search-input}`: same dimensions, magnifier glyph at the left edge in `{colors.mute}`; used in the doc sidebar and "Ask PostHog AI".

### Cards

- `{components.product-card}`: hedgehog illustration top-left, heading-sm-mixed title, body-sm description, optional tertiary "Learn more" link.
- `{components.doc-card}`: carries article sections, code blocks, callout banners, and tables.
- `{components.feature-tile}`: 3-up or 4-up grids on home and workflows, small icon and one-line description.
- `{components.pricing-tier-card}`: tier name in display-lg, large price and period, feature checklist with check bullets, primary or secondary CTA at bottom.
- `{components.hedgehog-mascot-card}`: product-card chrome with a hedgehog anchored in the right margin or top-right corner, the signature variant.

### Banners and code

- `{components.banner-tip-blue}` / `-green` / `-red` / `-purple`: doc article only, each prefixed with its emoji label (💡 Tip, ✅ Success, ⚠️ Warning, 📘 Info) then body copy, in a soft tinted side-rail panel. The four-colour family is the docs information-architecture vocabulary.
- `{components.code-block}`: full-width dark panel; syntax highlighting in muted accents (blue keywords, green strings, purple numbers), never the bright banner accents.
- `{components.inline-code}`: marks code snippets and identifiers inside prose.

### Navigation and footer

- `{components.primary-nav}`: cream like the page, 56px. Desktop layout: wordmark plus hedgehog logo left, menu cluster ("Pricing, Docs, Community, Company"), right cluster with search glyph, "Login", and the yellow "Get started - free" CTA at the far right.
- `{components.sub-nav-strip}`: under the primary nav on workflows/product pages, section anchor links and a contextual "Get started" link at right.
- `{components.doc-sidebar}`: sticky, cream, 240px; search/"Ask PostHog AI" at top, section headers each with a rounded outline-icon mini-illustration, nested item links indented under the active header.
- Mobile top nav: hamburger left, wordmark plus hedgehog centre, search and sticky yellow CTA right; primary nav becomes a full-height drawer sliding from the left.
- `{components.footer-section}`: cream, 1px hairline top rule, 6-column grid (Product, Resources, Company, Community, Pricing, Legal) with uppercase utility headers; bottom row wordmark plus small hedgehog, copyright in caption-xs mute, social icons far right.
- `{components.link-inline}`: teal in prose, no underline by default, underline on focus.

## Responsive behaviour

| Name | Width | Key changes |
|---|---|---|
| ultrawide | 1920px+ | Content holds at 1280px; outer gutters grow to about 80px |
| desktop-large | 1440px | Default: 4-up feature tiles, 240px sticky doc sidebar |
| desktop | 1280px | Same layout, narrower outer gutters |
| desktop-small | 1024px | Tiles 4-up to 3-up; doc sidebar remains |
| tablet | 768px | Tiles 3-up to 2-up; doc sidebar to top accordion; nav to hamburger |
| mobile | 480px | Single column; hero display-xl 36px to about 28px |
| mobile-narrow | 320px | Section padding tightens to 32px |

The source claims all interactive elements meet WCAG AA (at least 40x40px), and primary/secondary buttons do at 40px height, but the exceptions below fall short of that claim; follow the per-component sizes. Text input is 36px, under AAA but above AA at this size. Pill tab is about 32-36px high with padding extending the tappable area to about 44px. Doc-sidebar items are 14px text with about 32px line height plus 6px vertical padding, about 44px tap rows.

Collapsing: primary nav to hamburger drawer at 768px with the yellow CTA always visible; sub-nav horizontal row to horizontal scroll to mobile select; card grid 4 to 3 to 2 to 1 at 1024/768/480px with gutters 16px to 12px on mobile; pricing 3-up to 2+1 to 1-up; doc sidebar plus article to top accordion to fully collapsed accordion; footer 6 to 3 to 2 columns; section padding 80px desktop, 64px tablet, 48px mobile; hero headline 36px to about 28px holding 1.5 line height.

Hedgehog illustrations are inline SVG, preserve natural aspect at every breakpoint, and scale with `width: auto; max-width: 100%`. No responsive art direction, because there is no photography.
