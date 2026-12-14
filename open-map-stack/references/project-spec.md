# Reproducible GIS Project Specification: `openmapstack-project/v1`

For any **material multi-stage GIS analysis**, the deliverable is a *project artifact*, not just a map, dashboard, or narrative. This file keeps the always-applicable rules; long contracts/YAML are in the detail files at the end, same section numbers. Read before compiling any non-trivial analysis. Scaffolds: `../templates/` (`project.yaml`, `presentation.yaml`, `validation.yaml`, `dashboard.html` here).

**Core principle:** reasoning may be exploratory; the delivered analysis must be deterministic, inspectable, and reproducible. The **chat transcript is not part of the analytical dependency graph**: every decision lands in the artifact, then you rerun (section 7).

## 1. Project layout

```text
my-analysis/  project.yaml (manifest)  pipeline.py  README.md
  data/source/ (immutable)  data/overrides/ (corrections/scenarios)  data/derived/ (outputs)
  validation/latest-report.json  runs/run-<UTC>.json  dashboard.html  project.qgz (optional, s.2.0/5)
```

`validation`/`presentation` live **inside `project.yaml`**; split only when unwieldy (`validation/validation.yaml`, `styles/presentation.yaml`; `styles/` also holds reused `maplibre-style.json`/`.qml`). Run id `run-<YYYYMMDD>-<HHMMSS>` UTC, same in manifest/report/filename. Simple tasks need not every file; material work always has `project.yaml`.

## 2. `project.yaml` schema (`openmapstack-project/v1`)

Manifest = *what/why*, pipeline = *how*; keep it human-reviewable. **Normative split:** upstream `schemas/project-v1.schema.json` (`manifest.json_schema`) governs *shape*; this document governs *semantics* and cross-file invariants. Detail-file YAML is illustrative. `schemas/`, `examples/`, `templates/pipeline.py` are **not bundled in this install**.

**Extensions:** additive only where the schema permits (`additionalProperties: false` = closed); extra keys are not executed/validated, must not replace/change standard fields, should be namespaced + README-documented, and if they affect results must be implemented in the pipeline with validation evidence.

### 2.0 Selectable delivery: `openmapstack-delivery/v1`

Detail: [project-spec-delivery.md](project-spec-delivery.md).

New projects record delivery explicitly (dashboard default; QGIS-only, Observable-only, combinations supported). The analytical project stays mandatory, identical pins/provenance/assumptions/CRS/overrides/validation/clean reruns for every selection.

- `targets`: nonempty; unique ASCII IDs starting with a letter; `kind` is `dashboard`, `qgis`, or `observable`; unknown kinds/versions rejected. `output` and `evidence` bind existing, distinct document outputs with distinct paths (evidence JSON, web HTML, QGIS QGZ). `inputs`: nonempty unique analytical keys (`geodata`/`table`). Persistent map sources name an output/format variant or override geometry, never an unexported source table; checked without PyQGIS/browser.
- Selection is separate from engine/scheduler/`engine_preference`. Unselected needs no artifacts/runtime; selected QGIS keeps static/load/render duties. Missing selected artifact fails; unavailable runtime is `not_testable`. All analytical outputs checked; incidental files select nothing.
- Shared `presentation` = meaning; layout/provenance UI/editing = view choices. External-only views need no dashboard tabs/sliders/reset. Every view exposes provenance/limitations. Map-primary and legacy map blocks require a basemap; reports may omit one.
- Evidence: embed one `openmapstack-view/v1` record per view (HTML script element; QGIS project variable/custom property plus visible `projectMetadata`), built by `openmapstack.delivery.metadata_json(...)`; call `write_evidence(...)` before the run inventory/hash. Rewriting a receipt cannot certify stale metadata. Bindings prove identity/consistency, not truth or every pixel.
- `mode: local` default. `hosted` (Observable) needs HTTPS `url`, `retrieved_at` with offset, a `build` document output, and a retained HTML snapshot; checks never certify remote state. Publication is separate and explicit.
- No `delivery` block means **legacy v1 behavior** including QGIS obligations, not dashboard-only. Unsupported explicit declarations fail. Migration is explicit; a rerun changing selection fails.

### 2.1 Head and interpretation

Detail: [project-spec-manifest.md](project-spec-manifest.md).

Required: `project.id/title/question/created_at/updated_at/status` (`draft | in_progress | validated | warning | failed`), `interpretation.objective`, `assumptions`. `interpretation` pins what the user wanted, including rephrasing. Assumptions have nonblank `id/statement/rationale`; duplicates/placeholders rejected, empty warns. Extra fields are metadata only.

