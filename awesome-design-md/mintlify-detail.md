# Mintlify design detail

Detail for `references/brands/mintlify.md`, whose front matter holds all token values and component properties. This file holds per-token usage, layout and responsive behaviour, component intent, and gaps beyond that summary. Source pages analysed: mintlify.com/ (homepage), /startups, /pricing, /docs/components/tabs (live documentation); token coverage was identical across all four. Copy, tier names, logos, and quotes below are examples from those pages, not current claims. Per the no-hover policy, hover states are not documented; default and pressed/active states only.

## Colour usage

### Brand and accent

- Mintlify Mint (`{colors.brand-green}`): hero "Get started" pill, green checkmarks in feature lists, featured pricing tier border, sidebar active indicator dots. Deep Mint (`{colors.brand-green-deep}`) is its pressed/active variant; Soft Mint (`{colors.brand-green-soft}`) is a subtle tint for success states and confirmation surfaces.
- Brand Tag (`{colors.brand-tag}`): documentation tag/reference colour, `<Tabs>` JSX-style annotations and code-tag chips. Brand Annotate (`{colors.brand-annotate}`): inline code annotation green in the twoslash system. Brand Warn (`{colors.brand-warn}`): code warning highlight (deprecated, caution). Brand Error (`{colors.brand-error}`): required-field labels and error highlight; error tones for input borders and validation derive from it. Brand Cursor (`{colors.brand-cursor}`): twoslash cursor colour (same value as Stone).
- Testimonial Orange (`{colors.testimonial-orange}`): the "Cursor" testimonial card and warm callout surfaces. `{colors.testimonial-orange-deep}` is in the token set with no specific use recorded.

### Surfaces and hero

- Canvas White (`{colors.canvas}`): primary page and card background. Canvas Dark (`{colors.canvas-dark}`): promo banner, dark inversion surfaces, code editor wrapper. Surface (`{colors.surface}`): subtle section backgrounds, search-pill rest, code-inline background, sidebar active state. Surface Soft (`{colors.surface-soft}`): quieter section backgrounds and FAQ accordion. Surface Code (`{colors.surface-code}`): dark code-block wrapper.
- Hairline (`{colors.hairline}`): 1px borders and primary dividers. Hairline Soft (`{colors.hairline-soft}`): quieter table-row dividers and secondary section breaks. Hairline Dark (`{colors.hairline-dark}`): dividers on dark code surfaces.
- Hero Sky From/To (`{colors.hero-sky-from}`, `{colors.hero-sky-to}`): sky-blue to soft cream homepage hero gradient. Hero Dark From/To (`{colors.hero-dark-from}`, `{colors.hero-dark-to}`): dark teal to mint startups hero gradient.

### Text

- Ink (`{colors.ink}`): primary headlines and CTA text. Charcoal (`{colors.charcoal}`): body text, code-inline foreground. Slate (`{colors.slate}`): secondary text and metadata. Steel (`{colors.steel}`): tertiary text, table headers, sidebar inactive items, footer links. Stone (`{colors.stone}`): captions, twoslash cursor, muted labels. Muted (`{colors.muted}`): de-emphasized labels and disabled text.
- On Dark (`{colors.on-dark}`): white text on hero bands, code blocks, promo banner. On Dark Muted (`{colors.on-dark-muted}`): reduced-opacity white for code-block headers and metadata on dark.

## Typography use map

Sizes, weights, line heights, and tracking are in the main front matter. Inter, a variable typeface optimized for UI legibility, is used on every UI surface (body, headings, navigation, button labels, captions), fallbacks -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif. Geist Mono is used in code blocks, inline code, type signatures (`string`, `number`, `boolean`), and API property names, fallbacks 'SF Mono', Menlo, Consolas, 'Geist Mono Fallback', monospace. No italic variants of either face; emphasis comes from weight (500/600), colour shift, or background highlighting in code references.

