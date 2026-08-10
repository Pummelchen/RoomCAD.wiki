# Troubleshooting

## The app does not build

Check the platform and Swift toolchain:

```bash
uname -m
sw_vers
swift --version
```

RoomCAD requires Apple silicon, macOS 14 or later, and Swift 6.3-capable Xcode command-line tools. Then run:

```bash
swift test
./script/build_and_run.sh --verify
```

The build script closes an existing RoomCAD process before building. Save important in-app work before running it.

## The window will not resize

Drag any border or corner. RoomCAD explicitly enables the native resizable style and allows one-point resize increments.

The minimum content size is 720 × 520 points so essential controls remain usable. If the window will not become smaller, it has reached that safety minimum. There is no configured maximum size.

## 3D movement keys do not respond

Click once inside the Metal walkthrough, then try `W`, `A`, `S`, or `D` again. Text fields and other controls can own keyboard focus until the scene is clicked.

## 2D tool shortcuts do not respond

`V`, `W`, `D`, `E`, `B`, Delete, and arrow-key editing are window-scoped and intentionally disabled while a text field is active. Finish editing the search, room-name, length, angle, door-width, or grid field, click the plan, and try again.

Command shortcuts such as `⌘S` and `⌘Z` remain normal macOS menu commands.

## A wall drag does not create a wall

Pressing `Esc` cancels the active wall chain or drag by design. Choose Draw Wall again and complete both endpoints. A very short wall below the editor minimum is also not created.

## A door cannot be placed

Check that:

- the pointer is close enough to a partition wall;
- the wall is long enough for a 90 cm opening plus end clearances;
- that wall does not already have a door; and
- the 2D plan is active.

After placement, select the door to resize it from 60–200 cm when wall length permits. RoomCAD preserves 10 cm at each end.

## Furniture preview is red

The item is outside usable floor or collides with furniture, the bathroom, the upper stair flight, or the lower stair opening. Move it until the preview turns green. Rotate large furniture with `B` if its footprint fits in another orientation.

## Mouse-wheel zoom changes the wrong area

Wheel zoom anchors to the pointer. Move the pointer over the area you want to keep in view before scrolling. Use **Fit Plan** if orientation is lost, or click the overview map while zoomed in.

## Room labels do not follow plan rotation

Room labels and dimension text are designed to remain upright while the plan rotates. Reset plan orientation by clicking the degree indicator or using **Layout → Reset Plan Orientation** if the geometry direction is confusing.

## The seven-room demo did not appear

RoomCAD seeds the demo only into an untouched empty startup workspace. It will not replace a non-empty recovered layout.

Choose **Load 7-room demo** in the sidebar to load it manually. The app asks for confirmation, and the previous plan remains available through Undo.

## An older design opens as a migration

`.roomcad` and raw JSON are legacy formats. RoomCAD imports them, sanitizes supported geometry, and asks you to save a current `.rcad` file. This is expected.

If a file is rejected, check whether it is over 50 MB, corrupt, uses an unsupported future version or units, or contains duplicate object identifiers.

## Where is autosave?

Recovery autosave and named snapshots are private application support data. They are not substitutes for user-owned `.rcad` documents and are not intended to be emailed or moved manually.

Use **Save Design** or **Save Design As** to create a portable file. Use snapshots for local restore points.

## Toolbar hover text does not appear

Move the pointer over the icon and keep it still briefly. RoomCAD uses immediate custom hints rather than the longer system Help delay, including for disabled Undo and Redo buttons.

If hints still fail after rebuilding, confirm that the current `dist/RoomCAD.app` was produced from the latest source with `./script/build_and_run.sh --verify`.

## A saved file does not open from Finder

Build and launch the packaged `dist/RoomCAD.app` at least once so macOS can register its `.rcad` document type. You can always use **File → Open Design** (`⌘O`) from inside RoomCAD.

## Before reporting a bug

Include:

- macOS version and Mac model;
- `swift --version` for build issues;
- whether the problem is in 2D, 3D, file handling, or startup;
- exact steps that reproduce it;
- whether a fresh seven-room demo reproduces it; and
- process logs from `./script/build_and_run.sh --logs` when relevant.

Do not attach private source photos or confidential `.rcad` files to a public issue without reviewing their contents.
