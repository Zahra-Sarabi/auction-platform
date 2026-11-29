# System Overview

## 1. High-Level Architecture

```text
[ Frontends: storefront (3000) | live-auction (3001) | backoffice (3002) ]
                                  │
                                  ▼
                 [ API / WebSocket Entrypoints ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
[ Core API (NestJS:4000) ] [ Bid Engine (Go:4001) ]  [ Serverless Workers ]
(Clean Architecture + PG)  (WebSockets + Redis Lock) (PDF Invoice / Images)
        │                         │                         │
        └────────────┬────────────┴─────────────────────────┘
                     ▼
        [ Redpanda (Kafka-compatible:9092) ] ◄── Transactional Outbox & CDC
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
[ Analytics Worker ]      [ Observability ]
(ClickHouse OLAP)      (OpenTelemetry + Jaeger/Grafana)
```

---

## 2. Service & Port Map

### Applications (`apps/`) & Packages (`packages/`)

| Service / Package | Port | Protocol | Purpose |
| :--- | :--- | :--- | :--- |
| `apps/storefront` | `3000` | HTTP | Public e-commerce storefront (Next.js SSR/ISR) |
| `apps/live-auction` | `3001` | HTTP | Real-time auction room (Vite + React + Web Worker) |
| `apps/backoffice` | `3002` | HTTP | Admin & analytics dashboard (Next.js) |
| `apps/core-api` | `4000` | HTTP/REST | Core business API + Swagger UI at `/api/docs` |
| `apps/bid-engine` | `4001` | HTTP/WS | High-concurrency WebSocket bidding engine (Go) |
| `packages/ui-kit` | `6006` | HTTP | Storybook 8 component workbench |

### Infrastructure (`infra/docker-compose.yml`)

| Service | Port(s) | Phase | Purpose |
| :--- | :--- | :--- | :--- |
| PostgreSQL 16 | `5432` | Phase 1 | Primary OLTP relational database |
| Redis 7 | `6379` | Phase 1 | Distributed locks, pub/sub, caching |
| Redpanda (Kafka) | `9092` / `19092` | Phase 1 | Event streaming broker |
| Redpanda Console | `8080` | Phase 1 | Web UI for inspecting topics & messages |
| MinIO (S3) | `9000` (API), `9001` (UI) | Phase 1 | Object storage for images & PDF invoices |
| ClickHouse | `8123` / `9004` | Phase 5 | Real-time OLAP analytics database |
| Jaeger / Grafana | `16686` / `3003` | Phase 7 | Distributed tracing & observability |

---

## 3. Development Execution Model (Hybrid Dev)

- **Infrastructure runs in Docker** (`pnpm infra:up`) to keep macOS clean and ensure reproducible versions.
- **Application code runs natively on the host** with hot-reload (`pnpm dev` / `go run`) for fast iteration and debugging.
