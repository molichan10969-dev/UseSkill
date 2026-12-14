# Icons (primitive)

A monochrome icon library for IT/cloud diagrams: 87 icons in 12 categories. Each icon uses `currentColor`, so it inherits ink from its parent SVG and adapts to the editorial skin or any user-onboarded brand palette. The SVG snippets live in the detail files below; this file is the index and the rules.

## Usage

Pick the icon name from the catalog below, open its detail file with `muse.read`, and copy the fenced `<svg>` snippet under its `### name` heading into your diagram. Default size is 24x24; wrap in `<g transform="translate(x,y) scale(s)">` to position and resize. Set `color`, `fill`, or `stroke` on the parent group/SVG to control color.

Every snippet declares `width="24" height="24"`, but `viewBox` is not always `0 0 24 24`: some brand marks use 100, 128, or 483 units, and `pentaho` and `sas` are wide while `hop` is tall. Keep each `viewBox` exactly as written or the mark distorts or crops.

Generic icons (Compute, People, Network, Data, Kubernetes, Action, DevOps, File formats, and `sql`) are stroked at 1.5px, hairline like the rest of the skill. Most brand, data-stack, language, and statistical icons are filled silhouettes, but `docker`, `terraform`, `aws`, `azure`, `github`, and `active-directory` are stroked Tabler marks. Don't mix stroked and filled styles in the same diagram unnecessarily.

There is no `mail` icon; use `file` as the fallback for email hand-offs.

## Catalog

### Compute (6) - `primitive-icons-generic.md`

`laptop` User laptop or workstation; `phone` Mobile phone or tablet client; `desktop` Desktop computer; `server` Physical server or VM host; `container` Container image or running instance; `vm` Virtual machine.

### People (4) - `primitive-icons-generic.md`

`user` End user or single actor; `users` Group / cohort / team; `admin` Privileged user / admin; `robot` Bot, agent, or automated process.

### Network (8) - `primitive-icons-generic.md`

`cloud` Cloud provider or boundary; `internet` Public internet; `cdn` CDN or edge cache; `firewall` Firewall or perimeter control; `vpn` VPN or encrypted tunnel; `load-balancer` Load balancer / traffic split; `gateway` API gateway or ingress door; `dns` DNS / name resolution.

### Data (8) - `primitive-icons-generic.md`

`database` Relational or document database; `file` Generic file; `log` Log file / event stream; `queue` Message queue / FIFO; `cache` Cache layer; `bucket` Object storage / S3 bucket; `backup` Backup or snapshot; `search` Search index / query.

### Kubernetes (6) - `primitive-icons-ops.md`

`pod` Pod (smallest deployable unit); `node` Cluster node; `service` K8s service / virtual endpoint; `deployment` Deployment rollout; `ingress` Ingress controller / route in; `volume` Persistent volume.

### Action (7) - `primitive-icons-ops.md`

`api` API surface / endpoint; `request` Outbound request; `response` Inbound response; `sync` Sync / reconcile loop; `lock` Locked / authenticated; `key` Key / secret; `alert` Warning / paged alert.

### DevOps (6) - `primitive-icons-ops.md`

`git-branch` Branch / fork point; `terminal` Shell / CLI; `pipeline` CI/CD pipeline; `bug` Bug / defect; `monitoring` Metrics / observability; `test` Test / experiment.

### Brand (20) - `primitive-icons-brand-platforms.md`, `primitive-icons-brand-databases.md`, `primitive-icons-sqlserver-hive.md`

`docker` Docker engine / image; `terraform` Terraform IaC; `aws` Amazon Web Services; `azure` Microsoft Azure; `github` GitHub; `kubernetes` Kubernetes; `gcp` Google Cloud; `postgres` PostgreSQL; `redis` Redis; `nginx` Nginx; `gitea` Gitea self-hosted git; `keycloak` Keycloak identity / SSO; `active-directory` Active Directory / LDAP identity directory; `minio` MinIO S3-compatible object storage; `mysql` MySQL; `oracle` Oracle Database; `sqlserver` Microsoft SQL Server; `sqlite` SQLite embedded database; `hive` Apache Hive data warehouse; `starrocks` StarRocks MPP analytical DB.

