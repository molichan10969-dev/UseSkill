# Line Chart

**Best for:** continuous trends over time or a sequential index (signups over weeks, revenue by month, latency over releases), when direction and rate of change between points is the primary message.

Variants in this file: **slopegraph** (exactly two states, several series), **ridgeline** (one distribution per series), **streamgraph** (total and composition across many periods), **bump chart** (rank across 3-6 snapshots). Rationale, declaring-value code and manual check lists for each variant are in the detail files at the end; open the one you are building.

## Line chart layout

- **ViewBox** `0 0 1000 500`; plot margins left 80px, bottom 60px, top 40px, right 40px; baseline `y=420`.
- **Points:** 4-12. Fewer: consider a summary stat. More: aggregate into periods.
- **X-axis:** evenly spaced time/index labels below the plot, `arrow-label` role at 8px, centred on each point x.
- **Y-axis gridlines:** 4-6 horizontals at regular intervals, same faint treatment as the bar chart.
- **Lines:** `<polyline fill="none" stroke-linejoin="round">`. Focal series `stroke-width="1.8"`, others `"1.2"`.
- **Vertex dots:** focal series only, `r=4` filled. Other series: line only.
- **Area fill (optional):** `<polygon>` closing back to `y=420` at 0.08 opacity, focal series only, only when the area meaning is important.
- **Multi-series:** up to 5. Focal = `accent`; others = `series-1`, `series-2`, `series-3`, `series-4` from style-guide.md, applied in order, never skipped. (Variants below use an ink ramp instead; hue earns its place here because it is the only way to follow a series across many x-positions.)
- **Legend:** house rhythm shared by all chart types: rule at `y=462`, `LEGEND` at `478`, key swatches at `492`, key text at `496`. Keys are a 24px line, plus its dot on the focal series, so the key shows stroke weight. This is what `example-line.html` ships; a 16x8 rect key is only for streamgraph area fills.

```svg
<polyline points="x0,y0 x1,y1 x2,y2 ..." fill="none" stroke="{accent}" stroke-width="1.8" stroke-linejoin="round"/>
<circle cx="x0" cy="y0" r="4" fill="{accent}"/>  <!-- focal vertices only -->
<polyline points="x0,y0 x1,y1 ..." fill="none" stroke="{series-1}" stroke-width="1.2" stroke-linejoin="round"/>
```

**Anti-patterns:** more than 5 series; lines not starting at a shared zero baseline unless explicitly annotated; smoothed/spline curves over sampled data (polyline is honest); dots on every series at 4+ series; a y-axis omitting zero when absolute magnitude matters; connecting discontinuous segments without a visual gap.

## Shared variant rules

Slopegraph, ridgeline and bump share one colour system; streamgraph adapts it for areas.

