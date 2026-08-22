# 2D Editor Guide

The 2D plan is where you lay out walls, openings, furniture and lights. The
top of the plan is **north (0°)**. All measurements are centimetres.

## Tools

| Tool | Key | What it does |
| --- | --- | --- |
| Select | `V` | click to select; drag walls, openings, furniture |
| Wall | `W` | drag to draw a wall (90° only, snaps to the grid) |
| Door | `D` | click a wall to add a door, then drag to slide it |
| Window | `G` | click a wall to add a window, then drag to slide it |
| Erase | `E` | click anything to remove it |
| Measure | `M` | drag between two points for a distance readout |
| Furniture | sidebar / `F` | click the floor to place; `R` turns 90° |
| Light | sidebar | 60 W bulb or 200 W office panel, mounted on the ceiling |
| Public | sidebar | drag a rectangle to mark shared floor space |
| Label | sidebar / `T` | click to drop text anywhere on the plan |

## Grid and snapping

Pick **1 / 2 / 5 cm** in the toolbar. Walls snap to the grid, to room corners
and to other wall endpoints; a green dot marks the snap and a chip shows the
live length while you drag.

> **Tip** — draw on 5 cm to rough a room out, then switch to 1 cm to fine-tune
> a single wall. The grid only affects new input, never what you already drew.

## Walls

Axis-aligned only. Select a wall and it grows a **red dot at each end** — drag
one to make that end longer or shorter. Drag the middle to move the whole wall.
Walls shorter than 30 cm are discarded.

**Ends snap in.** Bring a wall end near another wall and it locks onto that
wall's centreline, whether you stopped short of it or ran past it. Corners win
over the middle of a wall, so a room closes at its corner rather than landing
beside it. Drawing a *new* wall into an existing one does the same thing. This
is what stops the hairline gaps that used to leak light in 3D.

A free-standing end never snaps, so a wall you meant to leave open keeps
exactly the length you drew.

## Doors and windows

- Slide an opening along its wall. Chips show the distance **on both sides**:
  to the wall ends and to the neighbouring opening.
- Select one and it grows a **red dot at each end**. Drag either to resize it
  from that side; the other end stays put.
- Set an exact position or width in the inspector instead of dragging.
- Doors are **open by default**. Double-click a door (or right-click →
  *Close door*) to toggle it; the inspector sets which way it swings.
- Widths clamp to 60–140 cm (doors) and 40–200 cm (windows), and an opening
  always keeps 10 cm of wall at each end.

## Furniture and lights

Ten pieces: bed, table, chair, wardrobe, desk, sofa, bookshelf, nightstand,
dresser, armchair.

- While you drag, the item turns **green** where it fits and **red** where it
  would hit a wall or another item. Flush against a wall (0 cm) is allowed;
  overlapping is not.
- Chips show the gap to the nearest wall and the nearest other item.
- Arrow keys nudge the selection by one grid step.
- A **light** is a fixture, not furniture: it mounts under the ceiling and may
  sit above furniture. The 60 W bulb hangs on a cord; the 200 W panel is a
  recessed 60 × 60 cm office fitting.

## Public areas

**Public** marks floor that belongs to everyone — a corridor, a living room.
Drag out a rectangle and both side lengths are shown in centimetres **while you
drag**, so you get the size right first time rather than checking afterwards.

Once placed, a public area is a real object: click to select it, drag a **red
corner handle** to resize, drag the middle to move it, and right-click for a
menu with its size and **Delete public area**. `⌫` deletes the selected one.

The automatic room layout leaves public areas alone.

## Labels

**Label** (`T`) drops text anywhere on the plan — room names, notes, whatever
the drawing needs. Select one to edit its text and cap height in the inspector,
`R` (or right-click → *Turn 90°*) turns it, and it moves by dragging.

A label turns with the plan so it stays on whatever it names, but it is flipped
upright whenever the rotation would otherwise leave it upside down — the same
convention a drafting program uses.

## Dimensions

Every wall, door and window carries a **permanent dimension line**: extension
lines, architect's ticks and a centimetre readout, sitting on the outside of
the plan so the middle stays clear. Door and window dimensions are tinted and
sit closer in, so the two rows never collide. Anything too short to letter at
the current zoom is left out rather than crowded — zoom in and it appears.

## Automatic floor layout

In the inspector, set **rooms** (how many) and **target m² each**, optionally
tick windows, then **Generate**:

```
Public areas ──► kept as-is
Everything else ──► split into N rooms by recursive cuts
                    + one door per room
                    + one window per room (outside-facing walls only)
```

**Redesign** produces a different but equally balanced variant. Each run is a
single undo step, so `⌘Z` takes you back to the previous design.

## View

| Action | Control |
| --- | --- |
| Zoom | mouse wheel (centred on the cursor), or the `−` / `+` buttons |
| Zoom to a value | double-click the percentage and type one |
| Preset zoom | **100%**, **200%**, **Fit** |
| Pan | hold `Space` and drag, or drag with the middle mouse button |
| Turn the plan 90° | `⌘[` / `⌘]` — labels stay upright |

## Undo, redo, delete

`⌘Z` / `⇧⌘Z`, or the toolbar arrows. `⌫` deletes the selection, `Esc` clears
it. A drag is one undo step, not fifty.
