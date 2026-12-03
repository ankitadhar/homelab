# homelab

Config for my Raspberry Pi 5 home lab (`ankita-pi5`, `192.168.0.14`).
Everything that runs on the Pi is defined here: if it's not in Git, it doesn't exist.

## Services

| URL | What |
| --- | --- |
| `https://home.lab.ankitadhar.tech` | Homepage: start page |
| `https://pihole.lab.ankitadhar.tech` | Pi-hole: DNS and ad blocking |
| `https://dockge.lab.ankitadhar.tech` | Dockge: manage stacks |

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
