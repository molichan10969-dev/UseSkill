# Diagram Design (Muse)

## Source, scope, and what is kept

- This skill is a Muse adaptation of the public MIT-licensed skill at https://github.com/cathrynlavery/diagram-design (checked 2026-12-09, upstream skill version 2.6, commit 28471cd). The upstream license is kept in this folder as `LICENSE`.
- Kept in full from upstream `skills/diagram-design/`: `references/` (19 general guides, 54 `type-*.md` files, 3 presets in `references/presets/`), `scripts/` (11 Python files), and `assets/` (5 templates, the icon gallery, and 244 example diagrams, all `.html`). The unmodified upstream SKILL.md is preserved as `references/upstream-skill-original.md` for detail; **this file wins wherever the two differ.**
- Upstream says 54 diagram types (its README and §3 "Visual-type guide (54)"), and this adaptation keeps all 54. Variants such as marimekko, dumbbell, slopegraph, ridgeline, streamgraph, bump, bubble, beeswarm, box plot, arc diagram, and polar/radial lollipop live inside their parent types and are also kept.
- Diagram requests are made in plain chat words, in Indonesian or English: for example "buatkan diagram arsitektur aplikasiku", "gambar flowchart proses ini", "buatkan sequence diagram login", or "jadikan mermaid ini diagram". There are no slash commands in Muse. Where upstream references mention `/export-diagram`, `/import-mermaid`, `/import-plantuml`, `/import-drawio`, `/import-excalidraw`, `/profile`, or `/doctor`, read them as the matching plain-chat request handled by this file.

## Hard output rules (the user's rules, stricter than upstream)

- Deliver exactly one standalone `.html` file per diagram: all CSS embedded in the file, the diagram as inline SVG, and **no JavaScript at all** — no animation, no motion controller, no interactive controls. If the user asks for an animated diagram, say this Muse version is static-only by their rule and offer the static version.
- **No external anything**: no external images, no external fonts (no Google Fonts link), no external CSS or scripts, no remote URLs in the file. The file must render fully offline by double-clicking it. Use font stacks that name the brand fonts first and fall back to local system fonts, and say in chat which fallback will likely render.
- Save every finished diagram to `~/workspace/your_files/` (create `~/workspace/your_files/diagrams/` if needed) with a clear kebab-case file name, and attach the file to the user in the reply. Never leave the only copy in `/tmp` or in this skill folder.
- Never copy JavaScript or remote references out of the upstream animated examples in `assets/`; those files are visual references only.
- Exports to SVG, PNG, or PDF happen only when the user asks, never unprompted.

## First-diagram brand gate (mandatory)

- Before the **first** diagram made with this skill, ask the user which brand colors / style to use. Do not silently draw with the shipped defaults. Ask in chat, offering:
  - (a) a website URL — read its colors and fonts with `browser.open` or `browser.browse` and map them to the semantic roles below;
  - (b) the user names colors and/or fonts directly, or pastes design tokens;
  - (c) a shipped preset: `blueprint`, `mono-print`, or `graphite` (in `references/presets/`);
  - (d) the shipped editorial default (paper `#f5f5f5`, ink `#2d3142`, accent coral `#bf4520`);
  - (e) a previously saved profile from this skill's `profiles/` folder.
- Once the user chooses, save the result as a profile at `~/workspace/custom-skills/diagram-design/profiles/<slug>.md` (slug: lowercase letters, digits, hyphens) containing the semantic-role values and font stacks, note the active profile at the top of `references/style-guide.md` only if the user approves editing it, and record the chosen brand briefly in the reply. Later diagrams skip the gate and reuse the active profile; a new brand request reopens it.
- In an unattended or scheduled run where nobody can answer, use the shipped default, do not write any profile, and state next to the deliverable that it uses the default skin and can be restyled.

## Workflow for every diagram

