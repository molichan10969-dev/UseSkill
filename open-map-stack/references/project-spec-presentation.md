# Presentation semantics (section 2.7 detail)

The full built-in dashboard presentation example, basemap and engine rules, dashboard edit-mode draft bundles, and multi-page views/design language. Summaries are in `project-spec.md` section 2.7.

---

### 2.7 Presentation semantics

The full example below illustrates a built-in map dashboard. Its layout, tabs,
browser editing and web-engine choices apply only to that selected surface.
External views map the shared analytical meaning onto their own interfaces;
see section 2.0.

```yaml
presentation:
  intent: analytical_workspace
  primary_view: map
  layout:
    type: map_with_sidebar            # map | map_with_sidebar | full_map | report
    sidebar:
      position: left
      width: medium
      organization: tabs              # tabs | stacked
      section_state: collapsible      # collapsible | static
      tabs:
        - id: analysis
          title: Analysis
          sections: [summary, metrics, criteria, assumptions, warnings]
        - id: findings
          title: Findings
          sections: [findings_metadata, findings_narrative, findings_evidence, findings_frontmatter]
        - id: map
          title: Map
          sections: [scenario_controls, filters, layer_controls, basemap]
        - id: edit
          title: Edit
          sections: [selected_feature, draw_geometry, draft_overrides, export_bundle]
        - id: provenance
          title: Provenance
          sections: [credits, provenance, overrides, validation, outputs, run_record]
  tables:                             # non-spatial outputs shown as scrollable tables
    - output: scenario_summary        # a kind: table output
      title: Scenario comparison
      downloads: [csv, xlsx]          # subset of the output's declared downloads
      default_sort: time_saved_h_year
  controls:                           # what the reader may reconfigure, and from where
    reconfigurable: true
    canonical_reset: true
    off_canonical_labelling: required
    filters:
      - id: min_area
        label: Minimum parcel area
        type: range                   # range | choice | multi_select | toggle
        field: area_m2
        unit: m2
        canonical: 20000              # the accepted value the pipeline ran
        step: 5000
      - id: education_threshold
        type: choice
        fields: [dist_school_m, dist_kg_m]
        canonical: 2000
        options: [1000, 1500, 2000, 2500, 3000]
        redraws: education_catchment_variants_geojson
    scenarios:
      - id: scenario_outage
        override: OVERRIDE-001        # the override this switch turns on and off
        canonical: true
        baseline_fields: [dist_school_baseline_m, dist_kg_baseline_m]
  map:
    engine_preference: maplibre       # maplibre | deck | kepler
    interaction:
      feature_select: true
      hover_tooltip: true
      zoom_to_selection: true
    basemap:
      # Required whenever a map is presented. Analysis geometry floating on
      # blank canvas is unreadable: the reader cannot tell which town, which
      # side of the river, or whether the CRS is displaced. Declaring the
      # basemap here is what makes "there is a background map" checkable
      # against the built product rather than a matter of trust.
      # Copy the configured fallback from ../templates/presentation.yaml and
      # verify its endpoints live; these placeholders describe the fields.
      id: goplex-protomaps
      kind: vector-style             # raster-xyz | raster-wms | vector-style
      url: "<verified light MapLibre style URL>"
      dark_url: "<verified matching dark MapLibre style URL>"
      tilejson: "<verified TileJSON snapshot URL>"
      attribution: "© OpenStreetMap contributors, Protomaps tiles by goplex.ee"
      default_visible: true
      note: "Reference/background map; not an analysis input."
    layer_groups:
      - id: analysis
        title: Analysis
        default_open: true
      - id: user_overrides
        title: Manual additions and corrections
        default_open: true
    layers:
      # semantic_role is the closed vocabulary in section 3. One entry per
      # rendered dataset; the group must be a declared layer_groups id.
      # ORDER IS BOTTOM-TO-TOP: the first entry is painted first, later
      # entries paint over it, and the basemap sits beneath all of them.
      # See section 5.3 for what this means in a QGIS layer tree, which
      # stacks the opposite way.
      - source: candidate_parcels
        group: analysis
        semantic_role: primary_result
        geometry: polygon           # point | line | polygon | raster
        style:
          visual_priority: primary
          opacity: 0.65
      # A layer holding browser-local draft state declares `persistence`
      # matching editing.draft_persistence. It is in the manifest so the
      # legend is complete, not as a claim about a delivered dataset: no file
      # backs it and no QGIS project can carry it, so the checks that hold the
      # product to the manifest (qgis.layers_match_manifest,
      # qgis.every_declared_layer_renders) skip it instead of failing it.
      - source: draft_overrides
        group: user_overrides
        semantic_role: user_override
        geometry: mixed
        persistence: local_storage
  legend:
    visible: true
    mode: semantic
  provenance_ui:
    feature_source_on_click: true
    show_source_timestamp: true
    show_override_badge: true
    show_assumptions: true
    credits:                          # first block of the provenance tab
      generated_with: true            # project.generated_with, linked
      analysis_timestamp: runs.latest.completed_at
      author: true                    # project.author name, mailto: email, optional url
  editing:
    allow_draw_geometry: true
    allow_attribute_override: true
    allow_hide_source_feature: true
    allow_add_annotation: true
    draft_persistence: local_storage
    export_format: openmapstack-override-bundle/v1
    canonical_application: pipeline_required
    targets:
      candidate_parcels:                  # rendered collection key
        label: Cadastral parcel
        source: cadastral_parcels         # immutable project source
        id_field: cadastral_id            # stable id in the rendered collection
        label_field: address
        fields:
          - view_field: land_use          # rendered/output alias
            source_field: siht1           # asserted source field in the override
            label: Land use
            type: choice                  # text | number | boolean | choice
            options: [ARIMAA, MAATULUNDUSMAA, TOOTMISMAA]
```

