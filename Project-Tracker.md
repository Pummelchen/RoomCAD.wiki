# Project Tracker

What is **outstanding** in RoomCAD: open work, decisions deliberately not to change
something, and the few facts that are easy to get wrong twice. One row per item.

**Completed work is not listed here.** It is in the git history, one commit per
thing, and `git log` is the record — this file used to carry all of it and became a
history of the development rather than a tracker. If you need to know whether
something was done, ask git; if you need to know what is left, read this table.

**Gate:** `./tests/run.sh` — the whole suite, 34 files and 2026 checks. CI runs it
on every push and pull request. Nothing here is `Done` until that is green.

**Version:** `roomcad/web/version.js` is the only release source. The repository is at
`10.8`; the live site at <https://roomcad.91.99.176.243.nip.io/> is still `10.7` until
someone runs `roomcad/server/deploy.sh`, which is what ships it. There are no tags and
no releases yet. `10.8` is the load that says what it had to repair — the first
user-facing change since the deploy.

**Codes:** `T` task · `D` deliberate, not a bug · `H` waiting on a human ·
`N` note. Code-level traps are not repeated here — they live in `AGENTS.md`, this
repository's one instruction file.

**Counts:** 1 Open · 8 Won't fix · 1 Waiting · 6 Reference.

| ID | Item | Status | Detail |
| --- | --- | --- | --- |
| T17 | Five modules of our own code are still over the 500-line guideline: `city.js` (5299), `walk3d.js` (2884), `editor2d.js` (2126), `app.js` (1844) and `server/server.py` (1195) | Open | **`styles.css` and `store.js` are done.** `store.js` is a facade over `roomcad/web/store/` — six files composed with `Object.assign`, all 78 methods present exactly once, and `createStore()` for a second store (the old query-string trick silently shared one room across five test clients; one check of forty-four caught it). `app.js` is next and is the awkward one: it is a script whose sections are wired by top-level side effects in order, ten tests grep its text, and `app-internals` lifts fragments with `new Function`, which only works while a fragment is self-contained. `tests/harness/app-source.mjs` landed first for that reason. Then `editor2d.js`, `walk3d.js`, `city.js`, and `server.py` last — it is the only one coupled to the deploy (`deploy.sh` copies that one file and the unit runs it), so a package means changing the deploy and the unit together and rehearsing it |
| D1 | `furnitureFootprint()` and `furnitureCenter()` stay strict about an unknown furniture kind | Won't fix | `sanitize()` guarantees the invariant at the one door a document comes through, and the two reachable call sites guard instead of relying on it. A default here would hide a broken invariant rather than handle one, and a guessed footprint answers "yes" about a position that is wrong. Held now by `tests/furniture-kinds.test.mjs`, which also mutation-checks both halves: the refusal in the two functions and the drop in `sanitize()` |
| D2 | The two axis-aligned collider cases are left unrotated | Won't fix | a wall along X or along Z gets exactly the axis-aligned box it always had, because those are the only runs this app can produce — `sanitize()` drops a diagonal one — so rotating them would change the geometry of every wall in every room for no gain. A run that is genuinely neither is now oriented to the wall instead of silently assumed vertical; the assumption is what `tests/wall-collider.test.mjs` was written to kill. See N6 |
| D3 | `Walk3D.dispose()` still has no caller in the app | Won't fix | the walkthrough lives for the page's lifetime, so nothing tears it down outside a reload. The path is no longer untested, though: `tests/walk3d-dispose.test.mjs` drives the real method on an object built from the real prototype and checks every release it claims — the city, each geometry and material, each light's shadow map, the Rapier world, the pipeline, the renderer, the canvas, and that a persistent subtree is lifted out rather than freed |
| D4 | `GET /api/session/last` answers `null` with a 200 on an empty database | Won't fix | odd for REST, but a pinned contract in `tests/server-live.test.py` |
| D5 | `POST /api/logout` needs no valid session | Won't fix | an already-invalid session must still be able to clear its cookie |
| D6 | `sanitize()` repairs and drops silently | Won't fix | it is the loader's defensive pass and is meant to be quiet. See T16 |
| D7 | The traffic is deliberately not reproducible in production | Won't fix | the layout is seeded but what the cars do is real `Math.random`, so no two reloads drive identically. `setTransportRandom()` exists so a gate can pin one drive, and nothing in the app calls it |
| D9 | `autoLayoutRooms` stays one 585-line function, which is why `plan/layout.js` is 635 lines and the only module still over the guideline | Won't fix | it is one algorithm whose phases share a large amount of closure state, and its inner helpers close over that state. Cutting it to reach a line count would mean threading that state through new parameters — mechanical surgery on the most intricate code in the repository, for no reader's benefit |
| H1 | Look at the 3D in a WebGPU browser, at night | Waiting | the light-pool and shadow-bias fixes were verified by lifting the real methods and by resolving every `shadow.bias`, but **nothing in this repository renders the scene** — `Walk3D` needs WebGPU and cannot be instantiated headlessly, and `tests/boot.test.mjs` deliberately stops at the module graph. If the normal bias derived for the street lamp's 512² map is wrong for its reach, the symptom would be shadow acne on lit street surfaces |
| N1 | Which green checks are evidence, and which are only guards | Reference | the checks that cannot fail without the fix are named where they live: the 10 acceptance guards in `tests/server-live.test.py` (including "no `Origin` is still accepted") and the "it still works" halves of the login and boot checks. They catch a regression in the fix; they do not detect the absent feature. Nothing else in the suite is in that category |
| N2 | The service user must own `/var/roomcad` itself, not just `rooms.db` | Reference | SQLite in WAL mode creates `rooms.db-wal` and `rooms.db-shm` beside the database, so a root-owned directory fails at boot on `PRAGMA journal_mode=WAL` with "unable to open database file". `deploy.sh`'s `install -d -o roomcadapp /var/roomcad` is what prevents it — do not "simplify" that into a chown of the three files |
| N3 | A fresh query string does not re-evaluate an already-imported ES module | Reference | the first version of `login.test.mjs` was built on the opposite assumption and was silently inert: every scenario after the first shared the first one's result, and the checks "passed" against a module that had not run. It loads a fresh copy at a fresh path per scenario instead |
| N4 | A test that configures its own preconditions can hide the bug it is for | Reference | the editor-fuzz coordinate-space check passed for months because `installDOM()` defaulted `dpr` to 1, making CSS and device pixels the same number. The fix is not only the right comparison but asserting that the two spaces differ, so the check cannot quietly go vacuous again |
| N5 | `plan.js` is a facade over `roomcad/web/plan/*.js` | Reference | five modules and every test import it as a namespace, so re-exporting made the split invisible to all of them. A source contract that greps `plan.js` for a line of code is now reading a file with no code in it; `tests/harness/plan-source.mjs` returns the whole package for that |
| N6 | The vendored builds are pinned by SHA-256, and Rapier's version IS readable | Reference | `THIRD_PARTY_NOTICES.md` used to say the Rapier release "cannot be determined from the repository" because its `version` export is a minified identifier. The identifier is opaque; what it returns is not — `await RAPIER.init(); RAPIER.version()` answers `0.20.0`. The file now carries a hash table for every file under `lib/` and names that version, and `tests/vendored-pins.test.mjs` recomputes each hash and asks the build its version, so an upgrade fails the gate until the table is updated |
