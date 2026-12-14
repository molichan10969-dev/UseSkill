# Basecamp design detail

Detail for `references/brands/basecamp.md`, whose front matter holds the token values and component properties. This file holds usage, derivations, responsive behaviour, and component nuances beyond that file's summary. Third-party analysis by getdesign.md, not affiliated with Basecamp; source and license lines are in the main file.

## Colour usage and derivations

### Brand and accent

- Basecamp Blue (`{colors.primary}`) is the only action colour: nav signup pill, in-page trial buttons, inline and footer links, the video-tour CTA, and the solid closing CTA panel. Nothing decorative is painted in it.
- `{colors.on-primary}` is white text and icons on every blue surface.
- Marker Yellow (`{colors.highlight}`) sits behind key phrases inside customer quotes: full-bleed rectangle, no radius, ink text at `{typography.body-strong}`.
- Marker Purple (`{colors.highlight-dark}`) is the dark-mode substitution; the highlight token repoints here so emphasis survives without glaring.
- Signal Orange (`{colors.orange}`) is the recommended-tier badge on the pricing selector: one badge, one page.
- Signal Red (`{colors.red}`) caps a class date badge and colours the star glyphs in the testimonial grid.
- Status Green (`{colors.green}`) is the operational status dot in the footer, deliberately never a button or heading.

### Surfaces

- Mint (`{colors.canvas}`) is the default page tint. Lilac, Peach, Sky, Rose, and Neutral are sibling tints; any one may carry a page and components are unaffected.
- Sheet (`{colors.surface}`) is white, for every card, panel, badge, and paper stack above the canvas.
- Tinted Sheet (`{colors.surface-tint}`) is ink at 5% over white: the quiet quote card on the pricing page.
- Selected Sheet (`{colors.surface-selected}`) is blue at 7.5% over white: the chosen row in the pricing selector.
- Flag Wash (`{colors.surface-flag}`) is blue at 12.5% over white: fill behind the quieter of the two tier flags.
- Off White (`{colors.off-white}`) fills the pricing detail panel and is the primary text colour in dark mode.
- Hairline (`{colors.hairline}`) is ink at 10% over white, drawn as a 1px rule between FAQ rows; it is the only divider in the system.
- Ring (`{colors.ring}`) is black at about 6% over white: the 1px inset ring that outlines cards instead of a border.

### Text and semantic

- Ink (`{colors.ink}`) is every heading and body sentence, a desaturated blue-black, never pure black.
- Ink Muted (`{colors.ink-muted}`) covers secondary lines, sub-captions, and disabled feature rows.
- Ink Deep, Ink Deeper, and Ink Deepest are respectively the elevated card surface, intermediate panel surface, and page canvas in dark mode.
- Black (`{colors.black}`) is never a text or fill colour; it exists solely as the base of every shadow, always at 4-50% alpha.
- Error (`{colors.error}`) shares the signal red used on excluded-feature markers in the pricing panel. Success is `{colors.green}`, the status indicator.

## Typography use map

Sizes, weights, line heights, and tracking for each token are in the main front matter, resolved at a 1440px viewport.

| Token | Use |
|---|---|
| `{typography.display}` | Page h1 |
| `{typography.heading}` | Section h2 |
| `{typography.subheading}` | Sub-section h2 |
| `{typography.title}` | Inline links, plan names, footer links |
| `{typography.body-lg}` | Question-list rows |
| `{typography.body-md}` | FAQ questions, path narrative |
| `{typography.body}` | Default prose, quotes |
| `{typography.body-strong}` | Highlighted phrases, hero link list |
| `{typography.button-md}` | Page and signup buttons |
| `{typography.button-sm}` | Nav buttons |
| `{typography.label}` | Tier flags |
| `{typography.caption}` | Quote attribution |
| `{typography.micro}` | Badge caps, date-badge month |
| `{typography.numeral}` | Date-badge day number |
| `{typography.mono-caps}` | Attribution name, uppercase |
| `{typography.mono-sm}` | Attribution company |
| `{typography.mono-control}` | Carousel arrows |

## Layout detail

### Spacing interiors

Spacing is em-relative, anchored to the fluid root size, so every gap scales with the viewport in lockstep with type and the page never re-tunes rhythm at a breakpoint. `{spacing.xxl}` (exactly 6em) is the page gutter on every page analysed: horizontal inset of `{nav-bar}`, top padding of the intro block, and all four sides of `{footer}`. Card interiors run much tighter: `{quote-card}` at 36.5714px, `{cta-panel}` at 25.71px, `{plan-row}` at 15.2381px with a 40.7619px left inset to clear the radio control.

### Grid and container

