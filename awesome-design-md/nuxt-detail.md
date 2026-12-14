# Nuxt design detail

Detail for `references/brands/nuxt.md`, whose front matter holds all token values and component properties. This file holds per-token usage, layout and responsive behaviour, and component intent and contents beyond that summary. Third-party analysis by getdesign.md, not affiliated with Nuxt; keep the `analyzedBy` and license lines in the main file when copying or sharing it. Copy, version numbers, counts, stats, and names below are examples from the analysed pages, not current claims. Home page rhythm: glow hero, logo strip, gradient feature band, testimonial strip, ringed card grids, sponsor table, footer.

## Colour usage

### Brand and accent

- Nuxt Green (`{colors.primary}`): "Get started" and "Start reading docs" fills, second headline line, active nav, docs and TOC links, prose links, badge text. On Primary (`{colors.on-primary}`): labels on green and white buttons. Green Light (`{colors.primary-light}`): text inside docs tip callouts.
- Green Tint (`{colors.primary-tint}`): 10% green fill behind announcement, version, and Official badges and tip callouts. Green Ring (`{colors.primary-ring}`): 25% green inset ring around those badges and the callout border. Hero Glow (`{colors.glow}`): top stop of the green glow under the header on home and templates heroes.
- Sponsor Violet (`{colors.violet}`), Violet Tint (`{colors.violet-tint}`, 10% fill), Violet Ring (`{colors.violet-ring}`, 25% ring): "Sponsor" badge on module cards.
- Vue Green (`{colors.vue-green}`): "vuejs.org" link and card tint in the proven-tools row. Vite Purple (`{colors.vite-purple}`): "vite.dev" link and tint. Nitro Pink (`{colors.nitro-pink}`): "nitro.build" link and tint.

### Surfaces and text

- Canvas (`{colors.canvas}`): page background, header base, outline buttons, inputs, template cards. Band (`{colors.surface-band}`): top stop of the vertical gradient on feature, modules, and sponsor sections. Card (`{colors.surface-card}`): module, stat, showcase, and share-template cards, testimonial strip, code-window shell. Raised (`{colors.surface-raised}`): subtle buttons, tier badges, kbd, inline code, active segmented tab, command bar. Inverse (`{colors.surface-inverse}`): white CTA fills, active carousel dot.
- Hairline (`{colors.hairline}`): section rules, card rings, header bottom border, dashed card dividers. Hairline Strong (`{colors.hairline-strong}`): inset rings on outline buttons, inputs, selects, tier badges, inline code.
- Ink (`{colors.ink}`): body copy, docs prose, button labels on dark fills. Ink Strong (`{colors.ink-strong}`): headlines, card titles, input text. Ink Soft (`{colors.ink-soft}`): share-template lead. Ink Muted (`{colors.ink-muted}`): nav links, hero leads, descriptions, footer and sidebar links. Ink Subtle (`{colors.ink-subtle}`): the "44" template count and "$" prompt.

### Semantic and gradients

- Success (`{colors.success}`, same hex as brand green): check icon and "Builds with Nuxt 4.7.1" on passing template cards. Error (`{colors.error}`): "Build failing" and "Install failing" status lines. Warning (`{colors.warning}`): "Builds with Nuxt 3.15.1" for templates on an older major.
- Hero glow: `{colors.glow}` directly under the header to `{colors.canvas}` about 170px lower. Section bands fade `{colors.surface-band}` to `{colors.canvas}` top to bottom. Each proven-tools card carries a 10% diagonal tint of its tool colour from the top-left corner.

## Typography use map

Values are in the main front matter. Outfit (geometric, weight 500) for display, section, docs, and footer headings; Inter (400/500/600) for interface and reading text; `ui-monospace` for code windows, inline code, and counts. Outfit and Inter are free Google Fonts; `ui-monospace` resolves to the platform monospace (SF Mono, Menlo, Consolas), JetBrains Mono a close stand-in.

- `{typography.display}`: home and modules hero h1. `{typography.heading-xl}`: section h2, templates h1. `{typography.heading-lg}`: docs page title. `{typography.heading-md}`: docs h2, "Share Your Template". `{typography.eyebrow}`: "Chosen by leading companies worldwide". `{typography.footer-heading}`: footer column titles.
- `{typography.lead}`: hero sub-copy. `{typography.lead-sm}`: share-template lead. `{typography.card-title}`: tool card and docs CTA titles. `{typography.title}`: feature, module, and template names. `{typography.body}`: default UI text. `{typography.prose}`: docs paragraphs. `{typography.body-sm}`: feature and template descriptions.
- `{typography.button-lg}`: hero buttons. `{typography.button}`: section buttons, nav links. `{typography.caption}`: inputs, module descriptions, footer links. `{typography.label}`: badges, chips, small icon buttons. `{typography.micro}`: template Official pill. `{typography.code}`: code window, inline code.