**`presentation.map.basemap` is required for map-primary views, and for every legacy v1 map block**, and its `tiles`/`url` and `attribution` are load-bearing rather than decorative. The dashboard must really request tiles from the declared endpoint and really display the declared attribution. Every party it credits must be visible; wording and order are free, so the map engine's own attribution control is enough and needs no second copy; `visual.dashboard_loads_in_browser` fails with `basemap_absent` when the manifest omits the basemap, when no tile request to the declared URL is ever issued, or when the attribution is not visible in the rendered product. Honor an explicit user choice, then prefer an appropriate local or official regional basemap (Estonia: Maa- ja Ruumiamet WMS). Otherwise use the preconfigured goplex.ee Protomaps vector fallback described in `web-delivery.md`. For `kind: vector-style`, `url` names the light MapLibre style; optional `dark_url` preserves automatic/manual theme switching, and optional `tilejson` pins its vector source. A style/TileJSON fetch alone is not tile evidence: the browser check resolves the observed metadata to actual tile templates. The dashboard may supply the manifest attribution itself.

Every basemap must declare `kind`: `raster-xyz`, `raster-wms`, or `vector-style`. A vector style requires `url`; `tiles` or `tilejson` alone cannot replace a style document. Raster kinds require `tiles` or `url`. **Migration:** older v1 manifests that omitted `kind` must add the actual kind before validation or regeneration. Read the provider metadata to identify it; do not infer it from a URL suffix or default an unknown kind to raster. The bundled templates already declare it explicitly.

`presentation.map.engine_preference` is a closed enum:

| Value | Meaning |
|---|---|
| `maplibre` | Default. Generate the reproducible delivered web map with MapLibre, normally reading PMTiles. |
| `deck` | Generate a MapLibre basemap plus a deterministic deck.gl overlay for density, flows, 3D magnitude, or very large rendered feature sets. |
| `kepler` | Generate an exploration-first kepler.gl view when UI-driven filtering, time playback, rapid aggregation, or interactive 3D is the primary need. |

Use the literal values above: `deck`, not `deck.gl`; `kepler`, not `kepler.gl`. QGIS is an optional selected companion for explicit delivery projects (required under legacy v1 material-analysis guidance) and is not a value in this web-renderer enum.

This enum is an authoring rule with no automated gate today: the JSON schema accepts
`presentation` as any object, and `openmapstack validate` does not check the value. The
contract is this section, not what the tooling happens to let through.

