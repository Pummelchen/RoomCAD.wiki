# File Format and Recovery

## Normal design documents

RoomCAD design files use the `.rcad` extension. They are UTF-8, pretty-printed JSON with sorted keys and the media type `application/vnd.roomcad+json`.

The exported Uniform Type Identifier is:

```text
com.maria.roomcad.design
```

The packaged app registers itself as an editor for `.rcad`, so a design can be opened from Finder as well as **File → Open Design**.

## Version 1 envelope

A current file contains:

```json
{
  "formatIdentifier": "com.maria.roomcad.design",
  "formatVersion": 1,
  "units": "metres",
  "createdAt": "ISO-8601 timestamp",
  "savedAt": "ISO-8601 timestamp",
  "plan": {}
}
```

The `plan` payload stores the complete editable state:

- survey and construction dimensions;
- grid spacing;
- partition walls;
- attached door openings;
- furniture positions, kinds, and orientations; and
- room labels.

View rotation, canvas zoom/pan, current selection, and the active editing tool are workspace UI state rather than design geometry and are not part of the portable file.

## Validation and safe opening

RoomCAD rejects:

- files larger than 50 MB;
- unknown future format versions;
- unsupported unit declarations;
- invalid format identifiers;
- corrupt content; and
- duplicate wall, door, furniture, or room-label identifiers.

After decoding, the plan is sanitized into supported measurement ranges and invalid object relationships are repaired where the model has a safe deterministic recovery path. The app reports when imported data required repair.

Opening another file asks before replacing edited work. The window title shows the current document name and an **Edited** marker for unsaved changes. The sidebar reports exact wall, door, furniture, and room-label counts and, for a saved document, its file size.

## Compatibility

RoomCAD still opens:

- the former `.roomcad` extension; and
- legacy raw `FloorPlan` JSON exports without the versioned envelope.

Legacy content is imported and must be saved as a current `.rcad` design. The old extension remains registered for read-and-migrate compatibility; it is not the preferred new-document format.

**Export JSON Copy** (`⇧⌘E`) exists for interoperability with older tooling. Use **Save Design** for normal work because it creates the versioned user-owned document.

## Recovery autosave

RoomCAD continuously writes a private recovery copy in the user's Application Support area. It restores the most recent local workspace when the app starts.

Recovery is intentionally separate from the current `.rcad` document:

- it protects an interrupted local session;
- it does not change the user-selected document path;
- it does not replace a portable save/archive workflow; and
- a non-empty recovered plan is not automatically replaced by the demo.

## Named snapshots

Enter a snapshot name in the sidebar and choose **Save Current Layout**. Snapshots store complete `FloorPlan` values in a private snapshots directory and are shown newest first.

Restoring a snapshot replaces the current editable plan and creates an Undo point. Deleting a snapshot removes that private snapshot file; it does not delete a user-owned `.rcad` design.

Use snapshots before experimenting with major layout changes, and use `.rcad` files for sharing, versioning, backup, and long-term ownership.

## Suggested workflow

1. Open or save a named `.rcad` design.
2. Create a named snapshot before a risky layout experiment.
3. Rely on Undo/Redo for short editing steps.
4. Save the `.rcad` document when the design reaches a useful state.
5. Keep external backups of important `.rcad` files.

The untouched bundled demo suggests `RoomCAD 7-Room Demo.rcad` so the saved file is not confused with an empty design.
