# Architecture and Development

RoomCAD is a Swift Package Manager executable application for Apple silicon macOS. It uses SwiftUI for the desktop workspace, narrow AppKit bridges for native window/input behavior, and Metal for the 3D renderer.

## Requirements

- macOS 14 or later
- Apple silicon Mac
- Xcode command-line tools with Swift 6.3 support

The package declares Swift 6 language mode and enables strict-memory-safety auditing.

## Source organization

```text
Sources/RoomCADApp/
├── App/       application entry point, menus, window scene
├── Models/    survey, editing geometry, furniture, and .rcad schema
├── Stores/    plan state, validation, Undo/Redo, files, snapshots, recovery
├── Views/     SwiftUI workspace, 2D editor, inspector, guide, walkthrough
└── Metal/     MTKView bridge, camera, procedural meshes, shaders

Tests/RoomCADAppTests/
└── FloorPlanTests.swift

script/
└── build_and_run.sh
```

## Shared plan model

`FloorPlan` is the source of truth for both 2D and 3D. It contains survey dimensions, partitions, doors, furniture, and room labels. `FloorPlanStore` owns editing state, selection, tools, Undo/Redo, document state, snapshots, and recovery.

Important model invariants include:

- wall endpoints stay inside the measured shell and snap to the configured grid;
- doors reference an existing wall and remain within its usable length;
- one door is allowed per partition wall;
- furniture remains inside usable floor, avoids fixed stair/bath geometry, and does not overlap other furniture;
- duplicate persistent identifiers are rejected on file import; and
- room areas subtract explicit circulation cutouts.

## 2D rendering and input

The editor creates an immutable `Sendable` drawing snapshot and renders it asynchronously with SwiftUI Canvas. Plan transforms centralize zoom, pan, and 90° orientation so hit testing, geometry, labels, snapping, dimensions, and the overview agree.

Small AppKit bridges handle behavior SwiftUI does not expose precisely enough for this desktop editor:

- border-resizable window configuration;
- window-scoped Escape handling;
- window-scoped editing hotkeys that stand down for text fields;
- mouse-wheel zoom anchored to the pointer;
- Space/middle-button canvas panning; and
- immediate toolbar text hints, including disabled controls.

The unsafe boundaries are explicit and limited to reviewed AppKit event/window access and Metal raw-pointer operations.

## Metal renderer

The renderer builds procedural geometry for the shell, fixed stair/bath core, partitions, door openings, furniture, windows, railings, and materials.

Performance choices include:

- cancellable mesh construction away from the main actor;
- Metal 4 shader compilation on macOS 26, Metal 3.2 on macOS 15, and Metal 3.1 fallback on macOS 14;
- fast Metal math on supported systems;
- separate opaque and translucent pipelines;
- no blending for opaque surfaces;
- glass blending without depth writes;
- reserved static mesh capacity; and
- shared unified memory suited to Apple silicon.

The renderer targets 60 fps. The base Apple M3 profile uses 2× MSAA; higher-tier Apple GPUs can retain 4× MSAA. Use the live HUD for current FPS, vertex count, MSAA, and GPU rather than copying a fixed scene benchmark into documentation.

## Build workflow

```bash
./script/build_and_run.sh
```

The default workflow builds release, stages `dist/RoomCAD.app`, strips the executable, creates `Info.plist`, registers `.rcad`/`.roomcad`, signs the bundle with an ad hoc identity, and launches it.

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
./script/build_and_run.sh --verify
```

The script closes an existing `RoomCAD` process before rebuilding. Do not run it while relying on unsaved in-memory state; save the design first.

## Validation

Run:

```bash
swift test
./script/build_and_run.sh --verify
codesign --verify --deep --strict --verbose=2 dist/RoomCAD.app
plutil -lint dist/RoomCAD.app/Contents/Info.plist
```

The automated suite covers:

- measured shell and fixed stair/bath relationships;
- grid and smart snapping;
- walls, exact handles, and attached-door preservation;
- door placement, sliding, width, hinge, and side measurements;
- furniture bounds, collision, fixed-core exclusion, rotation, duplication, selection, and corner magnets;
- room labels, zoom, rotation, and Undo/Redo;
- seven-room demo areas, furniture, private entrances, unobstructed rear window, and continuous bathroom route;
- named snapshots and recovery seeding; and
- `.rcad`, `.roomcad`, raw JSON, version, size, unit, identifier, and round-trip behavior.

## Documentation maintenance

When user-facing behavior changes:

1. update the concise feature/status summary in `README.md` if needed;
2. update the relevant wiki guide rather than duplicating all detail in the README;
3. verify commands and numeric claims against current source/tests;
4. avoid fixed performance numbers that change with scene geometry; and
5. run the validation commands before publishing.

## Distribution and licensing

The current bundle uses an ad hoc development signature and is not notarized. A public binary distribution would need Developer ID signing, hardened runtime and entitlements review, notarization, release packaging, and an update strategy.

The repository currently has no license file. Unless one is added, copyright law reserves reuse and redistribution rights to the repository owner.
