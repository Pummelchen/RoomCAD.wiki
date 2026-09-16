# Project Tracker

The single place that answers "what is being worked on, what is done, and what
is known to be wrong". Keep it short and true: an item moves to **Done** only
when it is committed to `main` and the suite is green, and a new discovery gets
a row here in the same session it is found.

**Gate:** `./tests/run.sh` — the whole suite, or `--fast` to skip the four long
fuzz files. CI runs the full suite on every push and pull request. A change is
done when that is green, not when it "should work".

**Versions:** the visible release is `roomcad/web/version.js`. A user-facing fix
bumps it; there are no tags and no releases yet.

---

## Status at a glance

| | |
| --- | --- |
| Visible version | `10.5` |
| Gate | `./tests/run.sh` (full suite, ~12–15 min) + CI on push/PR |
| Production | <https://roomcad.91.99.176.243.nip.io/> — deployed from `main` by `roomcad/server/deploy.sh` |
| Open bugs | 4 tracked below |
| Open tasks | 11 tracked below |

---

## Done — audit of 2026-09-16

A full pass from deployment to rendering, fixing every defect that could be
verified. Grouped by area; the commit history has the reasoning for each.

### Correctness and security (server)

| Item | Outcome |
| --- | --- |
| `POST /api/login` crashed with `TypeError` on a non-ASCII password — no response, dropped connection, and because the failure was never counted it escaped the login throttle entirely | `password_matches()` compares UTF-8 bytes; a non-ASCII password now also *works* |
| `_read_json()` returns a list or scalar for `[]`, `5`, `"x"`; callers reached for `.get(...)` — an unhandled `AttributeError` on `/api/live-check/` | all bodies go through `_read_json_object()` → 400 |
| `get_conn()` was an unlocked check-then-act: a leaked connection and a double `init_db`/migration | double-checked under a lock |
| `migrate()` unlinked each legacy file before committing its row — a crash lost the room from both places | commits the row before removing the file |
| `delete_room()` left the room's `LIVE_SEQ` entry behind — one entry per name ever seen | pruned with the draft |
| `rooms.db.sql` published two real saved rooms in a public repository | structure only; restores into an empty file |
| The API ran **as root with no sandbox** | `User=roomcadapp` + 10 sandbox directives; `systemd-analyze security` 9.4 UNSAFE → 5.3 MEDIUM |
| `encode gzip` sat at site level, wrapping the SSE stream | moved onto the static `handle` |
| `.gitignore` left `__pycache__`, the downloaded Caddy and `rooms.db` stageable | all ignored |

### Correctness (2D editor, mode switching, live sync)

| Item | Outcome |
| --- | --- |
| A drag torn down by blur/pinch left `dragTransactionActive` stuck — the client silently stopped accepting teammates' edits | one `abortDrag()` path for every non-committing teardown |
| Undo during a drag destroyed the user's most recent real history entry | one owner for the drag snapshot; undo/redo cancel the drag |
| `liveSeq` was never reset per room, so the **first edit in every newly-opened room** was refused as stale and discarded | reset when the watched room changes |
| A failed live push left `liveUnpublished` set, permanently disabling the drift check | cleared on failure |
| Walking in 3D also fired the 2D tool shortcuts (`W`→wall, `D`→door, `Delete`→delete selection) | 2D-only keys gated on mode |
| `⌘Z` inside a text field undid the drawing instead of the text | text-editing chords left to the browser |
| New Room / Open in 3D left the 3D view — and its render loop — running behind a 2D plan | the change handler follows the mode |
| A plain click with the measure tool committed a "0 cm" measurement | a real drag is required |
| `#version-modal` had no CSS rule at all | shares `#open-modal`'s overlay |
| `drawFixture` built an invalid colour (`"rgb(...)" + "30"`) and silently painted the wrong colour | real `rgba()` |
| `dimensionBoxes` was cleared after being filled; m² captions compared device px against CSS px | both fixed |
| A load naming an unknown furniture kind **threw**, so the defensive loader could not load the very documents it exists for | unknown kinds are dropped, as other unrepairable objects already were |
| A hand-edited diagonal wall survived the whole load path — `detectRooms` then reported the wrong room count silently, and the 3D collider built a Z-aligned box for it | such walls are dropped on load |
| `splitWallsAtJunctions` let two junctions 4 cm apart produce a 4 cm piece that `sanitize` then dropped on reload, so a boundary became a hole | cuts keep `MIN_WALL_LENGTH` apart |
| The `width`/`length` clamp claimed a 2–20 m range that `syncExtent()` overwrote on the next line | extent is derived; the clamp that remains is the plate's real one |

