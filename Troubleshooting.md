# Troubleshooting

## "Server not reachable" / cannot save

- The Python API isn't running: `systemctl status roomcad` (restart with
  `systemctl restart roomcad`).
- The API only listens on `127.0.0.1`; make sure Caddy reverse-proxies
  `/api/*` to it.

## Live updates do not arrive

- The Caddy `reverse_proxy` block must include `flush_interval -1`, otherwise
  SSE events are buffered.
- Confirm the watcher endpoint responds: `curl -N …/api/watch/ternak_room1`.

## Caddy reload fails with "permission denied"

- The uploaded Caddyfile landed with mode `600`. Run
  `chmod 644 /etc/caddy/Caddyfile && chown root:caddy /etc/caddy/Caddyfile`,
  then `systemctl reload caddy`.

## Cannot walk through a doorway

- Doors are open by default; a **closed** door blocks the gap. Double-click
  (2D) or right-click (3D) to change it.

## Furniture will not move where I want

- Furniture cannot overlap a wall or another item, but it can sit **flush**
  (0 cm) against a wall. Rotating with `R` shows green when it fits and red
  when it doesn't.

## 3D is dark or frozen

- The sun follows Singapore time and dims toward dusk; it never goes fully
  black. If the view is stuck, reload the page.
