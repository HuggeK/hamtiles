# Activation programmes: what OpenStreetMap has (draft)

Many amateur radio programmes are about *places*: parks, nature areas, summits, bunkers, lighthouses, castles,
mills, towers, lakes, islands. A map that shows their **areas**, and not just a dot per reference, answers the
question an activator actually has: *am I inside it?*

This page lists what OSM can give for each programme, and how HAMtiles would use it.

## OSM's own amateur radio tags

OSM has a tag family for programme references. The counts below are from taginfo on 2026-12-01:

| Tag | Objects | Mostly |
|---|---|---|
| `communication:amateur_radio:pota` | ~11 000 | areas (relations and ways) |
| `communication:amateur_radio:wwff` | ~2 800 | areas |
| `communication:amateur_radio:sota` | ~2 800 | summit nodes |
| `communication:amateur_radio:wca` | 44 | castles |

The coverage is very uneven. There are 694 distinct US POTA references, but no Swedish ones (`SE-` for POTA,
`SMFF` for WWFF, `SM/` for SOTA). **The reference tags can't be relied on alone. The geometry can.**

## Per programme

| Programme | References are | Geometry from OSM | Notes |
|---|---|---|---|
| POTA | parks, reserves | `boundary=protected_area`, `boundary=national_park`, `leisure=nature_reserve` | ~138 000 protected areas, ~5 900 national parks, ~152 000 nature reserves in OSM |
| WWFF | flora and fauna areas | the same, with `protect_class` | in many countries national parks, reserves and Natura 2000 sites |
| Natura 2000 | the EU network of protected sites | `ref:natura2000`, `natura2000_sitecode`, `protection_title` in many languages | sparse and inconsistent in OSM: see *Other sources* |
| SOTA | summits, and the activation zone 25 m (vertical) below the top | `natural=peak` | the zone can be **computed from terrain** (e.g. Mapterhorn), not drawn |
| WWBOTA | bunkers | `military=bunker`, `bunker_type` (~50 000) | |
| TOTA | towers | `man_made=tower` | |
| WCA | castles | `historic=castle` | |
| MOTA | mills | `man_made=windmill`, `man_made=watermill` | |
| Lighthouses | lighthouses | `man_made=lighthouse` | |
| LLOTA | lakes and lagoons | `natural=water` | |
| IOTA | island groups | `place=island`, `place=islet` | the groups themselves are IOTA's own |
| Tiles on the Air | 6-character locator squares | none needed | computed, see [grid.md](grid.md) |

## Geometry from OSM, references from the programme

1. HAMtiles ships **geometry** (ODbL), with the OSM tags that identify it (name, `protect_class`, any `communication:amateur_radio:*` reference).
2. The **programme's own list** (points with a reference and a name) stays with the consumer, which usually downloads it already. OpenX6X00's Field Ops does, in *Update list*.
3. A **join** puts the two together: the OSM reference tag when there is one, otherwise the area that contains the programme's point, with the name to settle ties (an area inside another, two reserves with a shared border).

This way HAMtiles never redistributes a programme's list. Their terms differ and are not checked here. The join
is a small, documented tool (C and JavaScript), not data.

## Other sources

OSM is not complete for every country's protected areas. Official open data can be added as separate layers, each
with its own attribution:

- **Natura 2000:** the European Environment Agency's Natura 2000 dataset.
- **Sweden:** Naturvårdsverket's protected areas (national parks, nature reserves, Natura 2000).
- Other national agencies in the same way.

*The licences of these sources still have to be checked before any of them is used.*

## What it gives

- **On a radio:** `htb_locate()` on the area layer answers "you are in SE-0123 / SMFF-0456". Field Ops can pick the reference from the GPS or the locator, and **warn when you are outside the boundary**.
- **On a phone:** filled areas on the MapLibre map, activated and hunted ones coloured from the log.

## Size

There are hundreds of thousands of protected areas. The web PMTiles can hold the world. A radio gets **one country
or region per file**, chosen by the user.