Content sits in a centred column inset by `{spacing.xxl}` from each edge. Two grids recur: a four-up testimonial grid of 286px cells, and a two-column prose layout that pins a bold heading in the left column against a body column on the right. The heading column is narrower, set at `{typography.heading}`, while the right column runs at `{typography.body}`; the imbalance makes the page scan as questions and answers.

The pricing selector inverts the usual tier grid: one sheet split into a radio list on the left and a single detail panel on the right, with only the right edge rounded, so the two halves read as one object.

Space separates arguments rather than decorating: section gaps are large, up to `{spacing.section}`, intra-component spacing is tight, so each block is a dense paragraph of thought with a long pause after it. Nothing is centred except the pricing and paths page headers; body prose is left-aligned and ragged right.

### Responsive breakpoints

| Name | Width | Key changes |
|---|---|---|
| Small phone | 22.5em (360px) | Baseline single column; nav collapses to logo plus signup pill |
| Phone | 23.4375em (375px) | Hero link list spacing adjusts |
| Large phone | 25em (400px) | Testimonial grid remains 1-up |
| Phablet | 30em (480px) | Testimonial grid moves to 2-up |
| Tablet | 48em (768px) | Two-column prose engages; pricing selector splits into list plus panel |
| Desktop | 64em (1024px) | Testimonial grid reaches 4-up; full `{spacing.xxl}` gutters apply |

Breakpoints are in `em`, responding to the user's font-size preference rather than raw device pixels. Because type is fluid, these breakpoints reorganise layout only; no font size is redefined at any of them. The system also branches on capability: `(pointer: coarse)` and `(hover: none)` adjust touch affordances, `(prefers-reduced-motion: reduce)` disables scroll and carousel motion, and `(prefers-color-scheme: dark)` switches the palette.

### Touch targets and collapsing

`{button-primary}` and `{button-text}` are 36px tall, below the 44px WCAG AAA target, but sit in the desktop nav where pointer input is assumed. Touch-facing CTAs are correctly sized: `{button-signup}` is 50px tall and `{cta-panel}` is a 286x96px tap area. Under `(pointer: coarse)` pad nav controls to at least 44px; the row has vertical room within the 76px `{nav-bar}`.

The nav never becomes a hamburger: wordmark, `{button-text}`, and `{button-primary}` survive at any width by dropping the gutter. Two-column prose stacks heading above body below 48em. The testimonial grid steps 4 to 2 to 1. The pricing selector stacks its radio list above the detail panel, at which point `{plan-panel}`'s right-only radius should become a full radius so the stacked panel does not read as a severed half.

### Images

Product screenshots sit in `{product-figure}` with no border, letting the shadow ring frame them. Journey thumbnails in `{path-thumb}` are fixed-ratio squares in a horizontally scroll-snapped row with `{carousel-control}` arrows; content overflows deliberately rather than wrapping. Illustrative diagrams inside `{path-sheet}` are inline SVG, scaling with the sheet rather than resampling. There is very little photography: screenshot content is presented at natural aspect ratio and never cropped to a fixed ratio, avatars are small circles, and video CTAs pair a landscape thumbnail with an inline label inside one blue `{video-trigger}` surface, the image inset within the button rather than above it.

## Elevation detail

| Level | Treatment | Use |
|---|---|---|
| 0 | Canvas tint, no shadow | Page background |
| 1 | 1px inset ring at about 6% black plus five-stop shadow ramp at 4% | `{product-figure}`, resting cards |
| 2 | 1px inset ring at about 11% black plus the same 4% ramp | `{date-badge}` |
| 3 | Five-stop shadow ramp at 10%, no ring | `{video-trigger}`, `{cta-panel}`, `{button-signup}` |
| 4 | Five-stop ramp at 5%, softened | Intro media frame |
| 5 | Five-stop ramp escalating 10% to 50% | Play control on video surfaces |

The paths page stacks two or three offset white sheets behind the active `{path-sheet}`, a physical paper-stack effect with no shadow beyond each sheet's own. It is the only illustrative depth device, earning its place by matching the page's subject: a sequence of documents. The dotted meander line connecting tool icons inside the sheet is a stroke, not an image, so it inherits `{colors.ink}` and adapts to dark mode.

## Radius use map

Exact values are in the main front matter. The px scale looks irregular but is regular in em: a 15.2381px button lands at 5.71428px radius, a 17.1432px button at 6.4287px, and a 17.1432px surface using the full `0.75em` lands at 12.8574px.

