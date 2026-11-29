# AGENTS.md — `auction-platform`

> Primary guide for engineers and AI coding assistants working in this repository.
> Full project history and roadmap: [`docs/project-context.md`](docs/project-context.md).

---

## 1. Project Overview

**`auction-platform`** is a Staff-level **Real-time Live Auction & Social Commerce** monorepo managed with **pnpm workspaces** and **Turborepo**.

### Monorepo Layout

| Path | Type | Tech Stack | Role |
| :--- | :--- | :--- | :--- |
| `apps/storefront` | Frontend | Next.js (App Router), Tailwind, TanStack Query | Public catalog, SSR/ISR, SEO |
| `apps/live-auction` | Frontend | Vite, React, WebSockets, Web Workers | Real-time bidding room, Optimistic UI |
| `apps/backoffice` | Frontend | Next.js, TanStack Table, ECharts | Admin panel, Virtualized grids, Analytics |
| `apps/core-api` | Backend | NestJS, TypeScript, Postgres, Prisma/Drizzle | Auth, catalog, orders, Clean Architecture |
| `apps/bid-engine` | Backend | Go (1.26+), WebSocket, Redis, Redpanda | High-concurrency live bidding engine |
| `apps/analytics-worker` | Data | Node.js/Python, ClickHouse | Stream consumer, micro-batch OLAP |
| `packages/ui-kit` | Package | React, Tailwind CSS, Storybook 8 | Shared Design System (`@auction/ui-kit`) |
| `packages/contracts` | Package | TypeScript, Zod, OpenAPI | Shared DTOs & Events (`@auction/contracts`) |
| `infra/` | Infra | Docker Compose | Local Postgres, Redis, Redpanda, MinIO |
| `ai-context/` | Docs | Markdown | Architecture, conventions, events, ADRs |

---

## 2. Common Commands

Run all commands from the repository root:

```bash
pnpm dev          # Start development servers via Turborepo
pnpm build        # Build all apps and packages
pnpm lint         # Lint all workspaces
pnpm typecheck    # Run TypeScript typechecking across workspaces
pnpm test         # Run unit/integration tests
pnpm clean        # Clean build artifacts

# Infrastructure (added in Step 1.3)
pnpm infra:up     # Start Docker infrastructure (Postgres, Redis, Redpanda, MinIO)
pnpm infra:down   # Stop Docker infrastructure
```

---

## 3. Non-Negotiable Rules (Red Lines)

1. **Respect Clean / Hexagonal Architecture in `apps/core-api`:**
   - Domain entities and business rules must have **zero** dependencies on NestJS, ORMs, or transport layers.
2. **Single Source of Truth for Contracts:**
   - All shared DTOs, validation schemas, and event payloads **must** live in `packages/contracts` (`@auction/contracts`) using Zod. Never duplicate payload types across services.
3. **Mandatory Design System Usage:**
   - All three frontends (`storefront`, `live-auction`, `backoffice`) **must** import shared primitives (`Button`, `AuctionCard`, `CountdownTimer`, `BidBadge`, etc.) from `packages/ui-kit` (`@auction/ui-kit`). Do not re-create base UI components inside apps.
4. **Never Write Live Bids Directly to Postgres:**
   - Real-time bids go through `apps/bid-engine` (Go + Redis concurrency lock) and are emitted as events (`BidPlaced`) to Redpanda.
5. **No Dual-Write Bugs:**
   - Whenever `core-api` updates Postgres and needs to emit an event, use the **Transactional Outbox** pattern.
6. **Keep Secrets Out of Git:**
   - Never commit `.env` files, credentials, or API keys. Only commit `.env.example`.

---

## 4. Deep-Dive Context

Before making architectural or cross-service changes, read:
- [`ai-context/00-SYSTEM-OVERVIEW.md`](ai-context/00-SYSTEM-OVERVIEW.md) — Services, ports, and data flow
- [`ai-context/01-CONVENTIONS.md`](ai-context/01-CONVENTIONS.md) — Coding standards and layer rules
- [`ai-context/03-EVENT-DICTIONARY.md`](ai-context/03-EVENT-DICTIONARY.md) — Redpanda topics and event schemas
- [`ai-context/adrs/`](ai-context/adrs/) — Architecture Decision Records
