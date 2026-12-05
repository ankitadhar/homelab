# Pi-hole

DNS for the whole house: blocks ad and tracker domains, answers
`*.lab.ankitadhar.tech` with the Pi's IP, and forwards everything else to
Cloudflare (1.1.1.1) and Quad9 (9.9.9.9).

| | |
| --- | --- |
| DNS | `192.168.0.14:53` (UDP + TCP) |
| Admin page | `https://pihole.lab.ankitadhar.tech/admin/`, **only through Caddy**: Pi-hole publishes no web port of its own |
| State | `./etc-pihole/` (git-ignored) |

## Before the first deploy

Do [`host/network/README.md`](../../host/network/README.md) first: the Pi must
use 1.1.1.1 for its own DNS, and the `proxy` network must exist.

```bash
sudo ss -tulpn | grep ':53 '        # must print nothing: port 53 is free
```

## Deploy

```bash
cd /opt/homelab/stacks/pihole
cp .env.example .env && nano .env   # set PIHOLE_PASSWORD, check PI_LAN_IP
docker compose up -d
docker compose ps                   # pihole ... Up (healthy)
```

The admin page has no port of its own: it's reached through Caddy on the
`proxy` network. On a fresh rebuild, DNS works straight away (the `dig` tests
below don't need the admin page), and the admin page appears once Caddy is up.

## Test (from the Mac, VPN off) BEFORE changing the router

```bash
dig @192.168.0.14 example.com +short                   # real IPs     -> forwarding works
dig @192.168.0.14 doubleclick.net +short               # 0.0.0.0      -> blocking works
dig @192.168.0.14 anything.lab.ankitadhar.tech +short  # 192.168.0.14 -> wildcard works
```

For comparison, the router (`@192.168.0.1`) returns Google's IPs for
`doubleclick.net`, and Vercel's IPs (`216.198.79.x`) for lab names, because
the public `ankitadhar.tech` zone has a `*` record.

Only when all three pass, point the router at Pi-hole.

## Point the router at Pi-hole

Router (`http://192.168.0.1`) > Advanced > Network > DHCP Server:

| Field | Value |
| --- | --- |
| Primary DNS | `192.168.0.14` |
| Secondary DNS | `192.168.0.14` (the **same** IP again) |

**Why Pi-hole goes in both fields:** if Secondary DNS is left empty, the
Archer BE550 (like other TP-Link routers) quietly hands out **its own IP,
`192.168.0.1`, as the second DNS server**. Devices use any DNS server they're
given, not strictly the first, so some lookups would skip Pi-hole: ads leak
through, and lab names sometimes open a Vercel page instead of the lab.

Save, toggle Wi-Fi on the Mac, then check what the router handed out:

```bash
ipconfig getpacket en0 | grep domain_name_server
# want: {192.168.0.14, 192.168.0.14}   (no 192.168.0.1)
scutil --dns | grep nameserver
# want: only 192.168.0.14 (listed more than once is fine)
```

Other devices switch over as their DHCP leases renew (toggle Wi-Fi to force it).
Pi-hole's Query Log should start showing their IPs.

**Rollback** (Pi-hole down, no internet in the house): clear **both** DNS
fields on the DHCP Server page and save. The router goes back to handing out
itself. Full router notes: [`host/network/README.md`](../../host/network/README.md).

## Admin page

`https://pihole.lab.ankitadhar.tech/admin/`, through Caddy. (During the first
setup it was temporarily published on port 8081; that port was removed once
Caddy worked.)

**If Caddy is down and you need the admin page**, publish the port again for a
moment: add `- "8081:80/tcp"` under `ports:` in `compose.yaml`, run
`docker compose up -d`, use `http://192.168.0.14:8081/admin/`, then remove the
line and run `docker compose up -d` again. Don't commit it.

## App password for Homepage's widget

Homepage reads Pi-hole's stats through its API with a separate **app password**,
so your admin password never leaves this stack:

1. Admin page > Settings > Web interface / API > switch to **Expert** >
   **Configure app password**. Copy it (shown once), then enable it.
2. Put it in `stacks/homepage/.env` as `PIHOLE_API_KEY`, then
   `docker compose up -d` in `stacks/homepage`.
3. Store it in 1Password (Homelab vault) with a note naming that `.env` variable.

To revoke Homepage's access, generate a new app password; your admin login is unaffected.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `dig` times out | Container not running, wrong IP, or a VPN on the Mac |
| `status: REFUSED` | Listening mode isn't `ALL` |
| Lab names return Vercel IPs | That device isn't using Pi-hole (VPN, Tailscale off, cached DNS) |
| `scutil` shows `192.168.0.1` next to `192.168.0.14` | Router's Secondary DNS is empty, so it adds itself. Set Secondary to `192.168.0.14` too |
| Pi can't pull images when Pi-hole is down | The Pi is using itself for DNS; redo the `nmcli` step |
| Admin page won't load | Caddy is down, or the `pihole` container isn't on the `proxy` network (`docker network inspect proxy`) |
