# Processing, outputs and validation declarations (sections 2.4-2.6 detail)

Worked YAML and full rules for processing steps, geodata/table/document outputs, validation parity, attested expectations and metamorphic relations. Summaries are in `project-spec.md` sections 2.4-2.6.

---

### 2.4 Processing steps

```yaml
processing:
  analysis_crs: EPSG:3301     # CRS used for metric operations
  storage_crs: EPSG:4326      # CRS used for storage/interchange
  steps:
    - id: load_parcels
      operation: read
      source: cadastral_parcels
      output: parcels_raw
    - id: calculate_area
      operation: calculate_area
      input: parcels_raw
      crs: EPSG:3301          # explicit CRS per metric step
      output_field: area_m2
    - id: select_large
      operation: filter
      input: calculate_area
      expression: "area_m2 >= 20000"
      output: large_parcels
    - id: road_distance
      operation: distance_filter
      input: large_parcels
      target: roads
      max_distance_m: 2000
      output: candidate_parcels
```

- Steps are **ordered and deterministic**.
- Every step declares `operation`, explicit `input`/`output` and any `crs`, parameters, and thresholds. Think: a GIS engineer can rerun each step from the list alone.
- Use symbolic names (`candidate_parcels`) that match `outputs.*`.
- **The step graph must resolve.** Every `input`/`inputs`/`source` symbol is either a key in `sources` or the `output` of an earlier step, and every `outputs.*.generated_by` names a real step. Dangling symbols (a step consuming `all_roads` that nothing produces, or a consumer using a different name than the producer declared) make the manifest unrunnable while still looking complete. Validate this as `manifest_graph_resolves` — it is cheap and catches manifest/pipeline drift that no data check will.

**Labels must match the operation, and the measurement basis must be stated.** A Euclidean buffer is never a "walking catchment"; call it a `2 km straight-line proxy` unless a routable network or isochrone was actually computed, and name derived columns for what they measure (`straightline_time_school_min`, not `walk_time_school_min`). Distance thresholds also need their *reference geometry* recorded as an assumption: `ST_Distance(polygon, point)` measures from the nearest parcel edge, so a 100 ha parcel qualifies when one corner is in range, while a centroid rule would reject it. State which one you used — the two produce materially different result sets on large rural parcels.

### 2.5 Outputs

```yaml
outputs:
  candidate_parcels:
    path: data/derived/candidate-parcels.parquet
    format: GeoParquet
    generated_by: road_distance
  catchment_variants:
    path: data/derived/catchment-variants.json
    format: GeoJSON
    generated_by: buffer_catchments
    role: exploratory_companion    # optional; anything that is NOT the result
    note: >-                       # optional; say what it is and is not
      Precomputed buffers for every radius the view offers. Never the
      accepted result — education_catchments is.
```

Outputs are first-class, with `generated_by` traces back to a step.

Geodata outputs are `extent: local` by default and must lie near `project.aoi`.
Mark an intentionally wider layer, such as a world locator frame or a global
reference grid, `extent: global` to exempt it from that check.

An output that exists to feed a control rather than to answer the question must
say so. Mark it `role: exploratory_companion` and name the accepted result in
`note`, so no reader mistakes a what-if artifact for the finding.

#### Non-spatial table outputs

Many answers are tables, not geodata: a scenario comparison, a cost-benefit
summary, a ranked list of sites. Declare them as first-class outputs with
`kind: table`, the columns the reader depends on, and the formats people can
download:

```yaml
outputs:
  scenario_summary:
    path: data/derived/scenario-summary.csv
    format: CSV
    kind: table                     # geodata (default) | table | document
    generated_by: compare_scenarios
    table:
      key: [scenario]               # columns that identify a row
      columns:
        - {name: scenario, type: string, label: Scenario}
        - {name: time_saved_h_year, type: number, unit: h/year, label: Time saved}
        - {name: daily_crossings, type: integer, unit: trips/day}
    downloads: [csv, xlsx]          # sibling files: scenario-summary.csv, scenario-summary.xlsx
  dashboard:
    path: dashboard.html
    format: HTML
    kind: document                  # a view, not data: no data checks apply
    generated_by: render_dashboard
```

- **Only a declared `kind` changes how an output is checked.** An output without
  one is geodata; an unreadable format stays visible as `not_testable`. A table
  declared as geodata fails geometry checks, and a table left undeclared is an
  `outputs.undeclared_derived_files` warning, so declare it.
- **Write machine-readable values.** Plain numbers with a point decimal and no
  thousands separators, ISO 8601 dates, one header row, UTF-8. Locale formatting
  (`1 234,5`) and units belong in the view and in `table.columns[].unit`, never in
  the cells. `tables.columns_declared` fails a numeric column that holds formatted text.
- **Downloads are files the pipeline writes.** Each format in `downloads` is the
  output path with that format's suffix, written by the canonical pipeline in the
  same step from the same rows: CSV (RFC 4180, comma-separated, UTF-8) for tools,
  XLSX (one sheet, typed numeric cells, header row) for spreadsheet users. They are
  declared outputs, hashed in the run record, and `tables.downloads_consistent`
  verifies that every format holds the same columns and values. Never generate a
  download in the browser from data embedded in the page: what a reader downloads
  must be what the run produced.
- A table may be the primary output in Parquet or JSON records (an array of
  objects) as well; `downloads` then lists the human formats beside it.

### 2.6 Validation

