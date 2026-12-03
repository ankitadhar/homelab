# Phase 2: Core plumbing

**Goal:** every service gets a friendly HTTPS name, ads are blocked
network-wide, and the lab is reachable from anywhere.

**Done when:** on 5G with Wi-Fi off, the iPhone opens
`https://home.lab.ankitadhar.tech` (Homepage) over valid HTTPS.

**You learn:** DNS, TLS and certificates, reverse proxies, zero-trust remote access.

Deferred work and options for later: [phase-2-future-improvements.md](phase-2-future-improvements.md).

## How the pieces fit

| Layer | Question it answers | Piece |
| --- | --- | --- |
| DNS | Which machine is `*.lab.ankitadhar.tech`? | Pi-hole wildcard → `192.168.0.14` |
| TLS | Can the browser trust it? | One Let's Encrypt wildcard certificate via DNS-01 on Vercel |
| Proxy | Which service on the machine? | Caddy, by host name |
| Remote access | How do I get in from outside? | Tailscale: DNS + a route to the Pi, no open ports |

## Order of work

Do each step and pass its check before starting the next. Commands are in each
folder's README.

| # | Step | Where | Check |
| --- | --- | --- | --- |
| 1 | Pi uses 1.1.1.1 for its own DNS; create the `proxy` network | `host/network/` §1–2 | `cat /etc/resolv.conf`; `docker network ls` |
| 2 | Deploy Pi-hole | `stacks/pihole/` | Three `dig @192.168.0.14` tests pass from the Mac |
| 3 | Point the router's DHCP DNS at the Pi (Primary **and** Secondary); IPv6 off | `host/network/` §3 | `scutil --dns` shows only `192.168.0.14`; Pi-hole's Query Log fills up |
| 4 | Deploy Homepage and Dockge (they need nothing from Caddy to start) | `stacks/homepage/`, `stacks/dockge/` | `docker compose ps` shows both Up |
| 5 | Create the Vercel token; build Caddy; staging certificate, then real | `stacks/caddy/` | `curl --resolve …` returns 200 with no certificate error |
| 6 | Open the three names in a browser at home | | Padlock on `home.`, `pihole.`, `dockge.` |
| 7 | Remove Pi-hole's temporary `8081` port; add Pi-hole app password to Homepage | `stacks/pihole/`, `stacks/homepage/` | Pi-hole widget shows stats |
| 8 | Install Tailscale on the Pi; approve the route; set tailnet DNS | `host/tailscale/` | `tailscale status` lists the Pi |
| 9 | Tailscale on both iPhones and the Mac | `host/tailscale/` §3 | The done-when test |

## Deploying a stack (same every time)

```bash
ssh pi5
cd /opt/homelab && git pull
cd stacks/<name>
cp .env.example .env && nano .env    # first time only
docker compose up -d
docker compose ps && docker compose logs --tail=50
```

## Rollback

| Broken | Undo |
| --- | --- |
| Pi-hole, so no DNS for the house | Router: clear DHCP Primary DNS (`host/network/` Rollback) |
| Caddy | `docker compose down` in `stacks/caddy`; nothing else depends on it for internet access |
| Tailscale | Turn it off in the app; at home everything still works |

## Pinned versions

| Component | Version |
| --- | --- |
| Pi-hole | `pihole/pihole:2026.11.0` |
| Caddy | `2.11.7` + `caddy-dns/vercel@90ab6e6` (no release tag yet) |
| Homepage | `ghcr.io/gethomepage/homepage:v2.7.0` |
| Dockge | `louislam/dockge:1.5.0` |
| Tailscale | installed from tailscale.com, updated with `apt` |
