# Streamgraph detail

Detail for `type-line.md`, which holds the streamgraph layout, colour and honest-data rules. Open this file when building or checking a streamgraph for the rationale, declaring-value code and manual check list below.

The `scripts/verify-streamgraph.py` file named in the upstream spec is not present in this skill's `scripts/` folder (checked 2026-12-15), so every check below is manual against the declared attributes. Do not claim a gate ran.

## Why this type

The symmetric baseline makes the envelope the hero: stream height at any period is the total, and each layer keeps its share inside it. A plain multi-series line loses the total; a 100%-stacked area loses it on purpose. The reader gets shape, not exact per-period numbers, which is why totals live in the legend and there are no y-axis ticks inviting precise readings off a curve.

- Budget rationale: below 3 periods there is no flow to show; above 6 layers the ink ramp runs out of distinguishable tones.
- Stack order is fixed, largest totals innermost so the two biggest layers hug the midline and smaller ones ride the outer edges where the curvature is.
- Catmull-Rom smoothing (control points at 1/6 chord) bends only the drawing between periods; every on-curve vertex sits where the stacked value puts it, so geometry can be read back against declared values. Between-vertex overshoot near a sharp change is the honest cost; never move a vertex to tame it or to open room for an annotation.
- At most one landmark annotation: the shipped example marks the week the focal layer becomes the largest. More than one and the shape stops being the hero.
- Legend keys are 16x8 rects because layers are area fills, unlike the line keys of the parent chart. Entries carry totals, e.g. `Unit · 789 min`.
- Area fills may run lighter than a line could: they are bounded by `paper` hairlines with no text on them, so the 3:1 stroke floor binding the slopegraph ramp does not bind here. Fills still stay `ink` at opacity or `accent`, adjacent tones at least ~0.15 apart or the hairline does all the work, and no text sits on a layer.
- Layer names must not contain digits because the legend prints one number per entry and a label carrying two numeric tokens is ambiguous: `E2E` fails, `End-to-end` passes.

## Honest-data rationale

The envelope claims the total and the layers claim its parts. A baseline drifting per period to minimise wiggle re-orders what the eye reads as growth; a bottom-pinned baseline is a stacked area wearing a costume. Neither is this type.

- Zero periods stay: in the shipped example the docs pipeline runs nothing in weeks five and six, so its band pinches to zero thickness and reopens. Bridging, resampling or dropping a zero prettifies the flow and deletes data.
- State the bucket size (weekly, daily, per release) in the source line: resampling to a coarser bucket smooths the story, and the reader deserves to know which story they got.
- A silently dropped small layer overstates every share that remains, so drawn layers and legend entries match exactly.
- Legend totals are sums of declared per-period values, not typed numbers: values, geometry and print are three statements of one number.

## Declaring the values

Each layer path declares its per-period values, and drawn geometry must put every vertex where those values stack. Every meaningful visible string is bound to an attribute stating the same thing.

```svg
<!-- A layer: closed region, top boundary left-to-right, then bottom back.
     Absolute M/C/L/Z only; on-curve vertices at every period column. -->
<path data-layer="Docs" data-values="8,9,7,6,0,0,5,7,8,8,9,9"
      d="M 80 297.5 C ... L 960 403.8 C ... Z"
      fill="{ink @ 0.30}" stroke="{paper}" stroke-width="1"/>

<!-- Period captions: data-index places the column, data-period binds the text -->
<text data-period="W05" data-index="4" x="400" y="440" fill="{muted}" font-size="8" font-family="{arrow-label}" letter-spacing="0.08em" text-anchor="middle">W05</text>

<!-- Legend entries: data-total binds the printed per-layer total. The family is the
     node-name family at regular weight; swap in the active skin's sans stack. -->
<text data-layer="Docs" data-total="76" x="808" y="496" fill="{muted}" font-size="8.5" font-family="'Geist', sans-serif">Docs · 76 min · paused</text>
```

Manual check: every layer's on-curve vertices sit at the shared period columns; per-period thickness matches `data-values` on one shared scale; layers tile with no gap or overlap; the envelope stays centred on one midline; control points sit where Catmull-Rom at 1/6 chord puts them, so the curve between vertices is determined by the vertices; each legend entry names its own layer and no other, with total matching both printed text and the sum of declared values; each period caption sits on its own column reading exactly its `data-period`.

Paths use plain absolute `M`/`C`/`L`/`Z` only; anything else is refused rather than half-parsed. No `transform` on a layer path, bound label or ancestor group: checks read raw coordinates.

An entry printing one layer's name above another's `data-layer` satisfies every number in the figure and still hands the reader the wrong band, which is why the legend name itself is bound, not just its total.