### Correctness (3D)

| Item | Outcome |
| --- | --- |
| **The 3D loop never stopped** — after one visit to 3D, WebGPU, Rapier and the 680-car traffic model ran at 60 fps behind the 2D editor | `pause()`/`resume()`, wired to the mode switch |
| The room was built twice on first 3D entry, the first build discarded unrendered and unlit | `build()` refuses to run before an environment exists |
| The sky dome (200 m) was smaller than the walkable city (≈272 m) — you could stand outside it | sized from the city's reach and follows the viewer |
| Physics read the traffic one frame behind what was drawn | city advances before the physics that consumes it |
| Lights and their shadow maps were dropped on every rebuild, never disposed | disposed in `disposeScene` |

### Process and documentation

| Item | Outcome |
| --- | --- |
| The suite had no runner: no timeout, no totals, and a hang produced no usable exit code | `tests/run.sh`, proven to fail on an assertion and on a timeout |
| Nothing ran the suite automatically; `deploy.sh` shipped without a gate | CI on push and pull request |
| `city-physics` was **genuinely flaky** — it failed on a machine that was merely busy | the traffic's runtime randomness is now swappable and the test seeds it; output is byte-identical across runs and passes under six-way parallel load |
| `THIRD_PARTY_NOTICES.md` did not exist, though `RELEASE.md` §1.6 requires it — Rapier (Apache-2.0) is redistributed with no licence header | notices + both licence texts |
| `AGENTS.md` was wrong about the repository in four places | corrected, along with the server README, root README and `roomcad/README.md` |
| The GitHub description ("Shophouse room planner for macOS"), homepage and topics | corrected through the API |
| Opening-width limits existed in four places that could drift apart; `isTyping()` existed twice with different rules | both single-sourced |
| 46 new checks across `deploy-config`, `three-environment`, `mode-switch`, `live-state` and `plan-editing`, each verified to fail against the previous code | the fixes cannot silently regress |

---

## Open — bugs

Ordered by what a user would notice.

| # | Bug | Where | Severity |
| --- | --- | --- | --- |
| B1 | `MAX_POINT_LIGHTS` counts *fixtures*, not lit ones, so the 17th ceiling light in a plan gets no real light while still being drawn as if it had one — and the user is never told | `walk3d.js` | Low (cosmetic, silent) |
| B2 | The shadow-bias policy is inconsistent: point and sun bias are pinned to 0 with a long comment explaining why, but the one shadow-casting street lamp sets `bias = -0.004` — the exact class of bias the other comment warns leaks light | `walk3d.js` `buildCityLightPool` | Low |
| B3 | `detectRooms()` silently gives up above 60 000 cells and returns no regions, at which point `floorArea` falls back to the bounding box and *every* wall becomes draggable. A large plan degrades quietly | `plan.js` | Low–Medium |
| B4 | Wall-length floors disagree: `sanitize` keeps walls ≥ 0.15 m while drawing and dragging both require 0.30 m, so a document can hold a wall the editor will not let you create or move | `plan.js`, `store.js` | Low |

## Open — tasks

