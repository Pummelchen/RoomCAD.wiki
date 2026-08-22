# Hosting and Deployment

RoomCAD is a static site plus a small Python API. The reference deployment is a
Debian VPS.

## How a request flows

```
browser ──HTTPS──► nginx :443            (Let's Encrypt, owns 80/443)
                     │
                     └──proxy──► Caddy :8077
                                   ├── /api/*  ──► server.py 127.0.0.1:8078 ──► rooms.db
                                   └── /*      ──► /var/roomcad/web  (static)
```

nginx is in front because it already owns 80/443 on this host for another
site, so Caddy cannot bind them. On a host where Caddy *can* own 443, drop the
nginx layer and let Caddy terminate TLS itself.

| Piece | Role |
| --- | --- |
| nginx | TLS termination for `roomcad.91.99.176.243.nip.io`, proxy to Caddy |
| Caddy | serves `/var/roomcad/web`, reverse-proxies `/api/*` |
| `server.py` | the API, under systemd on `127.0.0.1:8078` |
| `rooms.db` | SQLite (WAL) — every room and every version |
| `roomcad.env` | the shared password, mode `600`, **never in git** |

## On-disk layout

```
/var/roomcad/
  server.py          # the API
  rooms.db           # SQLite database
  roomcad.env        # ROOMCAD_PASSWORD=…   (chmod 600, host-local)
  web/               # the static app
/etc/systemd/system/roomcad.service
/etc/caddy/Caddyfile
/etc/nginx/sites-available/roomcad.conf
```

## Deploying a change

From `roomcad/server/`:

```bash
./deploy.sh                    # default host
./deploy.sh root@your-host     # or an explicit one
```

It rsyncs `web/` with `--delete` (so removed modules really disappear),
uploads `server.py`, installs the systemd unit and the Caddy/nginx configs,
then restarts everything. It **never touches `rooms.db` or `roomcad.env`**, so
live data and the password survive.

`deploy.sh` validates the Caddyfile **with the Caddy on the target host** before
installing it, and aborts without touching anything if it does not parse.
Caddy directives come and go between versions — this host runs 2.6.2, so a
config that validates against a newer local binary can still be rejected here.
A failed reload leaves the running site up, which means an invalid file
installed to `/etc/caddy/Caddyfile` would go unnoticed until the next restart.

> Bump `roomcad/web/version.js` before deploying a user-facing fix. The footer
> shows that version, which is how you confirm what is actually live.

### Manual equivalents

```bash
# web only
rsync -az --delete --exclude=bin --exclude=photos web/ root@host:/var/roomcad/web/

# API only
scp server.py root@host:/var/roomcad/server.py && ssh root@host 'systemctl restart roomcad'

# Caddyfile (must end up 644 root:caddy, or the reload fails)
scp Caddyfile root@host:/tmp/Caddyfile.new
ssh root@host 'caddy validate --config /tmp/Caddyfile.new &&
  mv /tmp/Caddyfile.new /etc/caddy/Caddyfile &&
  chmod 644 /etc/caddy/Caddyfile && chown root:caddy /etc/caddy/Caddyfile &&
  systemctl reload caddy'
```

## Key configuration details

**Caddy** — the `/api/*` block needs `flush_interval -1`, or Server-Sent
Events are buffered and live collaboration appears broken. It also has to
forward nginx's `X-Forwarded-*` headers: by default Caddy replaces them with
its own view, so the API sees `http` instead of `https` (and stops marking the
session cookie `Secure`) and sees nginx's loopback address instead of the real
client (making the login throttle global instead of per-client):

```caddyfile
:8077 {
	handle /api/* {
		reverse_proxy 127.0.0.1:8078 {
			flush_interval -1
			header_up X-Forwarded-Proto {http.request.header.X-Forwarded-Proto}
			header_up X-Forwarded-For {http.request.header.X-Forwarded-For}
		}
	}
	handle {
		root * /var/roomcad/web
		file_server
		encode gzip
	}
}
```

**nginx** — the same rule, one layer up:

```nginx
location /api/watch/ {
    proxy_pass http://127.0.0.1:8077;
    proxy_set_header Connection "";
    proxy_buffering off;          # required for SSE
    proxy_cache off;
    proxy_read_timeout 86400s;
}
```

**systemd** — the `-` on `EnvironmentFile` means "start even if missing", so a
lost password file disables logins rather than taking the service down:

```ini
[Service]
ExecStart=/usr/bin/python3 /var/roomcad/server.py
WorkingDirectory=/var/roomcad
EnvironmentFile=-/var/roomcad/roomcad.env
Restart=always
```

## HTTPS

```bash
certbot certonly --webroot -w /var/minecraftai/web/site/public \
  -d roomcad.91.99.176.243.nip.io --key-type ecdsa --agree-tos --non-interactive
```

`nip.io` resolves any `<ip>.nip.io` name to that IP, which gives a real
certificate without owning a domain. Renewal is automatic via `certbot.timer`.
Issue the certificate **before** `nginx -t`, since the HTTPS block references
it. Caddy 2.6+ also serves HTTP/3 on the TLS port automatically — just allow
UDP on it.

## Rebuilding from nothing

1. Install Caddy, nginx, certbot and Python 3 (stdlib only — no pip).
2. `mkdir -p /var/roomcad/web && cp server.py /var/roomcad/ && chmod 755 /var/roomcad/server.py`
3. Restore the database: `sqlite3 /var/roomcad/rooms.db < rooms.db.sql`
4. Copy `roomcad.service`, `Caddyfile` and `nginx-roomcad.conf` into place,
   write `roomcad.env`, then `systemctl daemon-reload && systemctl enable --now roomcad`.
5. Issue the certificate (above), `nginx -t`, `systemctl reload nginx`.

`roomcad/server/rooms.db.sql` in the repo is a full dump — structure and
content — so the VPS can be rebuilt from git plus that one file.

## Backups

The database is the only irreplaceable thing:

```bash
ssh root@host "sqlite3 /var/roomcad/rooms.db '.dump'" > rooms-$(date +%F).sql
```

Use `.dump` rather than copying `rooms.db`; in WAL mode the file alone may be
missing recent commits.