| Token | Use |
|---|---|
| `{rounded.none}` | `{highlight-mark}`, `{faq-row}`, `{path-thumb}`, `{carousel-control}`, `{date-badge-header}` |
| `{rounded.xxs}` | `{plan-badge}`, `{plan-badge-dim}` |
| `{rounded.xs}` | Inline images |
| `{rounded.sm}` | `{button-primary}`, `{button-text}`, `{product-figure}` |
| `{rounded.md}` | `{button-page}` |
| `{rounded.lg}` | `{date-badge}`, `{plan-row}`, `{plan-row-selected}` |
| `{rounded.xl}` | `{button-signup}` |
| `{rounded.xxl}` | `{video-trigger}`, `{quote-card}`, `{plan-panel}`, `{path-sheet}` |
| `{rounded.xxxl}` | `{cta-panel}` |
| `{rounded.full}` | Circular status and control glyphs |

## Component nuances

Every component documents its Default state only; `{plan-row-selected}` is a separately extracted variant with its own front-matter entry. Properties are in the front matter; what follows is behaviour and intent.

### Buttons

- `button-primary`: nav signup pill and the canonical action.
- `button-page`: in-page trial and conversion CTAs on pricing and paths pages.
- `button-signup`: large signup CTA with a leading icon; deliberately asymmetric padding reserves room for the icon on the left. Elevation level 3.
- `button-text`: quiet sign-in beside `button-primary`, transparent over the canvas.
- `carousel-control`: transparent arrows stepping journey thumbnails, set in Berkeley Mono so glyphs match the face's metrics rather than being icon fonts, padding on the leading edge only.

### Cards and containers

- `cta-panel`: occupies one testimonial grid cell at elevation level 3; the overflow action is a full colour block, not a "read more" text link.
- `video-trigger`: tour CTA pairing thumbnail with label at elevation level 3; zero padding is structural, thumbnail flush to the left edge.
- `product-figure`: screenshot frame with no border and no padding; the elevation-1 ring supplies the edge.
- `date-badge`: class-schedule date chip at elevation level 2, day number in `{typography.numeral}`.
- `date-badge-header`: month cap inside `date-badge`, square-cornered against the rounded shell so it reads as a printed band, not a nested pill.
- `quote-card`: single customer quote on the pricing page, elevation level 1.
- `testimonial-cell`: homepage grid cell separated from its neighbours by grid spacing alone; attribution uses `{typography.caption}`.
- `path-sheet`: large white document on the paths page, two or three offset copies behind it suggesting a sheaf of paper.
- `path-thumb`: journey thumbnail in the scroll-snapped selector, name in `{typography.mono-caps}` with company in `{typography.mono-sm}` beneath; the selected item is distinguished by a drawn frame on its inner figure, not a background change.

### Inputs and forms

- `plan-row`: selectable tier implemented as a label wrapping a native radio; large left inset clears the control.
- `plan-row-selected`: adds a 1px inset ring at about 7% black; the barely-there tint suits a form that expects one obvious answer.
- `plan-badge`: recommendation flag; smallest radius in the system, barely a softened corner, so it reads as a printed tag rather than a pill.
- `plan-badge-dim`: advisory flag styled down from `plan-badge`, a 12.5% wash of primary with matching text. Same shape, two very different volumes.
- `plan-panel`: detail pane with selected tier's price and features; rounding on right corners only, fusing with the radio list into a single sheet.
- `faq-row`: expandable pricing question; rows separated by the system's only true border, a 1px `{colors.hairline}` rule.

### Navigation and footer

- `nav-bar`: transparent over the canvas, wordmark left, `button-text` plus `button-primary` right; it scrolls away because the design does not assume you need the nav while reading.
- `footer`: transparent over the canvas, blue links at `{typography.title}` followed by a legal row.

### Signature components

- `highlight-mark`: the defining component, full-bleed against the text it marks.
- `link-intro`: each hero row is a link followed by a dash and a plain-language gloss.

## Illustrative examples

The `ex-*` front-matter entries are kit-mirror demonstration surfaces, not brand-native Basecamp components: standard SaaS patterns re-skinned with Basecamp primitives, every property resolving through a brand token, so consumers building these screens shape them against this document rather than a generic default.

- `ex-pricing-tier`: default pricing tier card, a white sheet on the page tint taking `quote-card` chrome.
- `ex-pricing-tier-featured`: promoted tier polarity-flipped to an ink fill with light text, inverting in dark mode.
- `ex-product-selector`: what's-included summary card, since Basecamp sells subscriptions rather than variant goods.
- `ex-cart-drawer`: subscription summary with hairline-ruled line items, not a literal cart.
- `ex-app-shell-row`: sidebar nav row, active state marked by a primary-coloured indicator.
- `ex-data-table-cell`: caption-weight headers over default body cells.
- `ex-auth-form-card`: sign-in card reusing `plan-row` chrome for fields and `button-page` for its action.
- `ex-modal-card`: modal dialog on `quote-card` chrome, lifted to elevation level 3.
- `ex-empty-state-card`: empty-state illustration frame on a white sheet.
- `ex-toast`: toast surface at `quote-card` shape with the level-3 shadow ramp.
