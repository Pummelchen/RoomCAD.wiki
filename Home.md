# RoomCAD Wiki

RoomCAD is a native macOS shophouse space planner with a precise SwiftUI 2D editor and a real-time Swift and Metal 3D walkthrough. It is designed to make measured room planning approachable while preserving real-world dimensions, explicit survey confidence, and recoverable editing.

## Start here

- **[Getting Started](Getting-Started)** — requirements, building, first launch, and loading the demo
- **[2D Editor Guide](2D-Editor-Guide)** — walls, doors, furniture, labels, navigation, and shortcuts
- **[3D Walkthrough](3D-Walkthrough)** — movement controls and rendering behavior
- **[Demo Layout and Survey](Demo-Layout-and-Survey)** — current measurements, fixed stair/bath interpretation, and the seven-room concept
- **[File Format and Recovery](File-Format-and-Recovery)** — `.rcad`, compatibility, snapshots, and recovery autosave
- **[Architecture and Development](Architecture-and-Development)** — source organization, build pipeline, tests, and performance design
- **[Troubleshooting](Troubleshooting)** — common build, window, input, demo, and file-opening issues

## What RoomCAD does

- Draws free-form wall chains on a configurable 1–50 cm grid with smart snapping, exact lengths, and exact angles.
- Attaches one door to a wall, lets the door slide and resize, shows both remaining side lengths, and supports hinge flipping.
- Places furniture with collision feedback, alignment guides, corner magnets, rotation, duplication, grid nudging, and multi-selection.
- Names rooms by double-clicking the plan and keeps labels upright when the plan rotates.
- Saves complete user-owned designs as versioned `.rcad` files and maintains local snapshots and recovery autosave.
- Displays the same plan in a real-time 3D walkthrough with keyboard and mouse navigation.
- Ships with a seven-room, bathroom-connected example that demonstrates dense manual planning around an existing stair core.

## Current status

RoomCAD is an actively developed prototype for Apple silicon Macs running macOS 14 or later. It builds from source with Swift 6.3 and the Xcode command-line tools. The local build workflow produces an app bundle with an ad hoc signature; there is no notarized binary release at present.

The app contains survey values with different confidence levels. Confirmed, sketch-derived, calculated, inferred, and photo-estimated values are identified in the inspector and the survey documentation.

## Safety boundary

RoomCAD is a concept and visualization tool. It does not calculate structural capacity, legal occupancy, accessibility compliance, fire compartmentation, escape distances, daylight, ventilation, electrical safety, sanitation compliance, or permit requirements.

The included rental-room demo must be reviewed by qualified local professionals before it is used for construction or rental decisions. Pay particular attention to windowless rooms, the 80 cm narrowest route transition, corridor widths, stair egress, bathroom access, ventilation, and Indonesian building and rental rules.

## Repository

- [Source code and README](https://github.com/Pummelchen/RoomCAD)
- [Issues](https://github.com/Pummelchen/RoomCAD/issues)

The repository currently has no license file. Unless a license is added, copyright law reserves reuse and redistribution rights to the repository owner.