Principles: Outfit only at weight 500, tracking tightening with size (-1.8px at 72px, -1.2px at 48px) to keep long headlines compact. Descriptions sit at 15px rather than 14px for comfort on dark backgrounds. Emphasis comes from colour, not weight: the hero second line and "372+" switch to `{colors.primary}` at the same weight.

## Layout and responsive behaviour

- Spacing, 4px base: `{spacing.xxs}` inside badges, `{spacing.xs}` and `{spacing.sm}` button padding, `{spacing.md}` card padding, `{spacing.lg}` and `{spacing.xl}` gutters, `{spacing.xxl}` footer padding, `{spacing.section}` between major bands.
- Content in a 1376px column inside 32px side padding at a 1440px viewport. Home features 4 columns, module cards 3, template cards 4, proven-tools 3 joined panels, docs sidebar plus reading column plus right rail.
- Home bands are tall and quiet, one headline, one lead, one button each. Catalogue pages trade whitespace for scanning density but keep 24px gutters so card rings read as separate objects.
- Breakpoints: sm 640px, single-column cards and stacked hero buttons; lg 1024px, hero splits into copy and code window and docs sidebar and rail appear. Below 1024px header links fold into a menu, the hero code window stacks under the copy, and docs sidebars collapse behind a toggle.
- Touch targets: primary buttons 36-40px tall; chips and small icon buttons 24-28px, relying on surrounding spacing.
- Images: template thumbnails cropped 16:9 to card width; showcase screenshots inset inside ringed cards; module logos fixed 32px squares.

## Elevation and shapes

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat `{colors.canvas}` | Page, footer, template cards |
| 1 | `{colors.surface-card}` + 1px `{colors.hairline}` ring | Module, stat, showcase cards, testimonial strip |
| 2 | `{colors.surface-raised}` + 1px inset `{colors.hairline-strong}` ring | Subtle buttons, tier badges, kbd |
| 3 | Inset ring plus 0 10px 15px -3px and 0 4px 6px -4px black at 10% | Floating docs ask bar |

Depth is drawn with light, not shadow: the green header glow, band gradients, and coloured corner tints of the proven-tools cards. The header is `{colors.canvas}` at 75% opacity so content dims beneath it.

Radius use: `{rounded.none}` docs CTA tile and testimonial strip; `{rounded.xs}` version badge, kbd, TOC links, feature cells; `{rounded.sm}` buttons, inputs, selects, square badges, inline code; `{rounded.md}` cards, sponsor grid, pager card; `{rounded.lg}` share-template panel and ask bar; `{rounded.xl}` hero code-window outer corners; `{rounded.full}` announcement badge, filter and feedback chips, avatars, dots. Avatars are circles, contributor photos small rounded squares, template thumbnails edge to edge at the card top with square corners.

## Component intent

Properties are in the main front matter; this is what each component is for, what goes inside it, and any ring, icon, or weight override not in the front matter.

### Buttons

- `button-primary`: "Get started" in the home hero, the single green action on the page; no border or shadow, `button-subtle-lg` immediately to its right. `button-primary-sm`: "Start reading docs" in the docs CTA tile and "Send" in docs feedback, with a trailing arrow icon.
- `button-subtle-lg`: "Nuxt in 100 seconds" beside the hero CTA, opening the intro video; 1px inset `{colors.hairline-strong}` ring, circled play icon after the label. `button-subtle`: "Preview" right of the templates command bar; inset `{colors.hairline}` ring, trailing arrow.
- `button-white`: "Explore all modules", "Learn how to deploy now", "Become a sponsor", "Submit Template"; usually a trailing arrow, heart, or GitHub icon. `button-white-sm`: "View all websites" under the showcase headline, otherwise identical. `button-subscribe`: "Subscribe" joined to the footer newsletter field, `{rounded.sm}` on the right corners only, left corners square where it meets the input.
- `button-outline`: "View all sponsors" beside "Become a sponsor"; drawn by a 1px inset `{colors.hairline-strong}` ring, not a border. `button-outline-sm`: "Start contributing" in the open-source card; inset ring and trailing GitHub mark.
- `button-ghost`: "Ask Nuxi" in the header, followed by icon-only search, theme, and GitHub buttons; transparent on the header, Nuxi mascot icon before the label. `button-icon-xs`: "+" (add module) and terminal (copy install command) at the foot of each module card; inset `{colors.hairline-strong}` ring, two side by side.

