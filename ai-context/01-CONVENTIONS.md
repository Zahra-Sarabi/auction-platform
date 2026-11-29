# Engineering Conventions

## 1. Backend: `apps/core-api` (Clean / Hexagonal Architecture)

Each business module (e.g., `auth`, `catalog`, `auctions`, `orders`) is organized into strict layers:

```text
src/modules/<module>/
├── domain/          # Entities, Value Objects, Domain Events, Repository Interfaces (Ports)
├── application/     # Use Cases / Commands / Queries (CQRS), DTO mapping
├── infrastructure/  # Prisma/Drizzle Repositories, Outbox Publisher, External Adapters
└── presentation/    # NestJS Controllers, Guards, Swagger decorators
```

**Dependency Rule:** `presentation` -> `application` -> `domain` <- `infrastructure`.
- `domain/` must never import NestJS, Prisma, Drizzle, or HTTP packages.
- Write operations that must emit domain events must persist to the **Outbox table** within the same database transaction.
- Payment and wallet operations must enforce **Idempotency Keys** and **Saga** compensating actions on failure.

---

## 2. Backend: `apps/bid-engine` (Go)

- Keep hot-path bidding in memory + Redis lock/pub-sub; never block WebSocket loops with synchronous SQL writes.
- Emit validated `BidPlaced` / `BidRejected` events asynchronously to Redpanda.
- Propagate `traceId` on every WebSocket message and Kafka event for end-to-end observability.

---

## 3. Frontends (`storefront`, `live-auction`, `backoffice`)

- **Shared UI:** Import reusable UI components from `@auction/ui-kit`.
- **Shared Types & Validation:** Import schemas and inferred TypeScript types from `@auction/contracts`.
- **`storefront`:** Prioritize SSR/ISR, streaming Suspense, and Lighthouse 100 SEO.
- **`live-auction`:** Offload WebSocket parsing and high-frequency message buffering to a **Web Worker**; use **Optimistic UI** with deterministic rollback on server rejection.
- **`backoffice`:** Use virtualized data grids (`@tanstack/react-table` + virtualization) for large datasets and RBAC guards.

---

## 4. Contracts (`packages/contracts`)

- Define schemas with **Zod** first; export both Zod schemas and `z.infer<typeof Schema>` types.
- Maintain backward-compatible event versioning (`version: 1`) for Redpanda events.

---

## 5. Git & Naming Conventions

- **Branching:** `main` (stable), `feat/<scope>`, `fix/<scope>`, `chore/<scope>`
- **Commits:** Follow **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- **Code language:** All code, identifiers, comments, and technical docs in English.
