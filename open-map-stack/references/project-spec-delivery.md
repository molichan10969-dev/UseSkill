# Selectable delivery (section 2.0 detail)

Full contract for `openmapstack-delivery/v1`: target declaration, embedded evidence, hosted mode, legacy behaviour and migration. The summary and rules that always apply are in `project-spec.md` section 2.0.

---

### 2.0 Selectable delivery — `openmapstack-delivery/v1`

New projects record delivery explicitly. The built-in dashboard is the default;
a user's explicit selection replaces that default. QGIS-only, Observable-only,
and combinations are supported. The analytical project remains mandatory for
material analysis, with the same source pins, provenance, assumptions, CRS,
overrides, validation/run records and clean reruns for every selection.

```yaml
delivery:
  schema: openmapstack-delivery/v1
  targets:
    - id: dashboard
      kind: dashboard
      mode: local
      output: dashboard
      inputs: [candidate_parcels, scenario_summary]
      evidence: dashboard_evidence
# Both bindings above must name outputs with kind: document. The pipeline
# generates dashboard.html plus delivery/dashboard-evidence.json.
```

`targets` is a nonempty list. IDs are unique ASCII identifiers beginning with a
letter. Supported `kind` values are `dashboard`, `qgis`, `observable`; unknown
kinds/schema versions are rejected. A target's `output` and `evidence` bind
existing, distinct document outputs with distinct paths. Evidence is JSON; web
outputs are HTML; QGIS outputs are QGZ archives. `inputs` is a nonempty, unique
list of analytical output keys (`geodata` or `table`), including the datasets its
shared map/table presentation uses. Format-variant layer keys and explicit
immutable override geometry are resolved statically. Persistent map-layer
sources must name an output/format variant or override geometry, never an
unexported source-table name. This rule is checked without PyQGIS or a browser.

Selection is separate from the compute engine, scheduler, and
`presentation.map.engine_preference`. Unselected integrations require no
artifacts or runtime. Selecting QGIS retains desktop static/load/render
obligations. A selected missing artifact fails; an unavailable runtime is
`not_testable`, never a pass. All declared analytical outputs are still checked,
even if no selected view uses them. Incidental files do not select targets.

Shared `presentation` declares analytical meaning (layers, scenarios, metrics,
canonical values, warnings). `layout`, `provenance_ui` and browser editing are
view implementation choices. The built-in dashboard requires its layout and
provenance UI; external-only views do not require dashboard tabs, sliders or
reset controls. Shared controls, when declared, still must agree with the
pipeline. Every view exposes the source provenance and limitations appropriate
to its surface. A report may carry map-layer metadata without a basemap;
map-primary views retain the basemap requirement. Legacy manifests retain the
old requirement for every declared map block.

#### Evidence and target mappings

The pipeline embeds one `openmapstack-view/v1` JSON record in every view:

- HTML: `<script id="openmapstack-view" type="application/json">…</script>`.
  Escape `<` in the JSON as `\u003c` to prevent script termination. Web views also
  expose one visible `data-openmapstack-provenance` element with source providers
  and display all declared warning statements, independently of their layout.
- QGIS: native project variable `openmapstack_delivery`, set with
  `QgsExpressionContextUtils.setProjectVariable`, or a serialized custom property
  `openmapstack.delivery` retained by the integration. Use PyQGIS to save the
  project, preserving its other properties. Native `projectMetadata` exposes
  source providers, assumption statements and rationales, and declared warning
  statements in the desktop interface (for example, in its abstract).
  `delivery.evidence_matches` checks these fields without PyQGIS; hidden binding
  metadata alone cannot pass. The verifier reads serialized property/Option or project-variable
  representations without requiring PyQGIS.

Use `openmapstack.delivery.metadata_json(root, project, target)` to build this
record. It binds target ID/kind, analytical output byte hashes, and shared
semantics: project ID, interpretation, sources, overrides, processing,
presentation meaning, analytical output definitions (including table units),
and warnings. Layout/web-engine details and transient run
pointers are excluded. Different targets bind the same shared semantics.
This is machine-readable evidence, not a substitute for visible provenance.

After creating the views, call `openmapstack.delivery.write_evidence(root,
project)` before computing the run's output inventory/hash. Each target's
`evidence` output contains `openmapstack-delivery-evidence/v1`, the embedded
metadata and the view's SHA-256. Verification reads back actual artifacts,
compares metadata to canonical semantics and input hashes, and checks the
receipt's view hash. Rewriting a receipt cannot certify stale embedded metadata.
QGIS static/native checks and web smoke checks remain independent. These bindings
prove declared identity/consistency, not arbitrary analytical truth or every
rendered pixel. Existing dashboard visual checks also apply to a selected
map-primary built-in dashboard; generic external web checks impose no dashboard
DOM/tab structure.

`mode` defaults to `local`. `hosted` is supported for Observable exports and
additionally requires `url` (HTTPS), `retrieved_at` (timestamp with UTC offset),
and `build` (a distinct document output containing inspectable build/export
configuration). The pipeline retains an HTML export/snapshot and the receipt
binds its bytes, configuration hash, URL and retrieval timestamp. A URL alone is
insufficient. Checks inspect retained local evidence and do not query or certify
current remote state. Publication and authenticated service operation are
separate, explicitly requested actions. Tool-specific adapters/examples belong
to integration work; a supported export contract does not imply a hosted adapter.

#### Compatibility and explicit migration

This is a versioned extension within `openmapstack-project/v1`. A manifest
**without `delivery` retains legacy v1 behavior**, including its QGIS companion
obligations. Do not treat omission as a new-project dashboard-only default.
New templates record the default; unsupported explicit declarations fail rather
than reverting to legacy. Inspect reports `delivery.mode` as `explicit` or
`legacy` and lists declared targets.

To migrate, choose targets, add the declaration, bind their document/evidence
outputs and analytical inputs, then update the canonical pipeline to rebuild only
the selected deliverables and embed/write their evidence. Keep still-required
analytical outputs, remove obsolete target-specific generation/dependencies/check
IDs deliberately, and regenerate validation/run inventories. Preserve old
artifacts/evidence in an archive if needed; the CLI never deletes them or changes
the selection implicitly. Run validate, canonical execution and verify --rerun.
A rerun that changes delivery selection fails. Use a CLI whose check catalog
includes `delivery.declaration_valid` and `delivery.evidence_matches`; older
versions that ignore the extension cannot certify a migrated project.

Upstream, an offline delivery-profile example demonstrates default, external-only, combined and hosted-export contract paths, and the Tartu example retains legacy combined delivery until explicitly migrated; neither example is bundled in this install.
