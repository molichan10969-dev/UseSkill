# Semantic presentation primitives (section 3 detail)

Dashboard UX defaults, reconfigurable-view honesty rules, findings artifact, tabular results, provenance UX and the full credits-header contract. Summary is in `project-spec.md` section 3.

---

## 3. Semantic presentation primitives

The semantic roles and provenance apply to every selected surface. The dashboard
layout, tabs, browser controls and table interactions below describe the built-in
dashboard (and legacy web delivery); they are not requirements for external-only
QGIS or Observable interfaces. Those interfaces expose the same analytical
meaning and limitations through their own controls and metadata, as in section 2.0.

Agents should **not** freely reinvent dashboard UX. The `presentation` block declares the semantics; a renderer implements them. Standard primitives: `map`, `summary`, `metric`, `filter`, `legend`, `layer_control`, `feature_details`, `table`, `chart`, `timeline`, `provenance_panel`, `warning_panel`, `validation_status`.

**Stable semantic roles** (use these; avoid random hex) — eleven discrete
values, not slash-joined pairs:
`primary_result`, `secondary_result`, `source`, `context`, `constraint`, `excluded_area`, `warning`, `user_override`, `planned`, `hypothetical`, `selected_feature`.

Declare one `presentation.map.layers` entry per rendered dataset and give each
a role. Source data, derived results, human corrections and scenario geometry
must not collapse onto a single role — that is the distinction the reader needs
most, and the eval suite fails a view whose layers are all one role.

### Standard GIS UX defaults

For analytical GIS applications prefer this opinionated layout:

```
┌─────────────────────────────────────────────┐
│ Header / project title / status             │
├───────────────┬─────────────────────────────┤
│               │                             │
│ Summary       │                             │
│ Filters       │            MAP              │
│ Layers        │                             │
│               │                             │
├───────────────┴─────────────────────────────┤
│ selection / table / details when needed     │
└─────────────────────────────────────────────┘
```

Recommended layer hierarchy (top to bottom in table, but top = most prominent in the panel):
```
Results
Constraints
Project overrides
Source datasets
Reference/context
Basemap
```
The user must be able to visually distinguish: external source data, derived results, human corrections, and assumption/scenario geometry.

### Reconfigurable views

A static screenshot answers one question; the reader almost always has the next one
(*what if the threshold were 3 km? what does that scenario override actually cost?*).
Offer that as controls — a sidebar organised into tabs of collapsible sections, an
on/off control per layer group, and a live control for each parameter the analysis
turns on. Keep the interactivity small and legible: reconfiguring the published rule,
not a second analysis engine in the browser.

These rules keep a reconfigurable view honest:

* **The canonical position is the accepted run.** Every control opens at the value
  `project.yaml` declares, and returning to those values must reproduce the published
  numbers exactly. Declare them in `presentation.controls` so the renderer reads the
  analysis rather than restating it, and validate that the declaration still matches
  the thresholds the pipeline ran — a `presentation` block that drifts from the
  pipeline turns the whole view into a confident lie.
* **Off-canonical states must say so.** The moment any control leaves its canonical
  position, label the view as exploratory and offer a one-click reset. A what-if that
  looks identical to the accepted result is worse than no control at all. The one
  exception is a control declared `effect: published`, which only switches between
  results the run published (s. 2.7, Pages and the design language).
* **Re-apply rules; never re-measure geometry.** The browser may re-evaluate a
  published rule against values the pipeline measured in the analysis CRS. It must not
  compute distances, areas, buffers or reprojections of its own — those belong to the
  pipeline, in a projected CRS, in the run record. If a control changes a shape on the
  map (a different buffer radius), materialise that shape in the pipeline and switch
  between precomputed variants.
* **Scenarios switch between measured states.** To make an override reversible in the
  view, export the baseline measurement beside the effective one
  (`dist_kg_m` / `dist_kg_baseline_m`) and let the control choose. Never approximate
  the counterfactual, and never let switching an override off imply the source data
  changed.
* **Variants switch between precomputed results.** A switch that only chooses which
  measured columns to show (travel mode, analysis year, a second metric) is not an
  override. Declare it under `presentation.controls.variants` with its `options`, the
  `canonical` option the view opens at, and, when it addresses a table output, the
  columns each option shows:

  ```yaml
  controls:
    variants:
      - id: travel_mode
        label: Travel mode
        options: [walk, bike]
        canonical: walk
        output: scenario_summary
        fields: {walk: [walk_time_saved_h], bike: [bike_time_saved_h]}
  ```

  `presentation.controls_match_pipeline` checks that the canonical option exists and
  that every listed column is a declared column of that output.

### Findings

New material projects generate `findings.md` from accepted pipeline results,
independently of the selected delivery target. Existing projects without a
`findings` declaration retain their previous checks. Bind it as a normal hashed
output:

```yaml
findings:
  schema: openmapstack-findings/v1
  output: findings
outputs:
  findings:
    path: findings.md
    kind: document
    format: Markdown
    generated_by: render_findings   # a real declared processing step
```