`author` (name/email/url?) and `generated_with` (OpenMapStack, https://jaakla.github.io/openmapstack-skills/) feed credits (s.3). Author from user/git identity, ask if unknown, never invent/placeholder. Schema-valid can fail the audit.

Declare `project.aoi` (`bbox` `[minx, miny, maxx, maxy]` in the x/y order of `crs`) for any bounded place. Invalid bounds are rejected; `verify` checks local geodata against the AOI grown by half its width/height per side (`geodata.layer_extent_within_aoi`): entirely outside fails (`axis_swap_suspected` if flipping x/y puts a strict majority inside), some outside warns. A suspected swap is a diagnosis, not permission to swap (`formats-and-crs.md`).

### 2.2 Sources

Detail: [project-spec-manifest.md](project-spec-manifest.md).

Each source records enough to re-fetch exactly: `role`, `provider`, `dataset`, `source_url`, `access` (method, retrieved/downloaded times, landed file + table/layer, format, size, counts, exact `request_spec`), `version`, `selection` (bbox/filter/`semantic_predicates`/`completeness`), `license`, `schema` (CRS/key/field roles/columns received), `rationale`.

- **No fabricated coordinates or mock geodata** without explicit consent; use real official endpoints and record exact names/timestamps.
- Pin `version.identifier`/`published_at`; **"latest" is not reproducible** and a mutable alias is unpinned whatever else is declared. Record both retrieval and download times when they differ (validator needs one).
- Always give `rationale`, especially for a rejected obvious candidate; preserve `license` through transformations.
- Semantic predicates (ownership, access, status) need the authoritative field/domain and exact expression; missing/ambiguous never becomes the desired category.
- Bounded APIs: record matched total, page size, pages, returned count under `selection.completeness`; a full page is not proof of completeness.
- Warehouse sources declare a pin class: `local_snapshot` (approved file under `data/source/` matching `sha256`) or `backend_snapshot` (real identifier, future `retention_until`, accessible verification). Expired/inaccessible is `not_reproducible` (`provenance.every_source_pinned`, `source.pin`).
- **Secrets never enter `project.yaml`**; `access.connection` is a reference (`env:`, `service:`, `keyring:`, `file:` outside the project). Discovery is read-only; local materialisation needs explicit approval (`user-data-sources.md`).

### 2.3 Overrides: analyst knowledge as data

Detail: [project-spec-manifest.md](project-spec-manifest.md).

**Non-external facts belong in `overrides`**; sources are immutable (`source + override = effective input`), **never silently mutated**. Each override: `id`, `action` (`add_feature | edit_geometry | replace_geometry | modify_attribute | hide_source_feature | merge_features | split_feature | add_annotation | add_aoi | add_scenario`), target/layer/geometry, `geometry_origin` (`user_drawn | copied | scenario | photo_traced`), `rationale`, nonempty `evidence`, `created_at`, `created_by`. Validate target and asserted `from`; reject placeholder evidence; report `applied`/`rejected`/`not_testable`. Scenario features are marked hypothetical, separate from authoritative layers. Evidence via `value`/`source`/`title` or plain string; declaration does not prove a document exists.

### 2.4 Processing steps

Detail: [project-spec-processing-validation.md](project-spec-processing-validation.md).

Declare `analysis_crs`/`storage_crs` and ordered deterministic steps (`id`, `operation`, explicit inputs/source/output, `crs`, parameters, thresholds) rerunnable from the list alone, with symbolic names matching `outputs.*`. **The graph must resolve** (`manifest_graph_resolves`): inputs are source keys or earlier outputs; `outputs.*.generated_by` names a real step.

**Labels match the operation and measurement basis.** A Euclidean buffer is a `2 km straight-line proxy`, never a "walking catchment", unless a network/isochrone was computed; name columns for what they measure. Record the distance reference geometry (nearest edge vs centroid) as an assumption.

### 2.5 Outputs

Detail: [project-spec-processing-validation.md](project-spec-processing-validation.md).

Outputs are first-class (`path`, `format`, `generated_by`, `kind`: `geodata` default, `table`, or `document` view). Only declared `kind` changes checking, so declare tables. Geodata is `extent: local` near the AOI unless marked `extent: global`. Control-feeding artifacts are `role: exploratory_companion` with a `note` naming the accepted result.

Tables declare `table.key`, `table.columns` (name/type/label/unit), and `downloads` (e.g. `[csv, xlsx]`): sibling files the pipeline writes in the same step from the same rows, hashed and checked (`tables.downloads_consistent`), never browser-generated. Cells are machine-readable (plain numbers, point decimal, ISO dates, UTF-8); locale formatting and units live in the view and `unit`.

### 2.6 Validation

Detail: [project-spec-processing-validation.md](project-spec-processing-validation.md).

Check names are flat identifiers (`no_duplicate_cadastral_id`) appearing verbatim exactly once as `checks[].id`. `required` gates "done"; `domain_checks` carry name + expression. Any `warning`/`not_testable` makes overall status `warning`; only all-passed may set `project.status: validated`. Report run ID/hashes must match a real `runs/*.json`.

Project answers go in `validation.expectations[]` (`geodata.row_count`, `feature_present`, `feature_absent`, `feature_field_equals`, `field_range`), unverified until independently attested against check/args, inputs hash, and evidence; unverified values are not executed and changed inputs make attestations stale. `validation.metamorphic[]` declares conditional invariants (`input_permutation_invariance`, `duplicate_resistance`, `positive_buffer_monotonicity`), `not_testable` when preconditions fail; never enable mechanically (counterexamples in detail file).

### 2.7 Presentation semantics

Detail: [project-spec-presentation.md](project-spec-presentation.md).

Shared `presentation` declares meaning (layers, scenarios, metrics, canonical values, warnings); layout/tabs/editing/engine belong to the selected surface. Prefer stable semantic roles (section 3) over hex colors. `map.layers` is **bottom-to-top**; browser-draft layers declare `persistence` and are skipped by QGIS layer checks.

**Basemap** (map-primary/legacy): load-bearing, real tile requests + visible attribution or `basemap_absent` fails. Preference: user, local/official regional (Estonia: Maa- ja Ruumiamet WMS), goplex.ee Protomaps fallback (`web-delivery.md`). `kind` required (`raster-xyz | raster-wms | vector-style`; vector needs `url`, raster `tiles`/`url`); never infer kind from URL suffix.

**Engine:** `engine_preference` is `maplibre` (default), `deck`, or `kepler`, literal values, QGIS excluded; an authoring rule with no automated gate. Pin deck overlay parameters and kepler package/config, and validate every declared layer/dataset actually renders.

**Edit mode** drafts are browser-local (`openmapstack-override-bundle/v1`, `draft_unvalidated`, scoped to project + base run) and never rewrite source data, status, report, or run record; preview is labelled `analysis_rules_reapplied` or `map_only`. Canonical application requires the trusted importer, rerun, per-override report, and a new run record.

**Pages:** multi-page projects list `views:` (id, HTML output, archetype, scope, exactly one `entry: true`). `presentation.design_language` (`openmapstack-views/0.1`) opts into control checks. Control `effect` is `exploratory` (default: label + reset off-canonical) or `published` (only switches between run-published results).

### 2.8 Runtime, runs, warnings

Detail: [project-spec-runtime.md](project-spec-runtime.md).

Declare `runtime.implementation`/`environment`. Parameters (`openmapstack-parameters/v1`) turn one knob by argument/environment binding; canonical run passes nothing, and step/field values must equal `canonical` (`project.parameters_match_steps`).

A **sampled run** (`role: sample_area | sample_rows | sample_fraction`) proves execution, **never establishes the result**; its record declares `mode: sampled` with requested and realized sample, and `runs.latest` must never reference it (`runs.sample_isolation`). `--dry-run` only prints the command.

`runs.latest` is the canonical run; `warnings` (id/severity/layer/issue/statement/mitigation) surface known data limits in the UX. Run records inventory inputs (all `data/source/` + `data/overrides/`, pipeline/command files, dependencies) and outputs (every declared path) with real SHA-256 per file. The pipeline writes the record and updates `runs.latest`/`project.status` itself, never hand-patched. Aggregate hashes: sort unique paths lexicographically; per path feed SHA-256 the 8-byte big-endian UTF-8 path length, the path, then the file bytes; identical in manifest, report, and record.

## 3. Semantic presentation primitives

Detail: [project-spec-views.md](project-spec-views.md).

Roles/provenance apply everywhere; dashboard layout/tabs/controls are built-in only. Do not reinvent UX. Primitives: `map`, `summary`, `metric`, `filter`, `legend`, `layer_control`, `feature_details`, `table`, `chart`, `timeline`, `provenance_panel`, `warning_panel`, `validation_status`.

**Roles** (eleven): `primary_result`, `secondary_result`, `source`, `context`, `constraint`, `excluded_area`, `warning`, `user_override`, `planned`, `hypothetical`, `selected_feature`. One layer entry per rendered dataset; source, derived, corrections, and scenario geometry must not collapse onto one role.

**Reconfigurable views:** controls open canonical, returning reproduces published numbers, validated vs pipeline; off-canonical labelled exploratory + reset (except `published`); browser re-applies rules, never re-measures geometry (precompute variants); scenarios switch measured baseline/effective fields. Variants: `presentation.controls_match_pipeline`.

**Findings:** new material projects generate `findings.md` from pipeline results regardless of target, a hashed document output (`openmapstack-findings/v1`, `write_findings(...)` before hashing) citing outputs/definitions/evidence hashes; empty result is a finding; consistency, not truth, is proven. Never hash run record/report into it; regenerate each run. Dashboard Findings tab; QGIS metadata relative link.

**Tabular results:** scrollable table with sticky header (sticky first column when wide), row count, text filter above roughly 50 rows, sortable with declared labels/units, downloads linked beside it (`presentation.table_downloads_linked`), rendered from the same output as the downloads.

**Provenance UX:** inspectable in the UI: per feature source/dataset/version/retrieved/original ID/transformation/overrides with author, rationale, evidence/validation status; per project sources, assumptions, manual edits, steps, validation, run history.

**Credits header:** provenance opens with, in the view's language: (1) made with AI using free OpenMapStack, linked to `generated_with.url`; (2) `runs.latest.completed_at` with offset (labelled `project.updated_at` fallback only pre-run); (3) author + `mailto:` email + optional url. Use `credit_payload`/`html_credits`/`write_qgis_credits`; first in provenance, openable if tabbed, never only JSON/script/invisible. One completion instant for all views/record; render before hashing; never embed a view's own hash. Neither field warns `credits_legacy_missing`; either requires both. Static checks do not certify prose/pixels; inspect rendered text.

## 4. Pipeline generation

Deterministic, readable, **deliberately boring** (`pipeline.py` or SQL/GDAL/PDAL/QGIS model/Makefile), per-step source/retrieval/rationale/CRS comments (reproject before metric work; EPSG:4326 never for area). No logic only in LLM reasoning. **One canonical implementation creates every output**; wrappers wrap without duplicating processing/QGIS/report logic.

## 5. QGIS project output (`project.qgz`)

Detail: [project-spec-qgis-cli.md](project-spec-qgis-cli.md).

Selected/legacy QGIS is a layer- and style-perfect view of shared semantics over exact pipeline outputs; desktop-only needs no dashboard.

- GeoPackage datasources include `|layername=...` or load as non-spatial tables. Use GeoPackage/GeoJSON/FlatGeobuf; export a QGIS-facing copy instead of GeoParquet (`qgis.datasource_formats`).
- Official regional unauthenticated basemap for map-primary delivery (CARTO tiles now watermark); dashboard and QGIS backgrounds may differ.
- Every layer needs a complete `<srs>` (wkt/proj4, not only IDs) matching the data CRS, and hand-written `.qgs` needs `ProjectionsEnabled`; PyQGIS avoids these traps. Failures are confidently wrong maps that pass static checks.
- QGIS paints its first tree entry on top, opposite manifest order: reverse the tree, basemap last (`qgis.every_declared_layer_renders`); every declared group appears by id or title (`qgis.groups_match_manifest`). QGIS edits export back to `data/overrides/`.

## 6. Validation is a pipeline stage

Detail: [project-spec-qgis-cli.md](project-spec-qgis-cli.md).

Validation emits `validation/latest-report.json`; four statuses, never implicit pass: `passed`, `failed`, `warning`, `not_testable`. `openmapstack run` executes then validates. Clean-room copies only manifest/README/source/overrides/pipeline/dependencies (no derived/reports/records/caches/chat); missing dependencies fail explicitly.

CLI: `validate` (`--preflight/--json/--strict`), `verify` (no golden answer; `--rerun/--metamorphic/--json`), `run` (declared pipeline/environment, then validation; `--dry-run` inert), `inspect` (read-only). `validate` does not recalculate domain answers; `verify` recomputes bounded predicates; exact answers need current attestations.

## 7. Iteration into the manifest

Exploration is ad-hoc; decisions land in the artifact, then rerun. Don't patch the chat.

## 8. Templates and examples

Copy/adapt `../templates/` files above; upstream `pipeline.py`/Tartu example not bundled (s.2). **Established-stack bindings** (`openmapstack-integrations/v1`, [established-stack.md](established-stack.md)) bind tool files + execution summary without replacing processing/provenance; absent = v1 behavior; clean reruns retain ownership/delivery.

## Detail Files

- `references/project-spec-delivery.md`: s.2.0 full. Open with `muse.read` for delivery declaration/migration/verification.
- `references/project-spec-manifest.md`: s.2.1-2.3 YAML/rules. Open for head/AOI, sources/pins, overrides.
- `references/project-spec-processing-validation.md`: s.2.4-2.6 YAML/rules. Open for steps, outputs/tables, checks, expectations, metamorphic relations.
- `references/project-spec-presentation.md`: s.2.7 full. Open for presentation, basemap/engine, edit bundles, pages.
- `references/project-spec-runtime.md`: s.2.8 full. Open for parameters, sampling, run records/hashes.
- `references/project-spec-views.md`: s.3 full. Open for view UX, findings, tables, provenance, credits.
- `references/project-spec-qgis-cli.md`: s.5-8 full. Open for QGIS XML/CRS/tree, clean-room, CLI.
