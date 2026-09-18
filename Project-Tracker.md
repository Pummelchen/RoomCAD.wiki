# Project Tracker

What is **outstanding** in RoomCAD: open work and open decisions, one row per item.

Nothing else is listed. Finished work is the git history — one commit per thing — and
the facts that are easy to get wrong twice live in `AGENTS.md`, this repository's one
instruction file. Rows that were finished, decided against, or only worth knowing have
been removed; this wiki's own git history is where they went.

**Gate:** `./tests/run.sh` — the whole suite, 41 files and 2401 checks. CI runs it on
every push and pull request. Nothing is closed until that is green.

**Numbering:** task numbers are sequential in this file and run in the order they were
raised. Earlier ids (`T17`, `H1`, and the `D*`/`N*` rows) came from a longer table that
also carried completed, declined and reference rows; that table is in this wiki's git
history, not here.

**Status:** `Open` = work to do · `Waiting` = blocked on a human action.

**Counts:** 3 Open · 2 Waiting.

| Task | Item | Status | Detail |
| ---- | ---- | ------ | ------ |
| T-01 | Ship `10.8`: the live site is still `10.7` | Waiting | The repository is at `10.8` (`roomcad/web/version.js` is the only release source, enforced by `tests/version.test.mjs`). The site at <https://roomcad.91.99.176.243.nip.io/> has not been deployed since `10.7`, so it does not carry the current source. `roomcad/server/deploy.sh` is the only thing that ships it: it validates the candidate Caddyfile with the VPS's own Caddy, aborts before installing anything if that fails, and refuses to report success until the live URL answers. It needs SSH key access, so it is a human step. A deploy is not a release — it creates no tag, no archive and no notes. |
| T-02 | `city.js` (5301 lines) and `server/server.py` (1241) are still over the 500-line guideline | Open | Five of the seven splits are done: `styles.css` into six sheets, `store.js` into `store/`, `app.js` into `app/`, `editor2d.js` into `editor2d/`, `walk3d.js` into `walk3d/`. Each was verified against the same check count as before it, which is the evidence a split was a move and not a rewrite. `city.js` is one class of ~123 methods and would go the same way as the other two classes. `server.py` is last because it is the only one coupled to the deploy — `deploy.sh` copies that single file and the unit runs it, so a package means changing the deploy and the systemd unit together and rehearsing it. Re-run the whole suite (41 files, 2401 checks) after the next split; the four slow fuzz files are part of it and take about fifteen minutes. |
| T-03 | Look at the 3D in a WebGPU browser, at night | Waiting | Nothing in this repository renders the scene: `Walk3D` needs WebGPU and cannot be instantiated headlessly, and `tests/boot.test.mjs` deliberately stops at the module graph. The lighting paths are covered without a browser — `tests/audit-walk3d.test.mjs` drives the real prototype's methods with fake resources, `tests/plan-seal.test.mjs` resolves every `shadow.bias` in `walk3d.js` and refuses a negative one, and the shadow-map sizes and the light pool are checked by `tests/room-lights.test.mjs`. What no check can see is what it *looks* like: if the normal bias derived for the street lamp's 512² map is wrong for its reach, the symptom would be shadow acne on lit street surfaces. This needs a human with a WebGPU browser after dark. |
| T-04 | Decide how `autoLayoutRooms` should treat a piece with no door frontage | Open | The one-room base case of `sliceByWeights()` now asks whether the piece has a door frontage before handing it back, and a piece without one becomes open floor through `partitionFloor()`'s existing `spare` path rather than a room nobody can enter. The alternative the old comments described — carving a hallway through it — does not exist anywhere in the module and would be a new feature, not a repair; it can also change the generated room count in that case. Decide which behaviour is wanted. The frontage check itself is done and pinned by `tests/auto-layout.test.mjs` and `tests/layout-fuzz.test.mjs`. |
| T-05 | Decide whether the city's vehicle lamps should follow the time of day | Open | `city.js`'s `_writeCarMatrices()` computed `1 - dayAmount` and never read it: headlights and tail lights are written unconditionally, at noon as well as at midnight. The unused factor was removed as dead code, and the removal is recorded rather than silently "fixed" because whether lamps should be daylight-gated is a design question. Decide it, then either gate the lamp writes on `dayAmount` or close the question and leave them on. The matrix packing and the per-lamp counts are pinned by `tests/city-physics.test.mjs` and `tests/city-fuzz.test.mjs`. |
