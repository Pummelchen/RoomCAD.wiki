# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/RoomCAD/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-03 | Check the 3D night lighting in a WebGPU browser for shadow acne on lit street surfaces. | Investigation | 3D | S | Blocked | maintainer | A human with a WebGPU browser opens `Walk3D` after dark. Evidence: nothing in this repository can instantiate it headlessly, while the lighting paths and the lamps are already covered by `tests/audit-walk3d.test.mjs`, `tests/room-lights.test.mjs` and `tests/city-fuzz.test.mjs`. |