- `{typography.hero-display}`: marketing hero display ("The intelligent Knowledge Platform"). `{typography.display-lg}`: major section opener ("Built for the intelligence age"), pricing price. `{typography.heading-1}`: page headlines ("Pricing on your terms"). `{typography.heading-2}`: section headlines ("Apply to the Mintlify startup program"). `{typography.heading-3}`: subsection headers, "Tabs" docs page title, pricing card title, testimonial quote. `{typography.heading-4}`: card titles, larger feature headers. `{typography.heading-5}`: smaller feature headers, FAQ questions, perk headings.
- `{typography.subtitle}`: hero subtitle, lead body. `{typography.body-md}`: primary body, FAQ answers. `{typography.body-md-medium}`: body emphasis, logo wordmarks. `{typography.body-sm}`: secondary body, table cells, navigation, feature lists, sidebar/TOC inactive, footer links. `{typography.body-sm-medium}`: active sidebar nav, button labels and button-link, tab labels, testimonial attribution, footer section headers. `{typography.caption}`: helper text, fine print, code-block headers, copy-code. `{typography.caption-bold}`: badge labels. `{typography.micro}`: footer microcopy, label chips. `{typography.micro-uppercase}`: sidebar section headers, "REQUIRED" labels, comparison section dividers. `{typography.button-md}`: pill button labels. `{typography.code-md}`: code block content. `{typography.code-sm}`: smaller code, type signatures, type badges. `{typography.code-inline}`: inline `<Tabs>` references, property names.

Principles: tight 1.05 hero leading at 72px; negative letter-spacing grows with size (-2px to -1.5px at display, relaxing to 0 below); 1.50 line-height on 14-16px body for dense long-form docs; Inter/Geist Mono contrast is the developer-respect signal; uppercase micro labels at +0.5px carry sidebar headers and "REQUIRED" tags.

## Layout

- Spacing base 4px, 8px primary increment; tokens `{spacing.xxs}` through `{spacing.hero}` are in the front matter. Section rhythm: marketing `{spacing.section-lg}` (96px) between major bands, pricing `{spacing.section}` (64px), documentation `{spacing.xxl}` (32px) between subsections. Card padding: `{spacing.xl}` (24px) compact, `{spacing.xxl}` (32px) pricing/feature, `{spacing.section}` (64px) testimonial hero-card.
- Marketing container 1280px max-width, 32px gutters; hero/feature bands often 2-column (text left, illustration/mockup right). Pricing: 3 tier cards in a row at desktop (FREE / Lift Off / Custom), then a comprehensive feature comparison table. Documentation: strict 3-column grid, left sidebar ~240px, centre prose ~720px max, right TOC ~200px. Logo walls: 6-up rows, cells 80-100px tall.
- Whitespace: marketing is generous (`{spacing.hero}` 120px above the fold so gradients read); documentation tightens to 32px section gaps, 16px table-row padding, 8px sidebar vertical rhythm.

## Elevation and shapes

Predominantly flat with strategic atmospheric depth. Level 0 flat: no shadow, `{colors.hairline}` border, default cards/table rows/inputs. Level 1 subtle: `rgba(0, 0, 0, 0.04) 0px 1px 2px 0px`, hover-elevated tiles. Level 2 card: `rgba(0, 0, 0, 0.08) 0px 4px 12px 0px`, standard feature cards. Level 3 mockup: `rgba(0, 0, 0, 0.12) 0px 24px 48px -8px`, hero product mockup. Level 4 brand-tinted: `rgba(0, 212, 164, 0.08) 0px 8px 24px`, featured pricing glow. Hero depth comes from imagery (cloud on sky gradient; rocket across dark teal gradient), not shadow; code blocks get internal depth from syntax colour on the dark surface, no shadow.

Radius use: `{rounded.xs}` inline code chips and micro tags; `{rounded.sm}` sidebar nav items and type badges; `{rounded.md}` inputs, search pill, code blocks, secondary cards, FAQ items; `{rounded.lg}` standard cards, pricing tiers, hero mockup; `{rounded.xl}` larger feature panels; `{rounded.xxl}` featured showcase tiles; `{rounded.full}` all buttons, pill tabs, badges. Never use a corner softening between `{rounded.md}` and `{rounded.lg}` for the same component family.

Photography geometry: hero illustrations (cloud, rocket) full-bleed on gradients, no internal framing; logo wall 1:1 cells without rounding, logos inline as wordmarks; testimonial photos 1:1 with `{rounded.md}`; code editor mockup `{rounded.lg}` on a hairline-bordered card with the level 3 shadow.

## Component intent

Properties are in the main front matter; this is what each is for and what goes inside it.

### Buttons

