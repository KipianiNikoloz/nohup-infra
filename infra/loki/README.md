# Loki Service

## Overview
Loki collects and indexes structured logs from the Beck MCP, Handelsregister MCP, and Streamlit Admin services. The configuration in `loki-config.yml` runs Loki in single-binary mode with ephemeral storage under `/tmp`, making it compatible with Railway's stateless filesystem while still enabling 24-hour log retention.

## Deploying on Railway
1. Create a new Railway service from the `loki/` directory and deploy using the repository's Dockerfile.
2. Railway reads `railway.toml` and uses the Dockerfile build. No extra settings are required.
3. Ensure port **3100** is exposed (Railway does this automatically when the `PORT` variable is defined).
4. After deployment, configure log shippers (e.g., the services' observability modules) to push logs to the Railway Loki URL.

## Environment Variables
The default configuration is file-based and does not require additional variables. You may optionally set:

| Name | Description | Example |
| --- | --- | --- |
| `PORT` | HTTP port for the Loki API (set automatically by `railway.toml`). | `3100` |
| `LOKI_RETENTION_DAYS` (optional) | Override retention period via environment templating and update `loki-config.yml` alongside. | `3` |

> To adjust retention or storage locations, edit `loki-config.yml` and redeploy.

## Post-Deployment Checks
- Open `<railway-service-url>/ready` and confirm the response is `ready`.
- Hit `<railway-service-url>/metrics` to confirm Loki is exporting Prometheus metrics.
- Push a sample log entry using `curl -XPOST <url>/loki/api/v1/push …` and verify it appears in Grafana's **Explore** view.

## Troubleshooting
- **`permission denied` on WAL paths**: Railway containers run as root by default, but if you override the user, ensure it can write to `/tmp`.
- **Query returns no logs**: Confirm your services ship to the correct URL with the default tenant (`default`). Check service logs for HTTP status codes.
- **High latency or OOM**: Reduce retention or increase instance size; ephemeral storage is not suited for long-term retention.
- **Config syntax errors**: Loki prints parsing errors on boot. Use `docker run --rm grafana/loki:latest -config.file=/etc/loki/local-config.yml -print-config-stderr` locally to validate before deploying.
