# Palantir design detail

Detail for `references/brands/palantir.md`, whose front matter holds the token values and component properties. This file holds source provenance, per-token uses, component anatomy, responsive behaviour, and exceptions beyond that file's summary. Third-party analysis by getdesign.md, not affiliated with Palantir; source and license lines are in the main file.

## Provenance and resolved values

- Source pages analyzed: home, `/warpspeed/`, `/platforms/gotham/`, `/platforms/apollo/`, `/careers/`. The same token set surfaces consistently across all five.
- Featured-product card padding is `{spacing.xl}` (30px).
- Arrow-tab tokens are padding 32px and height 96px; the closing CTA bands built from the same idea are 120px tall. Keep those as separate facts.
- Feed columns vary by band: 2-column at desktop at least 1200px and 1-column under 768px in one extraction, 3-up laptop and 4-up desktop in the responsive table below. Check the target page before choosing.
- Container width is about 1480-1500px: a fluid container caps just below 1500px, matched by a 1500/1820px breakpoint pair.

## Colour uses

### Brand and accent

- Forest Green (`{colors.accent}` `#2b5945`) is the only chromatic brand colour: the 8px dot beside category labels (`● ARTICLE`, `● PODCAST`, `● PRESS RELEASE`), the chevron logo glyph fill, and the active marker on indexed lists. Never a button background or body text.
- Ink (`{colors.ink}` `#1e2124`) is primary text, `{components.button-primary}` background, primary CTA fill, and dark-mode canvas. Darkest text and darkest surface are the same hex.
- Ink Soft (`{colors.ink-soft}` `#1e1f2b`) is a quarter-step warmer, slightly purple-tinged: a small subset of headings and dark product UI where a more atmospheric ink reads better.
- Named exceptions to the single-accent rule: pressed-state green `#2c6415` on `{components.button-primary-active}` (transient, not a static brand colour), the soft lavender fill animating inside `{components.progress-bar}` (the only non-system colour on the marketing page), and `{colors.error}` in product UI only.

### Surfaces and text

- Canvas (`{colors.canvas}` `#ffffff`): default page background for commercial pages (home, `/warpspeed/`, `/platforms/apollo/`, `/careers/`).
- Canvas Soft (`{colors.canvas-soft}` `#f7f7f7`): alternating band surface for filter pills, testimonial cards, and the lighter half of the split closing CTA.
- Surface Dark (`{colors.surface-dark}` `#1e2124`): `{components.nav-bar-dark}` on Gotham, the partner-logo strip on `/warpspeed/`, `{components.cta-split-band-dark}` on the homepage, and the entire Gotham platform page.
- Hairline (`{colors.hairline}` `#aaaaaa`): 1px dividers between feed rows, indexed-list separators, outlined-button borders. Hairline Soft (`#f7f7f7`, same hex as canvas-soft) is the very faint section separator on white.
- Scrim Light (`rgba(170,170,170,0.20)`): background of `{components.button-overlay}` over photography.
- Graphite (`#767676`): muted body, footer columns, secondary metadata. Silver (`#aaaaaa`): atmospheric hero type at display sizes and the partner-logo monochrome wash. On-primary and on-dark are white text on ink buttons and dark panels.
- Error (`#ff4136`): validation and destructive actions inside product UI; never on the marketing surface.

## Typography use map

Sizes, weights, line heights, tracking, and OpenType features are in the main front matter.

| Token | Use |
|---|---|
| `{typography.display-marquee}` | Marquee text inside dark featured-product cards |
| `{typography.display-xl}` | Hero declaration headline |
| `{typography.display-lg}` | Major section headers |
| `{typography.display-md}` | Sub-hero and manifesto headline |
| `{typography.display-sm}` | Section sub-headers |
| `{typography.heading-lg}` | Featured product card headline |
| `{typography.heading-md}` | Feed-row headline, manifesto paragraph |
| `{typography.heading-sm}` | Card title, dialog header |
| `{typography.body-lg}` | Indexed list item, prominent body |
| `{typography.body-md}` | Default body, nav links |
| `{typography.body-sm}` | Secondary body, metadata |
| `{typography.body-bold}` | Emphasized body |
| `{typography.button-lg}` | Large CTA arrow tab, such as "Request a Demo →" |
| `{typography.button-md}` | Primary button label |
| `{typography.caption-mono}` | Footer micro-copy, partner-logo metadata, uppercase mono-feeling captions |
| `{typography.caption-uc}` | Uppercase topic tag pill labels |
| `{typography.index-decimal}` | Decimal index numerals (`/0.1`, `/0.2`) |

Both Alliance faces are proprietary (Degarism Studio): No.2 is a geometric sans with humanist curves, No.1 its neutral grotesque companion. Inter matches No.1's feel best among substitutes, and substitute headlines read slightly more neutral without `ss04`.

## Layout detail