- `button-primary`: black pill, dominant action on all surfaces; pressed `button-primary-pressed`, disabled `button-primary-disabled`. `button-accent-green`: mint pill for brand-emphasis CTAs (hero "Get started", featured pricing CTA). `button-on-dark`: white pill on dark hero bands (startups "Get started"). `button-secondary`: outlined pill, secondary actions. `button-ghost`: quieter rectangular ghost for sidebar actions and tertiary nav. `button-link`: inline text link as subtle button, underline on activation. `button-icon-circular`: 32x32px circular utility button (close, copy, arrow).

### Cards and containers

- `card-base`, `card-help`, and `card-startup-perk` share identical properties. `card-base` is the standard documentation/feature card; `card-help` is the "Need help?" cards below pricing comparison ("Quickstart guide", "Guide to technical writing", "Founder", "Sales"); `card-startup-perk` is a startup perk grid item ("Discounts and credits", "Priority support", "Startup pack", "Founder community") with icon at top, `{typography.heading-5}` heading, `{typography.body-sm}` `{colors.steel}` description.
- `card-feature`: feature panel on light gray surface. `pricing-card`: standard tier, title `{typography.heading-3}`, price `{typography.display-lg}`, feature list `{typography.body-sm}` with green checkmarks. `pricing-card-featured`: highlighted tier (Lift Off) with mint border and brand-tinted shadow.
- `testimonial-card-feature`: large orange card, photo right, quote in `{typography.heading-3}` left ("Cursor - Every YC batch we consistently see the top performing startups use Mintlify to build their docs."), attribution `{typography.body-sm-medium}` below. `founder-quote-card` is the same orange treatment at smaller padding with founder portrait. `testimonial-card-quote`: smaller white quote card on startups. `startup-program-card`: larger card holding perks grid plus apply CTA.

### Inputs, tabs, badges

- `text-input` standard field; `text-input-focused` switches the border to brand mint as the activation signal. `search-pill`: documentation top-bar search.
- `segmented-tab`/`segmented-tab-active`: underline tabs inside the docs Tabs component ("First tab / Second tab / Third tab"), active gets a 2px ink bottom border. `pill-tab`/`pill-tab-active`: pill nav at top of pricing ("Pricing / Roadmap"), active is black with a matching black border. `toggle-monthly-yearly`: Monthly/Annual two-state pill, active state moves a white pill thumb.
- `badge-discount`: green "Save 20%" on the annual toggle. `badge-required`: red "REQUIRED" on property rows. `badge-type`: type signature chip (`string`, `number`, `boolean`). `badge-tag`: documentation tag chip such as a `<Tabs>` reference. `promo-banner`: sticky black promo strip above the top nav when present.

### Code and documentation

- `code-block` syntax-highlighted container; `code-block-header` language label plus copy button; `code-inline` inline reference in prose; `copy-code-button` in the header.
- `property-row`: API property row (e.g. `defaultIndex` on Tabs); property name in `{typography.code-inline}` plus type badge plus optional REQUIRED badge, description below in `{typography.body-sm}` `{colors.steel}`.
- `feature-comparison-table`/`feature-comparison-row`: pricing comparison; section dividers in `{typography.micro-uppercase}` `{colors.steel}`.
- `sidebar-nav-item`/`-active`: left rail links. `sidebar-section-header`: uppercase header ("COMPONENTS", "PRIMITIVES"). `doc-toc-item`/`-active`: right-rail TOC links; active may carry a left-border accent in `{colors.brand-green}`.

### Navigation and signature

