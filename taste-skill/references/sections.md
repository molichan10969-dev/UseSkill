# Sections

A page is built from its kind's plan; a deal changes the parts a template would fix. Every id has a
recipe in `sections-library.md`. The kind and what it may carry: `SKILL.md` sections 1 to 3 and
`effects-usage.md`. Heights and edges: `layout-v4.md`.

## 1. Plan in screens

Write the plan before building: line 1 the kind, line 2 the deal, then one line per section: its
id, its one idea, its picture, its screens (1 or 2, from the content height: `layout-v4.md`
section 2) and, on tech, the section that holds the effect, the scene or a moment.

- **Every section shows the real thing:** a photograph, a portrait, real icons, the client's UI, a
  diagram card or (tech only) the effect. A section without a picture is allowed only for a price
  list, an FAQ, a specs table, a booking form or a dealt statement moment's own section, once each,
  and two picture-less sections are never neighbours (the short page with no photograph, its
  statement hero, its statement moment and its one section, is the one exception, section 4). A quote needs a face or merges into the section above. The picture takes a real share:
  half a tile or more, 50/50 in a split, a whole screen as a layer. The close is its own picture (a
  photograph, the big button or the name set wide).
- **One object never carries the page** (in testing: a robot arm in six sections and a game's
  salvage rig in six, each "one object six times", both capped at 4 to 4.5). The object shown whole
  (the product's photograph, a game's key art) leads the hero and **at most two
  more sections**; every other picture section is carried by another kind of visual the brief
  supports, from its row below, no kind more than twice. A new angle, a recolour or a crop of the
  whole is the object again; a use photograph counts as use only when its setting fills the frame
  (the bench, the street, the room, half the picture or more; the object one thing in it). Write
  each plan line's kind; three object lines at most.

  | Kind | the object whole: hero + 2 | carries the other sections |
  |---|---|---|
  | Software | the `app-frame` | UI fragments of its subject on cards, a diagram card, real tool icons, a type moment, a named quote with its face, the effect or scene |
  | Gaming | the client's key art (none: the setting's photograph under the game's name) | the world (in-engine shots, else photographs of its setting), the crew at work (the client's screenshots), the trailer frame, the screenshot strip, a type moment, the real platform marks |
  | Tech hardware | the product (photograph, the client's CAD render; a render only when the brief asks for 3D) | its use (the device at a bench or in its place), parts close up, the motion video frame, a diagram card held still, a type moment (one figure set large), a context photograph of the trade (a workshop, a lab) |
  | Product | the product (photograph; a render only when the brief asks for 3D) | its use (loaded, carried, at home), people with it, close-ups of its parts, a diagram card held still, a type moment, a context photograph of where it lives |

- **The client's own assets get designed slots.** When the brief says the client has a trailer,
  key art, in-engine screenshots, CAD renders, an exploded model or a motion video, each gets a slot
  that reads finished now: the frame at the file's final ratio, holding a stand-in photograph (a
  kept live-search frame of the game's setting or of the product's kind in use, `photos.md`; a kit
  render still only when the brief asks for 3D), named in a comment for the client's file, never an
  empty, grey or broken frame and never a line saying the file is missing. The slots
  (`sections-library.md`, client-slots): the **trailer or motion video frame** (a real `<video>`
  with a stand-in poster, and a play control only when there is a page or file to play), the **screenshot strip** (three to five
  stand-in photographs of the setting, framed like captures), the **CAD or render frame**, the **exploded
  frame**; key art fills the hero's stage. The report lists every slot, its file and its stand-in.
- **One idea per section,** one h2, one action at most besides the main one (a pair only in the
  hero, or where a product needs "compare" beside "buy"). A two-screen section holds one list, table
  or form, or one idea in two groups, never two ideas.
- **The main action** reads the same, word for word, in the nav, the hero, the close (or the
  booking) and the phone bar, and nowhere else as a filled button (a place whose action is Get
  directions keeps it out of the nav, section 4).
- **Merge short blocks:** a quote, logo row, stat row or FAQ that alone would hold under 495px (464
  at 390) goes into the section above as its last element, 64 to 96px under its content, with no
  heading or ground of its own. An FAQ that reaches 495px with its answers open is its own section.
- **Repeats:** a card layout (2x2, bento, three cards, split card, open tiles) at most twice a page;
  neighbours never share a layout; on software, product and service a calmer section (quote, prices,
  FAQ) after at most two visual ones, and the back third of the page calm before the close. Repeat
  the section scaffold (head, padding, ground logic) so it is learned once.
