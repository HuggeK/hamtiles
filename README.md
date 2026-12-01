# HAMtiles

**Open map layers for amateur radio: CQ zones, ITU zones, countries and their subdivisions, and the Maidenhead grid. Built from OpenStreetMap and the official zone definitions, and shipped as vector data that any program can colour itself.**

> **Status: draft (v0).** This is a proposal for discussion, not working software yet. Nothing here is final: the
> formats, the names and the licences are all open to change. Comments are welcome in the issues.

## Why

Logging programs, contest tools, web maps and the small screens of radios all want the same few layers: which CQ
zone, which ITU zone, which country, which state or *län*, which grid square. Today each project draws its own,
or copies lines from another project whose source nobody knows. The free zone maps that exist are small hand-drawn
GeoJSON files with no stated origin, so their licence says little.

HAMtiles would make these layers **once, reproducibly and with a traceable source**, in formats for three kinds of
consumers:

| Consumer | Format | Example |
|---|---|---|
| Desktop and server tools, review | GeoJSON / FlatGeobuf | a logger's point-in-zone lookup, diffs in pull requests |
| Web maps | PMTiles (Mapbox Vector Tiles) | MapLibre GL JS on a phone, served offline by a radio |
| Small devices | HAMtiles compact binary + a one-header C reader | the LVGL maps of the Xiegu X6100/X6200 ([OpenX6X00](https://github.com/Guru-RF/OpenX6X00)), an ESP32 display |

The data is **vector, not pictures**. Each program chooses its own colours, line widths and which layers it shows.
That is what makes it useful for things like "colour the zones I worked today", "fill the grid squares in my log",
or a night theme on a radio.

## Layers

| Layer | What | Built from |
|---|---|---|
| `cq_zones` | the 40 CQ (WAZ) zones, covering the whole globe, seas included | zone definitions (below) + OSM boundaries + explicit cut lines |
| `itu_zones` | the 90 ITU zones, covering the whole globe | the same |
| `admin0` | countries (close to, but not the same as, DXCC entities) | OSM `admin_level=2` |
| `admin1` | states, provinces, *län*, oblasts... | OSM `admin_level=4` (per country, as OSM tags it) |
| `coast` | land outline, to clip boundaries to land for display | OSM land polygons |
| `labels` | a point and a name per feature, for placing text | computed (pole of inaccessibility) |
| `protected_areas` | national parks, nature reserves, protected areas (POTA, WWFF, Natura 2000) | OSM `boundary=protected_area`, `boundary=national_park`, `leisure=nature_reserve`: see [docs/programmes.md](docs/programmes.md) |
| `places` | bunkers, lighthouses, castles, mills, towers, peaks (WWBOTA, LH, WCA, MOTA, TOTA, SOTA) | OSM points and outlines, see [docs/programmes.md](docs/programmes.md) |
| `grid` | Maidenhead fields and squares (optional) | **computed, not stored**: see below |

### The Maidenhead grid is computed, not stored

The grid is plain arithmetic: fields are 20° of longitude by 10° of latitude (`AA`–`RR`), squares 2° by 1° (`00`–`99`),
subsquares 5′ by 2.5′ (`aa`–`xx`). Shipping it as data would only cost space. HAMtiles provides:

- a short specification and reference code (JavaScript for MapLibre, C for small devices) that makes the grid lines and labels for the area in view;
- optionally the same as an MVT layer in the PMTiles, for consumers that can't compute it (static renderers).

A client shows or hides each layer itself (MapLibre: `setLayoutProperty(id, 'visibility', ...)`; a radio: a layer flag).

## How the zones are built

A CQ zone is, for most of its length, a list of countries and subdivisions (US states, Canadian provinces, Russian
oblasts, Chinese provinces, Australian states...), plus a few meridians and parallels where it crosses open land or
sea. ITU zones are defined in the same way. So instead of drawing lines, HAMtiles **builds each zone from its
definition**:

```yaml
# zones/cq/05.yaml (illustrative)
zone: 5
name: "Eastern North America"
members:
  - iso3166_2: [US-ME, US-NH, US-VT, US-MA, US-RI, US-CT, US-NY, US-NJ, US-PA, US-DE, US-MD, ...]
  - iso3166_2: [CA-NS, CA-NB, CA-PE, CA-NL, ...]
  - osm_relation: 123456          # when an ISO code isn't enough
cuts:
  - meridian: -50                 # where the zone is bounded at sea or across land
    from_lat: 40
    to_lat: 60
sources:
  - "CQ WAZ zone list, as of 2018-04-01: https://cqww.com/cq_waz_list.htm"
```

The members are taken from OSM, unioned, extended over the sea to the cut lines, and the zones together must tile
the globe with no gaps or overlaps. Every line of every definition carries its source, so a reviewer can check it.

**Shared borders are stored once (topology).** When the lines are simplified for a small screen, neighbouring zones
keep exactly the same border, with no slivers and no gaps, and the files are smaller.

## Pipeline

```
OSM planet / country extracts ──┐
OSM land polygons ──────────────┤
zones/*.yaml (definitions) ─────┼─► build ─► topology ─► simplify per level ─┬─► GeoJSON / FlatGeobuf
                                │                                            ├─► PMTiles (MVT), z0–z8
                                │                                            └─► compact binary (.htb) + C header
cty.dat (test oracle only) ─────┴─► tests
```

Tools (all open source, run on a PC or in CI, never on a device): `osmium` for extracts, `mapshaper` or GEOS for
topology and simplification, `tippecanoe` and `pmtiles` for the tiles. Releases are versioned and checksummed, so a
consumer pins an exact version. See [docs/pipeline.md](docs/pipeline.md): GitHub Actions, Geofabrik extracts in a
matrix, a tested release once a month.

## Tests

- **Every polygon set tiles the globe:** no gaps, no overlaps, valid geometry, rings in the right direction.
- **Against an independent oracle:** [`cty.dat`](https://www.country-files.com/) (AD1C) lists a CQ zone, an ITU zone and a position for each prefix and for many single calls. Each such point must fall in a polygon of the same zone, and each exception is reviewed by hand. `cty.dat` is used to test, not shipped.
- **Against the definition lists:** every member of every zone definition is inside that zone, and in no other.
- **Golden files** for the compact binary, read back by the C reader and compared with the GeoJSON.

## Licences

| What | Licence | Why |
|---|---|---|
| Code (pipeline, readers, grid) and docs | MIT ([LICENSE](LICENSE)) | usable in any project, including GPL/LGPL firmware |
| Data derived from OSM | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) | required by OSM: share-alike for the database, attribution "© OpenStreetMap contributors" |
| Zone definitions (`zones/*.yaml`) | CC0 1.0 (proposed) | they record facts (which area is in which zone) and references, no OSM geometry; with any OSM coordinates in them they would be ODbL |

What this means for a consumer:
- a radio or a program may **ship and display** the data, with the attribution shown (in the map's corner, in the manual);
- someone who **changes the data and shares it** shares the changed data under ODbL;
- rendered pictures (Produced Works) need only the attribution.

The CQ zone list is © CQ Communications and WWROF. Which area is in which zone is a fact. HAMtiles would still ask
WWROF for its blessing before a first release. *(This is not legal advice.)*

## Consumers

- **[OpenX6X00](https://github.com/Guru-RF/OpenX6X00)** (Xiegu X6100/X6200 firmware), proposed in [issue #402](https://github.com/Guru-RF/OpenX6X00/issues/402):
  - the radio's LVGL maps read the compact binary (zone outlines, borders, more detail than its compiled-in coastline);
  - its web server serves the PMTiles and MapLibre GL JS to a phone, which draws a globe and colours zones, countries and grid squares from the radio's own log.
- Anyone else: loggers, contest tools, web pages, small displays.

## Roadmap

1. **v0.1:** `admin0` + `coast` + the grid code, the pipeline end to end, all three outputs. Proves the formats.
2. **v0.2:** `cq_zones` with all 40 definitions and the `cty.dat` tests.
3. **v0.3:** `itu_zones`.
4. **v0.4:** `admin1` for the countries contests and awards use (US, CA, SE, JA, VK, RU, CN, BR, ...).
5. **v1.0:** formats frozen, WWROF asked, first consumer shipping it.

## Open questions

- The official source for the ITU zones' boundaries, and its terms. The IARU publishes them for amateur use; the exact document still has to be found.
- How far to simplify for each output: a radio's 800×480 world view needs far less than a phone zoomed in on a state.
- DXCC entities as their own layer? Many are not countries (e.g. islands, special territories), and their boundaries are partly ARRL's own.

## Documents

- [docs/compact-format.md](docs/compact-format.md): the compact binary for small devices (draft)
- [docs/grid.md](docs/grid.md): the Maidenhead grid, computed in the client (draft)
- [docs/programmes.md](docs/programmes.md): activation programmes, what OSM has, and how areas are joined to references (draft)
- [docs/pipeline.md](docs/pipeline.md): the build in GitHub Actions and the monthly releases (draft)

---

Started by SH7HEK. 73!
