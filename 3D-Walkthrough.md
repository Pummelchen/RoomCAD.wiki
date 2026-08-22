# 3D Walkthrough

The 3D view is a first-person walkthrough of the plan, with real physics and
daylight.

## Movement

| Action | Control |
| --- | --- |
| Walk forward / back | `W` / `S` (or arrows) |
| Strafe | `A` / `D` |
| Look around | click (toggle free-look), then move the mouse |
| Jump / double-jump | `Space` |
| Crouch / stand | `C` / `Space` while crouched |

## Physics

Movement uses the [Rapier](https://rapier.rs) engine. You can jump onto beds,
tables and chairs (double-jump for taller items), crouch, and closed doors
block the way. Ceilings and door headers are solid, so you cannot jump through
the roof or over a door.

## Doors

Right-click a door to toggle it: an open door closes; a closed door opens to
the opposite side. The door plays a wooden sound each time it moves.

## Lighting and sun

The scene uses PBR materials, real shadow mapping, image-based lighting,
screen-space ambient occlusion and bloom. The **sun is computed for Singapore**
and starts at 15:00 (3 pm); it advances in real time, so shadows shift if you
leave the room open for hours.

## Floor selector

The inspector (right sidebar) has **Outside floor ▲/▼**. It raises or lowers
the city so you can simulate any floor (1 = ground floor, default 2).

## Outside the windows

Windows are transparent and show a procedural city — roads, intersections,
sidewalks and office buildings with lit windows and shop fronts on the ground
floor. The editable 2D canvas is never rendered outside the building: a
2.4-metre pedestrian path begins directly at the real wall envelope, followed
by a continuous road ring. Zebra crossings and streets on all four sides join
that ring to the surrounding city grid.

## Easter egg

Press `P` to pick up a paintball gun; click to shoot (bullets cast shadows and
leave splats). `P` again removes everything.
