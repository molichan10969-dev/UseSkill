# Bump chart detail

Detail for `type-line.md`, which holds the bump chart layout, colour and honest-data rules. Open this file when building or checking a bump chart for the rationale, declaring-value code and manual check list below.

The `scripts/verify-bump.py` and `scripts/test-verify-bump.py` files named in the upstream spec are not present in this skill's `scripts/` folder (checked 2026-12-15), so every check below is manual against the declared attributes. Do not claim a gate ran.

## Why this type

A slopegraph shows two moments and keeps magnitude; a bump chart trades magnitude away entirely for several moments of pure position. That trade is the type: a series whose downloads doubled while its rank held draws a flat line, and if that surprise matters the reader needed a line chart. The accent marks the series the story is about, never the winner; the shipped example spends it on the package that fell.

- The shipped example runs four axes at `x` 320/440/560/680, the slopegraph's 360px run spent in three segments instead of one. Past six snapshots the columns compress until rank changes cannot be followed.
- Rank is ordinal, so every vertex lands exactly on its rank row (example `y = 88 + 56 x (rank - 1)`) with no tolerance, unlike slopegraph endpoints whose `y` values are data-scaled. There is no honest reason for a vertex to sit off its row, and nudging one to dodge a label collision reads as a rank between two ranks.
- Straight segments, never splines: a curve between two quarterly snapshots draws a trajectory nobody measured. The upstream draft calls them subway curves and bans them outright.
- End labels need both coordinates: the row says which series a label belongs to, the outboard gutter column says which end of it, and neither implies the other. A first-end label slid along its row into the plot prints every rank correctly and reads against the wrong snapshot.
- No gridlines: the dots are the readable positions and the axis rules are the columns.

## Honest-data rationale

Rank hides magnitude by design, so the source line states the ranking key and tie-break: what "first" means and why no two series share a row. Each snapshot's ranks are a permutation of 1..N; a duplicated rank is a tie the stated tie-break cannot produce, and a skipped rank is an empty row the reader fills with a series that is not there. Never smooth a tie into a crossing; the tie-break decides the order.

A series entering late or leaving early starts or stops, and a real gap is absence, never interpolated across. The current grammar has no way to declare a gap, so every series must visit every snapshot until a gap declaration exists; a series with fewer vertices than columns is a finding, because widening the rule without a declaration would let a truncated series pass as a deliberate exit.

## Declaring the values

The path declares its ranks, and every visible string is bound to what it describes.

```svg
<path data-series="legacy-http" data-ranks="1,2,4,6" d="M320,88 L440,144 L560,256 L680,368" fill="none" stroke="{accent}" stroke-width="2.4"/>
<text data-series="legacy-http" data-end="first" data-role="name" x="272" y="91.5" fill="{ink}" font-size="11" font-weight="600" font-family="{node-name}" text-anchor="end">legacy-http</text>
<text data-series="legacy-http" data-end="first" data-role="rank" x="304" y="91.5" fill="{muted}" font-size="9" font-family="{sublabel}" text-anchor="end">#1</text>
<text data-axis="0" data-state="Q1" x="320" y="416" fill="{muted}" font-size="9" font-family="{eyebrow}" letter-spacing="0.14em" text-anchor="middle">Q1</text>
```

`data-ranks` is the basis of every geometric check, so a series whose labels go missing stays in the verified set and the missing label is itself reported.

Manual check: vertices exactly on rank rows; ranks a permutation of 1..N per snapshot; straight segments; dots at every vertex with focal pairing (2.4px stroke, `r=4` against 1.2px, `r=3`); name, rank and caption bindings match visible strings; end labels on their series' row and in the correct outboard gutter. The gutter x is read off the figure: every label sharing an end and a role must agree on one column, so a resized plot needs no constant changed.
