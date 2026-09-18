# Project Tracker

What is **outstanding** in RoomCAD: open work and open decisions, one row per item.

Nothing else is listed. Finished work is the git history — one commit per thing — and
the facts that are easy to get wrong twice live in `AGENTS.md`, this repository's one
instruction file. Rows that were finished, decided against, or only worth knowing have
been removed; this wiki's own git history is where they went.

**Gate:** `./tests/run.sh` — the whole suite, 41 files and 2405 checks. CI runs it on
every push and pull request. Nothing is closed until that is green.

**Numbering:** a number is assigned in the order the item was raised and is **never
reused**, so a gap means that item is closed — not that the list was renumbered. The
earlier ids (`T17`, `H1`, and the `D*`/`N*` rows) came from a longer table that also
carried completed, declined and reference rows; that table is in this wiki's git
history, not here.

**Status:** `Open` = work to do · `Waiting` = blocked on a human action.

**Counts:** 0 Open · 1 Waiting.

| Task | Item | Status | Detail |
| ---- | ---- | ------ | ------ |
| T-03 | Look at the 3D in a WebGPU browser, at night | Waiting | Nothing in this repository renders the scene: `Walk3D` needs WebGPU and cannot be instantiated headlessly, and `tests/boot.test.mjs` deliberately stops at the module graph. The lighting paths are covered without a browser — `tests/audit-walk3d.test.mjs` drives the real prototype's methods with fake resources, `tests/plan-seal.test.mjs` resolves every `shadow.bias` in the walkthrough and refuses a negative one, and the shadow-map sizes and the light pool are checked by `tests/room-lights.test.mjs` — and the city's own lamps are checked by `tests/city-fuzz.test.mjs` (bright in daylight, brighter after dark, brakes brighter than tail lights). What no check can see is what it *looks* like: if the normal bias derived for the street lamp's 512² map is wrong for its reach, the symptom would be shadow acne on lit street surfaces. This needs a human with a WebGPU browser after dark. |
