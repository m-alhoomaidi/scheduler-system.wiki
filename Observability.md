In This project we ships observability stack for logs, metrics, and traces:
- Traces: OpenTelemetry Collector → Jaeger
- Metrics: OpenTelemetry Collector Prometheus exporter + Prometheus scraping; Spring Boot Actuator Prometheus scrape
- Logs: Promtail → Loki; exploration in Grafana

## Quick links (docker compose)
- Grafana: http://localhost:3002 (admin/admin by default)
- Jaeger UI: http://localhost:16686
- Prometheus: http://localhost:9090
- Loki HTTP API: http://localhost:3100
- OTel Collector OTLP: http://localhost:4318 (HTTP), grpc://localhost:4317


## What we get
- Distributed traces across `scheduler-api` and downstream calls, viewable in Jaeger and Grafana
- Service, runtime, and custom business metrics in Prometheus/Grafana
- Structured container logs in Loki with Docker metadata; search and correlate in Grafana

## Repo pointers
- `docker-compose.yml`: services and ports
- `observability/otel-collector/config.yaml`: receivers, pipelines, exporters
- `observability/prometheus/prometheus.yml`: scrape jobs
- `observability/loki/loki-config.yml`, `observability/promtail/promtail-config.yml`
- `observability/grafana/provisioning/datasources/datasources.yml`


## Start stack
```bash
docker compose up -d --build
```

## Verify
- Grafana: http://localhost:3002 (user `admin`, pass `admin`)
- Jaeger: http://localhost:16686
- Prometheus targets: http://localhost:9090/targets
  - Should show up: `otel-collector:8889`, `prometheus:9090`, `scheduler-engine:8081`