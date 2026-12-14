# Manifest head, sources and overrides (sections 2.1-2.3 detail)

Worked YAML and full rules for project head/interpretation/AOI, source pinning including warehouse pin classes, and overrides. Summaries are in `project-spec.md` sections 2.1-2.3.

---

### 2.1 Head and interpretation

```yaml
schema: openmapstack-project/v1

project:
  id: tartu-development-access
  title: Potential development areas near main roads
  question: >               # the original / ethical restated user question
    Identify potentially developable parcels meeting the specified
    accessibility and land-use criteria.
  created_at: 2026-08-25T08:15:03+03:00
  updated_at: 2026-08-25T08:42:11+03:00
  status: validated        # draft | in_progress | validated | warning | failed
  aoi:                     # optional area of interest; local outputs must lie near it
    bbox: [640000, 6455000, 685000, 6500000]   # minx, miny, maxx, maxy in crs x/y order
    crs: EPSG:3301
  author:                  # who the analysis is made for and by; shown in the credits header
    name: Mari Maasikas
    email: mari.maasikas@example.org
    url: https://example.org/mari     # optional author link
  generated_with:          # constant for this toolkit; shown in the credits header
    tool: OpenMapStack
    url: https://jaakla.github.io/openmapstack-skills/

interpretation:
  objective: >             # analyst interpretation of the objective
  assumptions:
    - id: A1
      statement: >-
        "Near a main road" means <= 2000 m planar distance.
      rationale: >-
        User did not specify travel time or road-network accessibility.
    - id: A2
      statement: >-
        Parcel area measured in EPSG:3301.
      rationale: Metric area calculation is required.
```

`interpretation` is where "what the user actually wanted" is pinned, including any
rephrasing you did. Each assumption must be an object with `id`, `statement`, and
`rationale`, all nonblank strings. The schema enforces this shape; `openmapstack
validate` and `project.assumptions_have_rationale` also reject duplicate assumption
IDs. An empty assumptions array is schema-valid but produces a warning. The audit
additionally rejects unresolved placeholder text.

Additional assumption fields are allowed as project-specific metadata. For example,
`scope: accessibility` and a project-specific scope glossary can describe where an
assumption applies, but OpenMapStack does not resolve scope references, check that
glossary, or restrict an assumption's effect based on `scope`. Put applicability
needed to understand the analysis in `statement` or `rationale`, so consumers of
the standard contract can still interpret it correctly.

The schema requires `project.id`, `title`, `question`, `created_at`, `updated_at`,
and `status`, plus `interpretation.objective` and `assumptions`, and closes
`project.status` to the five listed values. `author` and `generated_with` are delivery requirements: the
credits header (section 3) renders them. Fill `author` from the requesting user or
their version-control identity (`git config user.name` / `user.email`) and ask when
neither is known; never invent an author or leave a placeholder in a delivered view.
A manifest can be schema-valid and still fail the semantic audit.

Declare `project.aoi` whenever the question has a bounded place: a city, county,
country or study area. `bbox` is `[minx, miny, maxx, maxy]` in the x/y order of
`crs` (longitude/latitude or easting/northing), whatever a service's own bbox
order is. Both `openmapstack validate` and `verify` reject non-finite, inverted,
or zero-width/height bounds independently of the outputs. `openmapstack verify`
then runs `geodata.layer_extent_within_aoi` on every local geodata output: the AOI is grown by half its width and height on each side,
transformed into the layer's own CRS, and compared with every feature. A layer
entirely outside fails (`axis_swap_suspected` when flipping x/y would put a strict
majority of the outside features inside, otherwise `extent_outside_aoi`); some
features outside is a warning. Invalid AOI CRS declarations or coordinates fail
as `aoi_invalid`; unavailable transformation capabilities remain `not_testable`.
These checks catch what CRS labels and coordinate ranges cannot: near Tartu, `(26.7, 58.4)` and
`(58.4, 26.7)` are both legal lon/lat. A suspected swap is a diagnosis to explain,
not permission to swap without source evidence (`formats-and-crs.md`).

### 2.2 Sources

