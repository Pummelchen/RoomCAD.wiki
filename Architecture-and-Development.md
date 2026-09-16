# Architecture and Development

RoomCAD is vanilla JavaScript ES modules — no framework, no bundler, **no build
step**, and no `package.json`. The backend is one Python file that uses only the
standard library. You can edit a `.js` file and reload the page.

## Stack

| Layer | Technology |
| --- | --- |
| UI | plain HTML / CSS / ES modules |
| 2D editor | HTML5 canvas |
| 3D renderer | [Three.js](https://threejs.org) WebGPU `r186dev` (vendored) |
| Physics | [Rapier](https://rapier.rs) (WASM, vendored) |
| Post-processing | Three.js TSL — SSAO + bloom |
| Backend | Python stdlib `http.server` + `sqlite3` |
| Web server | Caddy — the host's **master** terminates TLS and routes hostnames; RoomCAD runs its **own** Caddy on loopback for the static files and the `/api/*` proxy |

Three.js and Rapier live in `roomcad/web/lib/` and are wired up by an import map
in `index.html`, so the app works offline and pins its own versions. Their
licences are in [`THIRD_PARTY_NOTICES.md`](https://github.com/Pummelchen/RoomCAD/blob/main/THIRD_PARTY_NOTICES.md).

## Modules

The important seam is **`plan.js` is pure, `store.js` is stateful**. Geometry has
no UI and no side effects, which is why it can be unit-tested directly.

| File | Lines | Responsibility |
| --- | --- | --- |
| `plan.js` | ~3715 | room model, grid and snapping, wall/opening geometry, wall joins, room detection, auto-layout, the `.rcad` format |
| `store.js` | ~1470 | editing state, tools, selection, undo/redo, drag transactions, applying remote rooms |
| `editor2d.js` | ~2126 | 2D canvas: drawing, hit-testing, zoom/pan/rotate, context menu |
| `walk3d.js` | ~2843 | Three.js scene, sealed wall solids, sun model, Rapier player, paintball |
| `city.js` | ~5300 | the stylised city: blocks, roads, traffic, parking, signals, weather |
| `app.js` | ~1820 | toolbar/inspector/keyboard wiring, every `/api/*` call, live collaboration |
| `svg.js` | 239 | the plan as a measured vector drawing |
| `audio.js` | 70 | procedural Web Audio sounds |
| `login.js` | 55 | the password gate |

**`app.js` and `login.js` are the only modules that touch the network.**
`plan.js` and `store.js` do no I/O at all — `store.js` holds editing state and
nothing else; saving, loading and the live channel live in `app.js`. That is why
the two of them can be tested in Node with no server and no DOM.

## Design decisions

- **90°-only walls.** The editor locks to the grid axis to stay simple and
  kid-friendly. It is not AutoCAD, on purpose — and the model *enforces* it:
  `sanitize()` drops a wall with both `dx` and `dz`, because `detectRooms()`
  reads the plan off a grid built from wall endpoints and the 3D collider builds
  one axis-aligned box per wall, so a diagonal is a shape nothing downstream can
  represent.
- **The room's size is measured, not stored.** `syncExtent()` derives `width` and
  `length` from the walls that are actually drawn, on every commit. The stored
  fields are a starting point and a fallback for a plan with no walls.
- **Two repair passes, on purpose.** `sanitize()` runs on *load* and only
  repairs (or drops) what it cannot represent; `splitWallsAtJunctions()` runs on
  *edit* and cuts one long wall where a divider meets it. Keeping the cut out of
  `sanitize` is what makes "what you saved is what you get back" true.
- **Two different wall-length floors, and they are not the same rule.**
  `MIN_WALL_LENGTH` (30 cm) is what the *editor* will let you make: drawing or
  dragging below it is refused. `MIN_WALL_LENGTH_KEPT` (15 cm) is what a *file*
  may keep, so an older document holding a 20 cm wall still opens. Using the
  file's threshold as if it were the editor's is how a wall became legal to hold
  at 15 cm and impossible to draw at 25.
- **Rooms are closed solids.** Each wall is a single extruded solid with real
  door and window holes, biting 4 cm into the floor slab and the ceiling, and
  reaching across its neighbour's half thickness at a join. There are no stacked
  boxes and no hairline seams — see *Invariants* below.
- **The 3D view builds the wall envelope**, never the larger 2D drawing canvas,
  so the editable area never appears as concrete outside a window.
- **The city is a separate module**, behind a small interface: `build()`,
  `update()`, `applyTimeOfDay()`, plus `solids` (collision), `collectLights()`
  and `punchHole()`. It knows nothing about the room model or the store — it is
  handed a building envelope and a seed. That keeps the room renderer free of
  scenery concerns and means the city can be replaced wholesale.
- **The city is scenery, not simulation — for the room.** It is fully instanced
  (roughly two dozen draw calls for the whole neighbourhood), nothing casts into
  the room's shadow maps, and it is cached: ordinary editing never regenerates it
  because it is keyed on the building envelope, the room identity and the floor.
  It *does* provide colliders and lights, though — that is how you can stand on
  the pavement and see the street lamps come on.
- **SQLite + WAL + versioning.** Every save is an insert; nothing is overwritten.
- **SSE, not WebSockets.** Room updates only travel one way, so a plain event
  stream is enough.
- **Saves and live drafts are separate channels.** Drafts never create versions
  and never touch the database. An edit carries a `baseSeq`, and a publish built
  on a stale one is refused rather than allowed to overwrite newer work.

## Invariants worth knowing

These are enforced by `tests/plan-seal.test.mjs`. Breaking one shows up as light
leaking through a closed room.

- **Shadow bias must stay zero.** Three.js renders shadow maps from *back* faces,
  so a closed wall already provides a whole wall thickness of margin against
  acne. A negative bias on top of that is pure light leak — and because point
  shadows compare in a non-linear perspective buffer, the slack grows with the
  square of the distance (a `-0.0015` bias let light through occluders 27 cm away
  at 3 m, and 1.9 m away at 8 m).
- **A wall end must cross its neighbour's half thickness** (5 cm for a 10 cm wall)
  at a join, or the corner keeps a full-height notch of open air.
- **Only true wall ends are extended** — never a doorway edge, or the opening
  would narrow; never a free-standing end, or a drawn wall would measure long.
- **The city pavement tops out at the room's floor level and leaves the plot
  clear.** Anything above that datum inside the footprint appears *inside* a
  ground-floor room.
- **The sky dome must contain everywhere the player can walk**, and follow the
  viewer. A dome is only ever seen from inside it; the city reaches ~272 m from
  the plot, so a fixed 200 m sphere left the outermost streets outside the sky.
- **Frames stop when the 3D view is not on screen.** The loop renders, steps
  physics and drives the whole traffic model, so leaving it running behind the 2D
  editor costs a full 60 fps for nothing.
- **No shadow caster is ever given a negative depth bias.** The rule above is the
  rule for every light in the renderer, not just the room's — a street lamp held
  `-0.004` for a while, which is the same class of value and the same leak.
  `tests/plan-seal.test.mjs` resolves every `shadow.bias` in the file, literal or
  named, and refuses a negative one.
- **The renderer's light budget is spent on what you can see.** A room may hold
  more ceiling fixtures than the walkthrough will light, so the pool goes to the
  nearest ones and follows the viewer, rather than being dealt out in plan order
  where one particular lamp is dead for the life of the room. Being over budget
  is reported in the inspector, never silent.
- **A plan too large to decompose says so.** Room detection is a flood fill whose
  grid is built from wall endpoints, so cost grows with the square of the
  distinct coordinates; it has a memory cap and a `roomDetectionSkipped()` flag.
  Returning no rooms silently is what used to make every m² vanish and every wall
  draggable with no explanation.

## Tests

```bash
./tests/run.sh          # everything — the real gate
./tests/run.sh --fast   # skip the four long fuzz files, ~30 s
./tests/run.sh plan-seal
```

There is no test framework and no `npm test`: each file is a plain Node script
that prints `N passed, M failed` and exits non-zero. `tests/run.sh` runs them
serially with a per-file timeout, totals the counts, and fails on a timeout.
`tests/server-live.test.py` brings up a real server on an ephemeral port.

CI runs the full suite on every push and pull request, on top of GitHub's dynamic
CodeQL scanning.

`auto-layout`, `server-live`, `city-fuzz`, `city-physics`, `editor-fuzz`,
`layout-fuzz` and `model-fuzz` are behavioural — they drive the real modules.
Others mix real geometry checks with **source contracts**: assertions that grep
for exact strings in the source. They catch silent regressions, but they also mean
a rename can fail a test without any behaviour changing, so read the assertion
before "fixing" it.

**`app.js` used to be impossible to import**, and several tests still lift
functions out of its source with `new Function` because that was the only way in.
It is importable now: `tests/harness/three-resolver.mjs` is a module-resolution
hook that reads the import map out of `index.html` and resolves those specifiers
for the whole graph at once. Rewriting a module's own import lines cannot do it —
`walk3d.js` imports `three/addons/…`, and those vendored addons import the bare
`three` themselves, so the chain dies one file deeper than any rewrite reaches.
A test opts in with `registerHooks({ resolve })` before it imports, which needs no
runner change and touches no other test. Five of them are worth knowing by name,
because they check things the others structurally cannot:

- **`boot.test.mjs`** is a **boot contract**. It walks the app's real import graph
  from both entry modules, resolves every specifier through the import map in
  `index.html`, checks that every element id the code looks up exists in the page,
  and refuses a module nothing loads. Those failures leave every other test green
  and the site a blank page. It uses no browser and no dependencies, deliberately:
  this repository has no `package.json` and a headless browser would change that.
  It proves the graph and the DOM contract — **not** that anything renders.
- **`login.test.mjs`** loads the password gate for real, in a fresh **copy** of the
  file per scenario. A fresh query string is *not* enough: an already-evaluated
  module is returned as-is, so every scenario would silently share the first one's
  session-probe result.
- **`app-wiring.test.mjs`** boots `app.js` for real and drives it: it answers the
  API from a fake, lets the app adopt the room the server names, and then fires
  the app's own `document` keydown handler to check that ⌘Z reaches `store.undo`
  — and that a bare `z`, or ⌘Z inside a text field, does not. It also checks the
  live `EventSource` is opened for the resumed room. This is the wiring that
  exists only inside `app.js`, and nothing could reach it before the resolver did.
- **`app-clicks.test.mjs`** clicks the app's real controls. The stub loads the real
  `index.html` (`installDOM({ page: true })`), parses `innerHTML`, and bubbles events,
  so the toolbar, the palettes, the mode and grid pickers, New Room, the export menu
  and the inspector's delegated `data-action` handler are all driven the way a person
  drives them. Before that, none of those handlers was even attached: they are bound
  at load by querying markup the stub did not have.
- **`city-turns.test.mjs`** covers the traffic's junction decisions: that a
  recorded decision names a junction by road AND direction, that overriding a
  decision drops the record, and that a vehicle at the outermost junction is always
  told to turn. A bus that was told otherwise drove 13 m off the edge of the city.
- **`app-internals.test.mjs`** covers the HTML escaping boundary — `esc()` itself,
  plus a source contract that every user-controlled value interpolated into a
  template goes through it. It is the only thing between a room name (or a
  teammate's edit arriving over the live channel) and the `innerHTML` it lands in.

**Anything that drives the traffic must seed it.** `city.js` uses real
`Math.random()` for driving in production on purpose — no two reloads move
identically — which makes an unseeded fuzz a coin toss that fails on a busy
machine. `city-fuzz`, `city-physics` and `city-turns` each call
`setTransportRandom()` with their own generator first; seed any new drive the same
way. The app never calls it, so production stays unrepeatable.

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

The 3D view needs **WebGPU** — a current Chrome or Edge, or Safari Technology
Preview.

## Releasing

`roomcad/web/version.js` holds the single visible version; bump it for every
deployed user-facing fix (the footer reads it directly, and
`tests/version.test.mjs` enforces the link). Then [deploy](Hosting-and-Deployment).
