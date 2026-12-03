# Tailscale

Remote access with no open ports. Tailscale runs on the Pi itself (not in
Docker) so it survives Docker restarts and can route to the Pi's LAN IP.

## How a request from the iPhone on 5G works

1. The iPhone's DNS query goes through the tunnel to Pi-hole (tailnet DNS setting).
2. Pi-hole answers `home.lab.ankitadhar.tech` → `192.168.0.14`.
3. The Pi advertises a route to `192.168.0.14/32`, so the HTTPS request also
   goes through the tunnel and reaches Caddy.

## 1. Install on the Pi

```bash
curl -fsSL https://tailscale.com/install.sh | sh

# IP forwarding for the subnet route (file is in this folder)
sudo cp /opt/homelab/host/tailscale/99-tailscale.conf /etc/sysctl.d/
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

# --accept-dns=false: the Pi IS the DNS server. Taking the tailnet's DNS
#   setting would make it ask itself.
# --advertise-routes: only the Pi's own IP, not the whole home network.
sudo tailscale up --accept-dns=false --advertise-routes=192.168.0.14/32
# open the printed URL and sign in

tailscale ip -4                              # note the Pi's 100.x address
```

## 2. Admin console (login.tailscale.com/admin)

1. **Machines > ankita-pi5 > … > Edit route settings:** tick `192.168.0.14/32`, Save.
2. **Machines > ankita-pi5 > … > Disable key expiry.** Otherwise the Pi drops
   off the tailnet every few months until someone signs in again.
3. **DNS:**
   - Nameservers > Add nameserver > Custom > the Pi's `100.x` address.
   - Turn on **Override DNS servers** (may be labelled "Override local DNS"), so
     devices use Pi-hole for everything, which gives ad blocking away from home too.
   - Keep **MagicDNS** on.

## 3. Install on the other devices

iPhones and the Mac: install the Tailscale app, sign in to the same account.
In the app's settings, check that subnets/routes are used ("Use Tailscale
subnets" on macOS).

Remember: iOS runs only one VPN at a time, so Tailscale and Proton VPN can't
be on together. On the Mac they may conflict.

## 4. Done-when test

iPhone, Wi-Fi **off**, Tailscale on: open `https://home.lab.ankitadhar.tech`.
It should load with a padlock and no warning.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Lab name opens a Vercel page | Phone isn't using Pi-hole: Tailscale off, or DNS override not saved |
| Name resolves but page times out | Route `192.168.0.14/32` not approved, or IP forwarding off (`sysctl net.ipv4.ip_forward`) |
| Works on 5G, fails on some Wi-Fi | That network also uses `192.168.0.x` |
| Work sites won't load with Tailscale on | Office-only names can't be resolved by Pi-hole: switch Tailscale off, or use split DNS |
| Everything fails when home is offline | Expected with DNS override: turn Tailscale off until home is back |
