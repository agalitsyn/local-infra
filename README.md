# local-infra

Shared local development infrastructure. A single Docker Compose stack that provides databases, caching, messaging, object storage, and observability. Point your project configs at these services instead of running your own.

## Usage

```bash
docker compose up -d          # start all services
docker compose down           # stop all services
docker compose down -v        # stop and delete all data volumes
docker compose logs -f <svc>  # tail logs for a service
```

## Data Services

### PostgreSQL

Relational database.

- **Port**: 5432
- **Credentials**: `postgres` / `postgres`
- **Database**: `postgres`

Place `.sql` files in `postgres/init/` to run them on first startup (e.g. `01-create-mydb.sql`). Scripts execute alphabetically and only when the data volume is empty.

### Redis

In-memory key-value store.

- **Port**: 6379
- **Password**: `redis`

### MinIO

S3-compatible object storage.

- **API port**: 9000
- **Console**: http://localhost:9001
- **Credentials**: `accesskey` / `secretkey`

### RabbitMQ

Message broker with management UI and Prometheus metrics plugin.

- **AMQP port**: 5672
- **Management UI**: http://localhost:15672
- **Credentials**: `user` / `password`

## Telemetry

An observability pipeline: applications send metrics via OTLP to the collector, which batches and forwards them to Prometheus. Grafana visualizes the data.

```
App  ──OTLP──▸  OTel Collector  ──remote write──▸  Prometheus  ◂──  Grafana
                   (4317/4318)                       (9090)          (3000)
```

### OpenTelemetry Collector

Receives application telemetry and exports to Prometheus.

- **OTLP gRPC**: localhost:4317
- **OTLP HTTP**: localhost:4318
- **Self-metrics**: localhost:8888
- **Config**: `otel-collector/otel-collector-config.yaml`

### Prometheus

Time-series metrics storage. Scrapes OTel Collector self-metrics and receives remote writes.

- **UI**: http://localhost:9090
- **Config**: `prometheus/prometheus.yml`

### Grafana

Dashboards and visualization. Pre-provisioned with Prometheus as the default datasource. Anonymous admin access — no login required.

- **UI**: http://localhost:3000
- **Provisioning**: `grafana/provisioning/` (datasources, dashboards, alerting, plugins)
