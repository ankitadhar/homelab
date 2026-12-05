# monitoring

Metrics collection for the lab. Today it runs **node-exporter**; cAdvisor and
Prometheus join this stack next.

| Service | Image | Listens on | Reached by |
| --- | --- | --- | --- |
| node-exporter | `quay.io/prometheus/node-exporter:v1.10.2` | `172.17.0.1:9100` (docker0) | Containers on the Pi only |

## What node-exporter does

It reads the kernel's counters (`/proc`, `/sys`) and serves them as plain text
at `/metrics`. It stores nothing; Prometheus will scrape it every 15 s and keep
the history.

## Why it's set up this way

- **`network_mode: host`, `pid: host`, `/` mounted read-only at `/host`**:
  node-exporter reports on the *Pi*, not on its own container. Without these it
  would see the container's network interface, process list and filesystem.
  `--path.rootfs=/host` tells it where the host's filesystem is mounted.
- **`rslave`** on the mount: if the Pi mounts a new disk later (an NVMe drive),
  it shows up inside the container too.
- **Listening on `172.17.0.1`, not `0.0.0.0`**: with host networking, the
  default would publish port 9100 on the LAN and the tailnet. `172.17.0.1` is
  the host's address on Docker's default bridge (`docker0`), so containers can
  reach it (Prometheus will use `host.docker.internal`) and nothing outside
  the Pi can. Same rule as the web UIs: expose only what needs exposing.
- **Pinned version**, like everything else in this repo.

## Deploy

```bash
ssh pi5
cd /opt/homelab && git pull
cd stacks/monitoring
ip -4 addr show docker0            # confirm the IP is 172.17.0.1
cp .env.example .env               # edit if docker0 differs
docker compose up -d
docker compose ps && docker compose logs --tail=20
```

## Check

On the Pi:

```bash
# 1. It answers
curl -s 172.17.0.1:9100/metrics | head

# 2. CPU temperature (°C), the metric behind the 75 °C alert
curl -s 172.17.0.1:9100/metrics | grep -E '^node_(thermal_zone_temp|hwmon_temp_celsius)'

# 3. Root filesystem free and total bytes, behind the 80% disk alert
curl -s 172.17.0.1:9100/metrics | grep -E '^node_filesystem_(avail|size)_bytes.*mountpoint="/"'
```

From the Mac (this one should **fail**, which proves it isn't exposed):

```bash
curl --max-time 3 http://192.168.0.14:9100/metrics
```

## Rollback

`docker compose down` in this folder. Nothing depends on it yet.
