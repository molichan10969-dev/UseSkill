# Oracle design detail

Detail for `references/brands/oracle.md`, whose front matter holds the token values and component properties. This file holds per-token usage, responsive behaviour, and component nuances beyond that file's summary.

## Colour usage

### Brand and accent

- Oracle Red (`{colors.brand-mark}`) is the masthead wordmark and only the wordmark: never a button, link, border, band, or highlight. Elsewhere red appears only inside photography and logos printed on product hardware.
- Action Charcoal (`{colors.primary}`) fills every primary action. It is warm rather than neutral and a clear step lighter than `{colors.ink}`, so a filled button reads as an object rather than a block of text. `{colors.primary-pressed}` is its active state.
- On Primary (`{colors.on-primary}`) is the label on a filled action and the text colour on every inverted surface.
- Gold Rule (`{colors.accent-gold}`) is a 40 × 4px bar under the hero headline on every product page, the system's one piece of ornament.
- Gold Tab (`{colors.accent-gold-soft}`) is a paler gold, 5px tall, marking the selected item in the dark product sub-navigation.

### Surfaces

The surface set is a numbered ladder whose rungs are close enough that a band change reads as a shift in light rather than a new panel.

- Canvas (`{colors.canvas}`): masthead, footer, content cards, brightest section bands.
- Canvas Soft (`{colors.canvas-soft}`): the most common product-page section fill, one barely perceptible step off white.
- Canvas Tint (`{colors.canvas-tint}`): supporting sections and the contact hero.
- Canvas Warm (`{colors.canvas-warm}`): the warmest, most-used tint; carries the corporate index page almost end to end and every product hero band.
- Hairline (`{colors.hairline}`): tile and disabled-control border, last neutral rung before the dark end.
- Divider (`{colors.divider}`): the 2px vertical rule separating the contact page's channel columns.
- Field Border (`{colors.field-border}`): 1px border around the masthead search field, one clear step darker than `{colors.hairline}` so an input reads as interactive against a card that merely reads as a container.
- Ink Deep (`{colors.ink-deep}`): dark end of the ladder, full-width band behind the product sub-navigation.

### Text and semantic

- Ink (`{colors.ink}`) is every heading and body line: warm near-black, never pure black, which keeps the very light 300-weight display sizes from looking harsh.
- Link (`{colors.link}`) is a deep teal-blue for inline links in body copy and channel columns, set without an underline at the same size and weight as surrounding text; colour alone carries the affordance.
- On dark bands text inverts to `{colors.on-primary}` with no intermediate tone: one text colour per polarity.
- Focus (`{colors.focus}`) is declared once and applied identically on light and dark surfaces, so a keyboard user sees the same ring everywhere.
- Error (`{colors.error}`) covers validation messaging and error field text.
- Disabled Ink (`{colors.disabled-ink}`) labels a disabled control, paired with a `{colors.canvas-soft}` fill and `{colors.hairline}` border.

### Band colours

Chromatic colour enters only as a full section band, never as a control, card, or border.

- Band Teal (`{colors.band-teal}`): pale teal strip, roughly 120 to 160px tall, breaking a run of neutral sections.
- Band Forest (`{colors.band-forest}`): deep green band carrying white text and a multi-column link list, around 390px tall.

## Typography use map

Oracle Sans is a variable humanist sans with open apertures and a slightly squared construction; its axis is exercised hard, from the 350 declared base to 800 headings and 300 corporate display. Georgia's bracketed serifs and ball terminals read as distinctly bookish next to the sans beneath it, and its explicit Georgia-led stack renders as Georgia on virtually every machine rather than falling back. Consolas is declared for monospace and never appears in page chrome. Substitutes and the line-height/tracking principles are in the main file.

Sizes, weights, and line heights are in the main front matter; letter spacing is 0 on every role, with no tracked-out eyebrow, tightened display line, or small-caps label at any size from 12px to 56px.

