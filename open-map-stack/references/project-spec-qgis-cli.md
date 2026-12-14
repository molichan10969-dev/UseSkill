# QGIS output, validation stage and CLI (sections 5-8 detail)

QGIS datasource/CRS/layer-tree traps, the validation report and clean-room contract, the project CLI in full, templates/examples and established-stack bindings. Summaries are in `project-spec.md` sections 5-8.

---

## 5. QGIS project output (`project.qgz`)

When QGIS is selected (or legacy v1 material-analysis obligations apply), generate a first-class QGIS project whose declared output is a **layer- and style-perfect view** of shared presentation semantics. Match the web view when it is also selected; desktop-only delivery requires no dashboard.

### 5.1 Architecture & File Relationships
A `.qgz` file is literally a zip archive containing the `project.qgs` XML document. It must **reference the exact derived datasets and override files** produced by the pipeline — never an independent or disconnected analytical state:

```text
project.yaml
       │
       ├── pipeline.py
       │
       ├── data/
       │   ├── overrides/planned-road.geojson
       │   └── derived/
       │       ├── final-candidates.gpkg
       │       ├── education_catchments.json
       │       └── education_pois.json
       │
       ├── dashboard.html (MapLibre web view)
       └── project.qgz    (QGIS desktop view)
```

### 5.2 Critical QGIS Datasource Rules (Avoiding Non-Spatial Tables)
1. **GeoPackage vector layers:** The datasource string MUST include `layername=`:
   ```xml
   <datasource>./data/derived/final-candidates.gpkg|layername=final-candidates</datasource>
   <provider encoding="UTF-8">ogr</provider>
   ```
   *Warning:* If you omit `|layername=...`, GDAL opens the SQLite file without binding the geometry table, causing QGIS to load it as a non-spatial attribute table.
2. **GeoJSON vector layers:** Use relative paths:
   ```xml
   <datasource>./data/derived/education_catchments.json</datasource>
   <provider encoding="UTF-8">ogr</provider>
   ```
   **Use formats every QGIS build reads:** GeoPackage, GeoJSON or FlatGeobuf. GDAL's Parquet and Arrow drivers are optional build components that Debian/Ubuntu QGIS packages omit, so a layer on GeoParquet opens invalid there and the map draws nothing while every static check passes. Keep GeoParquet for analysis and export a QGIS-facing copy. `openmapstack validate` warns as `qgis.datasource_formats`.
3. **Tiled Raster Basemaps:** For map-primary delivery (and legacy projects), include an official tiled basemap matching the project region, and prefer one that answers unauthenticated requests. CARTO's raster XYZ tiles (`basemaps.cartocdn.com/rastertiles/…`) now return an *API KEY REQUIRED* watermark, so a project that ships them draws that watermark across every view. A dashboard using the global Protomaps vector fallback and its QGIS companion may legitimately carry different backgrounds; preserve the appropriate regional QGIS basemap rather than passing a MapLibre style to a raster provider. Every basemap layer must declare its own **complete** `<srs>` — see rule 4.
   - **Maa- ja Ruumiamet Baaskaart (WMS, EPSG:3301):**
     ```xml
     <datasource>contextualWMSLegend=0&amp;crs=EPSG:3301&amp;dpiMode=7&amp;featureCount=10&amp;format=image/png&amp;layers=BAASKAART&amp;styles=&amp;url=https://kaart.maaamet.ee/wms/alus</datasource>
     <provider>wms</provider>
     ```
   - **OpenStreetMap XYZ Tile Layer** (XYZ tiles are always Web Mercator, whatever the project CRS):
     ```xml
     <datasource>type=xyz&amp;url=https://tile.openstreetmap.org/{z}/{x}/{y}.png&amp;zmax=19&amp;zmin=0</datasource>
     <provider>wms</provider>
     ```
