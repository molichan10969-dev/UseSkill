# Hugging Face design detail

Detail for `references/brands/huggingface.md`, whose front matter holds the token values and component properties. This file holds per-token usage, layout and responsive behaviour, and component intent and nuances beyond that file's summary. Third-party analysis by getdesign.md, not affiliated with Hugging Face; analyzedBy and license lines are in the main file. Copy, prices, and counts below are examples from the analysed pages, not current claims.

## Colour usage

### Brand and accent

- Action Black (`{colors.primary}`): "View pricing", "Explore Models", pricing tier buttons, arrow pills, the active filter tab, and the community count badge.
- On Action (`{colors.on-primary}`): labels on every dark button and badge.
- Deep Ink (`{colors.ink-deep}`): the nav "Sign Up" pill, pricing headlines, and the top stop of the enterprise panel gradient.
- Hero Night (`{colors.hero-night}`): the home hero card and the bottom stop of the enterprise gradient.
- Slate (`{colors.slate}`): labels of white secondary buttons, the active repo tab, and the Enterprise badge.
- Night Chip (`{colors.night-chip}`): the 10% white feature chips ("Single Sign-On", "Regions") on the enterprise panel.
- PRO Pink (`{colors.pro-pink}`): first stop of the "Get Pro" gradient and the PRO badge. PRO Mint (`{colors.pro-mint}`) is the middle stop; PRO Yellow (`{colors.pro-yellow}`) is the last.
- Link Blue (`{colors.link-blue}`): "Contact sales", the "Most popular" label, and the Storage pill text.
- Deep Blue (`{colors.blue-deep}`): "NEW" badge text, the -33% discount, and leaderboard chips.
- PRO Gradient: drawn to the lower right from pink through mint to yellow on "Get Pro" and the PRO badge, with a soft halo of the same colours behind the button.

### Surfaces

- Canvas (`{colors.canvas}`): page background, cards, inputs, and secondary buttons.
- Surface Soft (`{colors.surface-soft}`): the repo header fade, the models sidebar fade, the active page number, and org-card gradients.
- Hairline Soft (`{colors.hairline-soft}`): repo-card and library-card borders, the nav and footer rules, and the keyboard hint fill.
- Hairline (`{colors.hairline}`): input, search, and secondary-button borders, feature-card borders, and the light button on the enterprise panel.
- Grid Line (`{colors.hairline-grid}`): the pricing page's blueprint grid, storage cards, and tag-chip outlines.
- Blue Wash (`{colors.blue-wash}`): "Most popular", "NEW", and the Storage pill. Blue Tint (`{colors.blue-tint}`): the -33% discount badge. Blue Mist (`{colors.blue-mist}`): leaderboard chips in the evaluation list.
- Amber Wash (`{colors.amber-wash}`): the "Hub" section pill. Violet Wash (`{colors.violet-wash}`): the "Spaces and Jobs Hardware" pill. Success Wash (`{colors.success-wash}`): the -20% and -25% discount badges.

### Text and semantic

- Ink (`{colors.ink}`): body text, nav links, repository names. Ink Body (`{colors.ink-body}`): tag-chip labels, pagination, model-card headings. Ink Secondary (`{colors.ink-secondary}`): footer links, pricing lead, inactive repo tabs.
- Ink Muted (`{colors.ink-muted}`): card subtitles, "/month", the Like counter. Ink Subtle (`{colors.ink-subtle}`): search placeholder, keyboard hint, "Starting at $20/user/month".
- Ink On Dark (`{colors.ink-on-dark}`): "Browse 2M+ models" and the enterprise panel heading. Ink On Dark Muted (`{colors.ink-on-dark-muted}`): the hero paragraph on the night card.
- Amber (`{colors.amber}`) is the "Hub" pill label; Violet (`{colors.violet}`) is the hardware pill label; Success (`{colors.success}`) is discount labels on green washes.

## Typography use map

Sizes, weights, line heights, and tracking for each token are in the main front matter.

