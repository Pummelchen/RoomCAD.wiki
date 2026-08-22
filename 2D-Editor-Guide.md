# 2D Editor Guide

The 2D plan is where you lay out walls, openings, furniture and lights. The
top of the plan is **north (0°)**.

## Tools

| Tool | Key | What it does |
| --- | --- | --- |
| Select | `V` | Click to select; drag walls, doors, windows, furniture |
| Wall | `W` | Drag to draw a wall (90° only, snaps to the grid) |
| Door | `D` | Click a wall to add a door, then drag to slide it |
| Window | `G` | Click a wall to add a window, then drag to slide it |
| Erase | `E` | Click anything to remove it |
| Light | sidebar | Click the floor to mount a 60 W ceiling light |
| Furniture | sidebar / `F` | Click the floor to place; `R` rotates 90° |

## Grid and snapping

Switch between **1 / 2 / 5 cm** grids in the toolbar. Walls snap to the grid,
room corners, and other wall endpoints. Green dots mark snap points, and while
drawing a chip shows the wall length in centimetres.

## Walls

Walls are always axis-aligned (90°). Drag an endpoint to resize; drag the
middle to move the whole wall.

## Doors and windows

- Slide an opening along its wall; chips show the distance in centimetres to
  the nearest neighbour or the wall end on **both sides**.
- Doors are **open by default**. Double-click to open/close; the inspector
  sets the **swing** (inside/outside).
- Windows are transparent in 3D and are ready for a future exterior integration.

## Furniture and lights

- Furniture is **black** by default. While dragging it turns **green** when the
  position is valid and **red** when it would hit a wall or another item. It
  can sit flush against a wall (0 cm) but never overlap it.
- A **Light** is a fixture, not furniture: it mounts under the ceiling and may
  hover above furniture.

## View

- **Zoom** — mouse wheel, centred on the cursor.
- **Pan** — `Space`-drag or middle-mouse drag.
- **Rotate plan** — `⌘[` / `⌘]` in 90° steps (labels stay upright).
- **Fit** — toolbar button.

## Undo / redo

`⌘Z` / `⇧⌘Z`, or the ↶ / ↷ toolbar buttons.