### Data stack (11) - `primitive-icons-data-stack.md`, `primitive-icons-query-bi.md`

`nifi` Apache NiFi data flow; `airflow` Apache Airflow scheduler / DAG runner; `hop` Apache Hop data orchestration / ETL; `pentaho` Pentaho PDI (Kettle) ETL & data integration; `dagster` Dagster data orchestration platform; `trino` Trino distributed SQL query engine; `superset` Apache Superset BI / dashboards; `redash` Redash open-source BI & dashboards; `tableau` Tableau data visualization; `powerbi` Microsoft Power BI; `jupyter` Jupyter / JupyterLab notebooks.

### Language (3) - `primitive-icons-language-stats.md`

`python` Python; `r` R statistical language; `sql` SQL / generic relational query.

### Statistical tools (5) - `primitive-icons-language-stats.md`

`spss` IBM SPSS Statistics; `sas` SAS analytics platform; `stata` Stata statistical software; `rstudio` RStudio / Posit IDE for R and Python; `qgis` QGIS open-source GIS platform.

### File formats (3) - `primitive-icons-ops.md`

`excel` Microsoft Excel spreadsheet; `csv` Comma-separated values file; `txt` Plain text file.

## License attribution

- **Tabler Icons** - MIT - https://github.com/tabler/tabler-icons
- **Simple Icons** - CC0 - https://github.com/simple-icons/simple-icons
- **Devicon** - MIT - https://github.com/devicons/devicon
- **log-z/logos** - MIT - https://github.com/log-z/logos

Each icon's own `Source:` line in its detail file names its library and upstream id. Five icons are direct fetches with no settled license in this set, marked "verify license before use" on their source lines: `hop`, `pentaho`, `dagster`, `sas`, and `stata`. Check before redistributing those.

All four libraries above permit redistribution, including in this repository's MIT-licensed source. Brand logos retain their respective trademarks; this set is for documentation and illustrative use only.

## Detail Files

Open the one file that holds the icon you picked, with `muse.read`; each contains the exact `<svg>` snippet and `Source:` line per icon.

- `references/primitive-icons-generic.md`: Compute, People, Network, and Data icons (26). Open for clients, servers, containers, users, cloud/network, database, queue, cache, and bucket marks.
- `references/primitive-icons-ops.md`: Kubernetes, Action, DevOps, and File formats icons (22). Open for pod/node/service, API/request/sync/lock, git/terminal/pipeline, and excel/csv/txt marks.
- `references/primitive-icons-brand-platforms.md`: `docker`, `terraform`, `aws`, `azure`, `github`, `kubernetes`, `gcp`, `nginx`, `gitea`, `keycloak`, `active-directory`, `minio` (12). Open for platform and infrastructure brand marks.
- `references/primitive-icons-brand-databases.md`: `postgres`, `redis`, `mysql`, `oracle`, `sqlite`, `starrocks` (6). Open for those database brand marks.
- `references/primitive-icons-sqlserver-hive.md`: `sqlserver` and `hive` (2), the largest snippets. Open only for Microsoft SQL Server or Apache Hive.
- `references/primitive-icons-data-stack.md`: `nifi`, `airflow`, `hop`, `pentaho`, `dagster` (5). Open for ingestion and orchestration marks; `hop`, `pentaho`, and `dagster` need a license check first.
- `references/primitive-icons-query-bi.md`: `trino`, `superset`, `redash`, `tableau`, `powerbi`, `jupyter` (6). Open for query, BI, and notebook marks.
- `references/primitive-icons-language-stats.md`: Language (`python`, `r`, `sql`) and Statistical tools (`spss`, `sas`, `stata`, `rstudio`, `qgis`) icons (8). Open for those marks; `sas` and `stata` need a license check first.
