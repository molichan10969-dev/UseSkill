# Chase design detail

Detail for `references/brands/chase.md`, whose front matter holds the token values and component properties. This file holds per-token usage, layout and responsive behaviour, and component nuances beyond that file's summary. Third-party analysis by getdesign.md, not affiliated with Chase; the analyzedBy and license lines are in the main file.

Source pages analyzed: chase.com homepage, personal/checking, personal/mortgage, creditcards.chase.com/sapphire/preferred.

## Colour usage

### Brand and accent

- Chase Blue (`{colors.primary}`) is the single dominant colour: wordmark octagon, sign-in CTAs, primary outlined CTAs, persona-tab indicators, link text, and the full-bleed hero/callout bands anchoring every long page. When a page needs emphasis, it reaches for a band of this colour.
- Press Navy (`{colors.primary-press}`) is the deepest navy, reserved for the pressed state of `button-primary`; contrast strong enough to register on saturated primary.
- Deep Link Blue (`{colors.primary-deep}`) is the muted inline-link variant inside body copy where saturated primary would compete with surrounding type: long disclosure text and footer link columns.
- Tint Blue (`{colors.primary-tint}`) is the light dropdown/hover-tint surface when an interactive dropdown opens or a list row is highlighted.
- Secondary Blue (`{colors.secondary}`) is both text and border colour of the outlined white-fill `button-secondary`; slightly deeper than primary to hold WCAG contrast as a 1px border on white.
- Navy (`{colors.navy}`) covers video-control bars, footer disclaimer bands, and other surfaces needing dark blue without true black.
- Open Green (`{colors.open-green}`) is the second action colour, reserved for "Open now" account-opening CTAs and "Apply as a guest" on credit-card pages. It is distinct from primary on purpose: opening a checking account is a different category of click than signing into one.
- Open Green Deep (`{colors.open-green-deep}`) is the hover-darker variant for tertiary green CTAs. Open Green Press (`{colors.open-green-press}`) is the pressed state of `button-open-green`.

### Surface

- Canvas (`{colors.canvas}`) is the universal page background; every section that is not a primary callout band sits on pure white.
- Surface (`{colors.surface}`) is the card/modal/drawer surface, identical to canvas so cards float on border plus shadow alone, not colour contrast.
- Hairline (`{colors.hairline}`) is the standard 1px border on product cards, table rows, dropdown menus, and search-pill containers.
- Hairline Soft (`{colors.hairline-soft}`) is the slightly lighter divider inside dropdown menus and meta-list separators.

### Text

- Ink (`{colors.ink}`) is headline/body type, faintly cool rather than pure black, softer for long disclosure reading.
- Ink True (`{colors.ink-true}`) is the form-input label colour and the FDIC "NOT FDIC INSURED…" emphasis block.
- Charcoal (`{colors.charcoal}`) is the typed-input value colour, slightly lighter than its label.
- Slate (`{colors.slate}`) is secondary headings and small-card body text on product pages.
- Mute (`{colors.mute}`) is meta text: disclosure paragraphs, footer copy, divider rules.
- Faint (`{colors.faint}`) is the dashed-outline focus ring on inputs and dropdowns, and the default input underline.
- Disabled (`{colors.disabled}`) is disabled CTA text and dimmed links. On-primary is white text on blue/green fills.

### Semantic

- Error (`{colors.error}`) is a rosy, slightly desaturated red for the input-error (and focused) underline and inline validation; it reads as a financial-system error, not an emergency alert.
- Alert (`{colors.alert}`) is the deep destructive red for system-level alerts and account-warning banners.
- Warning (`{colors.warning}`) is banner-icon amber in informational notices and disclosure callouts.
- Success (`{colors.success}`) is identical to open-green; confirmation states reuse the open-account green.

## Typography use map

Sizes, weights, line heights, and tracking are in the main front matter. Open Sans is the whole system, fallback `Helvetica Neue, helvetica, arial`: no display face, editorial serif, monospace, or marketing swap-in. Weight carries hierarchy: 200 hero airiness, 400 body, 600 buttons/product titles, 700 compressed display and emphasis. Resist a second family.

