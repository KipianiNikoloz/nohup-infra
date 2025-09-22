# Prometheus Service

## Overview
Prometheus scrapes metrics emitted by the automation services and stores them for alerting and visualisation. The bundled configuration sets a 15 second scrape interval and targets the Beck MCP, Handelsregister MCP, and Streamlit Admin exporters.

## Deploying on Railway
1. Deploy a new Railway service using this directory. Railway will use the Dockerfile defined in `railway.toml`.
2. Define the environment variables listed below (at minimum set `PORT`, which the manifest already provides).
3. Redeploy or restart the service after editing `prometheus.yml` to point at the correct targets for your environment.
4. Railway exposes port **9090** automatically; the public URL serves the Prometheus UI and API.

## Configuration & Environment Variables

| Name | Description | Example |
| --- | --- | --- |
| `PORT` | HTTP port Prometheus listens on. | `9090` |
| `PROMETHEUS_TARGET_<NAME>` (optional) | Use as placeholders in `prometheus.yml` if you template the config. | `https://service.up.railway.app` |
| `PROMETHEUS_BASIC_AUTH_USERNAME` / `PROMETHEUS_BASIC_AUTH_PASSWORD` (optional) | If your exporters are protected, update `prometheus.yml` accordingly. | `metrics` / `strong-pass` |

> The included `prometheus.yml` is static; edit it directly or adopt an external config management process if you need dynamic targets.

## Post-Deployment Checks
- Visit `<railway-service-url>` to open the Prometheus UI.
- Use the **Status -> Targets** page to confirm all scrape jobs are `UP`.
- Run a simple query such as `up` to verify samples are being stored.

## Troubleshooting
- **Targets show DOWN**: Check DNS/URL correctness, TLS scheme, and whether the exporter allows Railway traffic. Logs show detailed connection errors.
- **Config reload fails**: Prometheus logs configuration parse errors. Use `promtool check config prometheus.yml` locally before deploying.
- **High disk usage**: Adjust `--storage.tsdb.retention.time` in the Dockerfile/manifest or move to a persistent volume if long-term retention is required.
- **Authentication errors**: Update `prometheus.yml` with `basic_auth` or bearer token fields to match your exporters.
