### Observability

**Purpose**: End-to-end tracing, metrics, and centralized logging.

**Stack**
- Tracing: OpenTelemetry SDKs, Collector, Jaeger UI (`http://localhost:16686`).
- Metrics: Prometheus (`http://localhost:9090`).
- Dashboards: Grafana (`http://localhost:3002`).
- Logs: Loki + Promtail.

**Where**
- API: `apps/scheduler-api/src/tracing.ts` and OTEL env in `docker-compose.yml`.
- Infra: `observability/*` (collector, prometheus, grafana, loki, promtail configs).


