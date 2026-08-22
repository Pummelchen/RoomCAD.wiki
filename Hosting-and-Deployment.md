# Hosting and Deployment

RoomCAD is a static site plus a small Python API. The reference deployment is
a Debian VPS with [Caddy](https://caddyserver.com) as the web server and
reverse proxy.

## Components

| Piece | Role |
| --- | --- |
| Caddy | serves `roomcad/web/` and reverse-proxies `/api/*` to the Python API |
| `server.py` | Python API (save / load / list / delete + live updates), run under systemd |
| `rooms.db` | SQLite database (WAL mode) holding all rooms and versions |

## Caddy

The Caddyfile serves the web files on one port and the same files over HTTPS
on another, and forwards API traffic to the local API port:

```caddyfile
{
	auto_https disable_redirects
}

:8077 {
	encode gzip
	header {
		-X-Frame-Options "DENY"
		-X-Content-Type-Options "nosniff"
	}
	handle /api/* {
		reverse_proxy 127.0.0.1:8078 {
			flush_interval -1
		}
	}
	handle {
		root * /var/roomcad/web
		file_server
	}
}

example.com:8443 {
	tls internal
	# … same handlers as above …
}
```

Key points:

- `auto_https disable_redirects` stops Caddy from binding port 80 for
  automatic redirects when another service owns it.
- `flush_interval -1` disables response buffering so Server-Sent Events stream
  immediately.
- The API binds only to `127.0.0.1` — it is never exposed directly.

## The API service

Run `server.py` under systemd so it starts on boot and restarts on failure:

```ini
# /etc/systemd/system/roomcad.service
[Unit]
Description=RoomCAD save API
After=network.target

[Service]
ExecStart=/usr/bin/python3 /var/roomcad/server.py
WorkingDirectory=/var/roomcad
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now roomcad
```

The script creates `rooms.db` and migrates any legacy `.rcad` files on first
boot, so no manual database setup is required.

## Deploying a change

For normal releases, run the checked-in deployment command from `server/`:

```bash
./deploy.sh
```

It uses `rsync --delete` for `/var/roomcad/web/`, so removed static modules do
not remain on the VPS. It preserves the host-local database and password file,
then installs the service and web-server configuration before restarting the
services.

For a manual web-only sync:

```bash
rsync -az --delete --exclude='bin' --exclude='photos' \
  web/ root@<server>:/var/roomcad/web/
ssh root@<server> 'chown -R root:root /var/roomcad/web &&
  chmod -R u+rwX,go+rX /var/roomcad/web &&
  find /var/roomcad/web -name "._*" -delete'
```

Backend change:

```bash
scp server.py root@<server>:/var/roomcad/server.py
ssh root@<server> 'systemctl restart roomcad'
```

Caddyfile change:

```bash
scp Caddyfile root@<server>:/tmp/Caddyfile.new
ssh root@<server> 'caddy validate --config /tmp/Caddyfile.new &&
  mv /tmp/Caddyfile.new /etc/caddy/Caddyfile &&
  chmod 644 /etc/caddy/Caddyfile && chown root:caddy /etc/caddy/Caddyfile &&
  systemctl reload caddy'
```

> `scp` can upload files with mode `600`. The Caddyfile must be `644` and
> owned by `root:caddy`, or Caddy's reload fails with "permission denied".