| # | Task | Why it matters |
| --- | --- | --- |
| T1 | Cover `login.js` — the password gate has **zero** tests | It is the only thing standing in front of the whole app, and it is the one module nothing exercises |
| T2 | Give `app.js` real coverage. Today only fragments are lifted with `new Function` (`liveUpdateAction`, the sidebar functions, the mode switch) | It is the largest untested surface and where the live-sync state leaks were found |
| T3 | `tests/editor-fuzz.test.mjs` has its own `onScreen` helper comparing CSS px to device px — the same mismatch fixed in `editor2d.js`. It passes only because `installDOM()` defaults to `dpr = 1` | The test would encode the old bug the moment it is run at DPR>1 |
| T4 | Cap concurrent SSE streams, and raise `request_queue_size` from the stdlib default of 5 | An authenticated client can pin a thread per open stream |
| T5 | Decide on CSRF defence beyond `SameSite=Lax` — there is no token and no `Origin`/`Referer` check | One shared account, so the exposure is small; the design has no second line |
| T6 | Verify Caddy downloads in `serve.sh` / `install-caddy.sh` against a published checksum | Both fetch "latest" and run it unverified |
| T7 | `install-caddy.sh`'s default target list includes `/var/xaios_updater` — another project's directory | Contradicts the one-project-one-server rule the rest of the deployment is built on |
| T8 | Remove the dead code found and left in place: `CORRIDOR_WIDTH`, `frontageLength`, the write-only `hasDoor`/`hasWindow` sets, the vestigial `score`/`alternatives` returns, `Editor2D.displaySize()` | It misleads the next reader, and two of the comments describe algorithms that no longer exist |
| T9 | Nothing tests a real browser boot — the import map, the CSP, and the page actually starting | The deployment contracts check the config, not that the app runs |
| T10 | `walk3d.js`'s `cityReach()` recomputes city.js's reach formula from four of its constants. If the formula changes there, walk3d must follow, and nothing makes it | A `City.reach()` accessor would remove the duplication |
| T11 | Two residual per-frame allocations in the traffic: `turnsAllowedAt`/`_permits` build `"axis\|dir\|ix\|iz"` keys per vehicle per frame, and `_nextJunction` allocates an object per vehicle per frame | Same class as the junction keys already interned; small, off the critical path |

## Known and deliberate

Not bugs; recorded so they are not "fixed" by accident.

- **`furnitureFootprint()` and `furnitureCenter()` stay strict** about an unknown
  furniture kind. `sanitize()` guarantees the invariant on load and the three
  call sites that could be reached with an un-repaired item now guard, so a
  fallback here would only hide a broken invariant rather than handle one.
- **`walk3d.js`'s non-axis collider branch is now unreachable.** `sanitize()`
  drops diagonal walls on load, so the branch that builds an axis-aligned box for
  a slanted wall is defensive only. It is left in place rather than deleted: it is
  the collider's own guard against a wall it cannot represent, and it should not
  depend on a different module's filter for correctness.
- **`walk3d.dispose()` has no caller.** The walkthrough lives for the page's
  lifetime, so the teardown path is defensive only.
- **`GET /api/session/last` answers `null` with a 200** on an empty database.
  Odd for REST, but a pinned contract (`tests/server-live.test.py`).
- **`POST /api/logout` needs no valid session** — an already-invalid session must
  still be able to clear its cookie.
- **`sanitize()` repairs and drops silently** — walls under 0.15 m, doors on
  too-short walls, labels with no centre, furniture of an unknown kind, diagonal
  walls. It is the loader's defensive pass, and it is meant to be quiet.
- **The traffic is deliberately not reproducible in production.** The city's
  layout is seeded; what the cars then do is real `Math.random`, so no two
  reloads drive identically. `setTransportRandom()` exists so a gate can make one
  drive repeatable, and nothing in the app calls it.
- **The vendored Rapier build carries no version string**, so it cannot be
  identified from the repository. Recorded in `THIRD_PARTY_NOTICES.md`; the next
  upgrade should pin it.
