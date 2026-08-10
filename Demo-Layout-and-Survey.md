# Demo Layout and Survey

RoomCAD starts with a dense seven-room concept fitted around an existing stair and bathroom core. This page separates the measured shell assumptions from the editable demo layout.

## Survey values

All geometry is stored in metres. The app displays metres or centimetres where useful.

| Measurement | Current value | Confidence |
| --- | ---: | --- |
| Window-to-window length | **16.44 m** | Confirmed by owner, 3 August 2026 |
| Inside width | 4.87 m | Read from handwritten sketch; needs confirmation |
| Clear ceiling height | 3.60 m | Estimated from photos; needs measurement |
| Stair/bath core length | 6.00 m | Supplied by owner |
| Stair/bath core width | 2.50 m | Read from sketch; needs confirmation |
| First upward step from long wall | 2.40 m | Confirmed by owner |
| Lower stair width | 1.15 m | Confirmed by owner |
| Bathroom depth | 1.75 m | Confirmed by owner |
| Free landing space beside lower opening | 1.32 × 3.50 m | Calculated from supplied dimensions |
| Wall before rear window | 0.08 m | Confirmed by owner |
| Rear window to bathroom wall | 1.52 m | Confirmed by owner |
| Rear two-window width | 1.52 m | Inferred; not directly measured |
| Main floor tile module | 0.60 × 0.60 m | Inferred from photos |
| Front glazing | Four elements | Confirmed by photos/sketch |
| Rear glazing | Two elements | Confirmed by photos/sketch |

The inspector deliberately labels the 4.87 m width for verification and the 3.60 m height as an estimate. Updating survey dimensions re-derives fixed geometry within safe model limits.

## Fixed-core interpretation

The rear 6.00 m core contains the stair relationships and bathroom:

- the lower flight approaches beneath the bathroom;
- it continues beneath the transverse upper flight;
- a 1.15 × 3.50 m portion is exposed as the lower opening;
- the landing is calculated from the supplied dimensions;
- the upper flight crosses the room at the supplied 2.40 m offset; and
- the bathroom occupies the rear-right 1.75 m depth.

Current-floor architecture is solid in 2D. Below-floor stair geometry is dashed purple so it cannot be mistaken for an editable room boundary. The green “free landing space” overlay and label were intentionally removed because that region is normal circulation floor, not a separate room or reserved object.

The fixed shell also includes the four-pane street window, two-pane rear window, exterior walls, railings, and the continuous tiled floor.

## Seven-room concept

The demo creates:

- six front rooms of approximately 6.0–6.3 m²;
- a 1.15 m main walkway aligned with the arriving lower stair;
- a 90 cm turn around the lower stair opening;
- a 1.30 m stair-side bypass;
- an 80 cm narrowest transition into the rear bathroom approach; and
- an approximately 7.2 m² L-shaped Room 7 beside both stair zones.

Room 7 keeps a 1.10 m-wide furnished strip beside the stair geometry, then widens at the rear to the end of the complete 1.52 m two-pane window. Its window alcove remains empty. This shape reaches both window panels without consuming the bathroom route.

Every room has:

- one private entrance from shared circulation rather than through another demo bedroom;
- one 90 × 200 cm single bed;
- one 100 × 60 cm two-door wardrobe; and
- one 45 × 47 cm chair.

Large furniture is placed at room edges and corners. The furniture and circulation invariants are covered by automated geometry tests.

## Loading and preserving the demo

A fresh install seeds the complete demo once. RoomCAD does not overwrite a non-empty recovered workspace automatically.

Choose **Load 7-room demo** to replace the current editable layout. The action asks for confirmation and remains available through Undo. Saving an untouched demo suggests `RoomCAD 7-Room Demo.rcad`.

## Planning warnings

The demo optimizes count and editor demonstration, not regulatory approval. Before construction, independently check at least:

- minimum lawful bedroom and corridor dimensions;
- the 80 cm route transition and stair egress;
- fire separation, smoke detection, travel distance, and escape windows;
- daylight and ventilation, especially for windowless rooms;
- bathroom access, drainage, sanitation, and waterproofing;
- accessibility requirements;
- electrical loads and safe service routes;
- structural effects of new walls and openings; and
- Indonesian national and local rental/building rules.

Do not treat inferred window width, photo-estimated ceiling height, or sketch-derived shell width as construction measurements.
