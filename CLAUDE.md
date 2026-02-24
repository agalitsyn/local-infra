# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Shared local development infrastructure — a single Docker Compose stack providing databases, caching, messaging, object storage, and an observability pipeline. Projects point their local configs at these services instead of running their own.

## Commands

```bash
docker compose up -d          # start all services
docker compose down           # stop all services
docker compose down -v        # stop and delete all data volumes
docker compose logs -f <svc>  # tail logs for a service
docker compose restart <svc>  # restart one service
docker compose config         # validate compose file
```

## Services & Ports

| Service | Ports | Credentials |
|---------|-------|-------------|
| postgres | 5432 | postgres / postgres |
| redis | 6379 | password: redis |
| minio | 9000 (API), 9001 (console) | accesskey / secretkey |
| rabbitmq | 5672 (AMQP), 15672 (management UI) | user / password |
| otel_collector | 4317 (gRPC), 4318 (HTTP), 8888 (metrics) | — |
| prometheus | 9090 | — |
| grafana | 3000 | anonymous admin (no login) |

## Architecture

**Data services**: postgres, redis, minio, rabbitmq — independent, no cross-dependencies.

**Observability pipeline**: apps send telemetry via OTLP → `otel_collector` batches and forwards metrics via remote write → `prometheus` stores them → `grafana` visualizes (pre-provisioned with Prometheus datasource).

Prometheus also scrapes the OTEL collector's self-metrics on port 8888.

## Key Directories

- `postgres/init/` — SQL files here run on first postgres startup (via `docker-entrypoint-initdb.d`). Name them `01-foo.sql`, `02-bar.sql` for ordering. Only runs when the data volume is empty.
- `grafana/provisioning/` — Grafana auto-provisioning (datasources, dashboards, alerting, plugins).
- `otel-collector/` — OTEL collector pipeline config.
- `prometheus/` — Prometheus scrape config.
- `rmq/` — RabbitMQ env vars and enabled plugins.

## Conventions

- All services use `restart: unless-stopped`.
- Data persists in named Docker volumes (`postgres_data`, `redis_data`, etc.).
- Ports bind to all interfaces (0.0.0.0) for easy access from other local projects.
- EditorConfig: 2-space indent for YAML/JSON/JS/TS/HTML/CSS; 4-space default; tabs for Makefiles and Go.
