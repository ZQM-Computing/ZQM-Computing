# ZQM Computing

ZQM Computing develops reusable open-source geospatial capabilities, technical patterns, and infrastructure, alongside professional GIS services that help fund the open work.

> **ZQM Computing develops reusable open-source geospatial capabilities and infrastructure patterns. ZQM Labs puts selected capabilities into practice as location-based games and community experiences.**

[Browse open-source repositories](https://github.com/ZQM-Computing?tab=repositories) · [Geospatial Cookbook Index](https://github.com/ZQM-Computing/geospatial-cookbooks) · [Global Observatory](https://github.com/ZQM-Computing/zqm-observatory) · [Services and studio](https://zqmlabs.com)

ZQM Computing focuses on practical, auditable geospatial engineering: tools, reproducible workflows, data infrastructure, and technical documentation. The work is intended to be reusable, but geographic coverage and applicability depend on source availability, licensing, data quality, and the target environment.

## How the organizations fit together

| Organization | Purpose |
| --- | --- |
| **[ZQM Computing](https://github.com/ZQM-Computing)** | Builds reusable open-source geospatial capabilities and infrastructure patterns; professional GIS services help fund this work. |
| **[ZQM Labs](https://github.com/ZQM-Labs)** | Applies selected capabilities in browser-first location-based games, quests, and community experiences. |

The organizations share branding, the [ZQM website](https://zqmlabs.com), and the tagline **Play more. Plan less.** Their repositories, release claims, and operational responsibilities remain distinct.

## Start here

1. **[Geospatial Cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks)** — start with the maintained index, repository manifest, documentation conventions, and quality-gate guidance.
2. **[PostGIS Cookbook](https://github.com/ZQM-Computing/postgis-cookbook)** and **[DuckDB Spatial Cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook)** — practical spatial SQL and analytical workflows.
3. **[GDAL Cookbook](https://github.com/ZQM-Computing/gdal-cookbook)** and **[GeoPandas Cookbook](https://github.com/ZQM-Computing/geopandas-cookbook)** — foundational raster/vector processing and Python analysis patterns.
4. **[STAC Cookbook](https://github.com/ZQM-Computing/stac-cookbook)**, **[GeoParquet Cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook)**, **[COG Cookbook](https://github.com/ZQM-Computing/cog-cookbook)**, and **[MapLibre Cookbook](https://github.com/ZQM-Computing/maplibre-cookbook)** — discovery, cloud-friendly formats, and web mapping.
5. **[Global Observatory](https://github.com/ZQM-Computing/zqm-observatory)** — public, early-stage work on evidence-oriented public-data intelligence. Read its current documentation and source-rights notes before relying on any specific workflow or output.
6. **[Services and proposed delivery scope](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/commercial-service-contracts.json)** — understand the GIS service categories and their stated boundaries.

The [annotated cookbook directory](https://github.com/ZQM-Computing/ZQM-Computing/blob/main/COOKBOOKS.md) explains individual topics and portfolio fit. The maintained cookbook index and repository READMEs are the better sources for current status; directory inclusion is not certification of completeness or production readiness.

## What is usable today — and what is exploratory

- **Cookbooks and repositories:** public source, examples, documentation, and tests are available where published. Each repository has its own dependencies, license, maintenance state, and validation evidence. Check its README and current CI before using it.
- **Synthetic and offline demonstrations:** useful for exercising schemas, interfaces, and workflow logic. They do not establish real-world source coverage, scientific accuracy, regulatory compliance, or operational deployment.
- **Global Observatory:** public and actively documented, but early-stage in important areas. Treat it as an evolving project, not a mature, comprehensive, or universally available data service. Verify each source, product, integration, and release independently.
- **Professional GIS services:** the service registry describes proposed delivery categories and boundaries, not an automatically available product or guaranteed engagement. Scope, data rights, jurisdiction, access, schedule, and deliverables require confirmation before work begins.

## Engineering areas

The repository collection includes focused patterns across:

- **Spatial databases and analytics:** PostGIS, DuckDB Spatial, pgRouting, pgSTAC, TimescaleDB, and point-cloud storage.
- **Formats and discovery:** GDAL, GeoParquet, STAC, COG, Rasterio, PySTAC, and related interoperability workflows.
- **Analysis and processing:** GeoPandas, QGIS, GRASS GIS, WhiteboxTools, SAGA GIS, PDAL, OSMnx, and Earth Engine.
- **Mapping and services:** MapLibre, GeoServer, MapServer, GeoNode, GeoNetwork, MapProxy, Pelias, and routing services.
- **Scientific and specialized workflows:** LiDAR, remote sensing, terrain, hydrology, meteorological data, and photogrammetry.

Use the [cookbook index](https://github.com/ZQM-Computing/geospatial-cookbooks) for the maintained repository map. This list is a navigation aid, not a promise that every topic has an equally complete or production-tested implementation.

## Principles

1. **Open sources, lawful use.** Respect source access controls, terms, privacy, licenses, and applicable law.
2. **Evidence before claims.** Record source, retrieval time, method, and limitations for analytical outputs.
3. **Reproducibility.** Prefer documented prerequisites, pinned dependencies where practical, and repeatable checks.
4. **Clear assurance boundaries.** Unit tests, integration tests, target-application checks, field validation, and production evidence are different things.
5. **No implied certification.** A passing test or green CI run supports only the specific check and commit; it does not prove production readiness, regulatory compliance, or scientific validity.
6. **Authorized operation.** Active testing is limited to systems owned by or explicitly authorized for the work.

## Services

Professional GIS work helps fund reusable open-source development. The documented service categories include:

| Service area | Typical scoped output | Boundary |
| --- | --- | --- |
| Preliminary GIS, parcel, and environmental screening | Reproducible map, source/coverage register, constraint summary, and uncertainty notes | Not a certified survey, legal determination, wetland delineation, engineering opinion, or regulatory approval |
| GIS automation and spatial data engineering | Tested ETL workflow, spatial database or format integration, QA, and runbook | Source rights, operational access, and deployment must be verified for each engagement |
| Web GIS, APIs, and spatial applications | Scoped mapping interface or API with data contracts, testing, and handoff | Security, hosting, external services, and production operation require separate acceptance |

See the [service-contract registry](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/commercial-service-contracts.json). It documents proposed scope and evidence requirements; it does not establish pricing, turnaround, jurisdictional availability, or licensed data access.

## Contribute and verify

- Browse [all ZQM Computing repositories](https://github.com/ZQM-Computing?tab=repositories) and read the repository-specific README and license.
- Prefer small, reproducible examples with expected outputs and test data.
- Document coordinate reference systems, units, nodata behavior, provenance, and version assumptions where relevant.
- Separate unit, integration, target-application, and production validation.
- Report defects with reproduction steps, environment details, and expected versus observed behavior.
- Treat cross-repository connections as unverified until manifests, configuration, or integration tests demonstrate the interface.

ZQM Computing is maintained by a solo maintainer. Repository maturity and review capacity vary; check the relevant project for current activity and contribution guidance.

## Related organization

[**ZQM Labs**](https://github.com/ZQM-Labs) develops browser-first location-based scavenger-hunt games, quest tooling, and community experiences. The two organizations collaborate where geospatial methods support a game, without merging their missions or implying that every Computing project is used by Labs.

[Visit zqmlabs.com](https://zqmlabs.com) · [Browse ZQM Labs repositories](https://github.com/ZQM-Labs?tab=repositories)

---

*Play more. Plan less.*


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Material changes use branches and pull requests; this notice does not authorize merges or deployments.