Each source records how it was found, retrieved, selected, and licensed — enough to re-fetch exactly.

```yaml
sources:
  cadastral_parcels:
    role: authoritative_input     # authoritative_input | context | reference
    provider: Maa- ja Ruumiamet
    dataset: cadastral parcels
    source_url: https://...
    access:
      method: WFS                # WFS | WMS | STAC | http(s) | api | s3 | local
      retrieved_at: 2026-08-25T08:18:12+03:00
      downloaded_at: 2026-08-25T08:18:12+03:00   # when the bytes were pulled
      file:                      # what actually landed on disk
        name: cadastral.gpkg     # or archive_name + extracted_file
        table_name: "Tartu maakond"   # layer/table bound inside the file
        format: GeoPackage (GPKG/SQLite)
        size_bytes: 55746560
        row_count: 79056
        column_count: 32
      request_spec: >-           # the exact query / bbox / params used
    version:
      published_at: 2026-08-24
      identifier: "..."          # STAC item id, release tag, table/layer id
      etag: "..."                # when the service publishes one
    selection:
      bbox: [25.4, 58.3, 26.9, 58.9]
      filter: "..."
      semantic_predicates:       # decision-critical coded fields
        - field: ownership_code
          domain_value: 1 = municipal
      completeness:              # required for bounded APIs
        matched: 1444            # service-declared total
        returned: 1444           # rows materialized after pagination
        page_size: 1000
        pages: 2
    license:
      name: "..."
      url: "..."
    schema:                      # the shape you received, not the one you hoped for
      crs: EPSG:3301 (L-EST97)
      key: cadastral_id          # stable feature identifier
      area_field: area_m2        # name the roles the analysis depends on
      columns:
        - cadastral_id
        - area_m2
        - geometry
    rationale: >-
      Selected as the authoritative cadastral geometry source instead of
      OSM/Overture.
```

**Rules:**

- **No hallucination of coordinates or mock geodata:** Fabricating coordinates or inventing synthetic baseline geometries is strictly forbidden without explicit user consent. Always fetch and process real, authoritative data from official endpoints (e.g. Maa- ja Ruumiamet S3/WFS, OSM Overpass, STAC). Record exact file names, table/layer names, and download timestamps.
- Pin `version.identifier`/`published_at` (Overture release, STAC item ID, OSM extract date, portal download date). **Pinning to "latest" is not reproducible.**
- Record `access.retrieved_at` and `access.downloaded_at` (when you actually pulled it). It answers "which version/date was the source?"
- Always give a `rationale` for choosing one source over another — especially when you *rejected* an obvious candidate.
- Preserve `license` metadata through every transformation.
- If the question depends on a semantic predicate such as municipal ownership, public access, or active status, document the authoritative field/domain and exact selection expression. Do not turn missing or ambiguous values into the desired category.
- For bounded APIs, record the service total (`numberMatched`, `resultCount`, or equivalent), page size, pages fetched, and final returned count under `selection.completeness`. A page filled to its limit is not proof of completeness. `openmapstack validate` also accepts `completeness` at the top level of the source for backward compatibility, but `selection.completeness` is canonical: the counts describe that selection.
- Describe the data you received in `schema` — its CRS, the key, the field roles the analysis depends on, and the columns. Earlier drafts used a bare `expected_fields` list; `schema.columns` supersedes it.
- `access.retrieved_at` and `access.downloaded_at` are interchangeable to the validator, which needs one of the two. Record both when they differ (a cached extract retrieved later than it was published).

#### Pin classes — warehouse and mutable sources

`version.identifier` pins a published release, a STAC item, or a dated
extract. It does not pin a warehouse table: "the parcels table on
2026-08-30" names a moving target unless something froze it. A source whose
bytes come from a query declares **which of two pin classes** froze them:

