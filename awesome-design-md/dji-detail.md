# DJI design detail

Detail for `references/brands/dji.md`, whose front matter holds the exact token values and component properties. This file holds per-token and per-component usage, layout and responsive behaviour beyond that file's summary. Source pages analysed: dji.com home, the camera-drones category page, and a store product page. Components document their resting state only; no hover states are documented.

## Colour usage

### Brand and accent
- DJI Blue (`{colors.primary}`) is the brand-site action colour: nav Store pill, "Buy Now" pills, the active model selector, "Where to Buy" pills, and the announcement-bar link.
- Store Blue (`{colors.store-blue}`) is the store's action colour: Buy Now, the Add to Cart label, the selected option ring, the DJI Care tag, and inline store links. Store Blue Tint (`{colors.store-blue-tint}`) is the pale Add to Cart fill.
- `{colors.on-primary}` is white labels on blue and dark pills, and hero text over photography.
- Link Blue (`{colors.link-blue}`) is for "Learn More ›" and "Buy Now ›" text links on product and explore cards.
- Tier Orange (`{colors.tier-orange}`) is small eyebrows marking product rank ("Flagship", "Advanced"); Badge Orange (`{colors.badge-orange}`) is the corner badge on a highlighted store option. Orange never fills a button.
- Error (`{colors.error}`) is "Out of Stock" on unavailable store options.

### Surfaces and lines
- `{colors.canvas}`: page background, nav, cards, purchase bar. `{colors.canvas-soft}`: feature-link band, store panels, In the Box tiles, footnote panel, store footer. `{colors.panel}`: product benefits panel. `{colors.fog}`: Explore More band, product-card backdrop, Other Regions pill. `{colors.announce}`: announcement bar and category icon strip. `{colors.media-black}`: store feature media tiles.
- Footer trio: `{colors.footer}` ground, `{colors.footer-pill}` Download App pill, `{colors.footer-divider}` rules.
- Lines: `{colors.hairline}` tab track, `{colors.divider}` FAQ and purchase-bar rules, `{colors.card-border}` option cards, `{colors.dashed-border}` unavailable option, `{colors.input-border}` store email field, `{colors.control-border}` steppers and checkboxes.

### Text
- `{colors.ink}` headings and body on white; `{colors.ink-secondary}` secondary copy and inactive tabs; `{colors.ink-tertiary}` product-tile eyebrows. The three are black at stepped opacities, never pure black.
- Store text: `{colors.store-ink}` product and option titles, `{colors.graphite}` body copy and section headings, `{colors.slate}` store footer links and the dark footer's field border, `{colors.steel}` spec captions in the comparison table.
- `{colors.nav-ink}` nav labels on the white header; `{colors.footer-link}` links on the charcoal footer.

## Typography use map

Sizes, weights, line heights, and tracking are in the main front matter. Open Sans is the single family across brand site and store; hierarchy comes from size and a narrow weight range (400 body, links, buttons; 500 feature titles; 600 headings and store titles). Tracking is consistently negative, about −0.02em at body sizes and −0.03em at heading sizes. Large product names on photo tiles are logotype artwork, not part of the type scale. Spec values use display size at regular weight so numbers like "1063 g" read as large, calm data.

| Token | Use |
|---|---|
| `{typography.display-xl}` | Category page title ("Camera Drones") |
| `{typography.display}` | Section headings ("Popular Drone Comparisons", "Explore More") |
| `{typography.spec-value}` | Comparison spec values ("1063 g", "100 MP") |
| `{typography.heading}` | Store product title, store and home section headings |
| `{typography.card-title-lg}` | Field-card titles over photography |
| `{typography.news-title}` | Editorial/news card titles |
| `{typography.title-md}` | Explore card titles |
| `{typography.product-name}` | Model names in the comparison table |
| `{typography.price}` | Purchase-bar price |
| `{typography.subhead}` | Store sub-sections ("Select Option") |
| `{typography.feature-title}` | Feature-link band titles |
| `{typography.option-title}` | Store option titles |
| `{typography.body}` | Body copy, card text links |
| `{typography.button}` | Pill button labels |
| `{typography.faq}` | FAQ questions |
| `{typography.ui}` | Tabs, store lists, hero ghost labels, inline links |
| `{typography.nav}` | Top navigation and nav pills |
| `{typography.caption}` | Tier eyebrows, category labels, footnotes |
| `{typography.badge}` | Option corner badge |
| `{typography.footer-heading}` | Footer column headings |
| `{typography.micro}` | DJI Care tag |

## Layout detail

Spacing base unit is 4px, mostly in 8px steps; token values are in the front matter. Product tiles are separated by `{spacing.md}` white gutters; option cards pad `{spacing.xl}`; the feature-link band pads `{spacing.section}` vertically; the footer pads `{spacing.xxl}` by `{spacing.md}`.

