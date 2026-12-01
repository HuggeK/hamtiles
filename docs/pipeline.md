# Build pipeline and monthly releases (draft)

HAMtiles is built in GitHub Actions and released once a month. Nothing is built on a user's machine or on a device.

## Limits to design for

For standard GitHub-hosted runners on a public repository (free):

| Limit | Consequence |
|---|---|
| ~14 GB free disk (more can be freed by removing preinstalled tools), 16 GB RAM, 4 cores | the **whole planet file (~80 GB) does not fit** |
| 6 hours per job | every job has to be small |
| 2 GiB per release asset | large layers are split by region |
| scheduled workflows in a public repository are **disabled after 60 days without activity** | each release must leave a commit, or a keep-alive is needed |

## Shape

```
on: schedule (the 1st of each month) + workflow_dispatch
 ├─ extract   matrix: one job per Geofabrik region (a country or a part of one, each a few GB at most)
 │            download the .osm.pbf, check its MD5, record its replication timestamp
 │            osmium tags-filter: boundaries, protected areas, peaks, bunkers, lighthouses, castles, mills, towers, water
 │            → FlatGeobuf per region and layer (uploaded as a workflow artifact)
 ├─ build     merge the regions → zones from zones/*.yaml → topology → simplify per level of detail
 ├─ test      zones tile the globe, cty.dat oracle, valid geometry, golden files for .htb
 │            any failure: no release
 └─ release   tag YYYY.MM: *.pmtiles, *.htb, *.fgb, SHA256SUMS, ATTRIBUTION (ODbL)
              release notes: source timestamps, tool versions, a diff against the previous month
```

## Sources

- **Geofabrik extracts** (`download.geofabrik.de`) instead of the planet: many small parallel jobs, each keeping only what it filtered out. Once a month is a modest load. The extracts are fetched politely, with a descriptive User-Agent and no retries in a loop.
- **Alternative for the administrative boundaries:** Overture Maps' *divisions* theme, OSM boundaries as GeoParquet that DuckDB can read selectively from cloud storage. Not tested yet. It could replace part of the matrix.

## Reproducibility

- Tool versions are pinned (osmium, GDAL, tippecanoe, pmtiles, mapshaper), ideally in one container image.
- Every release records the replication timestamp of each extract and the tool versions.
- A diff report per release: "CQ zone 16: unchanged; 312 new protected areas; 4 changed names".

## Consumers

A consumer pins a release (`2026.12`) and checks its SHA-256. It updates when someone chooses to, and never
follows "latest" by itself. OpenX6X00 would do this in its build, the way `tools/world_map_gen.py` makes
`world_map.h` today.

## Status

[`.github/workflows/release.yml`](../.github/workflows/release.yml) is a skeleton: started by hand only, it does
nothing but print the plan. The schedule is switched on when the pipeline exists.