| Token | Use |
|---|---|
| `{typography.display-xl}` | Page hero display on product detail pages, e.g. "We're with you, all the way home" |
| `{typography.display-lg}` | Compressed bold display in tight callout bands; card-rewards numbers |
| `{typography.heading-1}` | Light hero heading on landing pages, the signature airy treatment |
| `{typography.heading-2}` | Section headings, e.g. "Choose what's right for you", "Experience seamless banking" |
| `{typography.heading-3}` | Sub-section headings, modal titles, callout-band headline |
| `{typography.heading-4}` | Product-card headlines, e.g. "Chase Total Checking®" |
| `{typography.heading-5}` | Footer column titles, small-card titles |
| `{typography.body-lg}` | Hero descriptive copy below display headlines |
| `{typography.body}` | Default body; input values, accordion labels |
| `{typography.body-sm}` | Compact copy in cards, feature grids, nav, footer |
| `{typography.caption}` | Captions, footnotes, award badges |
| `{typography.eyebrow}` | All-caps eyebrows above section headings, table-header caps, FDIC badge |
| `{typography.button-lg}` | Large-format hero CTAs |
| `{typography.button}` | Default button type, with the brand's slight wide tracking |
| `{typography.button-sm}` | Compact buttons in cards and toolbars |
| `{typography.link}` | Inline links; inherits surrounding size when smaller |
| `{typography.disclosure}` | Mandatory legal text: FDIC notices, fee disclosures, equal-housing language; drops to 9-11px in regulator footers where space demands |

- Light hero headlines (weight 200) are a brand signature and carry the warmth photography sets up; reserve for hero size only, never below 24px where legibility fails.
- Disclosure type is part of the brand: pages end with 200-400 character paragraphs at disclosure size. Bold uppercase phrases such as "NOT FDIC INSURED · NOT A DEPOSIT…" use weight 700 inside the same block for regulator emphasis.
- Open Sans is open-source (Apache 2.0, Google Fonts), so no substitute is required. For performance swaps, Roboto / Source Sans 3 match metric expectations most closely at body sizes.

## Layout and responsive behaviour

- Base unit 8px, with sub-8px fractional values for tight component padding. Tokens run xxs to section in the front matter.
- Section padding ranges from `{spacing.xxl}` (compact callout bands) to `{spacing.section}` (hero zones, footer top). Card interior padding defaults to `{spacing.xl}`. Standard inline button padding is `{spacing.sm} {spacing.md}`, square-ish, not pill. Grid gutters are `{spacing.lg}` on desktop, `{spacing.md}` on mobile.
- Max desktop content width is about 1140px (Foundation-grid derived). Hero bands span full viewport width with content in the same container.
- Product-card grids: 3 columns at 992px and up, 2 columns 768-991px, 1 column below 768px. Footer link columns: 4 desktop, 2 tablet, single-column accordion below 576px.
- Whitespace is utilitarian, not a marketing flex: sections separate at `{spacing.section}`, cards group at `{spacing.lg}`. Pages are efficiently packed because they surface a wide catalogue (about 6 checking accounts, 3 savings tiers, about 12 credit cards) above the fold. Do not import 100px-plus B2B SaaS section padding; it fights the information density.

| Breakpoint | Width | Key changes |
|---|---|---|
| xs | up to 575px | Single-column stacks; hamburger nav; category tile grid 2 columns |
| sm | 576-767px | 2-column card grids; persona-switcher tabs visible |
| md | 768-991px | 2-column product cards; nav links inline |
| lg | 992-1199px | 3-column product cards; full utility bar (Sign in, Customer service, Schedule meeting, Español) |
| xl | 1200px and up | Hero content reaches max container; 4-column footer |

The site also defines internal breakpoints at 319px, 767px, and 1440px for legacy/app-shell layouts.

