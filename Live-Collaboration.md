# Live Collaboration

Multiple people can edit the same room at the same time, Google-Docs style.
There is no lock and no merge resolution — **last write wins**.

## How it works

1. Each browser tab gets a random **client id**.
2. Opening (or saving) a room subscribes to its Server-Sent Events stream at
   `/api/watch/<name>`. The server sends the current snapshot immediately.
3. Editing a room **auto-saves** (debounced ~600 ms) via `POST /api/save`,
   carrying the client id.
4. The server writes the new version and **broadcasts** it to every watcher of
   that room. Each client ignores updates carrying its own client id, and
   applies the rest to the canvas.

## Behaviour

- Edits appear within about a second on the other clients.
- A remote update replaces the room on the canvas (keeping the current 2D/3D
  mode and tool), so an in-progress drag on another client can be interrupted.
- The status bar shows **Shared live** and the current version number.

## Notes

- This is intentionally simple (no CRDTs / operational transforms). It suits a
  small team on a private project.
- `flush_interval -1` on the Caddy reverse proxy is required, or SSE events
  are buffered and updates appear only after the connection closes.