- Base unit 8px, with parallel 5px and 10px sub-scales for micro-tuning. Token values are in the front matter.
- Card padding: 30px for testimonial and featured-product cards; 105px (`{spacing.section-md}`) for hero blocks. Feed rows pad 20px vertically.
- Section rhythm: 72px (`{spacing.section-sm}`) between adjacent same-canvas bands, 105px when the canvas colour shifts. The 105px constant recurs in hero blocks, between major sections on every analyzed page, and as partner-logo strip vertical padding.
- Indexed list rows are full-width with a hairline divider and the decimal index right-aligned in a fixed gutter of about 80px.
- Featured product band: 4-column or 5-column horizontal scroller of `{components.featured-product-card}` tiles.
- Closing CTA band: rigid 50/50 split, full-width, equal height, no gap.
- Whitespace is the silence between declarations: at least 105px above and below hero copy so the silver headline can fade, tight spacing inside indexed rows. Declarations breathe; information is dense.

## Elevation and decorative depth

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat, no shadow, no border | Default canvas page floor |
| 1 | 1px `{colors.hairline}` divider | Indexed rows, feed rows, footer columns |
| 2 | 2px `{colors.hairline}` outlined frame | `{components.button-outlined-light}` and small CTAs |
| 3 | `{colors.canvas-soft}` card on `{colors.canvas}` | Testimonial and featured-product cards |
| 4 | `{colors.surface-dark}` panel on `{colors.canvas}` | Dark CTA band, partner strip, Gotham page |
| 5 | Soft shadow `rgba(0,0,0,0.10) 0 4px 12px` | Floating product UI mockups inside dark feature cards only |

Only one outer-shadow definition exists. Elevation is background contrast plus the 1px hairline. No gradients, glassmorphism, or atmospheric mesh; the system is flat outside photography. On Gotham, a low-contrast tactical photograph (red LED clocks, dark machinery) supplies the visual energy under a centered silver headline with no decorative frame. Inside featured cards, huge marquee text bleeds past the card edges with an animated progress strip mid-card, reading as a peek through a window.

## Radius and photography

| Token | Value | Use |
|---|---|---|
| `{rounded.xxs}` | 2px | Featured product, marquee, testimonial cards, CTA split band |
| `{rounded.xs}` | 3px | Tab panels, dropdown menus |
| `{rounded.sm}` | 4px | Buttons, inputs, filter pills, links, images |
| `{rounded.md}` | 6px | Image frames, large content tiles |
| `{rounded.pill}` | 60px | GitHub footer link, the only true pill |
| `{rounded.full}` | 9999px | Topic tag, category-marker dot, circular icon buttons |

Hero photography is full-bleed `object-fit: cover` with no radius. Inline product photography uses 4px corners; customer photography in testimonial galleries uses 2px, reinforcing the editorial, archival feel. No avatars or circular crops anywhere.

## Component anatomy

Properties are in the main front matter; this section adds anatomy, examples, and states.

### Navigation

- `nav-bar`: sticky, canvas, no border, 64px. Chevron logo and wordmark left, primary items center (Platforms, Industries, Customers, Insights, Company, Careers), search icon, sign-in, and outlined CTA right.
- `nav-bar-dark`: same anatomy on surface-dark for Gotham; the chevron flips to white.
- `logo-wordmark`: 83x20px, ink Alliance No.1 about 16px beside a stylized delta-like chevron filled with accent green, the only chromatic chrome element.

### Buttons

- `button-primary`: ink background, white text, 1px ink border, 4px radius, padding 14px 19px, height 48px, `{typography.button-md}`. Examples: "Request a Demo", "Sign In".
- `button-primary-active`: pressed state, background `#2c6415`, 3px translate offset on press.
- `button-outlined-light`: canvas, ink text, 1px hairline border, 12px padding, 40px. Examples: "SEE ALL", "Watch the Demo →". `button-outlined-dark` is transparent with white text and a translucent white border on dark panels.
- `button-overlay`: scrim-light background over photography, white text, no border, padding 8px 32px, 36px.
- `button-text-link`: transparent inline link; the arrow glyph is concatenated to the label, not a separate icon.
- `button-arrow-tab-light` and `button-arrow-tab-dark`: the signature split-band CTAs at `{typography.button-lg}` (30px), 2px radius, label left and arrow right. Light is canvas-soft with ink text; dark is ink with white text.
- `button-icon-circular`: transparent, ink icon, true circle, 40px; back-arrow control on the featured-card carousel.

### Pills, markers, and indexed lists

