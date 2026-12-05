# Homepage

The lab's start page: links to every service, a health dot for each, Pi-hole
stats, and the Pi's CPU, memory, disk and temperature.

| | |
| --- | --- |
| URL | `https://home.lab.example.com` |
| Config | `config/*.yaml` (in Git). Edits apply on page reload, no restart needed |
| Logs | `config/logs/` (git-ignored) |

## Deploy

```bash
cd /opt/homelab/stacks/homepage
cp .env.example .env && nano .env   # PUID/PGID (`id -u`/`id -g`), LAB_DOMAIN, TZ, ROUTER_URL, Pi-hole app password
docker compose up -d
```

On start, Homepage creates any default file missing from `config/`
(`custom.css`, `custom.js`, `kubernetes.yaml`, `proxmox.yaml`). They're
committed: deleting them doesn't help, because Homepage just recreates them.
Use `custom.css` and `custom.js` to restyle the dashboard.

If a Homepage upgrade ever creates a **new** default file on the Pi, commit it
**on the Pi** and push. An untracked file on the Pi blocks `git pull` if a file
with the same name later arrives from GitHub.

## Adding a service

1. Add a block to `stacks/caddy/conf/Caddyfile` and reload Caddy.
2. Add an entry to `config/services.yaml` with `href` (the HTTPS name) and
   `siteMonitor` (the container name and port).

No DNS change is needed: Pi-hole's wildcard already covers the new name.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| "Host validation failed" | The URL you opened isn't in `HOMEPAGE_ALLOWED_HOSTS`. After changing it: `docker compose up -d` (a restart doesn't reload env vars) |
| Pi-hole widget shows an API error | Wrong or missing app password in `.env`; `version: 6` missing |
| Red health dot | That container is down, or not on the `proxy` network |
