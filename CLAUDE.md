# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a local development environment for exploring **Kong AI Gateway** features. It uses Docker Compose to spin up a full stack including:

- **Kong Gateway** (data plane, DB-less mode) connected to Kong Konnect control plane
- **Observability stack**: OpenTelemetry Collector → Langfuse (LLM tracing), Prometheus, Loki, Tempo, Grafana
- **Langfuse** (LLM observability): web + worker + ClickHouse + MinIO + Redis + PostgreSQL
- **Supporting services**: Memcached (Tempo cache), Kong-Redis (for AI rate limiting plugin)

## Environment Setup

Copy `.env.example` to `.env` and set your Konnect control plane ID:

```
CONTROL_PLANE_ID=<your-cp-id>
```

Place mTLS certificates from Konnect in `config/kong/certs/` (`cluster.crt` and `cluster.key`).

## Common Commands

```bash
# Start all services
docker compose up -d

# Start a subset of services (e.g., Kong + observability only)
docker compose up -d kong otel-collector prometheus loki tempo grafana

# View logs
docker compose logs -f kong
docker compose logs -f otel-collector

# Stop everything
docker compose down

# Stop and remove volumes
docker compose down -v
```

## Applying Kong Configurations (deck CLI)

Kong config files are **not** mounted into the container — they are applied to the Konnect control plane via `deck`. Set env vars to avoid repeating flags:

```bash
export KONNECT_CONTROL_PLANE_NAME=<cp-name>
export KONNECT_TOKEN=<your-konnect-token>
```

Apply a scenario:

```bash
deck gateway sync config/kong/<scenario>.yaml
```

Reset the control plane:

```bash
deck gateway reset --konnect-control-plane-name <cp-name> --konnect-token <token>
```

## Architecture

### Kong Gateway (DB-less, Data Plane)

Kong runs as a **Konnect-managed data plane** (`KONG_ROLE: data_plane`, `KONG_DATABASE: off`). Configuration is pushed from the Konnect control plane — not loaded from local files. The YAML files in `config/kong/` are declarative config snippets meant to be applied via `deck`.

- Proxy listens on port **8000**
- Status API on port **8100**
- Router flavor: `expressions`
- Tracing: all instrumentations enabled, sampling rate 1.0, exports via OTLP to otel-collector on port 4317/4318

### Observability Pipeline

```
Kong → OTel Collector (4317/4318)
          ├── traces → Langfuse (http://langfuse-web:3000/api/public/otel)
          ├── traces → Tempo (OTLP gRPC)
          └── logs   → Loki (OTLP HTTP)

Prometheus scrapes OTel Collector (8889)
Grafana (port 3001) visualizes Prometheus + Tempo + Loki
```

OTel Collector uses **tail sampling** to drop `/mcp` route traces (configurable in `config/observability/otel-collector/otel-collector-config.yaml`).

### Langfuse (LLM Observability)

Pre-initialized with:
- Org: `Kong` / Project: `AI Gateway`
- Public key: `pk-123456789`, Secret key: `sk-123456789`
- UI login: `visitor@example.com` / `password`
- Access at **http://localhost:3000**

The OTel Collector forwards traces to Langfuse using these credentials (Base64-encoded in the `Authorization` header).

### Kong Config Files (`config/kong/`)

Each numbered YAML represents a distinct AI Gateway feature scenario. Detailed verification steps are in the matching file under `docs/`.

| File | Scenario |
|------|----------|
| `01-semantic-routing.yaml` | Semantic routing |
| `02-least-connection.yaml` | Least-connection load balancing |
| `03-lowest-latency.yaml` | Lowest-latency load balancing |
| `04-round-robin.yaml` | Round-robin load balancing |
| `05-consistent-hashing.yaml` | Session-affinity (consistent hashing) routing |
| `06-lowest-usage.yaml` | Lowest-usage load balancing |
| `07-priority-routing.yaml` | Priority-based routing |
| `08-mcp-conversion-listener.yaml` | MCP conversion listener |
| `09-mcp-passthrough-listener.yaml` | MCP passthrough listener |
| `10-mcp-listener.yaml` | MCP listener |
| `11-mcp-with-acl.yaml` | MCP with ACL |
| `12-ai-rate-limiting-advanced.yaml` | Token-based AI rate limiting (uses `kong-redis` on port 6380) |

## Service Ports Reference

| Service | Port |
|---------|------|
| Kong Proxy | 8000 |
| Kong Status | 8100 |
| Langfuse UI | 3000 |
| Grafana | 3001 |
| OTel Collector gRPC | 4317 |
| OTel Collector HTTP | 4318 |
| Tempo | 3200 |
| Loki | 3100 |
| Prometheus | 9090 |
| MinIO (S3 API) | 9090 |
| MinIO Console | 9091 |
| Kong Redis | 6380 |
| Langfuse Redis | 6379 |
| PostgreSQL | 5432 |
| ClickHouse HTTP | 8123 |
| Memcached | 11211 |