- **One accent plus an `ink` opacity ramp, never the series palette.** Every variant series is named at its ends or in the legend, so hue would re-encode what labels already carry and spend the one-accent rule for nothing.
- **Ramp `0.80 -> 0.62`** for slopegraph/ridgeline/bump, hard floor **0.53** (where an ink stroke crosses 3:1 on light paper). Order it by the reading the legend states: left-hand value (slopegraph), top row to bottom (ridgeline), first-snapshot rank (bump). Adjacent ramp steps are not distinguishable at 1.2px; the ramp only helps trace a line through a crossing and must never be the only way to tell series apart. That is the labels' job.
- **Accent marks the editorially focal series, not the best, biggest or winner.** The shipped examples spend it on the service that got worse (slopegraph), the unusually shaped distribution (ridgeline) and the package that fell (bump).
- **Focus is stroke weight, not tone:** 2.4px focal against 1.2px in slopegraph, ridgeline and bump (1.8px in the parent line chart), with larger dots where dots are used. Streamgraph layers are areas, so its focal layer is marked by accent fill alone. The default accent has less contrast than the top of the ink ramp, and an onboarded accent may miss 3:1; weight, position, endpoint labels and legend wording carry the focus redundantly.
- **Labels stay `ink` (names) and `muted` (values/ranges/ranks) on every series, including the focal one.** Never set a value label in `accent`, and never set text in `soft`.
- **Legend wording is skin-neutral:** "strongest tone", never "darkest". The ink-at-opacity ramp inverts on dark paper, so "darker is higher" ships false in one skin while rendering perfectly in both.
- **4px grid** applies to designed constants (axis positions, gutter edges, caption baselines). Data-scaled coordinates are exempt; snapping them would move the data. The house legend constants `y=462`/`478` are off-grid in every chart type and stay, so variants align with bar, line, scatter and treemap.
- **No gridlines** in slopegraph, ridgeline, streamgraph or bump: endpoints, ranges, totals or dots already print the reading. The parent line chart is the exception.
- **Declaring values:** every visible string that carries meaning is bound to a `data-*` attribute stating the same thing, and the drawn geometry must match the declared values. Each variant takes its own attribute vocabulary (`data-from`/`data-to`, `data-bins`, `data-values`, `data-ranks`) so no two contracts claim the same figure. An unbound name, value or caption is a place the figure can lie while geometry stays correct.
- **No `transform`** on a data mark, a bound label, an ancestor `<g>`, or in a CSS rule. Checks read raw coordinates, so a transform moves the rendered mark away from the verified number. Bake offsets into coordinates. The rotated value/amplitude axis caption is exempt; it is neither verified geometry nor a bound label.
- **Checker scripts:** the variant specs name `scripts/verify-slopegraph.py`, `verify-ridgeline.py`, `verify-streamgraph.py` and `verify-bump.py`, but none of those files is present in this skill's `scripts/` folder (checked 2026-12-15). Treat their requirements as a manual self-check against the declared attributes; do not claim a gate ran.

## Slopegraph

**Best for:** change between exactly **two** comparable states across several series (two years, before/after, two cohorts). It reads direction, steepness and crossings (who overtook whom) at once, and both endpoints keep printed values. Not for three or more states (line chart or bump), a single series (write the sentence), ranking at one moment (bar chart), or unlike units (scatter plot). Its shared quantitative scale must be finite and nonzero.

- **Axes:** two vertical rules at `x=320` and `x=680`, `y` 40 -> 420. Keep the 360px run narrower than the 380px height; widening flattens every slope and throws away the comparison. Leftover width belongs to the label gutters. Rotated value-axis caption at `x=24`; legend at the house rhythm.
- **Gutters:** left names right-aligned ending `x=272`, values ending `x=304`; mirrored right from `x=696` (values) and `x=728` (names). Size the gutter to the longest name.
- **State captions:** `eyebrow` role 9px, centred under each axis at `y=440`, tracked `0.14em`, bound with `data-axis` and `data-state`.
- **Series count 4-10.** The ceiling is endpoint labels colliding, not lines tangling, so it sits above the parent chart's cap of 5. Below 4, a sentence or a pair of bars says it better.
- **Dots at both endpoints:** `r=3` non-focal, `r=4` focal. Legend keys are a 24px line plus dot.
- **Domain:** round bounds containing the data, stated in the source line (shipped example 100-550ms over `y` 420 -> 40). Including zero is not required: moving the origin leaves slopes unchanged when both axes move together. A tight domain magnifies all slopes equally, so disclose it. No log scale; it makes the angle mean nothing.

**Honest-data rule: both axes carry the same scale, units, origin and transform.** Any difference makes every angle fiction; a shifted origin is the hardest version to spot because rankings still look right. Label both endpoints with actual values. Round once, then draw from the rounded number, so label, metadata and `y` state one number. A series missing an endpoint is dropped and the omission stated, never interpolated. Crowded endpoint labels are data (the values are close); never move a point to make label room, and never nudge apart two series that coincide at both endpoints: merge them into one labelled line or drop one and name the omission. The straight line is a connector, not a trajectory: never read an intermediate value off a slope or annotate a crossing with a date. Never curve the connector.

**Declaring:** each `<line>` carries `data-series`, `data-from`, `data-to`; each of its four labels carries `data-series` and `data-end`, name labels also `data-role="name"`. Print one complete number per value label (a unit suffix is fine; a thousands separator that changes the value, or a second number, is not). A label drawn nearer another series' endpoint than its own renames the line. Code and binding rationale: detail file.

## Ridgeline

