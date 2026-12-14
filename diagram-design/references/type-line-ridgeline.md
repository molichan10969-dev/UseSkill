# Ridgeline detail

Detail for `type-line.md`, which holds the ridgeline layout, colour and honest-data rules. Open this file when building or checking a ridgeline for the rationale, declaring-value code and manual check list below.

The `scripts/verify-ridgeline.py` and `scripts/test-verify-ridgeline.py` files named in the upstream spec are not present in this skill's `scripts/` folder (checked 2026-12-15), so every check below is manual against the declared attributes. Do not claim a gate ran.

## Why this type

The parent line chart plots one value per x; a ridgeline plots a whole distribution per row, and the reading is the silhouette: where the mass sits, how tight it is, whether there is a second peak. A p50/p99 pair cannot show a bimodal service, and a box plot (the scatter variant) flattens it to a rectangle. The accent marks the service whose shape is unusual, not the slowest one.

- Budget rationale: below 3 ridges there is no family of shapes to compare (two distributions are small multiples); past 12 the stack is taller than a reader can hold one silhouette in mind across. Below 8 bins the outline is a histogram wearing a curve's clothes; past 40 the bins are narrower than the noise in them.
- Straight segments closed with `Z`, no splines. An upstream draft permits Catmull-Rom with vertices on true values; the shipped grammar does not use it, because unsmoothed bins need no footnote about what a curve is allowed to invent. If a figure ever does smooth, the source line names the method and vertices stay on true values: a spline inventing a second peak is indistinguishable from a service that has one.
- Fill is needed at all because the outline alone does not say which side of the curve is mass: focal accent at 0.16, non-focal `ink` at 0.12 so overlapping ridges read as depth rather than a third tone.
- No gridlines: the baselines are the rules, and every ridge prints its own range, the span of nonzero mass in x-axis units, which is the number a silhouette cannot give.

## Honest-data rationale

One amplitude on every ridge is the entire claim: ridges are stacked so silhouettes can be compared, and per-ridge normalisation destroys exactly that while rendering beautifully. A rare, flat distribution given its own scale wears the same shape as a tight one.

- A baseline nudged up for headroom is the same falsification as a private amplitude with different arithmetic, and harder to see because the silhouette above it is untouched. Each baseline sits on the fixed pitch with its rule drawn across the full bin run.
- Overlap into the row above reads as depth. A peak reaching two rows above is occluded by the peaks it passes; the fix is more pitch, never a smaller amplitude on one ridge. State the amplitude in the source line so a reader can convert height back into a number.
- First and last bins are zero so the outline closes along its baseline. A distribution clipped mid-mass draws a cliff, and a cliff reads as data.
- Height is share, not volume: each ridge is normalised to its own series' count before the shared amplitude, so the tallest ridge is the most concentrated, not the busiest. Say so in the source line, or a reader who assumes height is traffic reads the figure backwards.

## Declaring the values

The outline declares its bins and baseline, and every visible string is bound to what it describes.

```svg
<line data-ridge="checkout-api" data-role="baseline" x1="320" y1="320" x2="680" y2="320" stroke="{ink @ 0.25}" stroke-width="1"/>
<path data-ridge="checkout-api" data-baseline="320" data-bins="0,1,6,17,21,14,8,6,7,9,7,4,0" d="M320,320 L350,317.6 L380,305.6 L410,279.2 L440,269.6 L470,286.4 L500,300.8 L530,305.6 L560,303.2 L590,298.4 L620,303.2 L650,310.4 L680,320 Z" fill="{accent @ 0.16}" stroke="{accent}" stroke-width="2.4" stroke-linejoin="round"/>
<text data-ridge="checkout-api" data-role="name" x="304" y="323.5" fill="{ink}" font-size="11" font-weight="600" font-family="{node-name}" text-anchor="end">checkout-api</text>
<text data-ridge="checkout-api" data-role="range" x="696" y="323.5" fill="{muted}" font-size="9" font-family="{sublabel}">40–440 ms</text>
<text data-tick="2" data-bin="240" x="500" y="400" fill="{muted}" font-size="9" font-family="{eyebrow}" letter-spacing="0.14em" text-anchor="middle">240</text>
```

`data-bins` is this contract's own vocabulary: the slopegraph binds `data-series` on a `<line>`, this variant binds `data-bins` on a `<path>`, so neither contract claims the other's figure. Any further line variant should take its own attribute for the same reason. `data-baseline` makes a moved row detectable; without it the zero would have to be inferred from the drawing being checked. The printed range must match the first and last nonzero bin through the figure's tick scale, so a range widened by a word is a finding.

Manual check: one derived amplitude holds every vertex of every ridge; baselines on pitch with rules across the full bin run; shared bins and x-scale printed; straight-segment grammar; overlap ceiling; focal stroke/fill pairing; every name, range and tick binding matches its visible string.

No `transform` on an outline, baseline rule, bound label, ancestor `<g>` or CSS rule: checks read raw coordinates, so a transform moves the rendered mark away from the verified bin. The rotated amplitude caption is exempt.