`openmapstack.findings.write_findings(root, project, report=report, scope=scope,
findings=items)` writes Markdown with YAML frontmatter, using the current
execution's run ID and report before final output hashing. Each item has a unique
`id`, a pipeline-authored `statement`, `evidence` (analytical output keys), and
optional `limitations` (strings). Statements and numbers must come from the
pipeline's results, not an independent calculation or an invented narrative.
An empty result is a finding supported by the empty output, not a missing answer.
The optional `validation_report` argument selects a different project-relative
report path; the default is `validation/latest-report.json`.

The frontmatter follows the upstream packaged `findings-v1.schema.json` (not bundled in this install): question,
project/run identity, scope, validation statuses, assumptions/warnings, structured
findings, and cited output definitions (including declared column units and
meaning) with file hashes. Each evidence entry contains its `definition` and a
`files` inventory of project-relative `path`/`sha256` pairs. This inventory must
cover the primary output and every declared table download, exactly once:

```yaml
evidence:
  areas:
    definition: {path: data/derived/areas.csv, kind: table, downloads: [csv, xlsx]}
    files:
      - {path: data/derived/areas.csv, sha256: 'sha256:…'}
      - {path: data/derived/areas.xlsx, sha256: 'sha256:…'}
```

The writer expands downloads using the same paths as the run inventory and
rejects missing or unsafe evidence files. Validation rejects changed/missing
download files and omitted, duplicated or extra inventory paths. Markdown links
to every inventoried file. Findings bind analytical context through a SHA-256 of the
shared delivery semantics. The generated body links to the same evidence,
`project.yaml` and the validation report relative to the Markdown file.
Keep substantive method/uncertainty qualifications in the findings and supporting
result definitions; a short dashboard is not a reason to discard them.

`openmapstack validate` and `verify` check a declared artifact against the current
run, report, analytical context, output definitions/hashes and rendered body.
`findings.artifact_matches` exposes the same check to evals. This proves consistency
and provenance, not the truth of a statement: domain checks or independent oracles
must still establish analytical correctness. The run inventory includes the whole
Markdown file. Do not hash the run record/report into the findings: that creates
a circular dependency. Generate again on every canonical execution.

Selected delivery surfaces link to the findings artifact and its underlying
results. In built-in web dashboards, render `findings.md` inside a dedicated
**Findings** sidebar tab (`data-testid="findings"`, as provided by
`../templates/dashboard.html`) rather than exposing it only as a raw Markdown link:
write `findings.md` via `write_findings(...)`, pass
`openmapstack.findings.read_findings(root, project)` in the dashboard's
`app_data.findings` payload so the tab presents structured frontmatter metadata
(status, run ID, scope, context hash), formatted Markdown narrative, bound
evidence files with hashes, a collapsible YAML frontmatter block, and a
secondary link to raw `findings.md`. For QGIS delivery, expose the findings in
project metadata links and record the project-relative location in the abstract,
so a moved project folder retains the reference. Do not embed an absolute local
path or a findings hash in the `#openmapstack-view` delivery metadata; keep
`write_evidence(...)` and final output hashing separate from findings hashes.
Embedded chat is optional future work, not a requirement of this format.

### Tabular results

A table output shown in the view is a working table, not a picture of one:

* **Scrollable, with the header in view.** Put it in its own scroll container with a
  sticky header row and a sticky first column when it is wide; the page itself must
  not scroll sideways. Show the row count. Above roughly 50 rows add a text filter
  and keep scrolling inside the table; do not paginate a table that fits in memory.
* **Sortable and honest about units.** Sorting by any column header; `table.columns`
  supplies the labels and units for the header. Numbers are right-aligned with
  tabular figures and formatted in the reader's locale; the underlying value is
  unchanged.
* **Downloads next to the table.** A link per format in `downloads`, pointing at the
  file the pipeline wrote, relative to the dashboard (`data/derived/x.csv`), and
  shipped with it when the view is published. `presentation.table_downloads_linked`
  checks that the delivered dashboard links every declared download.
* **One source of truth.** The table the view renders is read from the same output the
  downloads come from, never a separately computed copy.

### Provenance UX

Make provenance inspectable in the UI, not hidden in a README. Selecting a feature should be able to show:

`Source`, `Dataset`, `Dataset version`, `Retrieved timestamp`, `Original feature ID`, `Transformation chain`, `Manual overrides`, `Override author`, `Override rationale`, `Evidence`, `Validation status`.

At the project level offer: `Sources`, `Assumptions`, `Manual edits`, `Processing steps`, `Validation results`, `Run history`.

#### Credits header

The provenance tab of a dashboard, or the provenance section of a report, opens with a credits block before any other provenance content. Write it in the view's language and render all three lines:

