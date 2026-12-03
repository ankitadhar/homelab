# Caddy

Reverse proxy and HTTPS for the lab. One wildcard certificate,
`*.lab.ankitadhar.tech`, from Let's Encrypt via the **DNS-01** challenge: Caddy
proves it controls the domain by writing a TXT record at
`_acme-challenge.lab.ankitadhar.tech` through Vercel's API. No ports are opened
on the router and the blog's records are never touched.

| | |
| --- | --- |
| Ports | 80, 443 (TCP) and 443 (UDP, HTTP/3) on all Pi interfaces, LAN and Tailscale |
| Config | `conf/Caddyfile` |
| State | `data/` (certificates + ACME key, secret), `config/`; both git-ignored |

## Routes

| Name | Container |
| --- | --- |
| `home.lab.ankitadhar.tech` | `homepage:3000` |
| `pihole.lab.ankitadhar.tech` | `pihole:80` (`/` redirects to `/admin/`) |
| `dockge.lab.ankitadhar.tech` | `dockge:5001` |
| anything else | connection dropped |

Containers are reached by name over the shared `proxy` Docker network, so they
don't publish their own ports.

## 1. Create the Vercel token

Vercel dashboard > Account Settings > Tokens > Create:
- Name: `homelab-caddy`
- Scope: the account or team that owns `ankitadhar.tech`
- Expiration: 90 days. Put a reminder in your calendar to rotate it.

The token can edit everything in that scope, including your blog's DNS. Keep it
only in `.env` on the Pi.

## 2. Build

```bash
cd /opt/homelab/stacks/caddy
cp .env.example .env && nano .env
docker compose build                      # compiles Caddy + plugin: a few minutes on a Pi 5
docker compose run --rm caddy caddy list-modules | grep vercel
# expect: dns.providers.vercel
```

## 3. First start with STAGING

Uncomment `acme_ca … staging` in `conf/Caddyfile`, then:

```bash
docker compose up -d
docker compose logs -f caddy
```

Look for `certificate obtained successfully` for `*.lab.ankitadhar.tech`.
While it's waiting, from the Mac you can see the challenge record appear:

```bash
dig TXT _acme-challenge.lab.ankitadhar.tech @1.1.1.1 +short
```

Then comment `acme_ca` out again and get the real certificate:

```bash
docker compose down
sudo rm -rf data/caddy/certificates
docker compose up -d && docker compose logs -f caddy
```

## 4. Test from the Mac

Before the router points at Pi-hole, force the name to the Pi with `--resolve`:

```bash
curl -sSI --resolve home.lab.ankitadhar.tech:443:192.168.0.14 https://home.lab.ankitadhar.tech
```

A `HTTP/2 200` and no certificate error means DNS-01, the certificate and routing all work.

## Certificate renewal

Caddy renews the certificate automatically, about 30 days before it expires.
There's no ACME account email (Let's Encrypt stopped expiry emails in 2025),
so add a certificate-expiry alert in Phase 3 monitoring: alert when fewer
than ~20 days are left, which means renewals have been failing.

```bash
# Check expiry by hand, from the Mac:
echo | openssl s_client -connect 192.168.0.14:443 \
  -servername home.lab.ankitadhar.tech 2>/dev/null | openssl x509 -noout -enddate
```

## Changing routes

Edit `conf/Caddyfile`, then reload without downtime:

```bash
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

If the reload fails, Caddy keeps running the previous config, so a typo can't
take the lab down.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `docker compose build` fails in `xcaddy` | Plugin incompatible with this Caddy version. Check github.com/caddy-dns/vercel for a newer commit or tag; keep `CADDY_VERSION` in step |
| `403`/`forbidden` from `api.vercel.com` | Token expired, or created in a different scope (personal vs team) than the domain |
| `timed out waiting for record to fully propagate` | Vercel slow to publish. Retry; Caddy retries automatically |
| `too many certificates` / rate limited | Too many real issuances while testing. Use staging until it works |
| Browser: certificate not trusted | Still on the staging certificate (see step 3) |
| Browser: connection closed | The name isn't in the Caddyfile (`handle { abort }`) |

## Later: keep the Vercel token off the Pi

Delegate only `_acme-challenge.lab.ankitadhar.tech` (CNAME) to an ACME-DNS
server and switch to the `caddy-dns/acmedns` plugin. A leaked credential then
can't touch the blog. See Let's Encrypt's "Challenge Types" page on delegation.
