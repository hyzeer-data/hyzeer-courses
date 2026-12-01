# File format

Each course has one JSON file, `courses/<CC>/<xx>/<id>.json`. A course with map details also has a GeoJSON file next to it, `<id>.features.geojson`. Where the files are, and why, is in the [README](README.md#whats-in-it).

- [General rules](#general-rules)
- [The course file](#the-course-file): [course](#course), [metadata](#metadata), [tees and baskets](#tees-and-baskets), [holes](#holes), [layouts](#layouts), [mandos](#mandos), [OB areas](#ob-areas)
- [Drawing a flight line](#drawing-a-flight-line)
- [The map details file](#the-map-details-file)
- [Example](#example)

## General rules

- **Encoding:** UTF-8 without a byte order mark, LF line endings, two-space indent, a newline at the end. Letters such as "ž" are written as they are, not escaped.
- **Missing means not set:** a field without a value is left out; no field is ever `null`. The lists `metadata`, `layouts`, `mandos` and `obAreas` are always there, empty (`{}` or `[]`) when there is nothing.
- **Positions** are WGS 84 degrees, rounded to 6 decimals (about 0.1 m). They come in two forms:
  - a single position is an object, `{"lat": 46.086739, "lng": 14.53136}`;
  - a line or an area is in **GeoJSON order**, `[lng, lat]`: `[[14.530236, 46.086811], …]`. Mind the order.
- **Distances** are metres, rounded to 0.1 m.
- **Stable output:** keys always in the order below, lists always in the order below, and nothing that changes from week to week (no export time). A course that didn't change gives a byte-identical file.
- **Natural order** sorts names as a person would, numbers by their value: `"2"` before `"10"`.
- **New fields may be added** later. Ignore fields you don't know.

## The course file

### Course

| Field | Type | Meaning |
|---|---|---|
| `id` | string | The course's ID, a UUID. Never changes. |
| `url` | string | The course's page on Hyzeer, `https://hyzeer.com/courses/<id>`. |
| `name` | string | 3–80 characters. |
| `description` | string, optional | Up to 500 characters, written by players. |
| `countryCode` | string | ISO 3166-1 alpha-2, upper case (`SI`). |
| `locality` | string, optional | The town or area, up to 100 characters. |
| `location` | position | Where the course is. |
| `status` | string | `active`, `closed` (can no longer be played) or `duplicate` (entered twice; use the other course). |
| `version` | integer | The course version, from 1. It goes up by one when a published change changes the tees, baskets or holes, so the same version always means the same holes. Changes to layouts, fairways or the course info don't change it. |
| `lastChangedAt` | string | When anything about the course last changed in Hyzeer, UTC to the second (`2026-12-01T10:11:33Z`). Map details don't change it. It can also change with nothing else in the file changing, e.g. when a photo is added: photos aren't in the data. |
| `metadata` | object | Facts about the course ([Metadata](#metadata)). |
| `tees` | list | [Tees and baskets](#tees-and-baskets) |
| `baskets` | list | [Tees and baskets](#tees-and-baskets) |
| `holes` | list | [Holes](#holes) |
| `layouts` | list | [Layouts](#layouts) |
| `mandos` | list | [Mandos](#mandos) |
| `obAreas` | list | [OB areas](#ob-areas) |

### Metadata

Facts about the course, by key, in alphabetical order. Only facts with a known value are written: a missing key means nobody has said, and `false` means "no".

| Key | Value |
|---|---|
| `website` | A web address (`http` or `https`), up to 500 characters. |
| `free_to_play` | `true` or `false` |
| `fee` | Text, up to 200 characters, e.g. `"5 € a day"`. |
| `parking` | `true` or `false` |
| `toilet` | `true` or `false` |
| `drinking_water` | `true` or `false` |
| `dogs_allowed` | `true` or `false` |

More keys may be added; a new key's value is a string or `true`/`false`.

### Tees and baskets

`tees` and `baskets` are lists of places, in natural order of their names. Only the tees and baskets that a hole uses are written.

| Field | Type | Meaning |
|---|---|---|
| `name` | string | 1–20 characters, e.g. `"5"`, `"5 long"`, `"A"`. Unique among the course's tees (and among its baskets), ignoring upper and lower case. |
| `location` | position, optional | Its GPS position, when someone has set one. |
| `note` | string, optional | Up to 200 characters, e.g. `"Concrete pad"`. |

### Holes

A hole is one way from a tee to a basket. Each tee → basket pair is at most one hole, and a course has at least one hole. Holes are sorted by tee name, then basket name, both in natural order.

| Field | Type | Meaning |
|---|---|---|
| `tee` | string | The tee's name. |
| `basket` | string | The basket's name. |
| `name` | string, optional | Up to 30 characters, e.g. `"Island"`. |
| `par` | integer | 1–10. |
| `distanceM` | number, optional | The hole's length in metres, 0–2,000, when known. |
| `note` | string, optional | Up to 200 characters, e.g. `"OB left of the path"`. |
| `line` | list, optional | The hole's **flight line**: the points the disc's path passes between the tee and the basket, `[lng, lat]`, up to 8, **without** the tee and basket themselves. Without it, the hole is a straight line. How to draw it: [Drawing a flight line](#drawing-a-flight-line). |

**Hole numbers.** `layouts`, `mandos` and `obAreas` refer to holes by number: a hole's place in `holes`, from 1. These numbers belong to the file. They can change when a hole is added or removed, and they aren't the numbers players know the holes by: players know a hole by its tee and basket, its name, and its place in a layout.

### Layouts

A layout is a way to play the course: which holes, in which order. Sorted by name, in natural order. A course without a layout has `[]`.

| Field | Type | Meaning |
|---|---|---|
| `name` | string | 1–50 characters, e.g. `"Main"`, `"Short"`. Unique in the course, ignoring upper and lower case. |
| `primary` | boolean | The course's usual layout. At most one layout is primary. |
| `holes` | list of integers | Hole numbers in the order they're played, 1–50 of them, each once. |

### Mandos

A mando is an object, such as a tree or a pole, that the disc must pass on one side. In a fixed order.

| Field | Type | Meaning |
|---|---|---|
| `holes` | list of integers | The holes it applies to, by number, in ascending order. |
| `location` | position | Where the object is. |
| `pass` | string | `left` or `right`: the side of the object the disc must pass, facing the direction of play. |
| `bearingDeg` | integer | The direction of play, 0–359, in degrees clockwise from north. |
| `dropZone` | position, optional | Where the player throws from after missing the mando. |
| `note` | string, optional | Up to 200 characters. |

A hole has up to 5 mandos.

### OB areas

An OB area is out of bounds. An in-bounds area is the opposite: for a hole that has in-bounds areas, everything outside them is out. In a fixed order.

| Field | Type | Meaning |
|---|---|---|
| `mode` | string | `ob` or `inbounds`. |
| `allHoles` | `true`, optional | The area applies to the whole course, including holes added later. When it's there, `holes` isn't. |
| `holes` | list of integers, optional | Otherwise: the holes it applies to, by number, in ascending order. |
| `name` | string, optional | Up to 30 characters, e.g. `"Pond"`. |
| `area` | list of rings | The area as GeoJSON Polygon coordinates: the outer ring first, then up to 10 cut-outs (an island in a pond). Each ring is a closed list of `[lng, lat]` (the last position is the first again), 3–200 corners, with no crossing edges; the rings go in no fixed direction. The outer ring is at least 4 m², and the cut-outs lie inside it and apart from each other. |
| `dropZone` | position, optional | Where the player throws from after going OB. |
| `note` | string, optional | Up to 200 characters. |

**Is a position OB on hole H?** Yes when it's inside an `ob` area that applies to H and not inside one of that area's cut-outs, or when H has `inbounds` areas and the position is outside all of them (or inside their cut-outs).

A course has up to 50 OB areas, and its flight lines and areas have up to 3,000 points together.

## Drawing a flight line

Hyzeer draws a hole with a `line` as a smooth curve that passes exactly through the tee, each point of `line`, and the basket, in that order. To draw the same curve:

1. **Points:** the tee's location, then the `line` points, then the basket's location. If the tee or the basket has no location, the hole can't be drawn.
2. **Metres:** convert every point to metres east (x) and north (y) of the tee, with 111,320 m per degree: `x = (lng − tee.lng) × 111320 × cos(tee.lat)`, `y = (lat − tee.lat) × 111320`.
3. **Curve:** a **centripetal Catmull-Rom spline** (alpha 0.5) through the points. Each segment from P1 to P2 uses the point before it (P0) and after it (P3). For the first segment, P0 is the mirror of the next point through the tee, `2·P1 − P2`; for the last, P3 is the mirror of the previous point through the basket, `2·P2 − P1`. So the curve leaves the tee heading straight at the first point, and reaches the basket coming straight from the last.
4. **Back to degrees** with the same formula, to draw it on a map.

Without `line`, the hole is a straight line from the tee to the basket.

## The map details file

`<id>.features.geojson` is a [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946) FeatureCollection of things on the course that help players find their way: paths, trees, water, buildings. They don't change how a hole is played. The file is there only for a course that has map details, and its features are in a fixed order.

Each feature has:

- `id`: the feature's ID, a UUID that doesn't change;
- `geometry`: a `Point`, a `LineString` (2–500 points) or a `Polygon` (one closed ring, 3–500 corners, no crossing edges, at least 4 m²), with positions `[lng, lat]`;
- `properties`:

| Property | Type | Meaning |
|---|---|---|
| `kind` | string | What it is (below). |
| `name` | string, optional | Up to 30 characters, e.g. `"Clubhouse"`. |
| `widthM` | number, optional | For `path`, `road`, `stream` and `tree`: how wide it is (for a tree, its crown), 0.5–50 m. Without it, Hyzeer draws a path 1.5 m wide, a road 5 m, a stream 10 m and a tree's crown 14 m. |
| `treeType` | string, optional | For `tree`: `broadleaf`, `pine`, `spruce`, `acacia`, `acacia_open` or `palm`. Without it, `broadleaf`. |
| `color` | string, optional | For `map_area`: `grass`, `moss`, `forest`, `lime`, `sand`, `clay` or `stone`. Without it, `grass`. |

| Geometry | Kinds |
|---|---|
| `Point` | `tree`, `toilet`, `sign`, `practice_basket` |
| `LineString` | `path`, `road`, `fence` (a fence or wall), `stream` |
| `Polygon` | `water`, `woods`, `parking_area`, `building`, `map_area` |

- A **line** lists the points it passes through. Hyzeer draws it as a smooth curve through them, the same curve as a flight line ([Drawing a flight line](#drawing-a-flight-line)), with the line's first point in place of the tee.
- A **map area** is the ground of Hyzeer's drawn map: the area in its colour. Together, a course's map areas are the outline of its drawn map.
- More kinds may be added; skip a kind you don't know.

A course has up to 2,000 map details, with up to 30,000 points together.

## Example

Disk golf igrišče Stožice in Ljubljana, `courses/SI/36/01a1fdc9-3efc-726b-9ca6-ee2522ec1236.json`, shortened to 2 of its 18 tees, 9 baskets and 18 holes, and 1 of its 3 mandos. Its 18 tees play to 9 baskets: tees 10–18 go to baskets 1–9 again. The layout's hole numbers count all 18 holes.

```json
{
  "id": "01a1fdc9-3efc-726b-9ca6-ee2522ec1236",
  "url": "https://hyzeer.com/courses/01a1fdc9-3efc-726b-9ca6-ee2522ec1236",
  "name": "Disk golf igrišče Stožice",
  "countryCode": "SI",
  "location": {
    "lat": 46.086739,
    "lng": 14.53136
  },
  "status": "active",
  "version": 4,
  "lastChangedAt": "2026-12-01T10:11:33Z",
  "metadata": {
    "dogs_allowed": true,
    "drinking_water": false,
    "free_to_play": true,
    "parking": true,
    "toilet": false
  },
  "tees": [
    {
      "name": "1",
      "location": {
        "lat": 46.086783,
        "lng": 14.531459
      }
    },
    {
      "name": "2",
      "location": {
        "lat": 46.08688,
        "lng": 14.530701
      }
    }
  ],
  "baskets": [
    {
      "name": "1",
      "location": {
        "lat": 46.086632,
        "lng": 14.530702
      }
    },
    {
      "name": "2",
      "location": {
        "lat": 46.086904,
        "lng": 14.529792
      }
    }
  ],
  "holes": [
    {
      "tee": "1",
      "basket": "1",
      "name": "Hole 1",
      "par": 3,
      "distanceM": 61
    },
    {
      "tee": "2",
      "basket": "2",
      "name": "Hole 2",
      "par": 3,
      "distanceM": 70,
      "line": [
        [14.530236, 46.086811]
      ]
    }
  ],
  "layouts": [
    {
      "name": "Main",
      "primary": true,
      "holes": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    }
  ],
  "mandos": [
    {
      "holes": [2],
      "location": {
        "lat": 46.086845,
        "lng": 14.530358
      },
      "pass": "left",
      "bearingDeg": 87,
      "dropZone": {
        "lat": 46.086789,
        "lng": 14.53036
      }
    }
  ],
  "obAreas": [
    {
      "mode": "inbounds",
      "allHoles": true,
      "area": [
        [
          [14.531559, 46.086861], [14.530958, 46.085934], [14.529927, 46.084494], [14.528767, 46.084913],
          [14.529006, 46.085617], [14.529309, 46.086421], [14.529006, 46.086541], [14.527236, 46.087017],
          [14.527236, 46.087553], [14.528158, 46.087411], [14.529124, 46.087311], [14.530669, 46.087036],
          [14.531559, 46.086861]
        ]
      ]
    }
  ]
}
```

The real files put every list item on its own line, also the numbers of a `[lng, lat]` pair; the example keeps short lists on one line.

Its map details, `01a1fdc9-3efc-726b-9ca6-ee2522ec1236.features.geojson`, shortened to 6 of its 81 features (70 of them trees):

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": "01a20ea2-064c-715b-b8c5-9ef3aeda35de",
      "geometry": {
        "type": "Point",
        "coordinates": [14.529824, 46.086691]
      },
      "properties": {
        "kind": "tree",
        "widthM": 10.5
      }
    },
    {
      "type": "Feature",
      "id": "01a20ec0-88a5-7a58-a1e9-8cf73aafd6ef",
      "geometry": {
        "type": "LineString",
        "coordinates": [[14.52933, 46.086476], [14.527362, 46.086965], [14.52723, 46.087067], [14.527238, 46.087512]]
      },
      "properties": {
        "kind": "fence"
      }
    },
    {
      "type": "Feature",
      "id": "01a20ec5-6f7b-7d3f-8775-53a252440bba",
      "geometry": {
        "type": "Point",
        "coordinates": [14.531457, 46.086707]
      },
      "properties": {
        "kind": "sign"
      }
    },
    {
      "type": "Feature",
      "id": "01a2190b-f4d6-7021-9e0f-adb8bf18f25b",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [14.527056, 46.08697], [14.529108, 46.086346], [14.528591, 46.084849], [14.530073, 46.084343],
            [14.531221, 46.08592], [14.532241, 46.087533], [14.527291, 46.087972], [14.527056, 46.08697]
          ]
        ]
      },
      "properties": {
        "kind": "map_area",
        "color": "grass"
      }
    },
    {
      "type": "Feature",
      "id": "01a2190c-4c5b-7d2d-90fe-0b0c8b652d2c",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [[14.527151, 46.087622], [14.532101, 46.087138], [14.532298, 46.08758], [14.527234, 46.088059], [14.527151, 46.087622]]
        ]
      },
      "properties": {
        "kind": "water"
      }
    },
    {
      "type": "Feature",
      "id": "01a21910-23f9-7112-9f5b-29299329bf62",
      "geometry": {
        "type": "Point",
        "coordinates": [14.527955, 46.086826]
      },
      "properties": {
        "kind": "tree",
        "widthM": 16.8,
        "treeType": "pine"
      }
    }
  ]
}
```