| Token | Use |
|---|---|
| `{typography.display-serif-xl}` | Product hero headline, Georgia |
| `{typography.display-serif-lg}` | Major section headline, Georgia |
| `{typography.display-serif-md}` | Product page headline and section headline, Georgia |
| `{typography.display-sans-lg}` | Corporate index section headline, Oracle Sans Light |
| `{typography.display-sans-md}` | Corporate index page headline, Oracle Sans Light |
| `{typography.heading-xl}` | Product section heading |
| `{typography.heading-lg}` | Section and channel-column heading |
| `{typography.heading-md}` | Sub-section heading |
| `{typography.heading-sm}` | Card heading |
| `{typography.heading-card}` | Corporate index card heading |
| `{typography.lead}` | Standfirst paragraph under a hero |
| `{typography.body}` | Product page running copy and links |
| `{typography.body-loose}` | Corporate index running copy, at the declared base weight |
| `{typography.body-strong}` | Emphasised list item and inline lead-in |
| `{typography.label}` | Button label |
| `{typography.label-strong}` | Navigation tile label |
| `{typography.caption}` | Footer links and fine print |

## Layout detail

- Base unit 8px, though working steps are finer at the small end and jump hard at the large end. Token values are in the main front matter.
- `{spacing.section}` (48px) is the universal rhythm constant: every full-width section on every page is padded `48px 0`, giving the band stack its regularity.
- `{spacing.xxxl}` is the grid gutter and corporate index card interior; `{spacing.xxl}` is the product card interior.
- Button padding is a fixed `10px 16px` everywhere; headings carry an 18px bottom margin.
- Outer container 1744px maximum with a 72px side gutter; context container 1600px maximum for content inside a band; minimum container 272px, the floor the layout collapses toward on the narrowest phones.
- Grid gap 32px between columns: corporate index tile row, channel columns, product card grids.
- Masthead 85px tall, full width, white. Product sub-navigation 64px, full width, sticky. Footer 105px, full width, white.
- Sections are full-bleed and square-cornered; the container constrains only the content inside them, never the band itself.
- Whitespace makes the tonal ladder legible: adjacent bands can differ by as little as four or five points of lightness, so each needs vertical room to register as a separate region, hence uniform 48px section padding and a 160px teal strip given an entire band. Inside a band the opposite applies: content packs into a 1600px column with 32px gutters and tight card padding, so the outer rhythm reads as structure rather than emptiness.

### Breakpoints

| Name | Width | Key changes |
|---|---|---|
| Small mobile | ≤ 450px | Single column throughout; masthead collapses to hamburger, wordmark, and icons; tile row stacks |
| Mobile | 451–600px | The system's heaviest breakpoint: sub-navigation becomes a scrolling strip, card grids go 1-up, hero type drops to its floor |
| Tablet | 601–770px | The second heaviest: grids go 2-up, search field collapses to an icon, channel columns stack and lose their dividers |
| Laptop | 771–974px | 2-up and 3-up grids, side gutters tighten from 72px toward the container minimum |
| Desktop | 975–1344px | Full multi-column grids, sub-navigation shows all items inline |
| Wide | 1345–1744px | Content reaches the 1600px context cap; bands continue full-bleed |
| Ultra-wide | ≥ 1744px | Outer container caps; surplus width is absorbed by the band fills on either side |

### Touch targets

`{components.button-primary}` stands 37px tall at its 10px vertical padding and 14px label, under the 44×44 WCAG AAA minimum, and relies on surrounding margin for comfortable tapping. `{components.text-input}` (roughly 46px), `{components.product-subnav}` (64px), and `{components.nav-tile}` clear it comfortably. For rebuilds, raising the button's vertical padding to 14px brings it to 45px without changing any other value in the system.

### Collapsing strategy

