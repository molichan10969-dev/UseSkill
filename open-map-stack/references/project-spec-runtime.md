# Runtime, runs and warnings (section 2.8 detail)

Parameter addressing, sampled-run isolation, run-record inventories and the canonical hash construction. Summary is in `project-spec.md` section 2.8.

---

### 2.8 Runtime, runs, warnings

```yaml
runtime:
  implementation:
    preferred_engine: duckdb-spatial
    pipeline: pipeline.py
    dependencies:                  # project-local files needed in a clean run
      - requirements.lock
      - config/analysis.toml
    parameters:                    # optional; how a variant run turns one knob
      - id: road_distance_m
        type: number               # integer | number | string
        canonical: 2000
        binding: {argument: "--road-distance-m"}   # or {environment: OMS_ROAD_DISTANCE_M}
        step: road_distance        # optional pair: the step that consumes it
        field: max_distance_m      # ... whose value must equal `canonical`
      - id: sample_area            # optional; the knob a sampled run turns
        type: string
        canonical: ""              # a canonical run samples nothing
        role: sample_area          # sample_area | sample_rows | sample_fraction
        sample: "26.68,58.35,26.76,58.39"   # what bare `--sample` binds
        binding: {argument: "--sample-area"}
  environment:
    python: "3.13"
    duckdb: "1.5.3"
    gdal: "3.9.x"
    proj: "9.4.x"

runs:
  latest:                       # the CANONICAL run; never a sampled one
    id: run-20260825-081503
    started_at: "..."
    completed_at: "..."
    status: passed              # passed | warning | failed
    inputs_hash: "sha256:..."   # hash of sources+overrides+pipeline
    outputs_hash: "sha256:..."
    record:                     # optional; the run record is also resolved
      path: runs/run-20260825-081503.json   # by convention from the run id
    validation_report:
      path: validation/latest-report.json

warnings:                        # known, unresolved data-quality limits
  - id: DATA-001
    severity: medium
    layer: pois
    issue: completeness_unknown
    statement: >-
      This dataset may omit recently opened or closed locations.
    mitigation: >-
      Verify material POIs against authoritative local sources before
      consequential decisions.
```

`runtime.implementation.parameters` is the versioned parameter-addressing
contract (`openmapstack-parameters/v1`). The canonical run passes nothing and
must produce the accepted result; a binding exists so a metamorphic relation or
a benchmark can run *the same pipeline with one knob turned* without editing
it. When `step`/`field` are given, `openmapstack verify` fails
`project.parameters_match_steps` if the step's declared value drifts from
`canonical` — the same honesty rule as `presentation.controls`.

#### Sampled runs

A wide-area, high-resolution analysis can run for hours before a late step
fails. A **sampled run** executes the same pipeline over a deliberately smaller
slice so that failure arrives in minutes. A parameter opts into this by
declaring a `role`, which is how `openmapstack run --sample`,
`--sample-area`, `--sample-rows`, and `--sample-fraction` address it. (Note
that `--dry-run` is a different thing entirely: it prints the command and
executes nothing.)

Sampling rules on top of the parameter contract above:

- at most one parameter may claim each role;
- `canonical` must be the role's *no sampling* value (`""` for a string, `0`
  for a number) — a canonical run passes nothing, so it must process the
  full inputs;
- `sample` is optional, must differ from `canonical`, and is what bare
  `--sample` binds; without it the role needs an explicit value on the
  command line;
- an explicit flag value equal to `canonical` is refused rather than run:
  `--sample-rows 0` samples nothing, so accepting it would label a full run
  `sampled`;
- a sampling parameter must **not** pair `step`/`field`: it selects *input*,
  not a processing threshold, so there is no step value to agree with.

**A sampled run proves the pipeline executes. It never establishes the
result.** Clipping to a test AOI breaks every neighbourhood operation at the
cut; row sampling destroys the spatial coherence a join depends on;
downsampling a raster changes areas and slopes non-linearly. Sampled counts and
aggregates are therefore not answers and must not be surfaced as such or bound
into `validation.expectations`.

That is enforced structurally rather than by convention. A sampled run
legitimately produces a different `inputs_hash` — clipped inputs are different
bytes — so it cannot share the canonical hash chain. On top of that:

- its `runs/<id>.json` record MUST declare `mode: sampled` (a record with no
  `mode` is canonical) and a `sample` object carrying `requested` and
  **`realized`**, plus an optional `scale_factor` in `(0, 1]`. Recording only
  what was requested is a failure: `TABLESAMPLE` and its equivalents
  approximate, so the realized rows, AOI, or resolution are the measurement;
- a canonical record MUST NOT carry a `sample` object;
- `runs.latest` MUST NOT reference a sampled record. It is what `verify`, the
  clean-rerun protocol, and every expectation attestation bind to, so a sampled
  record reaching it would launder a smoke test into a result.

`openmapstack validate` reports this as `runs.sample_isolation`; the same
invariant is exposed to external harnesses as the
`validation.sample_run_not_promoted` check.

`openmapstack run --sample*` additionally re-inspects the tree afterwards and
fails the command if the pipeline promoted its own sampled run by any route:

- moving `runs.latest.id` to the sampled record;
- rewriting or deleting the record `runs.latest` already resolves to. The id
  never changes in this case, so comparing ids alone would report success while
  the run of record has quietly become sampled evidence;
- writing no run record marked `mode: sampled` at all. A pipeline that ignored
  the sampling arguments leaves nothing recording that this run sampled, or
  what it realized, and an unmarked run reads as a canonical one.

It also reports any declared output the sampled run overwrote **or removed** —
those files no longer hash to what the canonical run recorded, so the project
is correctly no longer `validated` until it is re-run in full. Under `--strict`
that report is a failure.

**Warnings** give the explicit confidence/incompleteness handling. The rendered UX surfaces them (don't imply autoconfirmed geodata is current/complete). **Runs** capture what changed between executions and let a new engineer `rerun` tomorrow.

The corresponding `runs/<id>.json` record MUST contain `inputs` and `outputs`
file inventories. Each entry has a project-relative `path` and a SHA-256 of
the real file. Inputs MUST include every file under `data/source/` and
`data/overrides/`, the canonical pipeline or project-local command files, and
every declared runtime dependency. Outputs MUST include every declared
`outputs.*.path`; presentation artifacts may also participate.

The canonical pipeline writes the run record and updates `runs.latest` and
`project.status` in `project.yaml` itself.
Never patch them by hand: a clean rerun writes a new timestamped record, so a
hand-edited pointer names a record that does not exist.

`inputs_hash` and `outputs_hash` are canonical file-set hashes, not hashes of
manifest prose. Sort the unique inventory paths lexicographically. For each
path, feed SHA-256 an unsigned eight-byte big-endian length of its UTF-8 path,
then the UTF-8 path, then the complete file bytes. The same aggregate MUST be
recorded in the manifest, validation report, and run record. Validators MUST
recompute per-file and aggregate hashes and reject matching-but-invented,
missing, stale, duplicate, or incomplete inventories.