Home and category tiles run full width minus a small outer gutter, two-up below the hero; editorial and field cards run two-up and three-up. The comparison table is four columns; explore and support cards are two-up inside a 1200px container. The store product page splits into a large photo gallery on the left and a 500px purchase column on the right.

Photography fills the tiles; whitespace appears as consistent gutters and generous gaps above centred section headings. Inside the store, whitespace groups options into cards and panels rather than separating long sections.

### Responsive behaviour

| Name | Width | Key changes |
|---|---|---|
| Wide | ≥ 1200px | Full desktop grids, 1200px store container |
| Desktop | 1024–1199px | Store gallery and purchase column tighten |
| Tablet | 769–1023px | Nav condenses; two-up tiles remain |
| Mobile | ≤ 768px | Nav collapses to a menu; tiles, comparison columns and the store split stack to one column |
| Small | ≤ 456px | Compact type and tile heights |

Touch targets: store CTAs (`button-store-buy`, `button-store-cart`) and `button-outline-lg` are 48px tall; `button-primary` and `button-outline` are 40px; nav pills are 32px and rely on generous horizontal padding. FAQ rows are about 49px tall.

Collapsing: the nav collapses to a menu while the Store pill stays visible. Two-up product tiles and field cards stack to one column; the comparison table becomes horizontally scrollable columns. The store gallery stacks above the purchase column; the sticky `purchase-bar` keeps price and both CTAs reachable.

Images: hero images are full-bleed carousels with slide titles at the lower left; tile renders are centred studio cut-outs on soft grey; editorial cards use cropped landscape photography. Images load lazily as tiles scroll into view.

## Elevation and shapes

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow | Tiles, cards, bands, footer |
| Outlined | 1px border (`{colors.card-border}`, `{colors.divider}`, ink outline pills) | Option cards, FAQ rows, outline buttons |
| Selected | 2px `{colors.store-blue}` ring | Selected store option |
| Floating | Soft shadow, 0 8px 16px at 10% black | Floating circular buttons (support, back to top), the sticky purchase bar |

Elevation is rare: photography and flat grey bands carry depth, and shadows are kept for elements that genuinely float. Decorative depth comes from the renders themselves, soft-lit studio shots with gentle floor shadows on grey gradients and dramatic dark hero backdrops; store feature tiles use pure black behind product renders and lifestyle photography.

Radius uses (values in front matter): `{rounded.none}` photo tiles, cards, media tiles, bands; `{rounded.xs}` DJI Care tag; `{rounded.sm}` store option cards, benefits panel, Compare Options; `{rounded.xl}` product-card Buy Now / Learn More pills; `{rounded.xxl}` hero ghost pills; `{rounded.pill}` region pill, media toggle, Download App; `{rounded.full}` Store pill, store CTAs, large outline pill, dark pill. Floating support and back-to-top buttons are perfect circles. The orange option badge rounds only its bottom-left corner (8px), and email fields round only their left corners (4px) where they meet a square submit button.

Photography geometry: product tiles are square-cornered and close to 1:1 on the home page; category cards are similar large squares on a grey backdrop. Field and editorial cards use landscape crops. Store galleries use a large landscape frame with thumbnail strips; In the Box tiles are square.

## Components

Properties are in the main front matter; this section records intent and composition.

### Navigation
- `announcement-bar`: slim strip above the nav on `{colors.announce}`, `{typography.ui}` text, a `text-link` ("Shop Now ›") and a close icon.
- `nav-bar-overlay`: home nav over the hero photo, transparent with white labels, 64px tall; logo left, category links, then search, account, `region-pill` and `button-store-pill` at right.
- `nav-bar`: white nav on inner pages, `{colors.nav-ink}` labels, 64px tall.
- `button-store-pill`: blue Store button in the nav, left padding leaves room for a bag icon, 32px tall.
- `region-pill`: "Other Regions" selector on `{colors.fog}` with a globe icon, 32px tall.
- `store-nav`: store header, category links with a 2px indicator, a `care-tag` beside "Services", and search, cart and account icons.
- `category-strip`: icon row under the category-page nav, 124px tall, product icons over caption labels.

### Buttons and links
- `button-primary`: blue pill ("Buy Now", active model selector, "Where to Buy"), 40px tall. `button-outline`: its 1px ink-outline counterpart ("Learn More", inactive model selector). `button-outline-lg`: larger outline pill ("Compare DJI Camera Drones ›"), 48px.
- `button-hero-ghost`: white ghost pill over hero photography ("Learn More ›", "Buy Now ›"), 32px.
- `button-store-buy` and `button-store-cart`: store Buy Now and tinted Add to Cart, 48px, always side by side with cart first.
- `button-dark-pill`: compact dark pill ("switch now"), 32px. `button-download-app`: footer pill on `{colors.footer-pill}`, 40px.
- `compare-options-button`: full-width store panel button ("Compare Options") on `{colors.canvas-soft}`, with a blue circular chevron at right.
- `text-link`, `text-link-store`, `card-text-link`: inline links in `{colors.primary}`, `{colors.store-blue}`, and `{colors.link-blue}` respectively, all followed by a small chevron.