- **Proof as small exact objects,** only from the brief: a named quote with a face, a footnoted
  figure, press lines, a rating line, real customer logos with permission. No row of big stat
  numbers, no filler stat strips, no check-icon lists, no customer-logo wall.
- **Two boxes deep at most:** a card and its picture panel, or a panel and its UI. A card whose
  panel holds UI drops its box (`.card--open`) or runs the panel flush (`.panel--flush`).
- **One page, real links:** every nav word, button and footer link goes to an `#id` on the page, the
  logo to `#top`. The main action goes where it is done: the booking form's or the order section's
  id, `#visit` (the visit block) for Get directions, or, when the page has no form or booking system,
  a `mailto:` on `.example` (`copy.md`). Never `#contact` from outside the footer: `footer.closing`
  carries that id, and the checker WARNs a link that lands in the footer. Privacy, Terms and
  Imprint go to small pages you write (Imprint only when the brief gives the company's own details),
  or are left out. Never `/contact`, `/[page]` or a bare `#`.
- **At 390** the page keeps the desktop's grounds, photographs and order, each photograph after
  its text.
- **At 768 and 820** (the judges' tablet, held upright) plan the screens again: each section's
  stacked content within its screens (832px a screen at 768x1024), else two screens there or less
  that stacks; the first screen ends on a whole picture or a clear bleed (`layout-v4.md` sections 2
  and 3). Write the tablet count on the plan line when it differs ("2 at 768").

## 2. The deal

Deal the parts a template fixes from your kind's lists, never by taste:

```bash
node -e "for(const l of process.argv.slice(1)){const o=l.split('|');console.log(o[Math.floor(Math.random()*o.length)])}" "<nav>" "<footer>" "<close>" "<rhythm>" "<buttons>" "wordmark|initial|arc|ring|stack|dots"
```

The hero comes from `assets/layout/deal.mjs` and the pairing from `start.mjs` (`layout-v4.md`),
never from this line; a place takes the place hero. Write the results on plan line 2 and in the
comment at the top of `<body>`, and build exactly those. Deal one part again only when its recipe's
"use" does not fit. With no photograph to show, these dealt parts do not fit, and each is dealt
again from its own list without them, never drawn: `nav-cards` (and any nav panel of photograph
cards) to `nav-split` with no panel, or `nav-centre`; `close-photo` to the head row of `close-word`
without the name (the h2 and one line on the left, the main button on the right, both on the
`.wrap` lines); `media-band` to `space` (a game without art keeps it: a photograph of its setting is the layer); a place's hero to the `statement` hero on `.ground-brand`.
Write the change and its reason on plan line 2.

- **Nav** (one fixed, opaque bar on the `.wrap`; `system.md`): `nav-mega` (link columns and one
  picture card in the panel), `nav-cards` (three or four picture cards), `nav-centre` (the words in
  the middle), `nav-split` (the words left, the name in the middle). `nav--tone` puts the bar on the
  inverse ground (tech only).
- **Footer** (`footer.closing` row 2): `footer-columns`, `footer-dark`, `footer-statement` (the lit
  ground, tech only), `footer-visit` (a place or a service with a door).
- **Close** (`footer.closing` row 1): `close-type` (the h2, a line, the big button across the
  `.wrap`), `close-photo` (the head row, then the client's photograph down to the links),
  `close-word` (the h2 and the button, then the name set across the `.wrap`).
- **Rhythm:** `dark-band` (one `.ground-inverse` section at the page's middle or later, holding the
  strongest visual), `media-band` (one full-width photograph layer section mid-page, never on a
  place), `surface-pairs` (one `.ground-surface` band of one or two sections), `space` (one ground,
  sections parted by space only), `brand-band` (product: one section in the brand's own colour,
  `.ground-brand`, in the second half). No hairline rhythm.
- **Buttons** on `<html data-buttons>`: `solid`, `pill`, `tonal`, `arrow`, `block`.
- **Mark** beside the name in the nav and footer (`system.md`); a client's own logo replaces it.

## 3. The plans

Optional parts in brackets; each list is the order on the page. Tell it as a story: say what it
does, show it, prove it, let people explore. Tabs only on software, click only. The full plan for
the kind you are building is in its detail file (Detail Files, below); read it before planning.

**Software** (and AI, developer tools, fintech). nav, hero, [logo-row docked in the hero],
**app-frame** (the product big, section 2 or 3), two or three feature sections in different
layouts, [integrations diagram card; integrations-grid only for 9 or more listed tools],
[quote-stat or customer-proof-row from the brief; with neither, pricing or the FAQ is the calm
section], [pricing or comparison-table], faq, footer.closing. Pictures are the client's screens
as live HTML, else `assets/ui` fragments rewritten to its names and subject, diagram cards, and
real tool icons.
Nav `nav-mega|nav-cards|nav-centre` · footer `footer-dark|footer-statement|footer-columns` · close
`close-type|close-word` · rhythm `dark-band|surface-pairs|space` · buttons `solid|pill|tonal|arrow`.
Never: stock people at screens; an object render in place of the product; the product only as
small fragments centred on coloured panels.

**Gaming** (a game, a studio launching its game; page type software, site-kind gaming). nav, hero
(the game, named), [trailer frame], the world (one or two sections, full bleed), what you do
(screenshot strip, one verb each), [a game system as a diagram card], platforms and editions (real
store and platform icons, prices from), [press lines or a quote from the brief], [faq],
footer.closing with the main action. The h1 names the game and genre, with the launch date or
status the brief gives, never invented; key art fills the hero and world full bleed. With no art
files the hero is type-led over a stand-in photograph of the game's setting, never an effect or a
random object; the world, crew, trailer frame and screenshot strip carry the page (section 1, One
object and client slots). Real Steam, PlayStation and Epic marks; Xbox and Nintendo in type only.
Nav `nav-mega|nav-centre|nav-cards` · footer `footer-dark|footer-statement` · close
`close-word|close-type` · rhythm `dark-band|media-band|space` · buttons `solid|pill|block`.
Never: a hero that never names the game; an abstract effect, pattern or `statement` hero in place
of key art; UI fragments, a dashboard or SaaS widgets; a toy object, drawn SVG or empty panel in
place of the world; stock players at screens.

**Product.** nav, hero, the range or line-up within the first three sections, two or three feature
sections (one benefit each, each its own composition), specs, proof from the brief, [visit-map for
a showroom], [faq, five at most], footer.closing with the newsletter. Two or three photographs a
screen; the product whole in three sections at most, its use, parts and people in the rest; prices
are "from" prices from the brief only. Photographs first, the client's else stand-ins; a technical
product (site-kind tech) may take the effect, any other product none; a render only when the brief
asks for 3D or a render. Rules 1 to 7, the no-photographs path and the render path:
`sections-product.md`.
Nav `nav-cards|nav-split|nav-mega` · footer `footer-columns|footer-dark` · close
`close-photo|close-type|close-word` · rhythm `dark-band|brand-band` (one contrasting ground) ·
buttons `arrow|solid|block|pill`.
Never: a photograph of something else; screens of an app the product does not have; logo rows;
tabs; anything that apologises for what is missing; the product mid-size in a grey panel; the
product whole in more than three sections; one view twice; a promise not shown; a colour offered
and never shown; a fact twice.

**Service** (clinics, firms, agencies, studios, trades). nav, hero, services-list, work (3 to 6
project photographs, or photo-pair), steps, people-row, proof from the brief, [pricing-two or a
`rows` price list], [faq], booking-form with the address, footer.closing. Photographs of the work,
the team at work and the rooms, one or two a screen; real icons for tools a studio really uses.
Nav `nav-mega|nav-split|nav-centre` · footer `footer-visit|footer-dark|footer-columns` · close
`close-type|close-photo` · rhythm `surface-pairs|dark-band|space` · buttons `solid|tonal|block|arrow`.
Never: product UI the firm does not run; stock handshakes; logos of invented clients; tabs.

## 4. Place

Cafes, bars, bakeries, restaurants, guesthouses, shops, bookshops, florists, bike shops, local
studios (a creative agency stays service; a maker people visit stays a place: the door decides).
`<html data-type="place">`, `<meta name="page-kind" content="place">`. Real still photographs,
type and flat colour carry the page: one ground, one ink, hairlines, one button style. Where a
recipe and this section differ on a place, this section wins. Read `sections-place.md` and
`sections-place-sections.md` before building one.

**Never on a place:** an effect, WebGL, canvas, CSS gradient, grain, glass, print, scene, a moment
other than the one (two on a long page) `moments.mjs pick --page place` deals into its own section,
a loop, count, UI fragment or diagram; feature or plan cards, tabs, accordions, switches, logo rows,
timelines, fact strips (address or hours as labels), a calendar card, a map of a street the brief
does not give; a rating, review, figure or quote the brief does not give; words on a photograph, a
rounded or filtered photograph, a see-through or blurred nav; outline, pale, blurred or rotated
display type; SaaS furniture (a two-tone headline, a filled-plus-outline pair, a dotted timeline
rail, a carousel); a dark section except the one brand band.

### Plan and length

The nav is not a screen; `footer.closing` is one. **Full page** 12 to 20 photographs, at most 6
screens: hero, visit, the offer, the place, orders or booking when taken, footer.closing (over 6
screens drop the place, never the booking). **Compact** 8 to 12 photographs, 4 or 5 screens: hero,
visit, the offer, [the place], footer.closing. **Short** under 8 usable photographs: 3 screens,
2,700px at most at 1440 (`sections-place-short.md`). These names mean only these lengths. With no
client photographs the draft path (`photos.mjs pick`, then a live search) leads with photographs
whenever it reaches 8 frames; the count decides the length, not the trade, and stand-ins are
listed in the report, never named on the page.

### The deal

Never by taste; the hero and the splits are never dealt, the close is `close-photo` while a
photograph is left to show (else the re-deal of section 2):

```bash
node -e "for(const l of process.argv.slice(1)){const o=l.split('|');console.log(o[Math.floor(Math.random()*o.length)])}" "nav-split|nav-cards" "footer-visit|footer-columns" "surface-pairs|space|colour-band" "block|solid|arrow" "dots|arc|ring|petal|leaf|stack" "pair|strip|tall-small" "bleed|trio|strip|pair|wall|story" "address|name" "row|side"
```

Read them in order: nav, footer, rhythm, buttons, mark, the offer's composition, the place's
composition (deal it again while it equals the offer's), the type moment, the rooms layout.

### Designed variety without effects

Creativity comes from photographs, their arrangement and one moment of type, never an effect.
Never two sections built round one picture: the visit keeps its 6/6 split, every other photographed
section takes a composition (`bleed`, `pair`, `trio`, `strip`, `tall-small`; sizes in
`sections-place.md`), the offer and the place each a different one, neighbours never the same. One
display-type moment, dealt `address|name`. A photograph that leads somewhere is a link, zooming
1.03 as its card lifts 2px; each section after the hero holds at least one. One main action a
screen; Get directions never repeated. List text 16px at least. One footer credits line.

### The sections, order by trade, look

Hero (what, where, one fact), visit always screen 2 (`id="visit"`, 6/6, hours and address never
only in the footer), map only with a street from the brief, the offer (menu or prices as open text
groups, rooms, or goods), the place, orders or booking, close, footer, required phone bar, any
notice line; splits 6/6, text left, never mirrored. Sizes: `sections-place-sections.md`. Order by
trade, palette dealt by trade, grounds, accent, type, hover-only motion: `sections-place.md`.

## 5. Visuals

- **UI** (`cards.md`): paste `assets/ui/<name>/fragment.html` into the slot its recipe gives and
  rewrite every name, number, subject and logo, and a loop's arriving text in `data-ui-opts` (its
  `meta.json` `edit`). A pasted `<img src="assets/ui/icons/x.svg">` is the kit's sample mark: write
  each as the client's tool, `<img data-icon="<id>" src="assets/icons/<id>.svg" alt="">`, and
  `icons.mjs scan --colour` fetches it. The product UI section shows the product's own subject, never a stand-in
  fragment. `data-ui-load` shows the kit's sample text: drafts only. None on gaming.
- **Diagram cards** (`diagrams.md`): when the point is how things connect; tech 0 to 2 with pulses,
  product and service one held still, place none.
- **Real icons** (`icons.md`): every tool, app or file type the page names, in its own colours; on
  other pages only tools the client really uses.
- **Shader grounds** (tech only): the one effect and the card group's still grounds
  (`effects-usage.md`).
- **Photographs** (`photos.md`): the client's, else `photos.mjs pick`; every `<img>` carries
  `data-source` and `data-subject`.

## Detail Files

- `sections-plans.md`: section 3 in full for software, gaming and service (order, pictures, deal lists, never lists). Open with `muse.read` when building one of those kinds.
- `sections-product.md`: section 3, Product in full (rules 1 to 7, no-photographs stand-ins, render only when asked). Open with `muse.read` when building a product page.
- `sections-place.md`: section 4 in full except section specs and the short page (never list, lengths and draft path, deal, five compositions, type moment, order by trade, look). Open with `muse.read` before planning a place page.
- `sections-place-sections.md`: section 4 section specs with sizes and spans (hero, visit, map, offer, place, orders, booking, close, footer, phone bar). Open with `muse.read` when building a place page's sections.
- `sections-place-short.md`: the place short page under 8 photographs, including its tablet rules. Open with `muse.read` when a place totals under 8 usable photographs.