### Badges and chips

- `badge-announcement`: "Nuxt 4.7 is out" with arrow above the hero headline; text at weight 600, 1px inset `{colors.primary-ring}` ring, trailing arrow. `badge-version`: "v4.7.1" beside the Nuxt wordmark in the header; weight 600, inset ring.
- `badge-official`: "Official" top-right of official module cards, inset `{colors.primary-ring}` ring. `badge-official-pill`: "Official" beside template names, smaller and rounder, inset ring. `badge-sponsor`: "Sponsor" on paid placements at the top of the modules grid, inset `{colors.violet-ring}` ring, otherwise identical to `badge-official`. `badge-tier`: "Diamond", "Platinum", "Gold" top-left of sponsor grid rows; capitalised, inset `{colors.hairline-strong}` ring.
- `chip-category`: modules filter cloud, "Official", "AI", "Analytics", "Animation" and 26 more; inset `{colors.hairline-strong}` ring, 16px line icon before each label, chips wrap centred in four rows. `chip-filter-active`: "All" at the start of the templates category row, no ring. `chip-filter`: "SaaS", "Dashboard", "AI", "Docs" and other template categories; plain text until selected. `chip-feedback`: "Very helpful", "Helpful", "Not helpful", "Confusing" under docs pages; 1px `{colors.hairline}` border, beside a small Nuxi mascot.

### Cards and containers

- `card-feature`: the twelve home feature cells ("Zero Configuration", "Rendering Modes", "Routing & Layouts"); no fill, `{typography.title}` `{colors.ink-strong}` title and 20px green line icon above the description, four per row. `card-docs-cta`: "Deep dive into Nuxt now" in the last feature cell, square corners, `button-primary-sm` "Start reading docs" below.
- `card-tool`: "Frontend with Vue.js", "Bundler with Vite", "Server with Nitro"; 10% diagonal tint of `{colors.vue-green}`, `{colors.vite-purple}`, or `{colors.nitro-pink}`, `{rounded.md}` on outer corners only, 1px `{colors.hairline}` border, joined in one row.
- `card-stat`: "15M Monthly downloads", "61.2K GitHub Stars", "102k Followers", "32k Members"; 1px `{colors.hairline}` ring, 32px brand icon tile left of a bold figure and label, two stack on each side. `card-open-source`: centred "Open source" card between the stat columns; `{colors.hairline}` ring, title in 20px Inter 600, `button-outline-sm` below.
- `module-card`: every modules-grid entry and home module carousel item ("@nuxt/ui", "@nuxt/content"); `{colors.hairline}` ring, 32px logo, `{typography.title}` name, dashed `{colors.hairline}` divider, download, star, and health stats, two `button-icon-xs`. `card-showcase`: "Louis Vuitton", "Nintendo", "Trade Republic" in the showcase carousel; `{colors.hairline}` ring, ringed site screenshot inset 16px below the name.
- `card-template`: "Docus", "HackerNews", "Movies", "AI Chatbot" in the templates grid; `{colors.hairline}` ring, thumbnail on top, then name, `badge-official-pill`, and a green "Builds with Nuxt 4.7.1" status line. `card-share-template`: "Share Your Template" panel closing the templates page; `{colors.hairline}` ring, `{typography.heading-md}` title, then `button-white` "Submit Template" and a "Read the Requirements" text link with external arrow.
- `card-pager`: docs next-page card ("Installation"); 1px `{colors.hairline}` border, right-aligned title, 32px circular `{colors.surface-raised}` arrow chip. `testimonial-band`: the Evan You quote strip between the feature grid and proven tools; full-width, square corners, `{colors.hairline}` ring, oversized grey quote marks, 40px circular avatar with name and role.
- `sponsor-grid`: tiered sponsor table under "Sponsors"; 1px `{colors.hairline}` border with hairline row and column dividers, a `badge-tier` in each row's corner, centred logo plus name.
- `callout-tip`: lightbulb tip in docs ("If you want to play around with Nuxt in your browser..."); text at 24px line height, 1px `{colors.primary-ring}` border, links underlined in `{colors.primary}`. `inline-code`: `.vue`, `app/pages/`, `tsconfig.json` in docs prose; weight 500, 1px `{colors.hairline-strong}` border.

