# Live Collaboration

Two people can edit the same design at the same time. RoomCAD makes this
**deliberate**: you are never dragged into a shared session by surprise, and
you never leave one without saving for everyone.

## The flow

```
  someone else is in the project
              │
              ▼
     ┌──────────────────┐   click    ┌─────────────┐   click        ┌──────────┐
     │ Join Live (green)│ ─────────► │ Live Active │ ─────────────► │ your own │
     └──────────────────┘            └─────────────┘  Leave Live    │  copy    │
      appears only when               edits sync       (saves for   └──────────┘
      a teammate is present           both ways         everyone)
```

1. **Join Live** appears — pulsing green — only when another browser session is
   present *and* your design came from the server. Until you click it, nothing
   is shared.
2. **Live Active** — every edit you make is pushed to the others within about
   150 ms, and theirs arrive the same way. No versions are created.
3. **Leave Live Mode** — saves the current state once, for everyone, then
   detaches you. You keep working on your own copy.

## Two channels, on purpose

| | Saves | Live drafts |
| --- | --- | --- |
| Endpoint | `POST /api/save` | `POST /api/live/<name>` |
| Stored in | SQLite, a new version each time | server memory only |
| Survives a restart | yes | no — they are drafts |
| Broadcast to watchers | yes | yes (flagged `live: true`) |

Both arrive over the same Server-Sent Events stream, `GET /api/watch/<name>`.
A new watcher gets the saved room immediately, then the current unsaved draft
if there is one — so you join mid-edit already in sync.

## Rules that keep it safe

- **You must save first.** Joining with unsaved local edits is refused
  (*"Save your local changes before joining Live"*), so your work can never be
  silently replaced by the shared draft.
- **Drafts wait for you.** A teammate's draft that arrives before you join is
  held, not applied. Clicking **Join Live** adopts it — so joining picks up
  their work instead of overwriting it.
- **Your own edits never bounce back.** Each tab has a client id and ignores
  its own echo.
- **An active drag is never interrupted.** Remote updates are dropped while
  you are dragging something.
- **Version-matched.** A draft for a different saved version than yours is
  ignored.
- **Last write wins.** There is no locking, no CRDT and no merge — this is
  built for two or three people on a private project, not for fifty.

## Presence

Every browser polls `GET /api/status` every 3 seconds. The server counts the
session tokens it has seen in the last 30 seconds and returns
`{"count": 2}`. That number is what makes **Join Live** appear, and the same
round-trip drives the latency dot next to the version in the footer.

## Try it

1. Open RoomCAD in two different browsers (or one normal + one private window)
   and log into both.
2. **Save** in the first one — Live needs a server-side design.
3. Within ~3 s, **Join Live** turns green in both. Click it in both.
4. Drag a bed in one window; watch it move in the other.
5. Click **Leave Live Mode**. It saves once for everyone, and the status bar
   reads *"Saved for everyone · left Live Mode · working on your own"*.

## If updates do not arrive

The reverse proxy must not buffer the event stream. Caddy needs
`flush_interval -1`, and the nginx `location /api/watch/` block needs
`proxy_buffering off`. See [Troubleshooting](Troubleshooting).