```yaml
sources:
  parcels:
    access:
      method: postgis
      connection: {ref: "env:PARCELS_DSN"}    # a reference, never a DSN
    warehouse:
      backend: postgis                        # duckdb | postgis | bigquery | motherduck
      account: geo-prod                       # host / project identity, no secrets
      database: gis
      schema: cadastre
      table: parcels
      query_sha256: "sha256:..."              # digest of the exact SELECT used
      schema_sha256: "sha256:..."             # digest of the discovered column list
    pin:
      class: local_snapshot                   # (1) user-approved local copy
      path: data/source/parcels.parquet
      sha256: "sha256:..."                    # real content hash of that file
      captured_at: "2026-08-30T10:00:00Z"
    # -- or --
    pin:
      class: backend_snapshot                 # (2) backend time travel / snapshot id
      identifier: "pg_export_snapshot:00000003-000001A8-1"
      captured_at: "2026-08-30T10:00:00Z"
      retention_until: "2026-12-31T00:00:00Z" # when the backend may drop it
      verification: {at: "2026-08-30T10:05:00Z", status: accessible}
```

| Pin | Reproducible when | Reported as |
|---|---|---|
| `local_snapshot` | the file exists under `data/source/` and matches `sha256` | `pinned`; a missing or edited file is `not_reproducible` |
| `backend_snapshot` | `identifier` names a real snapshot, `retention_until` is in the future, and the last `verification` did not find it inaccessible | `pinned`; expired or inaccessible is `not_reproducible` |
| none | `version.identifier` / `published_at` is present and not a mutable alias (`latest`, `current`, `head`, …) | `pinned` by version identity |

`provenance.every_source_pinned` and `validate`'s `source.pin` check apply
this table. A backend snapshot id plus a timestamp is **not** a pin once the
retention has lapsed; the honest result is `not_reproducible`, never `pinned`
because a string is present. A mutable alias in `version.identifier` is
unpinned whatever else is declared.

**Secrets never enter `project.yaml`.** `access.connection` is a reference —
`env:NAME`, `service:NAME` (a `pg_service.conf` entry), `keyring:NAME`, or
`file:/absolute/path/outside/the/project` — and the manifest is scanned for
password fragments, credentialed URLs, and well-known key shapes
(`source.credentials`, `provenance.no_inline_credentials`). Connector
discovery is read-only, and materialising warehouse data locally requires an
explicit approval; see `user-data-sources.md`.

### 2.3 Overrides — analyst knowledge as data

**Everything that is not a fact of an external dataset belongs in `overrides`.** Sources are immutable:

```text
immutable source + project override layer = effective analysis input
```

```yaml
overrides:
  - id: OVERRIDE-001
    action: modify_attribute          # add_feature | edit_geometry | replace_geometry
    target:                           # | modify_attribute | hide_source_feature
      source: pois                    #   | merge_features | split_feature
      feature_id: "12345"             #   | add_annotation | add_aoi | add_scenario
    change:
      field: status
      from: active
      to: closed
    rationale: "Source dataset is stale; the facility has closed."
    evidence: [{type: url, value: "https://..."}]
    created_at: 2026-08-25T08:26:00+03:00
    created_by: user         # user | analyst | agent | scenario

  - id: OVERRIDE-002
    action: add_feature
    layer: planned_roads
    properties:
      name: Proposed connector
      status: planned
    geometry_file:
      path: data/overrides/planned-road.geojson
    geometry_origin: user_drawn   # user_drawn | copied | scenario | photo_traced
    rationale: "Planned road absent from machine-readable geodata but relevant."
    evidence: [{type: planning_document, title: "...", page: 37}]
```

**Never silently mutate downloaded source data.** Overrides are first-class and carry provenance, rationale, evidence, author, and timestamp. They answer audit questions: *"Was this geometry imported or manually added?"* and *"Why was this record removed?"*

Before applying an override, validate that its target exists and that any asserted `from` value matches the immutable source. Reject placeholder evidence. The run report records each override as `applied`, `rejected`, or `not_testable`. Hypothetical scenario features do not require an external factual claim, but must use `geometry_origin: scenario`, say that they are hypothetical, and remain separate from authoritative presentation layers.

Every override requires a nonempty evidence list. Each entry identifies evidence
through `value`, `source`, or `title` (in that precedence order, using the first
nonempty field), or a plain reference string. A planning-document title and page
are valid without a `value` field. Declaration checks reject placeholders; they
do not establish that the cited document exists or proves the claim.