4. **Every layer needs a complete `<srs>`, and the project needs `ProjectionsEnabled`.** These are two halves of one requirement: without both, QGIS cannot reproject, and a project whose layers are in more than one CRS shows only the layers that happen to match the map's CRS.
   - **The declared CRS must also be the data's.** QGIS trusts the `<srs>` you write. GeoJSON without a `crs` member is WGS84 (EPSG:4326, RFC 7946), so a WGS84 export declared as EPSG:3301 draws a few metres from the grid's origin, far from the analysis. Declare EPSG:4326 for such files, or export them in the project CRS. `openmapstack validate` fails it as `qgis.layer_crs_data`.
   - A `<maplayer>` with **no** `<srs>` is assumed to be in the **project** CRS and is never reprojected. Omit it on a Web Mercator basemap in an EPSG:3301 project and QGIS reads the projected metres as Web Mercator metres: an extent around Tartu (`x=660900 y=6469325`) resolves to 50.13°N 5.94°E and the background map is drawn from the Belgian Ardennes, ~1500 km away, under correctly placed analysis layers. `openmapstack validate` fails it as `qgis.layer_crs`.
   - An **incomplete** `<srs>` is the quieter version of the same fault. `<spatialrefsys>` carrying only `<srid>`/`<authid>` reads back as an *invalid* CRS — `layer.crs().authid()` still answers `EPSG:3301`, so every static check passes, but QGIS can build no transform from it and silently paints nothing for that layer. Write the full element, with `<wkt>` (or at minimum `<proj4>`) alongside the identifiers:
     ```xml
     <srs>
       <spatialrefsys nativeFormat="Wkt">
         <wkt>PROJCRS["Estonian Coordinate System of 1997",…,ID["EPSG",3301]]</wkt>
         <proj4>+proj=lcc +lat_0=57.5175539305556 +lon_0=24 … +units=m +no_defs</proj4>
         <srsid>1259</srsid><srid>3301</srid><authid>EPSG:3301</authid>
         <description>Estonian Coordinate System of 1997</description>
         <projectionacronym>lcc</projectionacronym>
         <ellipsoidacronym>EPSG:7019</ellipsoidacronym>
         <geographicflag>false</geographicflag>
       </spatialrefsys>
     </srs>
     ```
   - A hand-written `.qgs` must also carry the project property that turns reprojection on. Without it the `<projectCrs>` element is discarded on read however complete it is, and the project opens in whatever CRS the reader's defaults supply:
     ```xml
     <properties>
       <SpatialRefSys><ProjectionsEnabled type="int">1</ProjectionsEnabled></SpatialRefSys>
     </properties>
     ```

   All three traps are specific to hand-written `.qgs` XML. Building through the PyQGIS API (`QgsRasterLayer("type=xyz&url=…", name, "wms")`, `QgsProject.setCrs`, `QgsProject.write`) avoids them: the providers resolve their own CRS and QGIS serialises everything it needs on save. Nothing about a project with these faults looks broken — layers are valid, datasources resolve, the render is not blank — which makes them **confidently wrong maps**, the worst failure mode in the catalogue.

### 5.3 Layer Tree Groups & Semantic Styling
The layer tree groups in `<layer-tree-group>` and map layers in `<projectlayers>` must mirror the shared presentation hierarchy (and the web view when selected):
- **Analysis Results:** Categorized symbols (`Tier 1 Prime: #2e7d32`, `Tier 2 Good: #f57f17`, `Tier 3: #455a64`) with fill opacity and distinct border colors.
- **Constraints / Catchments:** Semi-transparent buffer fills (alpha 25–35) with dashed outline strokes.
- **POIs:** Circle marker symbols with distinct category fills and white borders.
- **Transportation & Overrides:** Styled solid lines for existing infrastructure and dashed gold lines for scenario overrides (`#ffd54f`).
- **Basemaps:** Official grey WMS basemap checked by default, alternative XYZ tiles unchecked.

**The two renderers stack in opposite directions.** `presentation.map.layers` is ordered **bottom-to-top** (a web map paints later layers over earlier ones), while a QGIS layer tree paints its **first** entry on top. Writing the manifest order straight into the tree therefore inverts the visual hierarchy: it puts the analysis fill above the point layer that belongs on top of it, and an opaque fill then hides those points completely — in a project where every layer still loads valid, every datasource resolves, and the render is not blank. **Build the layer tree in reverse manifest order, with the basemap group last (bottom).** `qgis.every_declared_layer_renders` enforces the consequence rather than the form: each declared layer is removed from an otherwise identical render, and the result must differ, so a layer that paints nothing fails no matter why.