The masthead changes most: at desktop it carries a hamburger, the wordmark, a wide search field, and three utility icons; below tablet the search field collapses to an icon while the rest holds position. The product sub-navigation keeps its full-bleed band at every width and becomes a horizontally scrolling strip rather than wrapping, so the active `{components.subnav-active-bar}` stays visible. Card grids step 4-up to 3-up to 2-up to 1-up across the ladder. Contact channel columns drop their `{colors.divider}` vertical rules when they stack, since a vertical rule between stacked blocks reads as a mistake. Section padding holds at `{spacing.section}` far longer than most systems would keep it, compressing only at the mobile breakpoints.

### Image behaviour

Photography is full-bleed inside its container and square-cornered when it fills a band, takes `{rounded.md}` inside a product card, and `{rounded.xl}` when it fills half of a corporate index content card. Video thumbnails carry a circular `{components.play-button-circular}` overlay. The contact hero uses a cut-out photographic strip with a soft feathered lower edge rather than a hard crop. Decorative pattern overlays, fine topographic contour lines and large open swirls, sit behind hero content at very low contrast and are treated as part of the band fill rather than as images.

## Elevation levels

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat fill on the neutral ladder | Every band, section, nav, and footer, the default |
| 1 | One rung up or down the ladder | Cards on a tinted band, the dark sub-navigation strip |
| 2 | 1px `{colors.hairline}` border | Navigation tiles and disabled controls |

No shadows at all: not on cards, the sticky sub-navigation, the masthead, or modals. A white card on a `{colors.canvas-warm}` band reads as raised because it is lighter; an `{colors.ink-deep}` sub-navigation reads as a distinct plane because it is far darker. Where two surfaces sit on the same rung, a 1px `{colors.hairline}` border separates them.

No gradients in page chrome. The only tonal transitions are the feathered lower edge of a cut-out hero photograph and the angled diagonal ending some hero bands, and both belong to the image, not the surface.

Hero bands carry very low-contrast pattern overlays, dense topographic contour lines on one product page and large open swirls on another, drawn a point or two off the band fill. They read as texture rather than image and keep a large area of `{colors.canvas-warm}` from feeling empty. Some hero bands end on an angled diagonal rather than a horizontal edge, letting the following band cut up into them.

## Radius use map

| Token | Use |
|---|---|
| `{rounded.none}` | Every band, section, masthead, sub-navigation, and footer |
| `{rounded.xs}` | Every button and anchor styled as a button |
| `{rounded.sm}` | Masthead search field and small column items |
| `{rounded.md}` | Product page cards and media frames |
| `{rounded.lg}` | Corporate index navigation tiles |
| `{rounded.xl}` | Corporate index content cards and their inner stat panels |
| `{rounded.full}` | The circular video play control |

The scale is fine-grained at the small end, with 4, 6, and 8 all in active use, each assigned to a different control family: buttons, fields, cards. The two large steps are template-specific, not interchangeable: corporate index uses 15px throughout, product pages use 8px, so a card's radius tells you which template you are on. 15px is a deliberate oddity; 16px would be conventional and the system consistently uses 15.

Images inside product cards take `{rounded.md}`; images filling half a corporate index card take `{rounded.xl}`; full-band photography is square-cornered. Aspect ratios are not fixed: video thumbnails run roughly 16:9, hero photography is a wide strip, card imagery fills whatever the card gives it. The system never crops to a circle except for the play control.

## Component nuances

Properties are in the main front matter; every component documents its Default state, variants as separate entries.

### Masthead and navigation

- `masthead`: full width, identical on every page; carries a hamburger, the wordmark, a wide search field, and three utility icons.
- `logo-wordmark`: the only appearance of red in the interface.
- `text-input`: the masthead search field; a leading icon is inset with 48px of left padding.
- `product-subnav`: sticky full-bleed strip below the masthead on a product page, holding that product's section links.
- `product-subnav-light`: same strip in light polarity, active item marked by an ink underline instead of a gold bar.
- `subnav-active-bar`: marks the selected item in the dark sub-navigation.

