# ADR-002: Go Bid Engine with Redis Lock and Redpanda

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

During popular live auctions, thousands of concurrent users may submit bids within the same second. Writing every incoming bid directly to PostgreSQL under row-level locks causes lock contention, high tail latency, and dropped connections.

## Decision

1. Isolate real-time bidding into a dedicated **Go** service (`apps/bid-engine`) handling WebSocket connections.
2. Use **Redis** for fast atomic concurrency control / pub-sub fan-out across engine instances.
3. Publish accepted/rejected bid events (`BidPlaced`, `BidRejected`) asynchronously to **Redpanda** for downstream persistence (`core-api`) and OLAP analytics (`analytics-worker` -> ClickHouse).

## Consequences

- **Positive:** Sub-millisecond bid validation, predictable memory/goroutine concurrency under load, and decoupling of OLTP writes from live socket traffic.
- **Negative:** Introduces eventual consistency between the live bid stream and PostgreSQL order/history tables, requiring idempotent consumers.
