# Phase 2: future improvements

Things we decided **not** to do while getting Phase 2 working, and why they're
worth coming back to. Each entry says what it fixes, what it costs, and what
should prompt you to do it.

Phase 2's runbook: [phase-2-core-plumbing.md](phase-2-core-plumbing.md).

## At a glance

| # | Improvement | Fixes | Effort | Do it when |
| --- | --- | --- | --- | --- |
| 1 | Narrow the certificate credential (delegate `lab.` to its own DNS zone) | Vercel token can edit the blog's DNS | 1–2 h | Before the first token expires |
| 2 | Move the Caddy plugin from a pinned commit to a release tag | Build depends on an untagged commit | 10 min | When `caddy-dns/vercel` tags a release (or after #1, not needed) |
| 3 | Stop devices bypassing Pi-hole | Private Relay, browser "Secure DNS" and VPNs skip Pi-hole | 30 min | If ads or Vercel pages appear on some devices |
| 4 | Run Unbound behind Pi-hole | Cloudflare/Quad9 see every lookup | 1 h | When you want more DNS privacy, or to learn recursion |
| 5 | Proper IPv6 instead of switching it off | IPv6 is off to stop DNS leaks | 2 h | If the ISP enables IPv6 and you want it |
| 6 | Tailscale split DNS | Office-only names fail while Tailscale is on | 15 min | If work sites break with Tailscale on |
| 7 | Move the home network off `192.168.0.x` | Clashes with office/guest networks using the same range | 1–2 h | Only if a clash actually happens |
| 8 | Route the whole home network over Tailscale | Only the Pi is reachable remotely | 15 min | If you need the router or other devices from outside |
| 9 | Container status in Homepage via a socket proxy | Homepage has no Docker access on purpose | 30 min | If you want running/stopped badges |
| 10 | A second Pi-hole | Pi reboot or failure = no DNS for the house | 1–2 h | If DNS outages start to annoy the household |
| 11 | Ethernet for the Pi | Wi-Fi drop = no DNS for the house | 15 min | If the Pi ends up near the router, or Wi-Fi drops show up in Phase 3 monitoring |

---

## 1. Narrow the certificate credential

**Today:** Caddy holds a Vercel API token so it can write the
`_acme-challenge.lab.ankitadhar.tech` TXT record for Let's Encrypt's DNS-01
challenge. Vercel tokens cover the whole account or team, so a leaked token
could change the blog's DNS.

The token is needed because Vercel is the **DNS host** (the nameservers),
not because the blog is deployed there. Any option below works with any
deployment platform.

| Option | How | Key can touch | Notes |
| --- | --- | --- | --- |
| **C. Delegate `lab.` to its own zone** (recommended) | NS records in Vercel send `lab.ankitadhar.tech` to another DNS host, e.g. deSEC (free, has `caddy-dns/desec`) | Only `lab.` | Blog untouched. Public lookups of lab names stop returning Vercel's IPs |
| **D. Delegate only the challenge record** | CNAME `_acme-challenge.lab` → an ACME-DNS server; `caddy-dns/acmedns` | Only challenge records | ACME-DNS must be reachable from the internet on port 53, so **not on the Pi** (no port forwards). Needs a hosted instance or a small VPS |
| **B. Move all DNS to Cloudflare** | Change nameservers, recreate every record | One zone, DNS-edit only | Migrates the blog's DNS too; some Vercel features expect Vercel nameservers |
| E. Tailscale certificates | `*.ts.net` names, Caddy fetches them automatically | Nothing to leak | One name per machine, Tailscale devices only, not your domain |
| F. Own certificate authority | `tls internal` in Caddy | Nothing to leak | Must install and trust the root certificate on every device |

**Steps for C (outline):**

1. Pick a DNS host with an API and a Caddy plugin, and **check it accepts a
   subdomain (`lab.ankitadhar.tech`) as its own zone**. deSEC is the first
   candidate.
2. Create the zone there; note its nameservers.
3. In Vercel DNS, add `NS` records for `lab` pointing at those nameservers.
   Check: `dig NS lab.ankitadhar.tech @1.1.1.1 +short`.
4. Create an API token at the new host, limited to that zone if it supports it.
5. In `stacks/caddy/Dockerfile`, swap the plugin; in the Caddyfile use
   `dns <provider> …` with the new token; rebuild; test with Let's Encrypt staging first.
6. **Revoke the Vercel token.**

**Until then:** the Vercel token has a 90-day expiry. Keep a calendar
reminder to rotate it, and keep it only in `stacks/caddy/.env` on the Pi.

## 2. Unpin the Caddy plugin commit

`stacks/caddy/Dockerfile` pins `caddy-dns/vercel` to commit `90ab6e6`,
because its libdns 1.0 port (needed by Caddy ≥ 2.10) had no release tag.
When a tag appears, switch to it, so updates are readable. Not needed if
#1 replaces the Vercel plugin.

## 3. Stop devices bypassing Pi-hole

Some features send DNS around Pi-hole, which shows up as ads on one device,
or lab names opening a Vercel page:

- **iCloud Private Relay** (iPhone, Mac)
- **Browser "Secure DNS" / DNS over HTTPS** (Chrome, Firefox, Edge)
- **VPNs**, e.g. Proton VPN (sends DNS through its tunnel, on purpose)

To do: check Pi-hole's settings for its built-in handling of Private Relay
and Firefox's DNS-over-HTTPS (Settings > DNS, expert mode), and turn off
Secure DNS in browsers on your own devices. VPNs are a deliberate choice:
Proton off at home, on when you need it.

## 4. Unbound behind Pi-hole

**Today:** Pi-hole forwards everything it doesn't block or know to Cloudflare
(1.1.1.1) and Quad9 (9.9.9.9), so they see every name the house looks up
(not which device).

**Improvement:** run **Unbound** as Pi-hole's only upstream. It resolves
names itself, starting at the root servers, so no single company sees all
lookups. Pi-hole's docs have a guide; Pi-hole's upstream becomes
Unbound's address, e.g. `unbound#5335`.

**Cost:** first lookups of a name are a bit slower; one more service to run.
**Learning value:** high. You'll see how DNS resolution really works end to end.

## 5. Proper IPv6

**Today:** IPv6 is off on the LAN so it can't hand out a different DNS
server. Everything works over IPv4.

**Improvement:** turn IPv6 back on and make it advertise Pi-hole:

1. Check the BE550's IPv6 LAN settings allow a **custom DNS server**.
2. Give the Pi a **stable private IPv6 address** (a ULA, starting `fd`),
   because the ISP's IPv6 prefix can change.
3. Make sure Pi-hole answers on that address.
4. Verify with `scutil --dns`: no IPv6 DNS server other than Pi-hole's.

**Do it when:** the ISP offers IPv6 and you want it, or to learn IPv6 addressing.

## 6. Tailscale split DNS

**Today:** "Override DNS servers" sends **all** DNS to Pi-hole while
Tailscale is on: ad blocking everywhere, but names that only an office's
own DNS knows (intranet, Wi-Fi sign-in pages) fail.

**Improvement:** restrict the Pi-hole nameserver to the domain
`lab.ankitadhar.tech` in the Tailscale admin console (DNS > nameserver >
restrict to domain) and turn off the override.
**Trade-off:** no ad blocking away from home.

## 7. Move the home network off `192.168.0.x`

`192.168.0.x` is common, and if another network you join (office, guest,
café) uses it too, the phone may send lab traffic to the wrong place.

**Fix:** change the router's LAN to an unusual range, e.g. `192.168.47.0/24`.
Then update: the Pi's DHCP reservation, `PI_LAN_IP` in `stacks/pihole/.env`,
the Tailscale advertised route, router DNS fields, `~/.ssh/config`, and the
docs. **Only do this if a clash actually happens.**

## 8. Route the whole home network over Tailscale

**Today:** the Pi advertises only `192.168.0.14/32`, so remotely you can reach
the Pi's services but not the router, Apple TV or other devices.

**Improvement:** advertise `192.168.0.0/24` instead and approve it in the admin
console. Consider Tailscale access rules (ACLs) so only your own devices use
the route. Eufy and Meross don't need this: their apps go through their cloud.

## 9. Container status in Homepage

**Today:** Homepage has no Docker socket, because socket access is root-equivalent.
Health dots come from `siteMonitor` HTTP checks.

**Improvement:** run a **read-only Docker socket proxy** (e.g.
`tecnativa/docker-socket-proxy`, allowing only container listing) on the
`proxy` network, and point Homepage's `config/docker.yaml` at it.

## 10. A second Pi-hole

With Pi-hole in both DNS fields, there is no fallback: when the Pi reboots or
fails, the house has no DNS until it's back (or you clear the router fields).

**Improvement:** a second Pi-hole on another always-on device, set as Secondary
DNS, with its settings kept in sync. Only worth it if outages actually bother
the household; for now the rollback in `host/network/README.md` is the plan.

## 11. Ethernet for the Pi

The Pi is on Wi-Fi, which is fine for this plan, but it now serves DNS for the
whole house: a Wi-Fi drop means no DNS for anyone. If the Pi moves near the
router, plug it in. Phase 3 monitoring will show whether drops happen.
