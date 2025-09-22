# Observability Infrastructure

This repository packages the shared observability stack for Beck MCP, Handelsregister MCP, and the Streamlit Admin interface. It centralises the Docker images, configuration, and Railway deployment manifests for:

- **grafana/** – dashboards and visualisations, provisioned with datasources for metrics, logs, and structured events.
- **loki/** – log aggregation pipeline accepting pushes from the services.
- **prometheus/** – metrics scraper for all exporters, feeding Grafana panels and alerting rules.

Each component is deployable independently on Railway, allowing teams to roll out upgrades or hotfixes without touching the application repositories.

## Quickstart

1. Clone the repository into your Railway-connected workspace.
2. For each subdirectory (`grafana/`, `loki/`, `prometheus/`):
   - Create a Railway service pointing at the directory.
   - Confirm `railway.toml` is detected so the Dockerfile build and start command are applied automatically.
   - Populate the required environment variables (see sections below and each submodule README).
   - Deploy and wait for the service to become healthy.
3. Update application services to use the new endpoints:
   - Prometheus scrape URLs for `/metrics` on each service.
   - Loki push URL for structured logs.
   - Grafana datasource URLs (`PROMETHEUS_URL`, `LOKI_URL`, `POSTGRES_*`).
4. Visit the Grafana public URL and verify the starter dashboard renders metrics and logs.

## Shared Environment Variables

| Variable | Applies To | Description |
| --- | --- | --- |
| `PROMETHEUS_URL` | Grafana | Base URL (including scheme) Grafana uses to query Prometheus. |
| `LOKI_URL` | Grafana | Base URL for the Loki datasource. |
| `GF_SECURITY_ADMIN_USER` / `GF_SECURITY_ADMIN_PASSWORD` | Grafana | Default admin credentials created on first boot. |
| `POSTGRES_HOST` / `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | Grafana | Connection details for the observability Postgres instance used for structured logs. |
| `GF_DATABASE_*` (optional) | Grafana | Provide if you want Grafana dashboards persisted in an external Postgres database. |
| `PORT` | All services | The HTTP port each container listens on (`3000`, `3100`, `9090`). Railway injects it automatically from each submodule manifest. |

## Architecture

```mermaid
graph LR
    subgraph Services
        A[Beck MCP]
        B[Handelsregister MCP]
        C[Streamlit Admin]
    end
    A -->|/metrics| P(Prometheus)
    B -->|/metrics| P
    C -->|/metrics| P
    A -->|Structured logs| L(Loki)
    B -->|Structured logs| L
    C -->|Structured logs| L
    P -->|Metrics| G(Grafana)
    L -->|Logs| G
    subgraph Storage
        PG[(Postgres: observability.log_events)]
    end
    G -->|SQL datasource| PG
```

## Directory Reference

- `grafana/` – Docker image, provisioning files, Railway manifest, and README for the UI layer.
- `loki/` – Single-binary Loki configuration tuned for ephemeral storage on Railway.
- `prometheus/` – Prometheus image and scrape configuration for all exporters.

## Additional Notes

- Validate configs locally with the upstream container images (`docker run --rm grafana/grafana:latest`, etc.) before pushing to Railway.
- If you require persistent storage, attach Railway volumes or external databases and update the manifests accordingly.
- Remember to rotate credentials regularly—no secrets should be committed to this repository.
