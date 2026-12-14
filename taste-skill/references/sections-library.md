# Section library

The recipe of every section id in `sections.md`. Read only the recipes you use. Each gives the job,
the numbers at 1440 and 390, the copy with an example, the visual, the motion and the mistakes the
checker or a reviewer catches. A place page follows `sections.md` section 4 wherever it differs.

## What every recipe assumes

- **Frame.** `system.css` at 1440: `.wrap` 1280 at x 80 (a place 1200 at x 120), gutter 24, h1 72,
  h2 48; at 390: 342 at x 24. Every section is one or two screens, its h2 first, `--padt` under its
  top (`layout-v4.md`). Never add a number the system lacks; a missing value becomes a token.
- **Splits** are the page's one split pair, text left and the visual right, top-aligned
  (`.grid`, never `.grid--middle` on a split), never mirrored; on a phone text first.
- **Cards.** `cards.md` builds the card, its panel, the ground and the UI on it, and wins over
  anything here except the depth rule: two boxes at most. A card whose panel holds UI is
  `.card--open` (no box: its words on the page ground, the panel under them with four round
  corners) or runs its panel flush (`.panel--flush`); an inset panel holds only a picture. From 640
  to 1023 a card with a panel takes the full row; from 1024 to 1279 span-4 cards with a panel go
  two-up, so a span-4 panel is never under 304px.
- **Grounds in frames (tech).** The page has one effect and one card group's still grounds
  (`effects-usage.md`). Where a recipe in the detail files says "the card ground", it means that group's dealt id
  with its own seed per panel; "the effect" means the page's one effect, only in the hero or the one
  `[data-visual]` frame. Every other frame takes the lit ground plain (`.frame--lit`), a flat
  `--g-alt` panel, a photograph or a diagram. Product, service and place frames hold photographs on
  flat colour: never a code ground.