1. **Pick the semantic pattern, then the visual type.** First match the message to one of the 9 semantic patterns in `references/semantic-patterns.md` (fan-in queue / bottleneck; stage framework with semantic slots; unstructured input → structured artifact; paired policy-evaluation traces; secure paved road; governance / control catalog; compensating security layers; traceable block decomposition; lifecycle phase map), then choose the nearest of the 54 visual types below and open its `references/type-*.md` file.
2. **Confirm before drawing.** State the chosen type, the nodes/sections planned, and the active brand profile in one short message before writing a large diagram, unless the user said to proceed without asking.
3. **Read before drawing:** `references/style-guide.md` (single source of truth for tokens), `references/primitives-core.md`, `references/layout-budget.md`, `references/output-spec.md`, the chosen type file, and the matching template in `assets/` (`template.html` by default). Optional primitives when relevant: `primitive-annotation.md`, `primitive-icons.md` (gallery `assets/icons.html`), `primitive-sketchy.md`, `primitive-terminal.md`.
4. **Write the file** with `muse.write` to `~/workspace/your_files/diagrams/<slug>.html`.
5. **Check it** (scripts already read and reviewed on 2026-12-09 before first use — see the scripts section): run `python3 ~/workspace/custom-skills/diagram-design/scripts/self_check.py <file>` and `python3 ~/workspace/custom-skills/diagram-design/scripts/verify_geometry.py <file>` with `muse.exec`, fix every finding, and re-run until clean. If Python is unavailable, do the same checks by reading the file yourself and say the automated checks were skipped.
6. **Deliver:** attach the HTML file, name the type used and the brand profile applied, and mention any fallback (for example a font fallback) that applies.

## The 54 diagram types

Architecture (`type-architecture.md`); Architecture delta (`type-architecture-delta.md`); IT current-state (`type-it-state.md`); Flowchart (`type-flowchart.md`); Sequence (`type-sequence.md`); State machine (`type-state.md`); ER / data model (`type-er.md`); Steps (`type-steps.md`); Timeline (`type-timeline.md`); Git graph (`type-git-graph.md`); Swimlane (`type-swimlane.md`); Quadrant (`type-quadrant.md`); Radar / Spider (`type-radar.md`); Polar chart (`type-polar.md`); Loop / flywheel (`type-loop.md`); Nested (`type-nested.md`); Tree (`type-tree.md`); Org chart (`type-org-chart.md`); Layer stack (`type-layers.md`); Exploded axonometric (`type-exploded.md`); Axonometric plan (`type-axonometric-plan.md`); Venn (`type-venn.md`); Pyramid / funnel (`type-pyramid.md`); Bar chart, incl. dumbbell (`type-bar.md`); Waterfall (`type-waterfall.md`); Treemap, incl. marimekko (`type-treemap.md`); Heatmap (`type-heatmap.md`); Line chart, incl. slopegraph, ridgeline, streamgraph, bump (`type-line.md`); Gantt (`type-gantt.md`); Scatter plot, incl. bubble, beeswarm, box plot (`type-scatter.md`); High-Level (`type-high-level.md`); Process (`type-process.md`); Medallion (`type-medallion.md`); Data flow (`type-data-flow.md`); DP integration (`type-dp-integration.md`); DP security matrix (`type-dp-security-matrix.md`); Sankey (`type-sankey.md`); Fishbone (`type-fishbone.md`); Wardley map (`type-wardley.md`); Kanban (`type-kanban.md`); User journey (`type-journey.md`); Service blueprint (`type-service-blueprint.md`); Deployment (`type-deployment.md`); Dependency graph, incl. arc diagram (`type-dependency.md`); UML class (`type-uml-class.md`); Story map (`type-story-map.md`); Database schema (`type-db-schema.md`); SBGN (`type-sbgn.md`); Requirement traceability (`type-requirement-traceability.md`); Event modeling (`type-event-modeling.md`); Unit Grid (`type-unit-grid.md`); Schedule network (`type-schedule-network.md`); Packet structure (`type-packet-structure.md`); Procedure chart (`type-procedure-chart.md`).

## Design system (summary — style-guide.md is authoritative)