**Best for:** one **distribution** per series, stacked at a fixed pitch with deliberate overlap, when each shape (where mass sits, how tight, a second peak) is the story and series are directly comparable, e.g. latency per service. Not for a single distribution (histogram), series in different units or x-ranges, time series, or near-identical shapes a percentile table says shorter.

- **Baselines:** one per ridge at a fixed pitch (shipped example: five at `y` 152/208/264/320/376, 56px pitch). X-run `x` 320 -> 680 sampled at bins (example 13 bins, 30px apart).
- **Labels:** name right-aligned ending `x=304`, range starting `x=696`, each on its ridge's row at `y = baseline + 3.5`. The range is the span of nonzero mass in x-axis units.
- **Ticks:** bin ticks in `eyebrow` 9px at `y=400`, centred on bin positions, tracked `0.14em`; x-axis caption `y=424`; rotated amplitude caption `x=24`.
- **Budget:** 3-12 ridges, 8-40 bins.
- **Outline:** straight segments between bins, closed with `Z`. No splines; the source line states the drawing is unsmoothed, and a curve through binned counts invents extrema between bins.
- **Fill:** focal ridge stroke `accent`, fill accent at 0.16; non-focal fill `ink` at 0.12 so overlaps read as depth. The outline alone does not say which side is mass.

**Honest-data rule: one amplitude on every ridge, stated in the source line.** Per-ridge normalisation destroys the silhouette comparison while rendering beautifully. Each baseline sits on the fixed pitch with its rule drawn across the full bin run; a nudged baseline is the same falsification with different arithmetic. Every ridge shares one x-scale. Overlap into the row above is intended; a peak reaching two rows above is occluded, and the fix is more pitch, never a smaller amplitude on one ridge. First and last bins are zero so the outline closes along its baseline, never as a clipped cliff. Height is share, not volume: each ridge is normalised to its own series' count before the shared amplitude, so the tallest ridge is the most concentrated, not the busiest; say so in the source line.

**Declaring:** baseline `<line data-ridge data-role="baseline">`; outline `<path data-ridge data-baseline data-bins="...">`; name and range labels bound with `data-ridge` and `data-role`; ticks with `data-tick` and `data-bin`. Check the printed range against the first and last nonzero bin through the tick scale. Code: detail file.

## Streamgraph

**Best for:** how a total and its composition breathe across many periods (build minutes by pipeline, traffic by service). Envelope height at a period is the total; each layer keeps its share inside it. Not for exact per-period values (bar chart or table), two or three periods (line chart or slopegraph), a single series (parent area fill), or ranking stories (bump chart).

- **Columns:** evenly spaced, `x` 80 -> 960 (parent margins; shipped example 12 weekly columns at 80px pitch). Budget **3-24 periods, 2-6 layers**.
- **Symmetric baseline at `y=230`**, middle of the 40 -> 420 plot. Each period's stack centres on it (baseline = -total/2). It is derived, not drawn; do not paint it.
- **One shared linear scale** for every layer and period (example 1.25px per build-minute); state the scale or bucket size in the source line.
- **Boundaries:** Catmull-Rom smoothed, control points at 1/6 chord, on-curve vertices exactly on true stacked values. Overshoot near a sharp change is the honest cost of smoothing; never move a vertex to tame it. Paths use absolute `M`/`C`/`L`/`Z` only.
- **Stack order fixed** for the whole figure, largest totals innermost, smaller layers on the outer edges. Boundaries get a 1px `paper` hairline.
- **Captions:** period captions `arrow-label` 8px centred under each column at `y=440`, tracked `0.08em`. No y-axis ticks.
- **Annotation:** at most one landmark period (short hairline above the envelope plus a mono label).
- **Legend:** 16x8 rects (area fills), one entry per layer **with its total** (e.g. `Unit · 789 min`); the legend is where the numbers live. House rhythm with keys at `y=488`, text at `496`.
- **Colour:** one accent layer plus an `ink` ramp (shipped 0.78 -> 0.30, strongest tone on the largest layer, adjacent tones at least ~0.15 apart). Area fills may run lighter than a line could; the 3:1 stroke floor does not bind, but fills stay `ink` at opacity or `accent`, and no text ever sits on a layer. **Layer names must not contain digits** (the legend prints one number per entry): `E2E` fails, `End-to-end` passes.

