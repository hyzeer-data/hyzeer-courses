<p align="center">
  <img src="logo.png" alt="Hyzeer" width="128" height="128">
</p>

# Hyzeer course data

Disc golf courses from [Hyzeer](https://hyzeer.com), as open data. Players build the courses together in the Hyzeer app, and every week this repository gets a copy of all published courses: tees, baskets, holes, layouts, fairways (flight lines, mandos, OB areas) and map details (paths, trees, water, …).

- **Licence:** [ODbL 1.0](LICENSE), free to use, also commercially, with attribution and share-alike ([below](#licence)).
- **Format:** one JSON file per course, and a GeoJSON file for its map details. Described in [FORMAT.md](FORMAT.md).
- **Updates:** weekly ([below](#updates)).
- **Corrections** are made in the Hyzeer app, not here ([below](#corrections)).

## Licence

Hyzeer course data is made available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL). Any rights in individual contents of the database are licensed under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) (DbCL). The full licence text is in [LICENSE](LICENSE).

The data comes from two sources:

- **Hyzeer players**, who add and correct courses in the app. They are credited as "Hyzeer contributors"; the data doesn't say who added or changed what.
- **[OpenStreetMap](https://www.openstreetmap.org/)**, for some course names and details: © OpenStreetMap contributors, also under the ODbL.

You may copy, share, change and build on the data, for any purpose, if you:

- **Credit both sources** when you publish the data, or something made with it (an app, a website, a map):

  > Course data © Hyzeer contributors, © OpenStreetMap contributors, ODbL 1.0

  with links to <https://hyzeer.com> and <https://www.openstreetmap.org/copyright> where you can.

- **Share alike:** if you publish a changed copy of the data, or a database made with it, publish it under the ODbL too.
- **Keep it open:** if you publish the data in a way that restricts its use (DRM, for example), also publish a copy without the restriction.

This is a summary; the [licence text](LICENSE) decides. For questions, write to support@hyzeer.com.

**Not included in the licence:** the Hyzeer name and logo (`logo.png`), the Hyzeer app and website, and course photos, which belong to the players who took them. Course photos and course maps (images) are not in this repository.

## What's in it

```
README.md
FORMAT.md                                   the file format
LICENSE                                     ODbL 1.0
logo.png                                    the Hyzeer logo, not under the ODbL
courses/<CC>/<xx>/<id>.json                 one course
courses/<CC>/<xx>/<id>.features.geojson     its map details, only for a course that has some
```

- `<id>` is the course's ID, a UUID that never changes, also when the course is renamed.
- `<CC>` is the course's country, an ISO 3166-1 alpha-2 code (`SI`, `US`, `FI`, …).
- `<xx>` is the **last two characters of the ID**. They spread a country's courses evenly over up to 256 folders, so no folder gets too big to list.

So a course's file follows from its country and ID alone. The course Disk golf igrišče Stožice, `01a1fdc9-3efc-726b-9ca6-ee2522ec1236` in Slovenia, is `courses/SI/36/01a1fdc9-3efc-726b-9ca6-ee2522ec1236.json`, and its page on Hyzeer is <https://hyzeer.com/courses/01a1fdc9-3efc-726b-9ca6-ee2522ec1236>. If you know only the ID:

```sh
git ls-files '*/01a1fdc9-3efc-726b-9ca6-ee2522ec1236.*'
```

A file moves only when its course's country is corrected; git shows it as a rename, and `git log --follow` keeps its history.

**Which courses:** every published course, with its `status`:

| Status | Meaning |
|---|---|
| `active` | The course can be played. |
| `closed` | The course can no longer be played. It stays in the data, so it doesn't just disappear. |
| `duplicate` | The course was entered twice; use the other one. |

Spam, tests and vandalism are removed from Hyzeer, and from this repository with the next update.

**Not in the data:** anything about players (who added or changed a course, games, scores), Hyzeer's course history, course photos and maps, and unpublished drafts. How a course changed week by week is in this repository's git history.

### Quick start

Every course in a country as a table, with [jq](https://jqlang.org/):

```sh
jq -r '[.id, .name, .status, .location.lat, .location.lng, (.holes | length)] | @tsv' courses/SI/*/*.json
```

Every course as one JSON Lines file:

```sh
find courses -name '*.json' -exec jq -c . {} + > courses.jsonl
```

The `.features.geojson` files open as they are in QGIS, uMap, geojson.io and other map tools.

## Updates

The data is exported from Hyzeer **every Monday at about 04:00 UTC**:

- **One commit** with the week's changes, e.g. `Course data 2026-W45: 12 added, 40 changed, 1 removed`. A week without changes adds no commit.
- **A tag for every week**, `2026-W45` (the ISO week), also when nothing changed. Use a tag to pin your copy to a known version.

## Corrections

Every update overwrites the course files, so this repository takes **no pull requests** and has no issues.

The correction is in this repository after the next weekly update.

To report personal data in the course data, or anything else, write to support@hyzeer.com.

## Where to find it

The repository is <https://github.com/hyzeer-data/hyzeer-courses>.