### Cards and containers
- `product-tile`: home and category photo tile, studio render at square corners separated by white gutters; centred `tile-eyebrow`, logotype product name, short tagline, and two text links or pills above the render.
- `tile-eyebrow`: tile kicker ("Beginner-Friendly Camera Drones") in `{colors.ink-tertiary}`. `tier-eyebrow`: product rank label ("Flagship", "Triple-Lens Flagship Camera Drone") in `{colors.tier-orange}`.
- `product-card`: category-page card on `{colors.fog}`, square corners, `tier-eyebrow` above the logotype name, tagline, then `button-primary` + `button-outline` side by side over the render.
- `comparison-tabs` + `comparison-tab-active`: table switcher ("Aerial Imaging", "Immersive Flight"); inactive tabs `{colors.ink-secondary}`, active tab ink with an ink underline, on a 1px `{colors.hairline}` track.
- `spec-column` + `spec-caption`: product render, `tier-eyebrow`, model name, a `button-primary` "Where to Buy" and a `card-text-link`, then stacked spec rows of icon, value, and `{colors.steel}` caption.
- `explore-card`: white card on the `{colors.fog}` band, square corners, photo on top, centred title, one-line description, `card-text-link`.
- `field-card`: full photo with white overlaid title ("Video Production", "Enterprise"), subtitle and "Learn More ›", square corners.
- `news-card`: editorial photo card, light photo with `tile-eyebrow`, news title and a text link, square corners.
- `feature-link-band`: "Where to Buy / Support / Fly Safe" band on `{colors.canvas-soft}`, three centred columns of outline icon, feature title and a link.
- `media-tile`: store feature tile on `{colors.media-black}`, white heading and paragraph over renders or lifestyle photography, square corners, mixed one- and two-column rows.
- `in-box-tile`: "In the Box" item on `{colors.canvas-soft}`, square product cut-out, name below and a "× 1" count.
- `footnote-panel`: numbered spec footnotes on `{colors.canvas-soft}` in secondary caption type.

### Store purchase components
- `benefits-panel`: shipping and feature summary beside the title on `{colors.panel}`, icon-led lists with a chevron.
- `option-card` states: selectable option with title beside a product thumbnail and price below. Default 1px `{colors.card-border}` border; selected (`option-card-active`) 2px `{colors.store-blue}` ring with 23px padding; unavailable (`option-card-disabled`) 1px dashed `{colors.dashed-border}` border and a red "Out of Stock" line.
- `option-badge`: orange corner badge pinned to the card's top-right, rounded only at the bottom-left.
- `care-tag`: small "DJI Care" tag in the store nav. `media-toggle` + `media-toggle-active`: gallery switch ("Photos" / "Intro"), active fills ink with a white label, inactive is plain text, 32px tall.
- `quantity-stepper`: minus, value and plus cells outlined in `{colors.control-border}`.
- `purchase-bar`: sticky bar, white with divider rule and soft shadow; delivery selector at left, price, then `button-store-cart` + `button-store-buy` at right.
- `region-banner`: region suggestion bar at the top of the store, close icon at left and a `button-dark-pill` at right.
- `faq-row`: FAQ question with chevron at right and a divider rule beneath.
- `newsletter-input`: footer email field on the dark footer, transparent with a slate border rounded only on the left, joined to a square grey submit button.
- `floating-circle-button`: 40px floating support and back-to-top circles with the soft floating shadow, pinned at the right edge.

### Footers
- `footer`: brand-site charcoal footer. An "Only in the DJI Store App" row with `button-download-app` sits above divider rules, then six link columns with white headings and `{colors.footer-link}` links, a subscribe field, social icons and a legal row.
- `footer-store`: light store footer on `{colors.canvas-soft}`, graphite headings, slate caption links, a subscribe field outlined in `{colors.input-border}` and a legal row.

### Examples (illustrative)
The ten `ex-*` entries in the front matter (`ex-pricing-tier`, `ex-pricing-tier-featured`, `ex-product-selector`, `ex-cart-drawer`, `ex-app-shell-row`, `ex-data-table-cell`, `ex-auth-form-card`, `ex-modal-card`, `ex-empty-state-card`, `ex-toast`) are illustrative kit-mirror surfaces, not brand-native. Each is composed only from the primitives above (store `option-card` shape, `button-primary` / `button-store-buy` pills, `canvas` / `canvas-soft` surfaces, Open Sans roles), so the same ten surfaces re-skin consistently in DJI's colours, radii and spacing. The featured pricing tier is polarity-flipped: dark fill with light text in light mode, light fill with dark text in dark mode.