| Token | Use |
|---|---|
| `{typography.display}` | Home hero "The AI community building the future." |
| `{typography.display-tight}` | Pricing headline |
| `{typography.price}` | "$9", "$20", "$500" |
| `{typography.heading-lg}` | Pricing section titles |
| `{typography.heading-md}` | "The Home of Machine Learning" |
| `{typography.heading-card}` | "Team & Enterprise", "Inference Providers" |
| `{typography.heading-sm}` | Feature-card titles |
| `{typography.tier-name}` | "PRO Account", "Team" |
| `{typography.lead}` | Pricing subtitle |
| `{typography.section-label}` | Trending column labels |
| `{typography.body-lg}` | Hero paragraph |
| `{typography.body}` | Body, nav, footer |
| `{typography.button-strong}` | Pricing buttons, active tab |
| `{typography.pill-label}` | Section pills |
| `{typography.body-sm}` | Chips, secondary buttons |
| `{typography.label}` | Feature chips, PRO grid titles |
| `{typography.caption}` | Badges |
| `{typography.caption-plain}` | Table headers, leaderboard chips |
| `{typography.repo-title}` | Repo name on a model page |
| `{typography.repo-name}` | Repo names in cards |
| `{typography.mono-table}` | Hardware rows |
| `{typography.mono-kbd}` | "Ctrl K" hint |

## Layout detail

### Spacing interiors

A 4px base: `{spacing.xxs}` 2px and `{spacing.xs}` 4px inside chips, `{spacing.sm}` 8px and `{spacing.md}` 12px for control padding, `{spacing.lg}` 16px gutters, `{spacing.xl}` 24px and `{spacing.xxl}` 32px card padding, `{spacing.section}` 64px between pricing sections.

### Grid and container

Content sits in a 1280px container with 16px side padding. The home trending row is three equal columns of about 400px; feature cards pair a 672px card with a narrow one, then swap sides. The pricing page frames everything in a visible blueprint grid of `{colors.hairline-grid}` lines with three 412px tier columns. /models is a 375px filter sidebar beside an 824px list; model pages split into a wide card column and a 506px sidebar.

Marketing sections breathe (80px hero padding, generous gaps between sections) while the hub pages are compact, with 8px gaps between list cards and 28px chips. Whitespace separates topics; inside a topic, density is a feature.

### Responsive breakpoints

| Name | Width | Behavior |
|---|---|---|
| Desktop | ≥1280px | Full 1280px container, sidebars visible |
| Laptop | 1024–1279px | Container fluid, sidebar columns narrow |
| Tablet | 768–1023px | Trending columns and feature grid stack, nav collapses to search and menu |
| Mobile | <768px | Single column, hero mock hidden behind copy |

Desktop controls are small: 28–30px chips and secondary buttons, 34px marketing buttons, 48px pricing buttons. Mobile layouts should raise chips to at least 40px.

The /models sidebar and the model-page sidebar drop below the main column; the pricing tier columns stack in order PRO, Team, Enterprise. Product mocks in feature cards are cropped by the card edge rather than scaled. Avatars and model logos are small fixed squares.

## Elevation and shapes

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat, 1px hairline border | Feature cards, tier columns, tables |
| 1 | `0 1px 2px rgba(0,0,0,0.05)` | Repo cards, storage cards |
| 2 | `0 1px 3px rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)` | Library cards, count badge |
| 3 | `0 20px 25px -5px rgba(0,0,0,0.1), 0 8px 10px -6px rgba(0,0,0,0.1)` | Hero outline button |
| Inset | `inset 0 2px 4px rgba(0,0,0,0.05)` | Search trigger, filter input |

Depth is mostly faked with gradients: white secondary buttons fade into `{colors.hairline-soft}`, org cards fade from `{colors.surface-soft}`, the repo header fades into gray, and the enterprise panel floats grey 3D cubes and cylinders over its gradient. The PRO button adds a blurred gradient halo.

| Token | Use |
|---|---|
| `{rounded.none}` | Tier columns, tables, prompt input |
| `{rounded.xs}` | Count badge, keyboard hint, NEW badge |
| `{rounded.sm}` | PRO and Enterprise badges, Like button |
| `{rounded.md}` | Repo cards, tool buttons, tag chips |
| `{rounded.lg}` | Feature cards, pricing buttons, storage cards |
| `{rounded.hero}` | Home hero card |
| `{rounded.xl}` | Open-source library cards |
| `{rounded.full}` | Sign Up, arrow pills, section pills, filter input |

There is no photography in the chrome. Org logos sit in small rounded squares, avatars are circles, and Space thumbnails are rounded tiles carrying their authors' gradients.

## Component intent

Properties are in the main front matter; below is intent plus facts the front matter does not carry (borders, gradients, widths, shadows, icons, states).

### Buttons