### Buttons

Every button is `{rounded.xs}` with `10px 16px` padding and a `{typography.label}` label; only fill and border change between variants.

- `button-primary`: the primary action everywhere, frequently marked up as an anchor rather than a button element.
- `button-primary-pressed` and `button-primary-disabled`: identical geometry, pressed fill and disabled pairing respectively.
- `button-secondary`: transparent outlined companion, always paired to the right of a primary.
- `button-tertiary`: borderless tonal variant whose fill is an 8% wash of `{colors.ink}` over whatever surface it sits on, reading as a soft block rather than a defined edge.
- `button-primary-inverse`: primary action on a dark band; polarity flips rather than colour changing.
- `button-secondary-inverse`: transparent with white text and border on dark surfaces.

### Bands and sections

All band variants are full-bleed, square-cornered, and padded `48px 0`; they differ only in fill.

- `hero-band`: opens every product page, carries a low-contrast pattern overlay, frequently ends on an angled diagonal.
- `hero-eyebrow-rule`: directly under the hero headline; the system's only ornament.
- `section-band-white`, `section-band-soft`, `section-band-tint`, `section-band-warm`: the four neutral rungs. A page is built by alternating them; the shift between adjacent rungs is deliberately small.
- `section-band-teal`: short chromatic strip interrupting a long neutral run.
- `section-band-forest`: the one deep colour band, white text and a multi-column link list.

### Cards and media

- `content-card`: corporate index workhorse, a wide card holding a headline, copy, a primary action, and a half-width image.
- `stat-panel`: tinted block nested inside a content card, holding a short bulleted list of figures.
- `product-card` and `product-card-warm`: product page equivalents at the smaller radius; the warm variant is used when the card sits on a white band.
- `nav-tile`: row of eight product entry tiles below the corporate index masthead, grouped under two light sans labels.
- `media-frame`: frame around an embedded video or product screenshot.
- `play-button-circular`: the only circular element in the system.

### Content, links, footer

- `channel-column`: three-up group on the contact page; each column holds a thin outline icon, an 800-weight heading, a short paragraph, and a `{components.link-inline}`, separated by full-height vertical rules.
- `link-inline`: no underline, same size and weight as surrounding copy.
- `footer`: a single horizontal row of fine-print links above a row of social icons. No rule, no fill change, no column structure.
- `footer-link`: set in ink rather than `{colors.link}`, which keeps the footer quiet.

## Illustrative examples

These ten surfaces are kit-mirror demonstrations, not components found on the brand's own pages. Each is composed from the primitives so downstream consumers re-skin the shapes this system actually uses: the square `{rounded.none}` band, the `{rounded.xs}` button, the `{rounded.md}` card, and a neutral ladder separating surfaces by tone and a hairline rule instead of shadow. Properties are in the main front matter.

- `ex-pricing-tier`: default tier card, CTA from `{components.button-secondary}`.
- `ex-pricing-tier-featured`: polarity-flipped to the action charcoal, the same inversion `{components.section-band-forest}` performs, CTA from `{components.button-primary-inverse}`.
- `ex-product-selector`: what's-included summary card one rung up the ladder, rows borrowing `{components.nav-tile}` chrome.
- `ex-cart-drawer`: subscription summary, line items separated by the same warm rule `{components.channel-column}` uses between columns.
- `ex-app-shell-row`: sidebar nav row, active state marked by the action charcoal, the system's only emphasis fill.
- `ex-data-table-cell`: header one rung up the ladder, rows divided by a hairline.
- `ex-auth-form-card`: sign-in card, inputs taking the `{components.text-input}` treatment.
- `ex-modal-card`: modal bounded by its hairline rule alone, no shadow.
- `ex-empty-state-card`: empty-state frame one rung up the ladder, padded to the section rhythm.
- `ex-toast`: toast on a white surface bounded by a hairline instead of an elevation.
