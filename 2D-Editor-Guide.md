# 2D Editor Guide

Open the plan with **2D Plan** in the sidebar or `⌘2`. The toolbar contains Undo, Redo, Inspect, Draw Wall, Place Door, Erase, and Furniture. Each icon displays an immediate text hint on hover, including disabled Undo and Redo controls.

## Navigate the plan

- **Zoom:** roll the mouse wheel over the canvas or use `⌘+` and `⌘−`. Wheel zoom stays anchored to the pointer. Zoom is limited to 50–400%.
- **Reset zoom:** press `⌘0` or click the percentage.
- **Fit Plan:** frames the complete measured shell.
- **Fit Selection:** frames the currently selected wall, door, furniture item, or room label.
- **Pan:** hold `Space` and drag, or drag with the middle mouse button.
- **Overview map:** while zoomed in, click a position in the small overview to jump there.
- **Rotate:** use the turn-left/turn-right controls or `⌘[` and `⌘]`. Rotation occurs in 90° steps. Geometry, furniture direction, dimensions, snapping, panning, and the overview rotate; text remains upright. Click the degree value to return to 0°.

## Configure snapping

Enter a grid spacing from 1–50 cm in **Editor grid**, or use the 1, 2.5, 5, or 10 cm presets. The default is 5 cm.

The visible grid, pointer coordinate, wall endpoints, doors, and furniture follow this spacing. The exact measured shell edges remain snap targets even when a room dimension is not an exact multiple of the grid.

Wall drawing adds smart candidates before falling back to the grid:

- shell and partition corners;
- wall endpoints and midpoints;
- intersections;
- parallel and perpendicular alignment; and
- 45° angle locks while `Shift` is held.

## Draw walls

1. Choose **Draw Wall** or press `W`.
2. Click a start point and an end point.
3. Continue clicking to chain connected segments.
4. Choose **Finish** when the chain is complete.

You can also drag from one point to another to create a single wall. The active wall bar accepts an exact length in centimetres and an angle in degrees.

Press `Esc` at any time to cancel the active chain or drag. A cancelled drag does not create a wall.

## Inspect and edit walls

Choose **Inspect** or press `V`, then select a wall.

- Drag a blue endpoint to resize the wall.
- Drag the wall body to move the complete segment without changing its length.
- Enter an exact length and angle in the inspector.
- Right-click a completed wall to see its size in metres and centimetres or delete it.
- Press Delete/Backspace or use the inspector to delete the selected wall.

Attached doors are preserved when an edited wall remains large enough. If a geometry change cannot keep a valid attached opening, RoomCAD protects the plan invariant instead of leaving an orphaned door.

## Place and edit doors

1. Choose **Add Door** above Furniture, click the toolbar door icon, or press `D`.
2. Click near a wall.
3. RoomCAD creates the opening and switches to Inspect.
4. Drag the door along its wall to position it.

Door behavior:

- New doors start at 90 cm.
- One door is allowed per partition wall.
- The selected door shows its width and remaining wall length on both sides in centimetres.
- The inspector changes width from 60 cm up to 200 cm when the wall is long enough, while keeping 10 cm clearance at each end.
- Use **Flip door hinge** to change the swing side.
- Delete the selected door with the inspector, Erase, or Delete/Backspace.

## Place furniture

The catalog contains:

| Item | Planning footprint |
| --- | ---: |
| Single bed | 90 × 200 cm |
| Square table | 70 × 70 cm |
| Chair | 45 × 47 cm |
| Two-door wardrobe | 100 × 60 cm |

Search the sidebar catalog and click an item, use the toolbar Furniture menu, or drag a catalog item onto the plan. Move the placement ghost to the desired position:

- green means the item fits;
- red means it overlaps something or is outside usable floor;
- beds and wardrobes magnet to nearby shell or partition corners; and
- alignment guides appear near other furniture.

Click to place repeated copies. Press `Esc` when placement is complete.

Furniture is fixed to floor level in 3D and cannot overlap another item, leave the measured shell, or occupy the bathroom, upper stair flight, or lower stair opening.

## Edit furniture

- Select and drag furniture in Inspect mode.
- Press `B` or choose **Rotate** to turn selected furniture 90° clockwise.
- `Shift`-click to select multiple furniture items.
- Press `⌘D` to duplicate the selection.
- Use the arrow keys to nudge the selection by one active grid step.
- Delete with Delete/Backspace, the inspector, or Erase.

The Objects list offers an accessible way to find walls, doors, room labels, and furniture by name.

## Name rooms

Double-click empty floor inside a room, enter a name, and choose **Add Label**. Double-click an existing label to rename or remove it.

Labels remain upright when the plan rotates and persist in Undo/Redo, snapshots, recovery autosave, `.rcad` files, and JSON export.

## Erase and recover

Choose **Erase** or press `E`, then click a wall, door, or furniture item. Use `⌘Z` to undo and `⇧⌘Z` to redo. Replacing the full layout or clearing an object category asks for confirmation and remains undoable.

## Keyboard reference

| Action | Shortcut |
| --- | --- |
| 3D walkthrough / 2D plan | `⌘1` / `⌘2` |
| Inspect / Draw Wall / Place Door / Erase | `V` / `W` / `D` / `E` |
| Cancel active drawing or placement | `Esc` |
| Zoom in / out / reset | `⌘+` / `⌘−` / `⌘0` |
| Turn plan left / right | `⌘[` / `⌘]` |
| Rotate furniture | `B` |
| Duplicate selected furniture | `⌘D` |
| Nudge selected furniture | Arrow keys |
| Delete selection | Delete or Backspace |
| Undo / Redo | `⌘Z` / `⇧⌘Z` |
| Open / Save / Save As | `⌘O` / `⌘S` / `⇧⌘S` |
| Export JSON copy | `⇧⌘E` |

Single-letter editing shortcuts deliberately stand down while a text field is active, so typing into search, label, and measurement fields is safe.
