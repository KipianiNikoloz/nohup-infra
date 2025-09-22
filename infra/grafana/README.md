# Grafana Service

## Overview
This container provides the visualisation layer for the observability stack. It bakes in the organisation's Grafana configuration, pre-provisioned datasources, and starter dashboards so operators can inspect metrics from Prometheus and logs from Loki immediately after deployment.

## Deploying on Railway
1. Create a new Railway service from this directory and choose **Deploy from Repository**.
2. Railway detects `railway.toml`; no extra build configuration is required.
3. Set the environment variables listed below before the deployment finishes.
4. Expose port **3000** (`PORT` is defined in the manifest). Railway sets the public URL automatically.
5. Once the deployment completes, open the service URL to reach the Grafana UI and sign in with the admin credentials you configured.

## Required Environment Variables

| Name | Description | Example |
| --- | --- | --- |
| `GF_SECURITY_ADMIN_USER` | Admin username that Grafana seeds on boot. | `observability-admin` |
| `GF_SECURITY_ADMIN_PASSWORD` | Admin password for the seeded account. | `super-secret` |
| `PROMETHEUS_URL` | Base URL (with scheme) for the Prometheus datasource. | `https://prometheus-production.up.railway.app` |
| `LOKI_URL` | Base URL for the Loki datasource. | `https://loki-production.up.railway.app` |
| `POSTGRES_HOST` | Hostname for the observability Postgres instance used for structured log search. | `postgres.internal` |
| `POSTGRES_DB` | Database name that stores `observability.log_events`. | `observability` |
| `POSTGRES_USER` | Database user with read access. | `grafana_reader` |
| `POSTGRES_PASSWORD` | Password for the Postgres user. | `change-me` |
| `GF_DATABASE_TYPE` (optional) | Set to `postgres` to persist dashboards outside the container. | `postgres` |
| `GF_DATABASE_HOST` (optional) | Hostname for the Grafana persistence database if enabled. | `grafana-db.internal` |
| `GF_DATABASE_NAME` (optional) | Database name for Grafana persistence. | `grafana` |
| `GF_DATABASE_USER` / `GF_DATABASE_PASSWORD` (optional) | Credentials for the persistence database. | `grafana_user` / `strong-password` |

## Post-Deployment Checks
- Browse `<railway-service-url>/login` and sign in with the admin credentials.
- Navigate to **Datasources** and run the **Save & test** action for Prometheus, Loki, and Postgres.
- Load the pre-provisioned dashboard "Observability Overview" to confirm panels render.

## Troubleshooting
- **Datasource test fails**: Verify the URLs and credentials; Grafana logs under *Service Logs* show detailed errors.
- **Dashboard panels return 502/timeout**: Ensure the downstream Prometheus or Loki services are reachable from Railway and that firewall rules allow traffic.
- **Cannot persist dashboards**: Set the `GF_DATABASE_*` variables and provision the external database before redeploying; Grafana falls back to SQLite otherwise.
- **Unexpected anonymous access**: Grafana inherits settings from `grafana.ini`; confirm environment overrides do not relax `[security]` options.
