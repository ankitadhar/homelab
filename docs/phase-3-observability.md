# Phase 3: Observability

**Goal:** you know something in the lab is broken before you notice it yourself.

**Done when:** you stop a container on purpose and your phone buzzes within
about 2 minutes.

## Three kinds of signal

| Signal | Question | Tools |
| --- | --- | --- |
| Metrics | How much, how hot, how full? | node-exporter, cAdvisor, Prometheus |
| Logs | What happened? | Alloy, Loki |
| Uptime checks | Can a user reach it? | Uptime Kuma |

Grafana shows metrics and logs and alerts on them; Grafana and Uptime Kuma both
alert through ntfy to the iPhone.

## Order of work

Do each step and pass its check before starting the next.

| # | Step | Where | Check |
| --- | --- | --- | --- |
| 1 | node-exporter | `stacks/monitoring/` | Temperature and disk metrics on `172.17.0.1:9100`; not reachable from the Mac |
| 2 | cAdvisor | `stacks/monitoring/` | |
| 3 | Prometheus, 7-day retention | `stacks/monitoring/` | |
| 4 | Grafana + Node Exporter Full | | |
| 5 | Loki + Alloy | | |
| 6 | Uptime Kuma | | |
| 7 | ntfy + iPhone app | | |
| 8 | Three alert rules | | The done-when test |

## Starter alert rules

| Rule | Kind | Fires when |
| --- | --- | --- |
| CPU temperature | Cause, early warning | Over 75 °C for 5 min |
| Disk | Cause, predictive | Over 80% used |
| Service down | Symptom | Down for 2 min |

## Pinned versions

| Component | Version |
| --- | --- |
| node-exporter | `quay.io/prometheus/node-exporter:v1.10.2` |