- **Fragments** are pasted from `assets/ui/<name>/fragment.html` into their slot and rewritten:
  every name, number, subject, app and logo becomes the client's (`data-ui-load` shows the kit's
  sample text: drafts only). They sit in a `.stage` at their true size (`meta.json` `size`,
  `fluid`), never scaled, at the place the recipe names (else `meta.json`'s `place`). A `.fit` slot
  takes only a fragment whose minimum width fits it (`cards.md`): 324 in a 2x2 card at 1024, 256 in
  a span-4 card. The edge rule (every edge 24px clear, or cut by 24px or more with a fade) holds at
  1440, 1280, 1024 and 768; move `--ax`/`--ay` until it does. On the phone cards.css places each
  fragment 16px in, its top at `--ay-sm` (24px unless set).
- **Motion.** Fragments hold their finished picture; the one loop of a card group, split or wide
  frame carries `data-ui-loop` and its pause button; below the hero two loops are never on one
  screen; nothing moves because the page scrolled. Every timing: `motion.md`. Other kinds: no loops.
- **Classes.** Only the system's, cards.css's and the kit's. Where a recipe needs one more rule it
  says "page CSS"; that only ever sits inside a visual, plus a place's visit panel (`sections.md` section 4).
- **Photographs** lead every main section of a product, place or service page: the client's own,
  else picked with `photos.mjs` (`photos.md`), one look, shown plain, credited in the one footer
  line. No caption, name, price or link line under a bare picture: a sold item's name and price sit
  inside its card's padding.
- **Names** in the examples (Ferrow, Rotaro, Kestrow, Ledgewick, Clausewise, Fenn, Halden...) are
  invented to show the form. Copy how they are written, never the words. Proof, quotes, customers
  and figures come only from the brief (`copy.md`).
- **Logo, buttons, links.** `.nav__logo` holds the client's SVG, else the dealt mark and the name
  (the same in the footer). Buttons take the dealt look from `<html data-buttons>`; the nav's main
  action is `.btn.btn--primary` at the one button height (`system.md` Nav). Nav words, buttons and footer links go to `#ids`, the logo
  to `#top`, Contact to `#contact`; Privacy and Imprint to pages you write, or left out.

## Recipe index

Open the detail file named for the group and read only the recipes you use there.

**Navigation, heroes, proof** (`sections-library-nav-heroes-proof.md`):

- `nav-mega`: company map one hover away, product grouped by what the visitor wants, newest release in one picture card; software with 6 to 12 feature pages or several product lines.
- `nav-cards`: two to four distinct products as picture cards with plain name and one line; resources as plain columns; also a place's offer (four photograph cards).
- `nav-centre`: quietest bar, words centred, logo left, main action right; software and services with four or five plain words.
- `nav-split`: place, shop, restaurant or studio people visit; name in the middle, short words left, main action right, one word opens photograph cards of the offer.
- Heroes: the ten heroes and the place hero, numbers in `layout-v4.md` section 3; paste the dealt `assets/layout/hero-<id>.html` and rewrite. The recipe adds copy rules, picture kinds (photograph, phone `.device`, one window, tech object), window-hero limits and the dimension `figure.drawing` limits.
- `logo-row`: real customer organisations docked under the hero, software and product only.
- `quote-stat`: named customer from the brief beside one number that backs the quote.
- `customer-proof-row`: three named customers, one measured result each.

**Features** (`sections-library-features.md`):

- `product-statement`: one paragraph on what the product is and what makes it different, then the product in one wide picture with three facts; products, never a place.
- `features-2x2`: four features of equal weight in one screen, each with its own small working visual; one feature matters more, use the bento.
- `bento`: one main feature large and four small; software with one lead feature, or a product with photographs of its main part and four details.
- `split-text-left`: one thing the product does in a few sentences and three facts beside a picture showing exactly that; the workhorse split.
- `tabs-tour`: software only, three to six jobs one at a time in a frame that stays still; click only, never timed.
- `chapter`: one feature area in depth (paragraph, link, wide frame, four feature names); two to four in a series is the one place neighbours share a layout.
- `app-frame`: the product itself big, one real app window across the `.wrap`, list beside the open item; every software page has one, in the hero or within the first three sections; never gaming, product, service or place.
- `steps`: how the product is used, in order, each step's result shown; only with three real steps.

**Photographs, rooms, services and people** (`sections-library-photos-services.md`):

- `photo-band`: one photograph across the screen as the section's layer, headline on its calm dark part; product and service, never a place, one per page.
- `photo-pair`: two photographs side by side (inside and out, detail and whole, two cases), one ratio, one light, nothing under them.
- `line-up`: models or sizes of a product, picture first, each with a price from; no line-up without pictures of every model.
- `rooms-list`: rooms, cabins or studios to rent as tiles (whole-room photograph, name, facts, price from with season); a place follows `sections.md` section 4.
- `services-list`: what a clinic, firm or trade does, each service one line and a price from, list beside one photograph, never icon cards.
- `peek-list`: short list beside one photograph that changes to the row under pointer, focus or tap; every row needs its own photograph, else `services-list`.
- `people-row`: the real people a client will meet, a portrait each, service or small maker, only the team the brief gives.

**Sections for a kind of content** (`sections-library-content.md`):

- `integrations-grid`: tools and file types the product works with, by real full-colour icons; four cards up to eight tools, the big grid only for 9 or more the brief lists.
- `calendar-frame`: the dates the product deals with on the client's real month, beside what they are for; tech only, real dates.
- `timeline-rail`: four dated moments in order on one line, each with a small panel; software and product, never a place.
- `menu-in-type`: menu or price list in readable type beside a photograph; a place follows `sections.md` section 4 (open groups, no tabs).
- `visit-map`: where the place is, when it opens, how to get there, practical facts as rows; on a place the visit section is `sections.md` section 4 and this gives only the map.
- `booking-form`: send a booking request, the one task of a place or service page; a booking system's link is the button instead.
- `client-slots`: the client's own trailer, key art, screenshots, CAD renders, exploded model or motion video when the brief says they have them; each frame reads finished now (stand-in photograph, render only when the brief asks for 3D) and takes the client's file later with one line changed.

**Price and questions** (`sections-library-price-close-footer.md`):

- `pricing-three`: software, three plans side by side, middle recommended, optional monthly/yearly switch.
- `pricing-two`: free and paid plan, or two fixed service prices; what both include said once.
- `comparison-table`: plans or models, or the product against how the job is done today, row by row; never sideways scroll on the phone.
- `faq`: the buyer's last questions, every answer open, no accordion; merged into the section above under 495px.

**Closes** (same file):

- `close-type`: one big line and one big primary button, any kind, no picture.
- `close-photo`: main action beside a photograph of the place or product in use; always the close on a place.
- `close-word`: h2 and button, then the client's name set across the `.wrap`; software, product and service, never on a place's `colour-band`.

**Footers** (same file):

- `footer-columns`: quiet footer on the base ground, company in one plain line, sitemap as the nav, legal row; software, products, services.
- `footer-dark`: dark ground, name set large, link columns; software and product, the one dark band at the end.
- `footer-visit`: place or local firm, address set large with the way there and the hours; no button, no map.
- `footer-statement`: close and footer as one slab on the page's lit ground, big line, full-width button, then columns; tech only.

**Page plans** (`sections-library-page-plans.md`): five worked deals, one per kind (software,
product including the no-photographs-yet variant, gaming including the no-art variant, place,
service).

## Detail Files

- `~/workspace/custom-skills/taste-skill/references/sections-library-nav-heroes-proof.md`: nav-mega, nav-cards, nav-centre, nav-split, heroes, logo-row, quote-stat, customer-proof-row in full. Open with `muse.read` when the dealt nav, hero or proof section is one of these.
- `~/workspace/custom-skills/taste-skill/references/sections-library-features.md`: product-statement, features-2x2, bento, split-text-left, tabs-tour, chapter, app-frame (including its page CSS), steps in full. Open with `muse.read` for any feature section.
- `~/workspace/custom-skills/taste-skill/references/sections-library-photos-services.md`: photo-band, photo-pair, line-up, rooms-list, services-list, peek-list, people-row in full. Open with `muse.read` for photograph, room, service or people sections.
- `~/workspace/custom-skills/taste-skill/references/sections-library-content.md`: integrations-grid, calendar-frame, timeline-rail, menu-in-type, visit-map, booking-form, client-slots in full. Open with `muse.read` for these content-kind sections.
- `~/workspace/custom-skills/taste-skill/references/sections-library-price-close-footer.md`: pricing-three, pricing-two, comparison-table, faq, close-type, close-photo, close-word, footer-columns, footer-dark, footer-visit, footer-statement in full. Open with `muse.read` for pricing, questions, the close or the footer.
- `~/workspace/custom-skills/taste-skill/references/sections-library-page-plans.md`: the five worked page plans (software, product, gaming, place, service) with their dealt choices and section order. Open with `muse.read` when planning a whole page or checking a deal against a worked example.
