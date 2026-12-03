# Network: Pi, router and DNS

How the Pi and the TP-Link Archer BE550 are set up for Phase 2, and how to undo it.

## Addresses

| What | Value |
| --- | --- |
| Router | `192.168.0.1` |
| Home network | `192.168.0.0/24` |
| Pi (`ankita-pi5`) | `192.168.0.14`, DHCP **reservation** in the router |
| Lab names | `*.lab.ankitadhar.tech` → `192.168.0.14` (Pi-hole wildcard) |

## 1. Pi: use public DNS for itself, never Pi-hole

If the Pi used Pi-hole and the container were down, the Pi couldn't resolve
names, so it couldn't pull the image needed to fix it.

```bash
nmcli connection show                        # find the Wi-Fi connection name
sudo nmcli connection modify "<wifi-name>" \
  ipv4.ignore-auto-dns yes ipv4.dns "1.1.1.1 9.9.9.9"
sudo nmcli connection up "<wifi-name>"
cat /etc/resolv.conf                         # nameserver 1.1.1.1 / 9.9.9.9
```

## 2. Pi: shared Docker network for the proxy

Caddy reaches every web UI by container name over this network.

```bash
docker network create proxy
```

## 3. Router: send every device's DNS to Pi-hole

Only after Pi-hole passes its `dig` tests (`stacks/pihole/README.md`).

**Original settings (the rollback):**

| Setting | Original value |
| --- | --- |
| Advanced > Network > DHCP Server > Primary DNS | empty (router hands out itself, `192.168.0.1`) |
| Advanced > Network > DHCP Server > Secondary DNS | empty |
| Advanced > IPv6 | no IPv6 router on the LAN (iPhone shows only `fe80::`, empty Router) |

**Change:**

1. Advanced > Network > DHCP Server:
   - **Primary DNS = `192.168.0.14`**
   - **Secondary DNS = `192.168.0.14`** (the same IP again)

   Why both: clients use any DNS server they're given, not strictly the first.
   If Secondary is left empty, the BE550 quietly hands out **its own IP
   (`192.168.0.1`) as the second DNS server**, so some lookups would skip Pi-hole.
2. Leave Advanced > Network > Internet DNS alone (that's the router's own upstream).
3. Advanced > IPv6: switch off, so IPv6 can never hand out a different DNS server.

**Check (Mac, VPN off, after toggling Wi-Fi):**

```bash
ipconfig getpacket en0 | grep domain_name_server
# {192.168.0.14, 192.168.0.14}  -- no 192.168.0.1
scutil --dns | grep nameserver               # only 192.168.0.14 (repeats are fine)
```

If `192.168.0.1` still appears, the Secondary DNS field is empty or wasn't saved.

Other devices switch over as their DHCP leases renew (toggle Wi-Fi to force it).

## Rollback (Pi-hole down, house has no internet)

Router > Advanced > Network > DHCP Server > clear **both** Primary and
Secondary DNS > Save. The router goes back to handing out itself. Toggle
Wi-Fi on devices to pick it up straight away.
