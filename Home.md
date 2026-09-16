# RoomCAD wiki

RoomCAD is a browser-based room planner. Draw walls on a centimetre-accurate
2D plan, add doors, windows, furniture and lights, then walk through the result
in 3D with real physics and daylight. Rooms are saved on a server (SQLite),
every save is a new version, and several people can edit the same design live.

**New here?** → [Getting Started](Getting-Started) takes you from login to a
saved, walkable room in about five minutes.

## Using RoomCAD

| Page | Read it when you want to |
| --- | --- |
| [Getting Started](Getting-Started) | build and save your first room |
| [2D Editor Guide](2D-Editor-Guide) | know every tool, snap and shortcut |
| [3D Walkthrough](3D-Walkthrough) | move around, set the time of day, toggle lights |
| [Live Collaboration](Live-Collaboration) | edit the same design with someone else |

## Running it

| Page | Read it when you want to |
| --- | --- |
| [Hosting and Deployment](Hosting-and-Deployment) | deploy, or rebuild the server from scratch |
| [Server API and Storage](Server-API-and-Storage) | call the API or understand the database |
| [File Format](File-Format) | read, write or generate `.rcad` files |

## Working on it

| Page | Read it when you want to |
| --- | --- |
| [Architecture and Development](Architecture-and-Development) | find your way around the code |
| [Project Tracker](Project-Tracker) | see what is done, what is open, and what is known to be wrong |
| [Troubleshooting](Troubleshooting) | fix something that is behaving oddly |

## Run it locally in 30 seconds

```bash
git clone https://github.com/Pummelchen/RoomCAD.git && cd RoomCAD
ROOMCAD_DB_PATH=/tmp/roomcad.db ROOMCAD_PASSWORD=letmein \
  python3 roomcad/server/server.py &
cd roomcad/web && ./serve.sh
```

Open <http://localhost:8080> and log in with `letmein`.
