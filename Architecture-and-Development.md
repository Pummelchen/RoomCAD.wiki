# Architecture and Development

RoomCAD is web-only: vanilla JavaScript ES modules, no build step, no
framework. The server side is a small Python script.

## Stack

| Layer | Technology |
| --- | --- |
| UI | plain HTML/CSS/JS ES modules |
| 2D editor | HTML5 canvas |
| 3D renderer | [Three.js](https://threejs.org) r160 (vendored) |
| Physics | [Rapier](https://rapier.rs) (WASM, vendored) |
| Post-processing | Three.js EffectComposer + UnrealBloomPass + SSAOPass |
| Backend | Python stdlib `http.server` + `sqlite3` |
| Web server | Caddy (static files + `/api/*` reverse proxy) |

## Modules

- `plan.js` — room model, grid/snapping, wall geometry, opening spacing, the JSON format, furniture wall-collision.
- `store.js` — editing state and operations, undo/redo, save/open, `applyRemoteRoom` for live updates.
- `editor2d.js` — 2D canvas rendering, tools, zoom/pan, red/green placement feedback.
- `walk3d.js` — Three.js scene: city, sun (solar position), PBR lighting, bloom/SSAO, Rapier player physics, paintball.
- `app.js` — toolbar/inspector wiring, keyboard, server API calls, auto-save + SSE live collaboration.
- `audio.js` — procedural Web Audio sounds.
- `login.js` — password gate + cookie.

## Design decisions

- **90°-only walls** — walls lock to the grid axis to keep the editor simple
  and kid-friendly ("not AutoCAD").
- **Rapier for 3D physics** — the player is a capsule; walls split by doorways,
  a ceiling and door headers are solid; furniture tops are climbable.
- **Procedural city + solar sun** — the outside world and daylight are
  generated at runtime (no asset files), and the sun follows Singapore time.
  The 3D building uses its real wall envelope, rather than the larger 2D
  editing canvas; a pedestrian path, road ring, crossings and city-street
  links begin directly outside that envelope.
- **SQLite + WAL + versioning** — every save is a new version so nothing is
  overwritten; WAL lets concurrent readers and the writer coexist.
- **SSE for live updates** — a lightweight push channel, simpler than
  WebSockets for one-way room updates.

## Local development

`roomcad/web/serve.sh` runs Caddy on `http://localhost:8080`. The local server has
no `/api` backend, so save/live features need a deployment running `server.py`.
Headless Chrome (`--headless=new --enable-unsafe-swiftshader`) is useful for
smoke-testing the 3D build.