**Honest-data rule: the envelope claims the total, the layers claim its parts.** State the zero-sum baseline and bucket size in the source line. A wiggle-minimised baseline or a bottom-pinned baseline is not this type (the latter is a stacked area). Zero periods stay: the band pinches to zero thickness and reopens, and that pinch is data; never bridge, resample or drop a zero. No layer is dropped silently: drawn layers and legend entries match exactly. Legend totals are sums of the declared per-period values, not typed numbers.

**Declaring:** each layer `<path data-layer data-values="...">`; period captions `data-period` + `data-index`; legend entries `data-layer` + `data-total`, naming their own layer and no other. Layers must tile with no gap or overlap and the envelope stay centred on one midline. Code: detail file.

## Bump chart

**Best for:** rank movement across **3-6 ordered snapshots** when position, not magnitude, is the story. The vertical axis is rank, every row one rank apart; a flat line means "nothing displaced it", not "nothing changed". Not for exactly two snapshots (slopegraph), magnitude stories (line chart), fewer than 4 or more than 8 series.

- **Axes:** one vertical rule per snapshot, evenly pitched, with slopegraph gutters (names end `x=272`, first ranks `x=304`; mirrored from `x=696`/`728`). Shipped example: four axes at `x` 320/440/560/680.
- **Rank rows on a fixed pitch** (example `y = 88 + 56 x (rank - 1)`). Rank is ordinal, so every vertex lands exactly on the 4px grid, no tolerance; an off-row vertex reads as a rank between ranks.
- **Segments:** straight between adjacent snapshots, dots at every vertex (`r=3`, focal `r=4`). Never splines; a curve between snapshots draws a trajectory nobody measured.
- **Labels at first and last appearance:** name and rank (`#1`...`#6`; the sigil keeps rank from reading as magnitude) at both ends, each on its series' row **and** in the gutter outboard of the end it names. Check both coordinates.
- **Snapshot captions:** `eyebrow` 9px centred under each axis, bound `data-axis`/`data-state` as in the slopegraph.

**Honest-data rule: state the ranking key and tie-break in the source line.** Each snapshot's ranks are a permutation of 1..N; a duplicated rank is a tie the tie-break cannot produce, a skipped rank an empty row. If the ranking measure changed definition between snapshots the chart is invalid. A series entering late or leaving early starts or stops; a gap is absence, never interpolated. The current grammar has no gap declaration, so every series must visit every snapshot until one exists. Never smooth a tie into a crossing, and never nudge a vertex off its row for label room.

**Declaring:** each `<path data-series data-ranks="1,2,4,6">` with straight `M`/`L` segments; end labels carry `data-series`, `data-end` (`first`/`last`) and `data-role` (`name`/`rank`). Labels sharing an end and role must agree on one gutter column, read off the figure. Code: detail file.

## Examples

Each type ships minimal light, minimal dark and full editorial in `assets/`:
`example-line.html`, `example-line-dark.html`, `example-line-full.html`,
`example-slopegraph.html`, `example-slopegraph-dark.html`, `example-slopegraph-full.html`,
`example-ridgeline.html`, `example-ridgeline-dark.html`, `example-ridgeline-full.html`,
`example-streamgraph.html`, `example-streamgraph-dark.html`, `example-streamgraph-full.html`,
`example-bump.html`, `example-bump-dark.html`, `example-bump-full.html`.

## Detail Files

- `references/type-line-slopegraph.md`: slopegraph rationale, contrast measurements, declaring-value code, binding table and manual check list. Open with `muse.read` before building or checking a slopegraph.
- `references/type-line-ridgeline.md`: ridgeline rationale, amplitude/baseline reasoning, declaring-value code and manual check list. Open with `muse.read` before building or checking a ridgeline.
- `references/type-line-streamgraph.md`: streamgraph rationale, smoothing/stacking reasoning, declaring-value code and manual check list. Open with `muse.read` before building or checking a streamgraph.
- `references/type-line-bump.md`: bump chart rationale, rank-grid reasoning, declaring-value code and manual check list. Open with `muse.read` before building or checking a bump chart.