- Touch targets: primary and open-green buttons stay 40px-plus tall on mobile; standard padding around button type gives about 36px, and mobile overrides bump to 44px for WCAG AAA. Category-tile icons are 48px square with the label below, a 64px-plus effective hit area.
- Collapsing: the top utility bar (Schedule meeting, Customer service, Español, Search) collapses into hamburger overflow on xs-sm. The persona switcher (Personal | Business | Commercial) stays visible, compressing to text-only chips on mobile. Footer columns become accordions below md. Hero bands keep the full-bleed background; only content padding tightens from section to xxl.
- Images: hero customer photography is 16:9 desktop, art-directed to 4:3 portrait crops on mobile preserving the subject focal point. Card thumbnails are 1:1 squares. The credit-card hero shows the card itself in vertical 3:4; that photograph is the product image, gets dedicated real estate, and is never cropped.

## Elevation

| Level | Treatment | Use |
|---|---|---|
| 0 | No shadow, no border | Page canvas, hero blue bands |
| 1 | 1px solid `{colors.hairline}`, no shadow | Footer columns, dropdowns, table cells |
| 2 | 1px `{colors.hairline}` plus `rgba(0,0,0,0.25)` 0 4px 4px | Product cards, sign-in cards |
| 3 | `rgba(0,0,0,0.2)` 2px 6px 4px, no border | Modals, drawer overlays |

Depth is unusually flat for consumer finance: never stacked shadow layers, never ambient-plus-key combinations, never backdrop-blur scrims. One solid drop gives a card just enough lift without competing with photography. There are no decorative depth effects (gradients, mesh, spotlight glows, parallax); the flat primary band is the only decorative surface and carries no gradient or texture.

## Shapes and photography geometry

Radius values are in the front matter. Intended use: none for hero bands, persona tabs, underline inputs, footer disclosure blocks; xs for default buttons (secondary, open-green), sign-in card, accordion rows; sm for `button-primary` and app-shell sidebar rows; md for product/featured/callout cards and image containers; lg for modals and large image containers; full only for circular icon backgrounds, e.g. the white phone-icon disc inside the hero band.

Known inconsistency in the source: front-matter component entries assign `{rounded.sm}` to signin-card, product-card, product-card-elevated, and featured-product-card, and `{rounded.none}` to accordion-row, where the prose above assigns xs/md/xs respectively. The front matter is preserved verbatim in the main file; treat the prose scale (xs buttons, md cards, lg modals) as the design intent and the front-matter values as the token record, and do not silently harmonise them.

Photography: hero 16:9 desktop / 4:3 mobile, full-bleed, no rounded corners. Product thumbnails 1:1 at md radius. Customer-photo cards on mortgage/checking pages 4:3 at md radius to soften warm imagery. Credit-card product image 3:4 vertical with no chrome; the card's own corners are the geometry.

## Components

No hover states are documented; only default and press/focus states, with variants as separate front-matter entries. Properties are in the front matter; this section records intent and structure.

### Navigation

- `nav-bar`: white top bar, Chase wordmark left, category links centre, Sign-In CTA right; hairline bottom border, about 56px tall.
- `persona-tab` / `persona-tab-active`: Personal | Business | Commercial switcher at the very top. Inactive is ink with no underline; active is primary text with a 2px primary underline.

### Buttons

- `button-primary`: solid Chase Blue for "Sign in", "Apply now", "Get started" (navigational/authentication). Press state `button-primary-press` darkens to press navy.
- `button-secondary`: outlined white fill for "Pre-qualify", "Schedule a meeting", and in some contexts "Apply as a guest"; alternative or lower-commitment actions.
- `button-open-green`: reserved for "Open now" / "Open an account", the most commercially consequential CTA, separated from primary so customers understand it commits them to a legal banking relationship. Press state `button-open-green-press`.
- `button-disabled`: pre-validation or post-submission state, disabled-colour text on canvas.

### Inputs and forms

