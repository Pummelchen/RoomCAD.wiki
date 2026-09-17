# Project Tracker

What is **outstanding** in RoomCAD: open work, decisions deliberately not to change
something, and the few facts that are easy to get wrong twice. One row per item.

**Completed work is not listed here.** It is in the git history, one commit per
thing, and `git log` is the record — this file used to carry all of it and became a
history of the development rather than a tracker. If you need to know whether
something was done, ask git; if you need to know what is left, read this table.

**Gate:** `./tests/run.sh` — the whole suite, 29 files and 1932 checks. CI runs it
on every push and pull request. Nothing here is `Done` until that is green.

**Version:** `roomcad/web/version.js` is the only release source. `10.7` is live at
<https://roomcad.91.99.176.243.nip.io/>; `roomcad/server/deploy.sh` is what ships it.
There are no tags and no releases yet.

**Codes:** `T` task · `D` deliberate, not a bug · `H` waiting on a human ·
`N` note. Code-level traps are not repeated here — they live in `AGENTS.md`, this
repository's one instruction file.

**Counts:** 6 Open · 9 Won't fix · 1 Waiting · 5 Reference.

| ID | Item | Status | Detail |
| --- | --- | --- | --- |
| T12 | Nothing asserts that `furnitureFootprint()` and `furnitureCenter()` refuse an unknown furniture kind — a deliberate decision held by a comment, not by a test | Open | add a test that an unknown kind is refused, and that the three guarded call sites never reach it. Small, and it turns D1 from a note into something the suite defends |
| T13 | The non-axis collider branch in `walk3d.js` is unreachable in the app, and no test executes it — "defensive" currently means never run | Open | drive a slanted wall through it directly, so the guard is verified rather than assumed. See D2 |
| T14 | `Walk3D.dispose()` has no caller and no test; every `.dispose()` call in the suite is `City.dispose()` | Open | build one via `Object.create(Walk3D.prototype)` with fake fields and assert teardown runs clean. `walk3d.js` is importable now, so this is finally possible. See D3 |
| T15 | The vendored Rapier build carries no version string, so which upstream release it is cannot be determined from the repository | Open | the version cannot be recovered from a minified wasm-bindgen bundle, but a SHA-256 of `rapier.mjs` can be recorded with a test that fails when it changes — so an upgrade can never again be silent. See D8 |
| T16 | `sanitize()` repairs and drops silently: walls under 15 cm, doors on too-short walls, labels with no centre, furniture of an unknown kind, diagonal walls | Open | a judgement call, not a defect: it could report a count the way `roomDetectionSkipped()` already does. "Quiet" is deliberate, and this changes what a user sees, so it needs a decision rather than a patch. See D6 |
| T17 | Seven modules of our own code are still over the 500-line guideline: `city.js` (5299), `walk3d.js` (2843), `editor2d.js` (2126), `app.js` (1820), `store.js` (1466), `styles.css` (1291) and `server/server.py` (1195) | Open | `plan.js` was split first because it is a pure function library, so the split was a **move** — verifiable, and the suite's 1932 checks are unchanged. The rest are not: `city.js` is one class with 123 methods that share instance state, and `walk3d`, `editor2d`, `store` and `app` are the same shape, so splitting each one is a **refactor** of shared state rather than a move, and each needs its own careful pass. `server.py` is additionally coupled to the deploy: `deploy.sh` copies that one file and the unit runs `/var/roomcad/server.py`, so a package would need the deploy, the unit and the docs changed together. Treat `styles.css` separately — one stylesheet is the norm for an app with no build step |
| D1 | `furnitureFootprint()` and `furnitureCenter()` stay strict about an unknown kind | Won't fix | `sanitize()` guarantees the invariant on load and the reachable call sites guard, so a fallback here would hide a broken invariant rather than handle one. T12 is the test it still lacks |
| D2 | `walk3d.js`'s non-axis collider branch is unreachable | Won't fix | left in place deliberately: it is the collider's own guard against a wall it cannot represent, and it should not depend on another module's filter for correctness. See T13 |
| D3 | `walk3d.dispose()` has no caller | Won't fix | the walkthrough lives for the page's lifetime, so the teardown path is defensive only. See T14 |
| D4 | `GET /api/session/last` answers `null` with a 200 on an empty database | Won't fix | odd for REST, but a pinned contract in `tests/server-live.test.py` |
| D5 | `POST /api/logout` needs no valid session | Won't fix | an already-invalid session must still be able to clear its cookie |
| D6 | `sanitize()` repairs and drops silently | Won't fix | it is the loader's defensive pass and is meant to be quiet. See T16 |
| D7 | The traffic is deliberately not reproducible in production | Won't fix | the layout is seeded but what the cars do is real `Math.random`, so no two reloads drive identically. `setTransportRandom()` exists so a gate can pin one drive, and nothing in the app calls it |
| D8 | The vendored Rapier build carries no version string | Won't fix | recorded in `THIRD_PARTY_NOTICES.md`. See T15 for the hash that would at least make a change visible |
| D9 | `autoLayoutRooms` stays one 585-line function, which is why `plan/layout.js` is 635 lines and the only module still over the guideline | Won't fix | it is one algorithm whose phases share a large amount of closure state, and its inner helpers close over that state. Cutting it to reach a line count would mean threading that state through new parameters — mechanical surgery on the most intricate code in the repository, for no reader's benefit |
| H1 | Look at the 3D in a WebGPU browser, at night | Waiting | the light-pool and shadow-bias fixes were verified by lifting the real methods and by resolving every `shadow.bias`, but **nothing in this repository renders the scene** — `Walk3D` needs WebGPU and cannot be instantiated headlessly, and `tests/boot.test.mjs` deliberately stops at the module graph. If the normal bias derived for the street lamp's 512² map is wrong for its reach, the symptom would be shadow acne on lit street surfaces |
| N1 | Which green checks are evidence, and which are only guards | Reference | the checks that cannot fail without the fix are named where they live: the 10 acceptance guards in `tests/server-live.test.py` (including "no `Origin` is still accepted") and the "it still works" halves of the login and boot checks. They catch a regression in the fix; they do not detect the absent feature. Nothing else in the suite is in that category |
| N2 | The service user must own `/var/roomcad` itself, not just `rooms.db` | Reference | SQLite in WAL mode creates `rooms.db-wal` and `rooms.db-shm` beside the database, so a root-owned directory fails at boot on `PRAGMA journal_mode=WAL` with "unable to open database file". `deploy.sh`'s `install -d -o roomcadapp /var/roomcad` is what prevents it — do not "simplify" that into a chown of the three files |
| N3 | A fresh query string does not re-evaluate an already-imported ES module | Reference | the first version of `login.test.mjs` was built on the opposite assumption and was silently inert: every scenario after the first shared the first one's result, and the checks "passed" against a module that had not run. It loads a fresh copy at a fresh path per scenario instead |
| N4 | A test that configures its own preconditions can hide the bug it is for | Reference | the editor-fuzz coordinate-space check passed for months because `installDOM()` defaulted `dpr` to 1, making CSS and device pixels the same number. The fix is not only the right comparison but asserting that the two spaces differ, so the check cannot quietly go vacuous again |
| N5 | `plan.js` is a facade over `roomcad/web/plan/*.js` | Reference | five modules and every test import it as a namespace, so re-exporting made the split invisible to all of them. A source contract that greps `plan.js` for a line of code is now reading a file with no code in it; `tests/harness/plan-source.mjs` returns the whole package for that |