- `button-signup`: "Sign Up" at the right end of the nav, the only filled control in the header; no shadow.
- `button-hero-outline`: "Explore AI Apps" on the night hero, before the underlined "Browse 2M+ models" link; faint sheen, 1px `{colors.ink-secondary}` border, level 3 shadow.
- `button-dark`: "Explore Models" and "View pricing" under the Inference Providers and Compute cards; no shadow.
- `button-light-on-dark`: "Getting started" on the Team & Enterprise panel, the panel's only action, beside "Starting at $20/user/month"; the light inverse of `button-dark`.
- `button-pricing-dark`: "Get Team (via credit card)" and "Talk to sales", full width in the Team and Enterprise columns; 343px wide, 2px white border.
- `button-pro-gradient`: "Get Pro" in the PRO column and the closing PRO section; pink-mint-yellow gradient, 2px white border, blurred gradient halo.
- `button-arrow-pill`: "→ Sign Up", "→ Get started with Spaces", "→ Learn more" under pricing section intros; a right arrow before the label.
- `button-use-model`: "Use this model" at the right end of a model page's tab row; `{colors.slate}`-to-black gradient, 1px `{colors.slate}` border.
- `button-secondary`: "Deploy", "Copy to bucket", "Sort: Trending", the everyday tool button; white fading into `{colors.hairline-soft}` at the bottom, 1px `{colors.hairline}` border, leading icon.
- `button-secondary-pill`: "Inference Available", the toggle chip in the /models list header; otherwise identical to `button-secondary` but a full pill.
- `button-secondary-xs`: "Getting started" in the inference widget's tab strip, preceded by provider logos; the compact cousin of `button-secondary`, same gradient and border.
- `button-send`: "Send" at the right of the chat prompt in the inference widget; `{colors.surface-soft}` fading into `{colors.hairline}`, rounded on the bottom-right corner only, 1px `{colors.hairline}` border.
- `button-feature-chip`: "Single Sign-On", "Regions", "Audit Logs", "Priority Support" floating on the enterprise panel; white at 10%, 1px white-at-10% border; scattered, never aligned.
- `button-more-tags`: "+ 44", "+ 49", "+ 12" closing each chip group in the /models sidebar; 1px `{colors.hairline-grid}` border.
- `button-meta-chip`: "Chat template" and "Files info" under the Safetensors block of a model sidebar; 1px `{colors.hairline}` border, small leading icon.
- `button-like`: "Like 7.17k" beside the repo name, a split control with the counter on its right; padding per segment, 1px `{colors.hairline}` border, faint red wash on the heart.
- `button-theme-toggle`: "System theme" at the top-left of the footer; 1px `{colors.hairline-soft}` border and a small monitor icon.

### Cards and containers

- `hero-card`: mascot, "The AI community building the future.", paragraph and outline button, with a models-browser mock on the right; paragraph in `{typography.body-lg}` `{colors.ink-on-dark-muted}`.
- `trending-panel`: the three "Trending on this week" columns (Models, Spaces, Datasets), each closed by a "Browse 2M+ models"-style link; canvas at 40% over a soft glow, five stacked cards with 8px gaps.
- `repo-card`: one model or dataset row, mono name (e.g. "thinkingmachines/Inkling-2-Mini") over a muted line of task, size, downloads and likes; 1px `{colors.hairline-soft}` border, level 1 shadow.
- `feature-card`: "The collaboration platform", "Move faster", "Explore all modalities", "Build your portfolio" on the home page; header padding 32px, 1px `{colors.hairline}` border, a cropped product mock below.
- `enterprise-panel`: the "Team & Enterprise" block under "Accelerate your ML", with floating chips and grey 3D shapes; gradient from `{colors.ink-deep}` to `{colors.hero-night}`, 1024px wide.
- `org-card`: logo tiles under "More than 400,000 organizations are using Hugging Face" (Ai2, Google, Intel); gradient from `{colors.surface-soft}` to white, name at weight 600, 1px `{colors.hairline-soft}` border, four per row.
- `library-card`: "Our Open Source" tiles (Transformers, Diffusers, TRL) in four staggered columns; canvas at 80%, title at weight 700, 224px tall, 1px `{colors.hairline-soft}` border, level 2 shadow.
- `pricing-tier-column`: the three /pricing columns "PRO Account", "Team", "Enterprise"; canvas at 40%, price in `{typography.price}`, square corners, footer padding 24px 32px, 690px tall, separated by `{colors.hairline-grid}` grid lines.
- `storage-price-card`: four tiles "Base", "50TB+", "200TB+", "500TB+"; large bold prices, 192px tall, 1px `{colors.hairline-grid}` border, level 1 shadow.
- `hub-feature-card`: "Create with ML", "Collaborate", "Play and learn", "Build your ML portfolio" on the amber Hub band; rounded top corners only, 288px tall, 1px `{colors.hairline-grid}` border, level 1 shadow.
- `hardware-table`: the Spaces hardware and Inference Endpoints price tables ("CPU Basic", "Nvidia T4 - small"); square corners, `{typography.caption-plain}` headers, dashed row rules.
- `pro-feature-grid`: the "Do more with Hugging Face PRO" grid (Private storage, ZeroGPU, Blog); square corners, `{colors.hairline-grid}` dividers, an icon atop each cell.
- `repo-header`: the model page header (org, mono repo name, Like, Follow, tag chips, tabs); fades from white to `{colors.surface-soft}`, square edges, 1px `{colors.hairline-soft}` rule under the tab row.
- `repo-sidebar`: the right column of a model page (downloads, Safetensors, Inference Providers, Model tree, evaluations); square corners, 1px `{colors.hairline-soft}` left border.

