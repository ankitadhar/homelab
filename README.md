# homelab

Config for my Raspberry Pi 5 home lab.

This repo is public, so it holds **no secrets and no personal values**. The
domain, IP addresses and time zone live in each stack's `.env` file, which is
git-ignored. In the docs, `lab.example.com`, `192.168.1.50` (the Pi) and
`192.168.1.1` (the router) stand in for the real values.
Everything that runs on the Pi is defined here: if it's not in Git, it doesn't exist.

## Services

| URL | What |
| --- | --- |
| `https://home.lab.example.com` | Homepage: start page |
| `https://pihole.lab.example.com` | Pi-hole: DNS and ad blocking |
| `https://dockge.lab.example.com` | Dockge: manage stacks |

These names exist only in Pi-hole, so they work at home and over Tailscale,
nowhere else.

## Layout

```
host/                 Config for the Pi itself (not containers)
  docker/             daemon.json: log rotation
  ssh/                sshd hardening
  network/            Pi DNS, router settings, rollback
  tailscale/          install, subnet route, tailnet DNS
stacks/               One folder per Docker Compose stack
  pihole/             DNS + ad blocking + *.lab wildcard
  caddy/              Reverse proxy + wildcard certificate
  homepage/           Start page
  dockge/             Stack manager UI
docs/                 One runbook per phase
```

Each stack folder has a `compose.yaml`, a `.env.example` and a `README.md`.

## Configuration (`.env` per stack)

| Variable | Used by | Example |
| --- | --- | --- |
| `LAB_DOMAIN` | pihole, caddy, homepage | `lab.example.com` |
| `PI_LAN_IP` | pihole | `192.168.1.50` |
| `TZ` | pihole, homepage | `Etc/UTC` (defaults to UTC if unset) |
| `ROUTER_URL` | homepage | `http://192.168.1.1` |
| `PIHOLE_PASSWORD` | pihole | secret |
| `VERCEL_API_TOKEN` | caddy | secret |
| `PIHOLE_API_KEY` | homepage | secret |
| `PUID`, `PGID` | homepage, dockge | `1000` |
| `STACKS_DIR` | dockge | `/opt/homelab/stacks` |

Compose refuses to start a stack if a required variable (like `LAB_DOMAIN`)
is missing, rather than running with a broken config.

Variables set in your shell override the `.env` file. If a value looks wrong,
check `docker compose config` and `echo $TZ`.

## Conventions

- **Secrets** live in `.env` next to each `compose.yaml` and are never committed.
  `.env.example` lists what's needed.
- **Image versions are pinned** (no `:latest`), so updates are deliberate.
- **Web UIs don't publish ports.** They join the `proxy` Docker network and are
  reached through Caddy.
- **Nothing is port-forwarded on the router.** Remote access is Tailscale only.
- The repo is cloned to `/opt/homelab` on the Pi.

## Phases

- [x] Phase 0–1: base system, SSH, Docker
- [ ] [Phase 2: core plumbing](docs/phase-2-core-plumbing.md): DNS, HTTPS, remote access
