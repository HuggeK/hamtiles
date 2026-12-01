# HAMtiles compact binary (`.htb`), draft v0

A small, read-only format for devices without a GPU or a vector tile decoder: a radio's LVGL map, a microcontroller
display. It is read with one C header and no allocation beyond what the caller chooses. It is not a tile format: one
file holds one level of detail for the whole world (or a region), and the reader culls by bounding box.

> Draft for discussion. Byte layouts will change before v1.0.

## Principles

- **Little-endian, aligned to 4 bytes**, so a memory-mapped file can be read in place.
- **Quantized coordinates:** longitude and latitude as signed 16-bit integers on a per-file scale. The default is
  360°/65536 ≈ 0.0055° (≈ 600 m at the equator), which is enough for a world or continent view on a small screen.
  A finer file can use 32-bit coordinates (a header flag).
- **Topology:** borders are stored once as *arcs*. A polygon ring is a list of arc indices, negative meaning
  reversed (as in TopoJSON). Neighbouring zones share their border exactly.
- **Delta + zigzag + varint** for the points of an arc: small steps take one byte.
- **A bounding box per feature and per arc** (quantized), so the reader skips what is not in view without decoding it.

## Layout

```
Header            magic "HTB0", version, flags, scale, layer count, offsets
Layer table       per layer: name (16 bytes, NUL-padded), kind, feature count, offsets
Arc table         per arc: bbox (4 × int16), point count, offset into the point data
Point data        per arc: first point (2 × int16), then (dx, dy) zigzag varints
Feature table     per feature: id (uint16), bbox, ring count, offset into the ring data, label offset
Ring data         per ring: arc count, then arc indices (int32, negative = reversed)
Labels            per feature: label point (2 × int16), UTF-8 name, NUL-terminated
```

`kind` is `polygon` (zones, admin areas, land) or `line` (borders without fill). A feature's `id` is the zone number
for `cq_zones` and `itu_zones`, and an index into the label table for admin layers, whose ISO 3166 code is stored
with the name.

## Reader API (sketch)

```c
#include "htb.h"

htb_t map;
htb_open_mem(&map, data, size);                     /* checks magic, version and offsets; no copies */

int layer = htb_layer(&map, "cq_zones");
htb_bbox_t view = htb_bbox_deg(-30, 30, 40, 75);     /* lon0, lon1, lat0, lat1 */

htb_feature_iter_t it;
for (htb_features(&map, layer, &view, &it); htb_feature_next(&it); ) {
    /* it.id, it.name; then each ring's points, already culled by bbox */
    htb_point_iter_t p;
    for (htb_ring_points(&it, 0, &p); htb_point_next(&p); )
        draw_to(project(p.lat, p.lon));
}

int zone = htb_locate(&map, layer, 59.3, 18.1);     /* point in polygon: 14 (CQ zone 14) */
```

`htb_locate` makes "which CQ/ITU zone is this grid square in" work on the device with no other data.

## Levels of detail

A release ships several files, each simplified for one use:

| File | Tolerance (approx.) | For |
|---|---|---|
| `world-low.htb` | ~20 km | a whole-world view on a small screen |
| `world-mid.htb` | ~5 km | continents, a 6 m map |
| `<region>-high.htb` | ~1 km | one country or region, zoomed in |

The sizes will be measured when the pipeline exists, not guessed here.

## Compatibility

- A reader refuses a file with an unknown major version.
- New layers and optional sections can be added in a minor version. Readers skip what they don't know.
