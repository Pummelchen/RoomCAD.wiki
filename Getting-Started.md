# Getting Started

## Requirements

- Apple silicon Mac
- macOS 14 or later
- Xcode command-line tools with Swift 6.3 support
- Git

RoomCAD currently builds from source. The repository does not publish a notarized binary release.

## Build and launch

```bash
git clone https://github.com/Pummelchen/RoomCAD.git
cd RoomCAD
./script/build_and_run.sh
```

The script:

1. closes an existing RoomCAD process;
2. builds the Swift package in release mode;
3. stages `dist/RoomCAD.app`;
4. strips the release executable;
5. generates the app property list and registers `.rcad`/`.roomcad` document types;
6. signs the complete bundle with an ad hoc identity; and
7. launches the app.

Additional modes:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
./script/build_and_run.sh --verify
```

`--debug` starts LLDB with the debug executable. `--logs` follows process logs. `--telemetry` follows the `com.maria.RoomCAD` subsystem. `--verify` builds, launches, and checks that the process starts.

## First launch

The first launch opens the Quick Start guide and a complete seven-room example.

- Choose **Explore Demo** to enter the 2D plan in Inspect mode.
- Tick **Do not show again** if the guide should stay hidden on future launches.
- Reopen the guide at any time with **Quick Start Guide** in the Workspace sidebar.
- RoomCAD only seeds an untouched empty startup workspace. It does not replace a non-empty recovered layout automatically.

## Learn the workspace

The main window has three areas:

1. **Workspace sidebar** — switches between 3D and 2D, opens the guide, loads the demo, starts door/furniture placement, lists objects and snapshots, and manages files.
2. **Main canvas** — either the 2D editor or 3D walkthrough.
3. **Survey inspector** — edits measured dimensions and grid spacing, reports survey confidence, and shows controls for a selected wall, door, or furniture item.

The window is resizable from every border and corner. Its minimum content size is 720 × 520 points; there is no fixed maximum.

## Try the demo safely

Select **Load 7-room demo** in the sidebar to replace the current editable layout. RoomCAD asks for confirmation and keeps the previous layout available through Undo.

The demo includes seven private room entrances and one furniture set per room. It is a dense editor example, not an approved construction plan. Read [Demo Layout and Survey](Demo-Layout-and-Survey) before interpreting its measurements.

## Save your work

- **Save Design** (`⌘S`) saves to the current `.rcad` document or asks for a destination.
- **Save Design As** (`⇧⌘S`) creates another `.rcad` document.
- **Open Design** (`⌘O`) opens `.rcad`, older `.roomcad`, or legacy RoomCAD JSON.
- **Export JSON Copy** (`⇧⌘E`) exports an interoperability copy; it is not the preferred normal save format.
- Name a sidebar snapshot and choose **Save Current Layout** before a risky experiment.

RoomCAD also keeps a private recovery autosave. Recovery is not a substitute for saving a portable `.rcad` file.

## Next steps

- Learn plan editing in the [2D Editor Guide](2D-Editor-Guide).
- Learn movement in the [3D Walkthrough](3D-Walkthrough).
- See [File Format and Recovery](File-Format-and-Recovery) before sharing or archiving designs.
- Use [Troubleshooting](Troubleshooting) if the app, input, or build does not behave as expected.
