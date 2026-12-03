# Caddy + the Vercel DNS plugin, so Caddy can solve Let's Encrypt's DNS-01
# challenge by writing a TXT record in the ankitadhar.tech zone on Vercel.

ARG CADDY_VERSION=2.11.7

FROM caddy:${CADDY_VERSION}-builder AS builder
# caddy-dns/vercel was ported to libdns 1.0 (needed by Caddy >= 2.10) on
# 2026-07-10, but that change has no release tag yet: the latest tag (v0.0.2)
# is the old, incompatible code. So pin the exact commit on main.
RUN xcaddy build \
    --with github.com/caddy-dns/vercel@90ab6e6ed7835757bc5caf78168456c461d54b74

FROM caddy:${CADDY_VERSION}
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
