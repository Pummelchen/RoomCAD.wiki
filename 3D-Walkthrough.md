# 3D Walkthrough

Open the walkthrough with **3D Walkthrough** in the sidebar or `⌘1`. It renders the current measured shell and editable layout, so changes made in 2D can be explored in the same project.

## Controls

| Action | Control |
| --- | --- |
| Move forward / backward | `W` / `S` |
| Move left / right | `A` / `D` |
| Look around | Mouse drag |
| Move upward / downward | `Space` / `C` |
| Move faster | Hold `Shift` |

Click the Metal view if movement keys do not respond. This gives the walkthrough focus and prevents other controls from receiving the keys.

## What is rendered

The procedural scene includes:

- the measured exterior shell;
- editable partition walls and their door openings;
- the stairwell opening, lower stair continuation, transverse upper flight, landing, and rear bathroom;
- four-element front glazing and two-element rear glazing;
- floor-aligned beds, tables, chairs, and wardrobes;
- glossy grey-veined floor tiles with a continuous 60 cm module and 4 mm grout estimate;
- white plaster, dark wood-look stair tiles, black steel rails, glass, and timber details; and
- physically inspired direct and ambient lighting.

## Performance behavior

The renderer targets 60 fps at Retina resolution. It separates opaque and translucent geometry, avoids blending on opaque surfaces, renders glass without depth writes, reserves static mesh capacity, and uses shared unified memory appropriate for Apple silicon.

MSAA adapts to the GPU profile: the base Apple M3 path uses 2× MSAA to prioritize a stable 60 fps, while higher-tier Apple GPUs can use 4× MSAA. The HUD reports the current measured frame rate, vertex count, MSAA level, and GPU name instead of relying on a fixed documentation benchmark.

Mesh construction is cancellable and performed away from the main actor. Editing changes rebuild the scene without making the SwiftUI workspace responsible for heavy geometry work.

## Relationship to the 2D editor

The 2D and 3D views share one `FloorPlan` model. Wall, door, furniture, room-dimension, and fixed-core changes are not separate 3D copies. Save/open, recovery, snapshots, and Undo/Redo operate on the shared plan.

Room labels are planning annotations and are not rendered as signs in the 3D scene.

## Scope

The walkthrough is for spatial understanding, not photorealistic construction verification. Material appearance, daylight, artificial lighting, window dimensions, and ceiling height may include estimates. Confirm the survey and construction details before relying on visual clearances.
