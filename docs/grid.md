# The Maidenhead grid, computed in the client (draft)

The grid needs no data: each client makes the lines and labels for the area it shows. HAMtiles gives the
definition and reference code, so every consumer draws the same grid.

## Definition

| Level | Characters | Size (lon × lat) | Count |
|---|---|---|---|
| Field | `A`–`R`, `A`–`R` | 20° × 10° | 18 × 18 |
| Square | `0`–`9`, `0`–`9` | 2° × 1° | 10 × 10 per field |
| Subsquare | `a`–`x`, `a`–`x` | 5′ × 2.5′ | 24 × 24 per square |
| Extended square | `0`–`9`, `0`–`9` | 30″ × 15″ | 10 × 10 per subsquare |

Longitude is counted from 180° W and latitude from 90° S, longitude first in each pair: `JO76jv` is field `JO`,
square `76`, subsquare `jv`.

## In the client

- **Which level** follows the zoom: fields on a world view, squares from a continent view, subsquares close in.
- **Only what is in view** is made: for a view of `lon0..lon1`, `lat0..lat1`, the lines are the multiples of the
  level's step inside it, and a label goes at the centre of each cell (or its lower-left corner when cells are small).
- **On a globe**, lines are made as many short segments (for example every 1°), so that they follow the curve.
- **Fill** for "worked" cells: the client turns each logged `GRIDSQUARE` into its cell's rectangle and fills it.
  The log decides the colour, not the data.

## Reference code (to come)

- `grid.js`: makes a GeoJSON `FeatureCollection` of lines and label points for a bounding box and a level, to use as
  a MapLibre `geojson` source that is updated on `moveend`.
- `grid.h`: the same for C, calling back for each line segment and label, with no allocation.
- Both share one set of test vectors: lat/lon ↔ locator at every level, including the edges (180°, the poles).