- `filter-pill`: canvas-soft, borderless, 8px padding, 32px; examples "ShipOS", "Warp Speed", "Systems Migration". `filter-pill-active` switches to canvas with a 1px hairline border, the only bordered pill on the band.
- `topic-tag`: canvas, hairline border, full radius, uppercase `{typography.caption-uc}`; examples "WARP SPEED FOR WARSHIPS", "AI IN BUSINESS PODCAST".
- `category-marker`: 8px accent dot inline with uppercase caption text.
- `index-divider-row`: transparent, headline in `{typography.body-lg}`, `/0.1` numeral in `{typography.index-decimal}` right-aligned in the fixed gutter, 1px hairline rules top and bottom, 30px vertical padding. Pairs an editorial sentence with its index; used for the homepage product index, careers role list, and platform feature lists.
- `manifesto-paragraph`: canvas, ink, `{typography.heading-md}` (26px), 105px left and right padding, inline italic phrases in the same font.

### Cards, feed, and sections

- `featured-product-card`: canvas-soft, 2px radius, 30px padding, content stack of uppercase subhead, headline, arrow CTA.
- `featured-product-mark`: inset `rgba(30,33,36,0.55)` card holding the headline over the marquee, white `{typography.heading-md}`, 4px radius, 24px padding.
- `marquee-card-dark`: `rgba(30,33,36,0.85)`, white 180px marquee text bleeding horizontally past the edges by design, with an inline progress strip.
- `progress-bar`: canvas-soft, uppercase `{typography.caption-mono}`, full radius, 28px, label `PROGRESS: LOADING…` to `PROGRESS: 100%`, lavender animated fill.
- `testimonial-card`: canvas-soft, 2px radius, 30px padding, top-right corner clipped about 24x24px for a folded-paper effect; uppercase company name, blockquote, name and title attribution.
- `feed-row`: transparent, `{typography.body-md}`, 20px vertical padding, 1px hairline top divider; category dot and uppercase label, topic pill, headline, optional date stamp.
- `hero-headline-light` and `hero-headline-dark`: silver `{typography.display-xl}` on canvas or surface-dark, 105px padding, centered or left-aligned per page, intentionally low contrast.
- `partner-logo-strip-dark`: surface-dark, 72px vertical padding, logos about 32px tall in silver monochrome.
- `cta-split-band` and `cta-split-band-dark`: adjacent 50/50 tiles, "Request a Demo →" on canvas-soft and "Start Building →" on ink, no gap, no rounding on inner edges, 120px each, 30px labels. The polarity inversion is the point.
- `roles-sidebar`: careers left rail, canvas, 2px radius, 20px padding, 240px wide; each role pairs its name with a right-aligned index ("Deltas 01", "Echos 02", "Devs 03") and the active role gets a small dot.
- `text-input`: canvas, ink, 1px hairline border, 4px radius, 48px. Focused state replaces the border with a 2px ink outline, no offset.
- `watch-demo-link`: outlined 40px link with trailing arrow. `github-pill`: canvas, hairline border, 60px radius, 36px, the only true pill.
- `footer`: canvas on commercial pages, surface-dark on Gotham, 72px padding, multi-column uppercase `{typography.caption-mono}` in graphite where the slashed zero actively reads, accent chevron at bottom-left.

## Responsive behaviour

| Name | Width | Key changes |
|---|---|---|
| Mobile | under 640px | Nav collapses to chevron, hamburger, sign-in pill. Indexed rows stack headline above index. Filter pills scroll horizontally. Closing CTA stacks, light above dark. |
| Tablet | 640-960px | Nav stays horizontal, utility links collapse. Featured carousel 2-up. Manifesto padding 105px to 72px. |
| Laptop | 960-1200px | Full nav, 3-up feed grid. Hero may step from display-xl to display-lg. |
| Desktop | 1200-1500px | Full nav, 4-up feed grid, side-by-side 50/50 closing CTA. |
| Wide | at least 1500px | Container caps about 1480px; extra space is outer margin. 180px marquee renders only here and above. |

The extracted breakpoint set has 27 tiers (1820, 1600, 1500, 1200, 1061, 1060, 1024, 961, 960, 896, 768, 767, 761, 760, 641, 640, 610, 600, 561, 550, 530, 481, 480, 426, 425, 400, 359), suggesting a fluid grid with frequent micro-tuning rather than strict tiers.

Touch targets: primary button 48px meets WCAG AAA; outlined and watch-demo links at 40px fall just below, paired with 12px gaps; filter pills at 32px fall below AAA, so consider 40px on mobile or rely on the 12px row gap; arrow tabs at 120px are destination elements, not normal tap targets.

Collapsing: the chevron stays visible at every width. Hero type steps 180px to 80px to 50px with silver constant. Indexed headline wraps and the index drops below, right-aligned. Featured carousel goes 4-up, 3-up, 2-up, horizontal-scroll 1-up. Manifesto padding goes 105px, 72px, 24px. Hero photography keeps its focal subject (machinery, control panels, soldiers) roughly centered; inline card imagery keeps 4px corners and lazy-loads. The partner-logo wash is one CSS rule, `filter: grayscale(1) brightness(0) invert(0.67)`, not per-asset overrides.