**Mirroring is checkable.** Every group declared in `presentation.map.layer_groups` must appear as a `<layer-tree-group>`, named by either the group's `id` or its `title` — matched case-insensitively, with spaces, underscores and hyphens treated as equivalent. So a group declared `{id: user_overrides, title: Manual additions}` may be named `user_overrides`, `Manual additions`, or `Manual-Additions` in the tree, but not `Extras`. A manifest group with no corresponding tree group means the QGIS project shows less than the dashboard claims, and fails `qgis.groups_match_manifest`.

Deliberate edits made in QGIS editable layers can be exported back into `data/overrides/` to update the pipeline inputs cleanly.

---

## 6. Validation is a pipeline stage

Validation is executable, not prose. `openmapstack-project/v1` runs it and emits a machine-readable report such as `validation/latest-report.json`:

```json
{
  "run_id": "run-20260825-081503",
  "status": "passed",
  "checks": [
    {"id": "geometry_valid", "status": "passed", "features_checked": 12458},
    {"id": "no_duplicate_cadastral_id", "status": "passed", "duplicates": 0},
    {"id": "poi_completeness", "status": "warning",
     "reason": "No authoritative completeness baseline available"},
    {"id": "pipeline_rerun", "status": "not_testable",
     "reason": "Sources unavailable from this environment"}
  ]
}
```

Agent **MUST distinguish four statuses** and never turn "not tested" into an implicit pass:

| Status | Meaning |
|---|---|
| `passed` | Actually checked, green |
| `failed` | Actually checked, red → blocks "validated" status |
| `warning` | Known limit / soft miss, surfaced in UX |
| `not_testable` | Could not run — **explicit**, not "passed by default" |

Rerun contract: `openmapstack run project.yaml` executes the canonical pipeline and
then validates the resulting artifact. A fresh environment with the documented
sources reproduces the project even without the original LLM conversation.

For an independent clean-room check, copy only the manifest, `README.md`, immutable
source data, override data, the declared pipeline/command files, and project-relative
`runtime.implementation.dependencies`. Do not carry derived outputs, validation
reports, run records, caches, rendered presentation artifacts, prompts, or chat
state into the second workspace. Execute the declared canonical entrypoint,
rerun full artifact validation, and compare normalized semantic outputs and
validation evidence. A missing dependency must fail explicitly; undeclared
access back into an eval harness or conversation is not reproducibility.

### 6.1 Project CLI

Install the repository's Python package and use the project manifest or its
directory as the command target:

```bash
openmapstack validate project.yaml
openmapstack verify project.yaml
openmapstack run project.yaml
openmapstack inspect project.yaml
```

- `validate` performs a full artifact audit: schema and metadata, assumptions,
  source URL/retrieval/version/selection/licensing, bounded-API completeness,
  projected analysis CRS, processing graph, override provenance and referenced
  geodata, declared outputs, report parity and status propagation, override
  application results, and run-record identity/hashes. `--preflight` limits the
  check to inputs and declarations before the first run. A missing
  `local_snapshot` file is `not_testable` in preflight, since generated source
  data may be absent in a clean checkout; a present file with the wrong hash
  fails, and full validation still fails when the file is missing. `--json` emits
  `openmapstack-validation-result/v1`; `--strict` treats warnings as a failing exit.
- `verify` derives an applicable check plan from the manifest and inspects the
  produced artifacts without requiring a repository-owned golden answer. It
  reports partial execution as warning, evaluates only allowlisted and current
  attestations, optionally performs the independent clean rerun with
  `--rerun`, and optionally executes every declared metamorphic relation with
  `--metamorphic`; `--json` includes applicability coverage and evidence class.