1. **Generated with:** a statement that the analysis was made with AI using the free OpenMapStack toolkit, linked to `project.generated_with.url` (https://jaakla.github.io/openmapstack-skills/).
2. **Analysis made:** the date and time of `runs.latest.completed_at`, shown with its UTC offset. Fall back to `project.updated_at` only for a view of a project that has no canonical run yet, and label it as such.
3. **Author:** `project.author.name`, with `project.author.email` as a `mailto:` link and `project.author.url`, when present, as a link.

Labels and surrounding prose may be translated. Keep the visible timestamp in
ISO 8601 with its offset, e.g. `2026-08-25T08:42:00+03:00`, also in a `<time
datetime="…" data-oms-credit="analysis" data-oms-clock-source="runs.latest.completed_at">`
element (`project.updated_at` as the source for the pre-run fallback). Preserve
these field identifiers when translating labels. The values come from the
manifest and run record, never from chat or a separate rendering clock.

**Renderer contract.** `openmapstack.credits.credit_payload(project,
completed_at=completed_at)` prepares the identity and time;
`html_credits(payload)` returns a static `data-openmapstack-credits` section with
linked `toolkit`, `author` and optional `author-url` fields identified by
`data-oms-credit`. Put it first in provenance, including in a labeled tab that
the reader can open. Do not put the only copy in JSON, a script, a template or
an invisible element. A hidden `role="tabpanel"` only qualifies when it has a
unique ID and a visible, enabled, named `role="tab"` with a unique ID, reciprocal
`aria-controls` / `aria-labelledby` and an inactive selection state
(`aria-selected="false"` when declared). Controls hidden
inside their own panel, disabled/inert controls and ambiguous IDs do not establish
access. Hidden descendants cannot supply an implicit tab label. These associations do not prove that a click handler works; browser QA
must actually open the panel. Dynamic controls must preserve the block. For QGIS,
`write_qgis_credits(qgz_path, payload)` adds desktop-visible author, abstract and
metadata links while retaining findings/provenance and other archive members.
Its abstract starts with three logical credit lines: toolkit identity
(`OpenMapStack`), the offset-bearing ISO analysis time, and author. The time line
includes `[clock:runs.latest.completed_at]` or `[clock:project.updated_at]` to bind
the source without depending on a translated label. Keep that marker when
translating; both the author metadata field and the third abstract line must
contain the exact `name (email)` author value (the abstract may add a translated
label followed by a colon and a final period). Link URLs remain bound to the
manifest. Source provenance, including other timestamps, follows these lines.
Earlier canonical helper headers without a marker remain supported; the old
English pre-run fallback label is also accepted for compatibility.

Capture one completion instant after analytical work and use it for every view,
`runs.latest.completed_at` and the run record. Render declared view outputs before
final output hashing. Legacy HTML snapshots that embed finalized aggregate run
hashes are rendered afterward and remain outside their own hash set; do not add
such a snapshot to the hash it embeds. Never embed a view's own final hash in it.
A canonical rerun refreshes credits; QGIS archives containing that run time may
change bytes even when their analytical layers reproduce.

**Checks and legacy compatibility.** Both fields are optional in the v1 schema
for compatibility, but their declared shapes are validated. A project with
neither field gets warning `credits_legacy_missing`, not a new hard failure or
an implicit pass. Declaring either opts into the complete pair: non-placeholder
name, email and safe absolute HTTP(S) URLs. New projects and updated deliveries
must declare both; the legacy warning is not an authoring exemption.
`credits.declaration_valid` checks identity and an offset-bearing canonical time
(or the explicitly labeled `project.updated_at` fallback only when no run exists).
`credits.rendered_matches` checks every selected HTML/QGIS surface and declared
report page, or known legacy view paths, against those values. Partial metadata, missing/hidden credits,
stale times and mismatched links fail. Preflight checks declarations; full
`validate` and `verify` also inspect artifacts. Geodata-only projects have no
rendered surface to inspect. These offline checks establish field/link
consistency, not remote URL availability or CSS/JS pixel visibility. In particular,
**the checker does not certify the meaning of attribution prose in any language**:
a toolkit anchor alone can pass its field/link predicate, even though omitting
the required AI/free-toolkit statement violates the delivery requirement above.
Renderers must emit that statement and a labeled pre-run fallback, if applicable;
reviewers must inspect their meaning in the view's language. The shared helpers
emit the required prose; static field checks are not a complete credits review.
Static HTML visibility recognizes only structural hidden markers and simple inline
lists with one declaration per property. Comments, strings, custom properties,
functions, repeated properties and unsupported visibility values return
`not_testable`, pointing to `visual.credits_visible_in_browser`; they never count
as a visibility pass. Run that browser assertion through explicit visual execution
(e.g. eval case 031 with `--mode visual`); ordinary `verify` does not schedule it
or add a browser capability gap for it. It opens the credits panel on desktop
and mobile and checks computed-visible block/field text against the manifest.
Stylesheets and CSS cascade/inheritance belong to this visual check, not the
static checker. Inspect attribution meaning in browser/native QA as well.