### Inputs and forms

- `search-trigger`: "Search models, datasets, users..." in the nav, a button that opens search; 1px `{colors.hairline}` border, inset shadow.
- `kbd-hint`: "Ctrl K" (or "⌘K") inside the search trigger; no border, sits flush right in the field.
- `input-filter`: "Filter by name" in the /models list header; left padding clears the leading icon; 1px `{colors.hairline}` border, inset shadow.
- `input-prompt`: "Your prompt here..." in the inference widget; square corners, 1px `{colors.hairline}` border shared with `button-send`.

### Navigation

- `top-nav`: logo, search trigger, icon links Models, Datasets, Spaces, Docs, Pricing, then "Log In" and "Sign Up"; 1px `{colors.hairline-soft}` bottom rule.
- `nav-link`: each header link ("Models", "Datasets", "Spaces") with a grey glyph, plus "Log In"; no fill, the active page is not highlighted.
- `filter-tab-active`: "Main" in the /models sidebar tab row (Main, Tasks, Libraries, Languages, Licenses, Other); a small black lozenge.
- `filter-tab`: the inactive sidebar tabs beside it; no fill, same box as `filter-tab-active` so nothing shifts.
- `repo-tab-active`: "Model card" on a model page, with a cube icon; no fill, 2px `{colors.ink-body}` underline.
- `repo-tab`: "Files and versions" and "Community", the latter carrying a `badge-count`; label at weight 500, transparent 2px underline.
- `pagination-active`: the current page "1" under the /models list; 1px inset `{colors.hairline}` ring.
- `pagination-link`: "2", "3", "100", "Next", and the greyed "Previous"; no fill, "Previous" drops to `{colors.ink-subtle}` when disabled.
- `footer`: the marketing footer with Website, Company, Resources, and Social columns; bold black column headings, 1px `{colors.hairline-soft}` top rule.
- `footer-compact`: the single-row footer of /models (System theme, TOS, Privacy, About, Careers, logo, Models, Datasets, Spaces, Pricing, Docs); 1px `{colors.hairline-soft}` top rule, links spread evenly.

### Signature badges and chips

- `badge-popular`: "Most popular" beside the Team tier name; the only marker of the recommended tier.
- `badge-pro`: the italic "PRO" tag before "PRO Account" and in the closing PRO section; pastel pink-mint-yellow gradient, text at weight 700, 1px `{colors.hairline}` border.
- `badge-enterprise`: the italic "Enterprise" and "Team" tags on org cards; gradient from `{colors.slate}` to `{colors.ink-deep}`, 1px `{colors.hairline}` border.
- `badge-discount-green`: "-20%" and "-25%" beside storage tiers; sits inline after the tier label.
- `badge-discount-blue`: "-33%" beside the 500TB+ tier, the deepest discount; otherwise identical to `badge-discount-green`.
- `badge-new`: "NEW" after the "Inference Providers" heading in the model sidebar; caption reduced to 9.6px, uppercase.
- `badge-count`: "81" on the Community tab; number at weight 500, level 2 shadow.
- `chip-leaderboard`: "leaderboard ↗" links in the Evaluation results list, one per benchmark row; the score sits right-aligned after it.
- `section-pill-storage`: "Storage" above "Transparent, volume-based pricing"; eyebrow pills replace uppercase kickers across /pricing.
- `section-pill-hub`: "Hub" above "Explore, experiment, collaborate and build technology with Machine Learning"; the band below it carries a matching pale amber glow.
- `section-pill-hardware`: "Spaces and Jobs Hardware" above "On-demand GPU hardware. Starting at $0."; the Inference Endpoints pill uses the same shape.
- `tag-chip`: task, library, and app chips ("Text Generation", "PyTorch") in the /models sidebar and repo header; 1px `{colors.hairline-grid}` border, tinted icon tile on the left.
- `tag-chip-pill`: "Add your hardware" in the sidebar and "License: apache-2.0" in the repo header; otherwise identical to `tag-chip` but a full pill.