- `run` first performs preflight validation, invokes exactly the pipeline or
  shell-free command in `runtime.implementation`, and then performs the full
  artifact validation. For Python pipelines, it installs the Python dependencies
  in `runtime.environment` into a reusable `.openmapstack/venvs/` environment
  using the CLI's Python version. Flat package versions accept exact pins,
  `x` wildcards, and version constraints; `environment.packages` accepts a list
  of PEP 508 requirements (including extras and markers). PyYAML is included for
  manifest support. Setup uses `uv` when available, otherwise `venv` and `pip`;
  failures stop execution and report JSON `phase: environment`. The `python`,
  `gdal`, `proj`, `qgis`, `postgis`, and `postgresql` (alias `postgres`) fields
  describe external runtimes and are not passed to a Python package installer.
  Declare Python bindings explicitly under their distribution names (for example,
  `packages: ["pyproj>=3.7,<4"]`). With no Python dependencies, execution uses
  the CLI interpreter. Projects needing Conda, containers, SQL engines, another
  Python version, or another launcher can declare `runtime.implementation.command`
  as a string or argument list; explicit commands own their environment and bypass
  automatic setup. Use `--dry-run` to inspect setup and execution without installing
  anything. Exclude `.openmapstack/venvs/` from version control and run inventories.
  Runtime advisories appear on stderr or in JSON `warnings`, including on dry runs;
  they do not change artifact-validation status or `--strict` behavior. A Python
  mismatch warns without blocking: a major/minor pin accepts any patch release,
  while an exact patch pin or a version constraint is compared as declared. An
  explicit command's Python is not inferred from the CLI interpreter. Native
  requirements receive installation and verification guidance, with availability
  explicitly unverified. Install GDAL and required drivers/bindings in the actual
  pipeline runtime; a system Python binding is not automatically visible in a
  virtualenv. Install PostGIS on the target PostgreSQL server and enable it in the
  target database; a Python client does not provide the server extension. The
  exact declaration `gdal: DuckDB spatial extension` requests no separate system
  GDAL installation; the canonical pipeline must install/load `spatial` itself.
- `inspect` is read-only. It summarizes identity, CRS, pinned sources,
  overrides, ordered steps, outputs, latest run, and current validation issues;
  `--json` emits `openmapstack-inspection/v1`.

`validate` does not claim to recalculate project-specific domain answers; it
verifies that every declared pipeline check occurs exactly once with an
explicit result. `verify` independently recomputes the bounded artifact
predicates it can address. Exact project answers run only through current,
allowlisted attestations, and semantic fitness still requires authoritative
domain evidence rather than a generic CLI claim.

---

## 7. Iteration into the manifest

Agent exploration is allowed and encouraged to be ad-hoc, but every *decision* it makes must land in the artifact:

```
Run 1 → duplicate OSM features → prefer national dataset → update project.yaml rationale → rerun
Run 2 → missing planned road     → add override layer        → rerun
Run 3 → validation passes       → render final dashboard
```

If you discover a problem mid-run, update `project.yaml`, add the override, and rerun — don't patch the chat. The chat transcript is not part of the dependency graph.

---

## 8. Templates & examples

Grab a scaffold from `../templates/` and copy/adapt:

- `../templates/project.yaml` — full sparsely commented skeleton
- `../templates/presentation.yaml` — semantic presentation defaults
- `../templates/validation.yaml` — validation rules + report starters
- `../templates/dashboard.html` — built-in dashboard, including the Findings tab

Upstream also has a `templates/pipeline.py` skeleton and a worked Tartu example under `examples/tartu-development/`; neither is bundled in this install.

## Optional established-stack bindings

`integrations.schema: openmapstack-integrations/v1` binds authoritative tool
files and the derived execution summary without replacing the processing or
provenance contract. See [established-stack.md](established-stack.md) for the
integration boundary and examples; the upstream packaged project JSON schema and
`integration.bindings_valid` / `integration.evidence_matches` own its shape and
checks. Absent integrations preserve existing v1 behavior. A clean rerun must
retain declared ownership and delivery selection, and rebuild selected outputs.