- Semantic roles: `paper`, `paper-2`, `ink`, `muted`, `soft`, `rule`, `rule-solid`, `accent`, `accent-tint`, `link`. Shipped defaults: paper `#f5f5f5`, ink `#2d3142`, accent `#bf4520` (editorial coral, at most 1–2 focal elements per diagram).
- No shadows anywhere (`box-shadow` forbidden, including summary cards); borders carry the structure. Corner radius at most 6–10px, never pill/`rounded-2xl`; node boxes `rx=6`, type tags `rx=2`. No gradients. No dark-mode cyan/purple glow.
- All structural geometry sits on a 4px grid (origins, widths, heights, gaps, padding divisible by 4). The SVG's `min-width` equals its viewBox width, inside a local `overflow-x: auto` wrapper.
- Typography roles: a serif display for the H1 title and italic callouts, a medium sans for node names, a mono only for genuinely technical text (ports, commands, URLs, sublabels, arrow labels) — never a blanket mono look.
- Arrows: muted by default, accent only for the headline path, link color for HTTP/API/external, dashed `5,4` for optional/passive/return/async; arrows are drawn before the boxes they connect.
- Six mandatory connector rules: (1) orthogonal connectors only, rounded right-angle elbows r=8 (r=6 minimum when tight), straight lines only when both ends share an x or a y, no diagonals; (2) arrow labels at most 14 characters, all caps, centered, on an opaque mask held 6–10px clear of the stroke, beside vertical segments, never sitting on the line; (3) no shared or stacked strokes — parallel routes offset at least 12px, a bridge/hop at a single crossing; (4) fan attach points at L·k/(N+1), at least 12px apart (8px on very small boxes); (5) no connector transits behind a box that is not its endpoint — reroute, and only if unavoidable use dashed `4,3` with the label at the visible end; (6) a label mask must not overlap a node painted after it.
- Complexity budget: at most 9 nodes, 12 arrows/transitions, 2 accent elements, 2 annotation callouts per diagram, with tighter per-type limits in `references/layout-budget.md`; above that, split into an overview plus a detail diagram. Target density about 4/10.
- Summary cards: never 3 identical cards — vary the widths (for example 1.1fr 1fr 0.9fr), white background, 1px hairline border, 6px radius, no shadow.
- Anti-patterns: identical boxes, a legend inside the diagram, arrow labels without a masking rect, vertical `writing-mode` text, accent color everywhere, hidden-by-default disclosure, and reproducing a Mermaid renderer's layout when redrawing.
- Accessible SVG contract: `<svg role="img" aria-labelledby="...">`, `<title>` as the first child before `<defs>`, IDs `<slug>-title` and `<slug>-desc` matching the file name, title at most 60 characters, `<desc>` one sentence about the content (not the geometry), decorative SVGs `aria-hidden="true"`.

## Importing an existing diagram

- Sources the user supplies — `.drawio`, Mermaid (`.mmd`/`.mermaid` or a fenced block), `.excalidraw`, PlantUML (`.puml`/`.plantuml`/`.pu` or a fenced block) — are first reduced to a digest with the matching read-only extractor in `scripts/` (`drawio_extract.py`, `mermaid_extract.py`, `excalidraw_extract.py`, `plantuml_extract.py`), then redrawn fresh in this design system following `references/import-drawio.md`, `import-mermaid.md`, `import-excalidraw.md`, or `import-plantuml.md`. Never trace the source renderer's layout.
- Import dials (state the chosen values with the deliverable): detail faithful (≤24 nodes) / balanced (≤12, default) / simplified (≤7); audience engineer / mixed (default) / executive; size doc-inline (default) / doc-wide / slide-16x9 / slide-4x3 / print-a4-landscape and the other sizes in `references/import-*.md`. Format stays HTML in this Muse version; SVG/PNG/PDF only on request.

## Scripts — read before running, and what each is for

All 11 upstream scripts were read and reviewed on 2026-12-09 before being saved here. None was executed during setup. Review summary: the four extractors, `self_check.py`, `verify_geometry.py`, and `export_svg.py` are standard-library-only file parsers/checkers that read a local file and print or write a result; `export_png.py` and `export_pdf.py` render a local HTML file in headless Chromium via Playwright; no script deletes files, reads credentials, or uses `eval`/`exec`/`os.system`. Rules:

- Run a script only through `muse.exec`, only on files the user's current task names, and only after reading that script's contents in this skill folder if it has changed since the review.
- `self_check.py <file>` and `verify_geometry.py <file>` — the standard pre-delivery checks (workflow step 5).
- `export_svg.py`, `export_png.py`, `export_pdf.py` — only when the user asks for that export. PNG/PDF need Playwright plus Chromium; check availability first and do not install anything without asking the user.
- `report_issue.py` — **disabled in this Muse adaptation, never run it.** Upstream it drafts and (with `--submit`) files GitHub issues through the `gh` CLI; reporting problems with the skill is done by telling the user in chat instead.
- `mcp_server.py` — **not used in Muse.** It is an MCP wrapper for other hosts; Muse calls the checkers and exporters directly.
- Upstream's repo-root `scripts/verify-motion.py` is not part of the skill package and is not included; motion is out of scope under the no-JavaScript rule.

## Assets

- `assets/template.html` is the default starting point; `template-full.html`, `template-dark.html`, and `template-terminal.html` are variants to copy only when the brand profile or the user asks for that variant. `template-motion.html` is kept for completeness but must not be used — it depends on JavaScript.
- `assets/icons.html` is the icon gallery; icons are inline SVG paths copied into the diagram, never linked.
- `assets/example-*.html` files are finished reference diagrams per type (including variant examples such as arc diagram, beeswarm, box plot, marimekko, sequence-oauth, state-lifecycle). Open the matching example for the chosen type before drawing an unfamiliar type.
