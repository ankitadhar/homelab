# Dockge

A web UI for the stacks in this repo: start/stop/restart, live logs, and an
editor for each `compose.yaml` and `.env`.

| | |
| --- | --- |
| URL | `https://dockge.lab.ankitadhar.tech` |
| Reads | `/opt/homelab/stacks/*/compose.yaml`, i.e. this repo's working copy on the Pi |
| State | `data/` (its login and settings; git-ignored) |

## Deploy

```bash
cd /opt/homelab/stacks/dockge
cp .env.example .env && nano .env
docker compose up -d
```

Open `https://dockge.lab.ankitadhar.tech` and create the admin login right
away: the first visitor gets to set it.

## Rules

- **Git is the source of truth, Dockge is a convenience.** Edits made in Dockge
  change files in the repo on the Pi. Commit them (`git status` will show
  them), or they'll be lost or overwritten on the next `git pull`.
- **Don't stop the `dockge` stack from inside Dockge:** you'd lose the UI.
  Restart it from SSH: `docker compose restart` in this folder.
- **It controls Docker, which means root on the Pi.** Never expose it beyond
  the LAN and tailnet, and use a strong password.