The preference selects an implementation; it does not move canonical state out of the manifest. `presentation` remains the reviewable source of layer, interaction, filter, view, and provenance semantics. Renderer-specific styles or configs are generated artifacts. For `deck`, pin every overlay parameter and validate that each declared layer renders. For `kepler`, pin the package/config version and assert after load that every expected dataset and layer ID is present; a schema mismatch that silently drops a layer fails validation. See `web-delivery.md` for the three renderer lanes and examples.

**Separate analysis semantics from rendering implementation.** The project declares *what* to show and its hierarchy (map/summary/metric/filter/legend/layer control/feature details/table/chart/timeline/provenance/warning). A renderer decides spacing, fonts, colors, controls. Prefer the **stable semantic roles** of section 3 (`primary_result`, `source`, `context`, `constraint`, `excluded_area`, `warning`, `user_override`, `planned`, and the rest) over arbitrary agent-chosen hex colors.

#### Dashboard edit mode and draft override bundles

When `presentation.editing` enables an operation, the dashboard may record it as
a browser-local draft. Edit mode never rewrites embedded source data and never
changes `project.status`, the validation report, or a run record. The dashboard
renders the effective preview as immutable base data plus active draft operations.

Drafts are scoped to the project id and base run id. A source refresh therefore
opens a different draft rather than silently applying edits to a new snapshot.
Undo/redo is represented by an event history; the exported bundle contains the
currently active operations and may also retain that history for audit.

`openmapstack-override-bundle/v1` is JSON with this minimum contract:

```json
{
  "schema": "openmapstack-override-bundle/v1",
  "status": "draft_unvalidated",
  "project": {
    "id": "tartu-development-access",
    "base_run_id": "run-20260825-145400",
    "inputs_hash": "sha256:..."
  },
  "exported_at": "2026-08-25T15:30:00Z",
  "operations": []
}
```

Each operation uses the override fields from section 2.3 and additionally records
the base run, target source version/hash, asserted prior value where applicable,
and `status: draft_unvalidated`. User-drawn coordinates are permitted because
they are explicit user geometry; mark them `geometry_origin: user_drawn` and keep
scenario/annotation/AOI semantics distinct.

The UI must distinguish preview capability:

- `analysis_rules_reapplied`: existing browser rules were re-applied to values the
  canonical pipeline already measured (for example hiding a candidate or changing
  an exported land-use value).
- `map_only`: the map changed, but downstream spatial measurements were not
  recomputed (for example moving a facility or drawing a new road in a phase-1
  editor).

An exported bundle becomes canonical only after a trusted pipeline importer
checks the project/run identity, verifies every source precondition, writes or
references real override geodata, reruns affected processing steps, reports every
override `applied`, `rejected`, or `not_testable`, and emits a new run record.

#### Pages and the design language

A project whose result needs more than one page — a citywide screening app and a
report on one district, say — lists them in a top-level `views:` block. Without it
the project has one page, its dashboard.

```yaml
views:
  - id: screening
    output: screening_view        # a declared output whose path is an HTML page
    archetype: workspace          # from the declared design language
    scope: citywide               # what this page's numbers describe
    entry: true                   # exactly one page opens first
  - id: detail
    output: dashboard
    archetype: report
    scope: north_west
    presentation:                 # overrides top-level presentation keys for this page
      controls:
        variants:
          - id: scenario
            options: [T, M, TM]
            canonical: T
            effect: published     # every option is a result the run published
```

`presentation.design_language` names the version of the design language the pages
follow (`openmapstack-views/0.1`; see `design-language.md`). Declaring it opts the
pages into that version's checks: every declared control is found and operated
through the version's state protocol, on whichever tab it sits. A project that does
not declare it keeps the checks that predate the language.

Every control in `filters`, `scenarios` and `variants` has an `effect`. The default,
`exploratory`, means that leaving the canonical position must show the exploratory
label and offer a reset. `published` is for a control that only switches between
results the run itself published, such as the scenarios a report compares side by
side; it needs no exploratory label. A sensitivity variant, a re-applied rule or a
reader's filter is never `published`.