```yaml
validation:
  required:
    - geometry_valid
    - crs_known
    - row_count_gt_zero
    - no_duplicate_cadastral_id      # <check>_<field>, one flat identifier
    - no_null_cadastral_id
    - source_semantics_verified
    - source_result_complete
    - overrides_applied
    - manifest_graph_resolves
    - view_controls_match_pipeline   # section 3: the view still matches the run
    - qgis_project_static_valid
    - manifest_report_parity
  domain_checks:
    - name: parcel_area_range
      expression: "area_m2 > 0 AND area_m2 < 100000000"
  expectations: []                  # optional independently attested answers
```

**Check names are flat identifiers**, not mappings: write `no_duplicate_cadastral_id`, not `no_duplicate: cadastral_id`. Every name in `required` and every `domain_checks[].name` must appear verbatim as a `checks[].id` in the report, so parity is a literal string comparison with no flattening rule to implement.

The `required` list gates "done"; the run *report* captures what that run actually evaluated.

Every required and domain check must appear exactly once in the report. `warning` or `not_testable` checks make the overall run/project status `warning`; only an all-passed report may set `project.status: validated`. The report run ID and hashes must match a real `runs/*.json` record.

Project-specific answers that generic checks cannot know belong in
`validation.expectations[]`, not in assistant prose and not in an assertion the
pipeline silently derives from its own output. Supported checks are
`geodata.row_count`, `geodata.feature_present`, `geodata.feature_absent`,
`geodata.feature_field_equals`, and `geodata.field_range`.

Start with an unverified proposal:

```yaml
validation:
  expectations:
    - id: accepted-parcel-count
      check: geodata.row_count
      args: {path: data/derived/parcels.parquet, equals: 1242}
      attestation:
        status: unverified
        reason: "Awaiting comparison with the cadastral register"
```

`openmapstack verify --json` reports the canonical
`expected_expectation_sha256`. After independently checking the answer, the
reviewer binds the exact check/arguments, current project inputs, and retained
evidence:

```yaml
      attestation:
        status: verified
        verified_by: "reviewer or authority"
        verified_against: "stable source or review-record locator"
        verified_at: "2026-08-30T00:00:00Z"
        evidence_path: validation/evidence/cadastral-count.json  # optional
        evidence_sha256: "sha256:<64 hex characters>"
        expectation_sha256: "sha256:<digest reported by verify>"
        inputs_hash: "sha256:<current runs.latest.inputs_hash>"
```

The verifier uses a fixed check allowlist, rejects unsafe project paths and SQL
identifiers, and does not execute unverified expected values. Editing the check
or arguments, changing `runs.latest.inputs_hash`, or changing a retained local
evidence file makes the attestation stale and produces a warning. Attestation
records reviewer evidence; it is not relabelled as an independently
reproducible oracle in reports.

#### Metamorphic relations — invariants without a golden answer

`validation.metamorphic[]` declares relations that must hold when an input or
parameter is perturbed in a controlled way. They need no frozen answer, so
they transfer to data nobody has an oracle for — and they are **conditional**:
each relation is valid only under preconditions the declaration must state,
and `openmapstack verify --metamorphic` reports `not_testable` with the reason
when a precondition does not hold on the actual data rather than guessing.

```yaml
validation:
  metamorphic:
    - id: parcel-order
      relation: input_permutation_invariance
      source: {path: data/source/parcels.geojson}
      outputs: [candidate_parcels]
      key: cadastral_id
      preconditions:
        tie_break: "candidates are keyed by cadastral_id; no selection depends on input order"
    - id: parcel-duplicates
      relation: duplicate_resistance
      source: {path: data/source/parcels.geojson}
      outputs: [candidate_parcels]
      key: cadastral_id
      preconditions: {dedup_key: cadastral_id, measure: set}
    - id: road-distance-monotonic
      relation: positive_buffer_monotonicity
      parameter: road_distance_m        # declared under runtime.implementation.parameters
      variant: {multiply: 3}
      outputs: [candidate_parcels]
      key: cadastral_id
      preconditions: {predicate: within_distance, expected: superset}
      limits: {timeout_s: 600, max_source_bytes: 67108864}
```

| Relation | Transformation | Expected | Valid only when |
|---|---|---|---|
| `input_permutation_invariance` | source features shuffled (deterministic `seed`) | outputs semantically equal | a deterministic `tie_break` rule is declared and `key` is unique in the output |
| `duplicate_resistance` | every source feature appended once more | outputs equal | the analysis deduplicates on `dedup_key` (unique in the source) and the output is a keyed *set*; counts and sums are rejected |
| `positive_buffer_monotonicity` | a declared numeric parameter increased (`multiply` > 1 or `add` > 0) | every baseline key survives (`superset`) | the parameter drives an inclusion `predicate` (`within_distance`, `intersects_buffer`, `within_buffer`) |

Each relation reruns the canonical entrypoint in an isolated copy prepared like
a clean rerun, perturbs only that copy, compares against the produced outputs,
and deletes the copy. The project's own `data/source/` and `data/overrides/`
are hashed before and after; a variant that mutates them fails. Unknown
relation names, `source` paths outside the immutable trees, non-growing
variants, and `duplicate_resistance` declared for a count or sum are
declaration failures, not skipped checks.

**Counterexamples — do not enable a relation mechanically:**

- a nearest-neighbour join with ties has no order invariance until the tie
  rule is fixed in the pipeline; declare `tie_break` only once it is;
- a facility *count* per parcel is not duplicate-resistant — duplicating a
  facility legitimately changes the count; only a keyed set of facilities is;
- an *exclusion* buffer (parcels farther than N m) is monotonic the other way;
  `positive_buffer_monotonicity` only establishes `superset` for inclusion
  predicates and refuses any other `predicate`;
- a threshold that also changes a classification (`tier1` below 1 km, `tier2`
  below 2 km) keeps the key set but changes attributes; the relation only
  compares keys, so declare it knowing that.
