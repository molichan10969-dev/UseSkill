# Slopegraph detail

Detail for `type-line.md`, which holds the slopegraph layout, colour and honest-data rules. Open this file when building or checking a slopegraph for the rationale, contrast measurements, declaring-value code and manual check list below.

The `scripts/verify-slopegraph.py` file named in the upstream spec is not present in this skill's `scripts/` folder (checked 2026-12-15), so every check below is manual against the declared attributes. Do not claim a gate ran.

## Why this type

A slopegraph reads direction, steepness and crossings (who overtook whom) at once. Tufte's original (*The Visual Display of Quantitative Information*, 1983) is a table whose rows have been given an angle: every number is still printed, which is why both endpoints keep their labels.

- The plot sits inside `x` 40 -> 956, rotated value-axis caption at `x=24`.
- The 360px run against the 380px height puts the steepest shipped slope at 35 degrees and the flattest at 4 degrees, the spread needed before "halved" and "barely moved" look like different claims. Widening the run flattens every slope toward horizontal; leftover width belongs to the label gutters, and a name colliding with the axis cannot be fixed by moving a coordinate.
- The 4-10 series cap is higher than the parent line chart's 5 because eight-vertex polylines tangle in mid-plot and a slopegraph has no mid-plot. Endpoint labels colliding set the ceiling.
- No gridlines: every endpoint prints its own value, so a gridline carries nothing the figure has not already said. The two axis rules are the scale.
- Dots at both endpoints (`r=3`, focal `r=4`) because there are exactly two per series and both are where a value is read. The parent chart dots only the focal series because dots at eight vertices per series would be mush.
- Domain example: 100-550ms over `y` 420 -> 40 is 0.84px per millisecond. A tight domain differs from a truncated bar baseline: moving the origin leaves every slope unchanged when both axes move together, while bar ratios distort. It does magnify all slopes equally, so state the bounds in the source line.
- The 4px grid covers designed constants; endpoint `y` values are data-scaled and exempt. Legend rule `y=462` and `LEGEND` baseline `478` are off-grid in every chart type in `assets/` and stay, so this variant aligns with bar, line, scatter and treemap.

## Colour measurements

- Ink ramp 0.80 -> 0.62 ordered by left-hand value. Hard floor 0.53: that measures 3.03:1 against light paper, 0.52 measures 2.95:1, and every line here is data. The shipped ramp bottoms at 0.62 (3.84:1) rather than hugging the floor, leaving room to add a series.
- The ramp separates the ends of the range, not adjacent members: 0.80 and 0.74 are not distinguishable at 1.2px. It helps trace one line through a crossing and must never be the only way to tell two series apart.
- Default `accent` measures 4.71:1 on light paper and 5.21:1 on dark, less contrast than the top of the ink ramp it is meant to dominate, so focus is stroke weight (2.4px against 1.2px), the cue that survives both skins and greyscale.
- The default accent clears WCAG 1.4.11's 3:1 floor for a graphical object, but an onboarded accent may not, and a heavier stroke does not raise a contrast ratio. Focus therefore also rests on redundancy: position, endpoint labels (`ink` 11.8:1, `muted` 6.1:1), legend wording and stroke weight. Nothing rests on the accent alone. Accent contrast is a property of the skin's accent token; style-guide.md holds every skin to the contrast contract.
- The default accent passes AA as text (4.71:1), but an onboarded accent often does not. A focal value label in accent is the most common way to make a slopegraph fail contrast while looking deliberate, so labels stay `ink`/`muted`. Never set text in `soft` (3.48:1 on paper).

## Declaring the values

Every visible string that carries meaning is bound to an attribute stating the same thing. Each unbound string is a place the figure can lie while every geometric check stays green.

```svg
<!-- State captions: data-axis names the axis, data-state binds the text -->
<text data-axis="from" data-state="BEFORE" x="320" y="440" fill="{muted}" font-size="9" font-family="{eyebrow}" letter-spacing="0.14em" text-anchor="middle">BEFORE</text>
<text data-axis="to" data-state="AFTER" x="680" y="440" fill="{muted}" font-size="9" font-family="{eyebrow}" letter-spacing="0.14em" text-anchor="middle">AFTER</text>

<!-- A series: the line declares its two values, and each of its four labels
     declares which series and which end it belongs to -->
<line data-series="Recommender" data-from="238" data-to="431"
      x1="320" y1="303.5" x2="680" y2="140.5" stroke="{accent}" stroke-width="2.4"/>
<circle cx="320" cy="303.5" r="4" fill="{accent}"/>
<circle cx="680" cy="140.5" r="4" fill="{accent}"/>
<text data-series="Recommender" data-end="from" data-role="name" x="272" y="307" fill="{ink}" font-size="11" font-weight="600" font-family="{node-name}" text-anchor="end">Recommender</text>
<text data-series="Recommender" data-end="from" x="304" y="307" fill="{muted}" font-size="9" font-family="{sublabel}" text-anchor="end">238</text>
<text data-series="Recommender" data-end="to" x="696" y="144" fill="{muted}" font-size="9" font-family="{sublabel}">431</text>
<text data-series="Recommender" data-end="to" data-role="name" x="728" y="144" fill="{ink}" font-size="11" font-weight="600" font-family="{node-name}">Recommender</text>
```

Non-focal series: `stroke="{ink @ 0.68}"` at `stroke-width="1.2"`, dots `r=3`, names at `font-weight="500"`.

What each binding buys, and what omitting it costs:

| Binding | Without it |
|---|---|
| `data-from` / `data-to` on the line | Labels become the only record, and a series whose label went missing drops silently out of the verified set. |
| `data-end` on a value label | A printed number cannot be cross-checked against the value it claims to state. |
| `data-role="name"` on a name label | Two series names can be exchanged between rows, renaming both lines with every number still correct. |
| `data-axis` on a state caption | The captions can be swapped, reversing the direction every slope is read in. |
| `data-state` on a state caption | Swapping just the two visible strings leaves both captions in place and reverses the figure anyway. |

Manual check: all bindings present; each visible string matches its binding; no label sits nearer another series' endpoint than its own (a label on the wrong row renames the line); both axes share scale, origin and transform, tested separately because a shifted origin keeps rankings plausible while every rate is wrong; domain bounds stated in the source line.

No `transform` on a series line, bound label, ancestor `<g>` or CSS rule: checks read raw `x`/`y`, so `transform="translate(0 80)"` on one line would slide its endpoint 80px past every check. Transforms are rejected rather than resolved; bake the offset into coordinates. The rotated value-axis caption is exempt.

Print one complete number per value label. A unit suffix is fine (`208ms`); a thousands separator that changes the value is not, and neither is a second number: reading only the first numeric fragment would let `512,000` agree with metadata saying `512`.

In the shipped example one service regresses while four improve, so its line crosses three others. None of the crossings is annotated, because the connector says nothing about the path between endpoints.
