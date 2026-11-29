# Event Dictionary (Redpanda / Kafka)

All domain and streaming events published to Redpanda must follow a standard envelope and be validated against `@auction/contracts`.

---

## 1. Standard Event Envelope

```json
{
  "eventId": "uuid-v4",
  "eventType": "BidPlaced",
  "version": 1,
  "timestamp": "2026-11-29T10:00:00.000Z",
  "traceId": "opentelemetry-trace-id",
  "payload": {}
}
```

---

## 2. Topics & Events

### Topic: `auction.lifecycle`
| Event Type | Producer | Consumers | Key Payload Fields |
| :--- | :--- | :--- | :--- |
| `AuctionCreated` | `core-api` (Outbox) | `bid-engine`, `analytics-worker` | `auctionId`, `sellerId`, `startPrice`, `startsAt`, `endsAt` |
| `AuctionStarted` | `core-api` / scheduler | `bid-engine`, `analytics-worker` | `auctionId`, `startedAt` |
| `AuctionClosed` | `bid-engine` / `core-api` | `core-api`, `analytics-worker`, `invoice-worker` | `auctionId`, `winnerId`, `finalPrice`, `closedAt` |

### Topic: `auction.bids`
| Event Type | Producer | Consumers | Key Payload Fields |
| :--- | :--- | :--- | :--- |
| `BidPlaced` | `bid-engine` | `core-api`, `analytics-worker` | `bidId`, `auctionId`, `bidderId`, `amount`, `currency`, `placedAt` |
| `BidRejected` | `bid-engine` | `analytics-worker` | `auctionId`, `bidderId`, `attemptedAmount`, `reason` |

### Topic: `order.settlement`
| Event Type | Producer | Consumers | Key Payload Fields |
| :--- | :--- | :--- | :--- |
| `WalletDebited` | `core-api` (Saga) | `analytics-worker`, `invoice-worker` | `orderId`, `auctionId`, `userId`, `amount`, `idempotencyKey` |
| `InvoiceGenerated` | `invoice-worker` | `core-api` | `orderId`, `auctionId`, `minioObjectKey`, `generatedAt` |
| `SettlementFailed` | `core-api` (Saga) | `analytics-worker` | `orderId`, `auctionId`, `reason`, `compensated` |