### Inputs and forms

- `input-command`: "npm create nuxt@latest" under the hero buttons, a read-only install line; inset `{colors.hairline-strong}` ring, terminal prompt icon left, copy button right. `command-bar`: "$ pnpm create nuxt@latest my-nuxt-app -t minimal" on the templates page; monospace, 1px `{colors.hairline}` border, package-manager icons left, `{colors.ink-subtle}` "$" prompt, copy icon right.
- `input-search-module`: "Search a module..." in the modules hero; inset `{colors.hairline-strong}` ring, search icon left, `kbd` "/" right. `select-sort`: "Downloads" sort select beside the module search, followed by a square sort-direction button; inset ring and chevron.
- `select-filter-xs`: "Any status" and "Recommended" in the templates filter row; inset `{colors.hairline}` ring, leading icon, trailing chevron. `input-search-xs`: "Search templates..." at the right end of that row; inset `{colors.hairline}` ring, search icon.
- `input-newsletter`: "you@domain.com" in the footer; `{rounded.sm}` on the left corners only, inset `{colors.hairline-strong}` ring, `button-subscribe` closes it on the right. `input-ask-bar`: "Ask anything..." floating at the bottom of docs pages; inset `{colors.hairline-strong}` ring plus the level 3 shadow, `kbd` hints, green send button.
- `kbd`: "/" in the module search and the command-I hint in the ask bar; glyph at 11px uppercase, inset `{colors.hairline-strong}` ring.

### Navigation

- `top-nav`: sticky header on every page, `{colors.canvas}` at 75% opacity, 1px `{colors.hairline}` bottom border; logo and `badge-version` left, seven centred links ("Docs", "Modules", "Templates", "Showcase", "Nuxters", "Updates", "More"), `button-ghost` and icons right. `top-nav-link` has no fill or underline; `top-nav-link-active` (the current section, e.g. "Modules") is marked by colour alone.
- `docs-tab`: docs section row "Structure", "Guide", "API", "Deploy", "Examples", "Community", line icon before each label, in a hairline-ruled 48px bar. `docs-tab-active`: "Get Started" in that section, green text and icon with a green underline on the bar's bottom rule.
- `docs-sidebar-link`: "Installation", "Configuration", "Views" in the docs left column, each with a 16px line icon. `docs-sidebar-link-active`: current page ("Introduction"), green text and icon at weight 600, no fill.
- `docs-toc-link`: right-hand "On this page" entries, nested entries indented beside a thin `{colors.hairline}` rail. `docs-toc-link-active`: section in view ("Automation and Conventions"), green text with the rail segment beside it in green.
- `segmented-tab-active`: "Minimal" in the templates starter switcher and hero code-window tabs; 1px `{colors.hairline}` ring, leading icon. `segmented-tab`: "Nuxt UI", "Content", "Module", "Nuxt 5 Nightly", and "Routing", "Data Fetching" in the code window; transparent until selected.
- `footer`: four-column footer under a hairline carrying the Nuxt mark; "Community", "Explore", "Enterprise" in `{typography.footer-heading}`, then the newsletter; bottom bar holds the copyright and five social icons.

### Signature components

- `hero-code-window`: tabbed editor beside the home headline ("Minimal", "Routing", "Data Fetching", "Auto-Imports", "API Routes"); `{rounded.xl}` on the left corners, hairline ring, inside a file tree and a `{colors.canvas}` code pane bleeding off the right edge.
- `hero-glow-band`: top of the home and templates heroes; `{colors.glow}` to `{colors.canvas}` vertical fade directly under the header, behind a `{typography.display}` `{colors.ink-strong}` headline whose second line switches to `{colors.primary}`.
- `logo-strip`: "Chosen by leading companies worldwide" with Louis Vuitton, Nintendo, GitLab, Prada, Back Market, and Microsoft; single row of monochrome grey wordmarks, left-aligned, no dividers or cards.
- `module-icon-wall`: faded grid of module logos behind "Build faster with 372+ Nuxt Modules"; rounded logo tiles on `{colors.canvas}` fading out toward the centre, under a centred `{typography.display}` headline with "372+" in `{colors.primary}`.
- `carousel-dot-active`: pagination under the module and showcase carousels; inactive dots dark grey, single centred row of nine or ten.
