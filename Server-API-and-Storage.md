# Server API and Storage

Rooms are stored in a single SQLite database (`rooms.db`), not as files. The
Python API in `server.py` (stdlib `http.server`) exposes the endpoints below
and is reverse-proxied by Caddy under `/api/*`.

## Storage

```sql
CREATE TABLE rooms (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    version INTEGER NOT NULL,
    json TEXT NOT NULL,
    saved_at INTEGER NOT NULL,
    client_id TEXT,
    UNIQUE(name, version)
);
```

- **WAL mode** (`PRAGMA journal_mode=WAL`) so readers don't block the writer.
- `synchronous=NORMAL` and `busy_timeout=5000` keep concurrent saves from
  failing with "database is locked".
- A single connection is used across the `ThreadingHTTPServer` request threads
  (`check_same_thread=False`), guarded by a lock.
- On first boot, legacy `.rcad` files are imported as version 1 and removed.

## Versioning

Every `POST /api/save` **inserts a new row** with `version = max(version) + 1`
for that room — nothing is overwritten. Loading without a version returns the
latest; a specific version can be requested explicitly.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/rooms` | list rooms (latest version of each) |
| `POST` | `/api/save` | save a new version (`{ json, name?, clientId }` → `{ name, version }`) |
| `GET` | `/api/load/<name>` | load the latest version (`?version=N` for a specific one) |
| `GET` | `/api/versions/<name>` | list that room's versions |
| `DELETE` | `/api/rooms/<name>` | delete all versions of a room |
| `GET` | `/api/watch/<name>` | Server-Sent Events stream of live updates |

Names are auto-generated (`ternak_room1`, `ternak_room2`, …) unless the client
supplies one; names are sanitised to `[A-Za-z0-9_-]`.