- Top navigation (marketing): sticky white bar ~64px, `{colors.canvas}`, bottom border `1px solid {colors.hairline-soft}`; Mintlify wordmark plus Solutions, Pricing, Customers, Documentation, Changelog; right side secondary "Talk to sales" and black-pill "Get Started".
- Top navigation (documentation): compressed ~56px bar, search-pill at centre, Documentation / Guides / API Reference / Changelog links plus account/upgrade CTAs ("Talk to us" and green "Get started") right.
- `hero-band-sky`: homepage hero, gradient `linear-gradient(180deg, {colors.hero-sky-from} 0%, {colors.hero-sky-to} 100%)`, text `{colors.on-dark}` early shifting to `{colors.ink}` lower; centred `{typography.hero-display}` headline, centred `{typography.subtitle}`, centred button row (`button-accent-green` "Get started" plus `button-secondary` "Talk to us"), product mockup below.
- `hero-band-dark`: startups hero, gradient `linear-gradient(135deg, {colors.hero-dark-from} 0%, {colors.hero-dark-to} 100%)`, `{colors.on-dark}` text; headline left in `{typography.hero-display}`, rocket illustration right cutting across the gradient, `button-on-dark` plus ghost link.
- `hero-product-mockup`: code-editor mockup in the homepage hero carrying a documentation preview (sidebar left, prose body, mock UI controls).
- `logo-wall-item`: customer logo cell in 6-up trust rows (examples "Anthropic / Cognition / Mintlify / Vercel / react / Lovable", "Stripe / Block / PayPal / Compound / Auth"), wordmarks vertically centred.
- `faq-accordion-item`: pricing FAQ item; question `{typography.heading-5}`, expanded answer `{typography.body-md}` `{colors.steel}`, chevron `{colors.steel}` 16px.
- `footer-region`: multi-column footer, 5 groups (Explore / Resources / Company / Legal plus brand mark); headers `{typography.body-sm-medium}` `{colors.ink}`, links `footer-link` in `{typography.body-sm}` `{colors.steel}`.

## Responsive behaviour

| Name | Width | Key changes |
|---|---|---|
| Mobile (small) | < 480px | Single column. Hero 36px. Pill nav collapses to hamburger. Pricing tiers stack 1-up. Footer 1-column accordion. |
| Mobile (large) | 480-767px | Same as small, but feature tiles 2-up. Hero 44px. |
| Tablet | 768-1023px | 2-column feature grids. Pill-tab nav returns. Documentation sidebar collapses to drawer. Hero 56px. |
| Desktop | 1024-1279px | Full 3-column docs grid. 3-tier pricing row. Hero 72px. |
| Wide desktop | >= 1280px | Wider hero gutters, larger product mockup, fixed 240px sidebar. |

Touch targets: pill buttons 36-40px effective height, 44px on mobile via padding override; circular icon buttons 32x32px desktop to 44x44px mobile; form inputs 40px to 44px mobile; sidebar nav items ~32px, bump to 44px in mobile drawers.

Collapsing: promo banner stays full-width, truncates < 480px; top nav below 1024px collapses to hamburger with links in a drawer; hero 2-column stacks below 1024px with mockup below text on mobile; documentation grid 3-column to sidebar-drawer below 1024px to single column below 768px; pricing tiers 3-column to 1-column below 768px with comparison table horizontal-scroll; hero typography 72px to 56px tablet to 44px mobile-large to 36px mobile-small; logo wall 6-up to 3-up tablet to 2-up mobile; footer 5-column to 2-column tablet to accordion mobile. Hero illustrations lazy-load with the hero band and stay crisp (SVG); product mockup keeps aspect ratio and scales proportionally; customer logos are SVG wordmarks, crisp on retina.

## Iteration guide

1. Focus on ONE component at a time; the system has high internal consistency.
2. Reference component names and tokens directly (`{colors.primary}`, `{component-name}-pressed`, `{rounded.full}`); do not paraphrase.
3. Run `npx @google/design.md lint DESIGN.md` after edits to catch broken refs and contrast issues.
4. Add new variants as separate `components:` entries (`-pressed`, `-disabled`, `-focused`, `-active`).
5. Default to `{typography.body-md}` for body and `{typography.subtitle}` for emphasis; headlines step down `hero-display` to `display-lg` to `heading-1` to `heading-2` to `heading-3` to `heading-4` to `heading-5`.
6. Keep `{colors.brand-green}` confined to accent moments; if it appears on a generic surface, ask whether it earned that role.
7. Pill-shaped buttons (`{rounded.full}`) always; squared buttons signal "third-party widget" in this language.
8. Documentation prose is `{typography.body-md}` 16px at 1.50 line-height; anything denser breaks the reading experience.

## Known gaps

- Specific dark-mode token values for canvas, surface, ink, and hairline are not surfaced on these pages; no published dark-mode palette yet.
- Animation/transition timings are not extracted; 150-200ms ease recommended for hover/focus transitions.
- Form validation success state is not explicitly captured beyond defaults; implement with green-border plus success badge patterns.
- Code syntax highlighting palette is not formalized; samples carry twoslash annotation tokens (`{colors.brand-tag}`, `{colors.brand-annotate}`, `{colors.brand-warn}`) but the full highlight scheme is not enumerated.
