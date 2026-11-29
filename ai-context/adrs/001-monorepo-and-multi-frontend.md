# ADR-001: Turborepo Monorepo and Three Separate Frontends

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

`auction-platform` serves three distinct user experiences with conflicting runtime and architectural requirements:
1. **Public Storefront:** Needs fast initial load, SSR/ISR, Edge caching, and SEO.
2. **Live Auction Room:** Handles high-frequency WebSocket bid streams, Web Workers, and Optimistic UI updates.
3. **Backoffice Admin:** Renders massive virtualized tables, real-time analytics charts, and RBAC-protected workflows.

## Decision

1. Use a **pnpm workspaces + Turborepo** monorepo to share types (`@auction/contracts`) and UI primitives (`@auction/ui-kit`) with deterministic task caching.
2. Split the frontend into **three independent apps** (`apps/storefront`, `apps/live-auction`, `apps/backoffice`) rather than one monolithic SPA/Next.js app.

## Consequences

- **Positive:** SEO pages are never bloated by WebSocket/admin bundles; teams and services deploy independently; shared design system prevents UI drift.
- **Negative:** Requires cross-app navigation and shared auth session handling across origins/ports in local dev.