- `text-input` / `text-input-focused` / `text-input-error`: floating-label, bottom-border-only chrome, no surrounding box. Default underline is faint with charcoal value text. Focus switches the underline to error rosy red (the distinctive focus-as-attention pattern) plus a dashed faint outline ring for keyboard accessibility. Error is identical to focused, plus an inline message below.
- `checkbox`: square 16px, ink-true mark, e.g. "Remember username" on the sign-in card.

### Cards and containers

- `signin-card`: white card inside the hero blue band on landing pages, holding username, password, "Remember username", Sign In, "Use token", "Forgot username/password", "Not enrolled?".
- `product-card`: the product tile in every "Choose your account/card" grid, anchoring the commercial layer. Internal structure: product name (bold blue at top), benefit-bullet list, fee tag, CTA (usually open-green).
- `product-card-elevated`: same chrome plus the 4px shadow, for the "Featured / Most popular" tile in a grid.
- `featured-product-card`: 2px primary border instead of hairline, marking the editorial pick.
- `category-tile`: icon-above-label tile in the "Choose what's right for you" homepage grid (Business, Credit cards, Checking, Travel, Savings, Home loans, Auto, Investments); no border or radius, defined by spacing alone.

### Signature components

- `hero-blue-band`: full-bleed primary section opening almost every page; left headline, body, and green CTA, right-side asset (sign-in card on homepage, illustration on landing pages).
- `callout-blue-band`: shorter mid-page hero variant as a section divider, e.g. "Need a human touch? We'll be your guide"; one white headline line plus an outlined-white CTA.
- `benefit-icon-row`: three- or four-column icon-above-text benefit summary ("Convenience ATMs and branches", "Chase Mobile App", "Card Lock"); Chase-blue line icons about 48px.
- `accordion-row`: expander on credit-card pages ("Explore Additional Benefits"); primary label left, chevron-right right, body paragraph revealed below, hairline bottom border.
- `card-rewards-stat`: large stat callout on card detail pages ("75,000 bonus points", "5x on Chase Travel"); number in display-lg primary, label below in body-sm.
- `award-badge`: small grayscale industry-award badge (NerdWallet, Money, Investopedia), about 96px square, in a horizontal row near the top of card pages.
- `disclosure-block`: dense regulator-mandatory legal block below product cards and at the foot of product pages, set off by hairline top-and-bottom rules rather than a fill.
- `footer-band`: 4-6 link columns, social icons, FDIC/equal-housing badge, final mandatory legal block.
- `fdic-badge`: boxed "Member FDIC · Equal Housing Lender" badge in every footer, eyebrow caps, 1px ink border.

### Links

- `link-default`: inline primary link, weight inherited; body copy and product descriptions.
- `link-deep`: primary-deep inside disclosure blocks, where saturated primary would over-compete with muted type.
- `link-mute`: mute link in footer columns and meta rows where it is one of many.

## Illustrative examples (ex-*)

Auto-derived kit-mirror demonstration surfaces (from `scripts/derive-examples-block.mjs` in the source), not literal Chase components. Each references brand-native primitives so downstream consumers (`/preview-design`, `/generate-kit`) re-skin the same 10 surfaces consistently. The source notes TO_FILL markers would indicate missing primitives; none appear in the recorded values.

- `ex-pricing-tier`: default pricing tier card, product-card chrome on canvas.
- `ex-pricing-tier-featured`: featured tier, polarity-flipped (dark fill/light text in light mode, reversed in dark mode).
- `ex-product-selector`: "What's Included" summary card for SaaS/B2B, not a literal product gallery.
- `ex-cart-drawer`: subscription summary for SaaS/B2B, line items per add-on, not a literal cart.
- `ex-app-shell-row`: sidebar nav row; active state uses primary as the indicator.
- `ex-data-table-cell`: data-table th/td chrome; eyebrow header type over body-sm cells, hairline row borders.
- `ex-auth-form-card`: sign-in/sign-up card reusing feature-card chrome with text-input primitives inside.
- `ex-modal-card`: modal surface, feature-card chrome with elevated shadow.
- `ex-empty-state-card`: empty-state illustration frame with body caption.
- `ex-toast`: toast surface, feature-card shape with medium shadow.
