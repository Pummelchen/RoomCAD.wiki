# Architecture and Development

RoomCAD is vanilla JavaScript ES modules — no framework, no bundler, **no
build step**. The backend is one Python file. You can edit a `.js` file and
reload the page.

## Stack

| Layer | Technology |
| --- | --- |
| UI | plain HTML / CSS / ES modules |
| 2D editor | HTML5 canvas |
| 3D renderer | [Three.js](https://threejs.org) WebGPU `r186dev` (vendored) |
| Physics | [Rapier](https://rapier.rs) (WASM, vendored) |
| Post-processing | Three.js TSL — SSAO + bloom |
| Backend | Python stdlib `http.server` + `sqlite3` |
| Web server | Caddy (static files + `/api/*` reverse proxy) |

Three.js and Rapier live in `roomcad/web/lib/` and are wired up by an import
map in `index.html`, so the app works offline and pins its own versions.

## Modules

The important seam is **`plan.js` is pure, `store.js` is stateful**. Geometry
has no UI and no side effects, which is why it can be unit-tested directly.

| File | Lines | Responsibility |
| --- | --- | --- |
| `plan.js` | ~1100 | room model, grid and snapping, wall/opening geometry, wall joins, auto-layout, the JSON format |
| `store.js` | ~880 | editing state, tools, undo/redo, drag transactions, applying remote rooms |
| `editor2d.js` | ~1270 | 2D canvas: drawing, hit-testing, zoom/pan/rotate, context menu |
| `walk3d.js` | ~1690 | Three.js scene, sealed wall solids, sun model, Rapier player, paintball |
| `city.js` | ~630 | the stylised city: blocks, roads, traffic, street furniture |
| `app.js` | ~1200 | toolbar/inspector/keyboard wiring, every `/api/*` call, live collaboration |
| `audio.js` | 70 | procedural Web Audio sounds |
| `login.js` | 55 | password gate |

`app.js` is the only module that touches the network.

## Design decisions

- **90°-only walls.** The editor locks to the grid axis to stay simple and
  kid-friendly. It is not AutoCAD, on purpose.
- **Rooms are closed solids.** Each wall is a single extruded solid with real
  door and window holes, biting 4 cm into the floor slab and the ceiling, and
  reaching across its neighbour's half thickness at a join. There are no
  stacked boxes and no hairline seams — see *Invariants* below.
- **The 3D view builds the wall envelope**, never the larger 2D drawing
  canvas, so the editable area never appears as concrete outside a window.
- **The city is a separate module.** `city.js` is handed a building envelope
  and a seed and knows nothing about the room model, the store or the editor.
  walk3d owns the integration. That keeps the room renderer free of scenery
  concerns and means the city can be replaced wholesale.
- **The city is scenery, not simulation.** Everything is instanced (roughly a
  dozen draw calls for the whole neighbourhood), nothing casts into the room's
  shadow maps, and it has no colliders. It is also cached: ordinary editing
  never regenerates it, and `disposeScene()` deliberately steps around it.
- **SQLite + WAL + versioning.** Every save is an insert; nothing is
  overwritten.
- **SSE, not WebSockets.** Room updates only travel one way, so a plain event
  stream is enough.
- **Saves and live drafts are separate channels.** Drafts never create
  versions and never touch the database.

## Invariants worth knowing

These are enforced by `tests/plan-seal.test.mjs`. Breaking one shows up as
light leaking through a closed room.

- **Shadow bias must stay zero.** Three.js renders shadow maps from *back*
  faces, so a closed wall already provides a whole wall thickness of margin
  against acne. A negative bias on top of that is pure light leak — and
  because point shadows compare in a non-linear perspective buffer, the slack
  grows with the square of the distance (a `-0.0015` bias let light through
  occluders 27 cm away at 3 m, and 1.9 m away at 8 m).
- **A wall end must cross its neighbour's half thickness** (5 cm for a 10 cm
  wall) at a join, or the corner keeps a full-height notch of open air.
- **Only true wall ends are extended** — never a doorway edge, or the opening
  would narrow; never a free-standing end, or a drawn wall would measure long.
- **The city pavement tops out at the room's floor level and leaves the plot
  clear.** Anything above that datum inside the footprint appears *inside* a
  ground-floor room.

## Tests

```bash
for t in tests/*.mjs; do node "$t"; done   # geometry, layout, UI contracts
python3 tests/server-live.test.py          # spawns a real server on a temp DB
```

`auto-layout` and `server-live` are behavioural. The others mix real geometry
checks with **source contracts** — assertions that grep for exact strings in
the source. They catch silent regressions, but they also mean a rename can
fail a test without any behaviour changing, so read the assertion before
"fixing" it.

## Local development

```bash
ROOMCAD_DB_PATH=/tmp/roomcad.db ROOMCAD_PASSWORD=letmein \
  python3 roomcad/server/server.py &   # API on 127.0.0.1:8078
cd roomcad/web && ./serve.sh           # app on http://localhost:8080
```

`web/Caddyfile` proxies `/api/*` to the local API, so save, versions and live
collaboration all work locally. Skip the API and you get the app with a
"server not reachable" banner. The first `serve.sh` run downloads Caddy into
`web/bin/` (git-ignored).

The 3D view needs **WebGPU** — a current Chrome or Safari Technology Preview.

## Releasing

`roomcad/web/version.js` holds the single visible version; bump it for every
deployed user-facing fix (the footer reads it directly, and a test enforces the
link). Then [deploy](Hosting-and-Deployment).
