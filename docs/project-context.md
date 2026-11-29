# نقشه جامع و تاریخچه کامل طراحی پروژه `auction-platform`

این سند شامل **تمامی جزئیات، تصمیمات معماری، توضیحات فنی، فازبندی‌ها و وضعیت سیستم** است که در طول گفتگوی طراحی پلتفرم توافق شده است.

---

## ۱. هدف و ماهیت پروژه
* **نام پروژه:** پلتفرم تجارت اجتماعی و حراج لحظه‌ای (**Real-time Live Auction & Social Commerce**)
* **هدف:** ساخت یک پروژه پورتفولیویی در سطح **مهندس نرم‌افزار ارشد / Staff-Level** که توانایی اجرای معماری‌های مدرن را در فرانت‌اند، بک‌اند، مهندسی داده و DevOps به شکل واقعی و توجیه‌پذیر نمایش دهد (نه صرفاً کنار هم چیدن ابزارها).

---

## ۲. معماری کلان سیستم (چرا و کجا از هر معماری استفاده می‌شود؟)

```text
[ Frontends: Next.js Storefront | Vite Live Room | Next.js Backoffice ]
                                  │
                                  ▼
                 [ API Gateway / BFF (REST / WebSocket) ]
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
[ Core API (NestJS) ]    [ Bid Engine (Go) ]      [ Serverless Workers ]
(Clean Architecture)     (EDA + WebSockets)       (PDF Invoice / Image)
        │                         │                         │
        └────────────┬────────────┴─────────────────────────┘
                     ▼
        [ Redpanda (Kafka-compatible) ] ◄── Transactional Outbox & CDC
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
[ Analytics Worker ]      [ Observability ]
(ClickHouse OLAP)      (OpenTelemetry + Jaeger)
```

1. **Client-Server / BFF:** برای تعامل استاندارد، مدیریت احراز هویت (Auth)، کاتالوگ و صفحات عمومی با کشینگ پیشرفته (SSR/ISR).
2. **Event-Driven Architecture (EDA):** هسته حراجی (`bid-engine`)؛ هنگام ثبت هم‌زمان پیشنهادات توسط هزاران کاربر، رویدادها (`BidPlaced`) بدون قفل کردن دیتابیس اصلی وارد Message Broker می‌شوند.
3. **Microservices:** جداسازی سرویس‌های حراجی زنده، سرویس اصلی/سفارشات، و ورکرهای پردازش و تحلیل.
4. **Serverless (FaaS):** وظایف رویدادمحور و ناهمگام مثل تغییر سایز و واترمارک تصاویر و صدور فاکتور PDF پس از پایان حراجی.
5. **Data Streaming & Engineering:** انتقال رویدادهای کلیک و پیشنهاد قیمت به دیتابیس تحلیلی **ClickHouse (OLAP)** بدون کند کردن دیتابیس تراکنشی **PostgreSQL (OLTP)**.

---

## ۳. ساختار Monorepo و تفکیک پروژه‌ها (۸ بخش اصلی)

کل سیستم در یک Monorepo با **pnpm workspaces** و **Turborepo** مدیریت می‌شود:

| نام پروژه / پکیج | نوع | پشته فناوری | الگوی معماری شاخص |
| :--- | :--- | :--- | :--- |
| **`apps/storefront`** | Frontend (عمومی) | Next.js (App Router), Tailwind, TanStack Query | SSR, ISR, Streaming Suspense, Edge Caching, SEO (Lighthouse 100) |
| **`apps/live-auction`** | Frontend (اتاق حراج زنده) | Vite, React, WebSockets | Web Workers (پردازش سوکت خارج از Main Thread), Optimistic UI با Rollback |
| **`apps/backoffice`** | Frontend (پنل ادمین و تحلیل) | Next.js, TanStack Table, ECharts | Virtualized Data Grids (صدها هزار ردیف بدون افت فریم), RBAC, Real-time Charts |
| **`apps/core-api`** | Backend (هسته اصلی) | NestJS (TypeScript), Prisma/Drizzle, Postgres | Clean / Hexagonal Architecture, Modular Monolith, Swagger, Transactional Outbox |
| **`apps/bid-engine`** | Backend (موتور حراج زنده) | Go (1.26+), WebSocket, Redis, Redpanda | Event-Driven, In-Memory Concurrency Lock, Redis Pub/Sub |
| **`apps/analytics-worker`** | Data Engineering | Node.js/Python + ClickHouse | Stream Consumer, Micro-batching, CDC |
| **`packages/ui-kit`** | Shared Design System | React, Tailwind CSS, Storybook 8 | Atomic Design, Design Tokens, Headless UI |
| **`packages/contracts`** | Shared Contracts | TypeScript, Zod, OpenAPI | Single Source of Truth برای DTOها و Eventها |

### چرا ۳ فرانت‌اند مستقل داریم؟
در سیستم‌های بزرگ سازمانی، صفحه اصلی فروشگاه (نیازمند SEO و لود زیر ۱ ثانیه) نباید در یک اپلیکیشن با اتاق زنده حراجی (پر از پیام‌های سوکت در ثانیه) یا پنل ادمین (جداول سنگین داده) ترکیب شود. هر ۳ فرانت‌اند از یک پکیج مشترک (`packages/ui-kit`) تغذیه می‌کنند.

---

## ۴. الگوهای پیشرفته بک‌اند، فرانت‌اند، دیتا و DevOps

### بک‌اند:
* **Clean / Hexagonal Architecture:** جداسازی کامل Domain و Business Logic از فریم‌ورک و دیتابیس.
* **CQRS:** جداسازی مدل نوشتن (Write) از خواندن (Read).
* **Transactional Outbox Pattern & CDC:** حل مشکل Dual-Write هنگام نوشتن در Postgres و ارسال هم‌زمان رویداد به Redpanda/Kafka.
* **Saga Pattern:** مدیریت تراکنش‌های توزیع‌شده (کسر از کیف پول -> رزرو کالا -> در صورت شکست، اجرای Compensating Transaction).
* **Idempotency & Concurrency Control:** جلوگیری از ثبت تکراری پرداخت و کنترل Race Conditionها در پیشنهاد قیمت.

### فرانت‌اند:
* **Optimistic UI با Rollback:** تغییر فوری عدد در صفحه کاربر هنگام کلیک و بازگردانی نرم در صورت رد شدن توسط سرور.
* **Web Workers برای WebSockets:** جلوگیری از فریز شدن رابط کاربری در حراجی‌های شلوغ.
* **Local-First & Offline Resilience:** پایداری در قطعی‌های کوتاه اینترنت.
* **Virtualized Grids:** رندر جدول‌های بسیار حجیم در پنل ادمین.

### مهندسی داده و رصدپذیری:
* **Real-time OLAP:** تحلیل زنده آمارها در **ClickHouse**.
* **Observability:** **OpenTelemetry** + **Jaeger / Grafana** برای رهگیری کامل یک درخواست (Trace ID) از کلیک کاربر در فرانت تا وب‌سوکت، کافکا و دیتابیس.

---

## ۵. استراتژی مستندسازی برای هوش مصنوعی (`ai-context/` و `AGENTS.md`)

برای اینکه هر مدل هوش مصنوعی (Antigravity, Claude, Gemini, Cursor) فوراً معماری را بفهمد و قوانین را نقض نکند:
* **`AGENTS.md`** در ریشه: راهنمای اصلی، دستورات اجرا، و خط قرمزها.
* **`ai-context/00-SYSTEM-OVERVIEW.md`**: نقشه پورت‌ها، سرویس‌ها و جریان داده.
* **`ai-context/01-CONVENTIONS.md`**: قوانین Clean Architecture و اجبار استفاده از `ui-kit`.
* **`ai-context/03-EVENT-DICTIONARY.md`**: نام Topicها و ساختار دقیق رویدادها.
* **`ai-context/adrs/`**: ثبت تصمیمات معماری (Architecture Decision Records).

---

## ۶. زیرساخت Docker (و دلیل استفاده از آن)
* **روش ترکیبی بهینه (Hybrid Dev):** سرویس‌های زیرساخت (**Postgres 16**, **Redis 7**, **Redpanda + Redpanda Console**, **MinIO**, و در فازهای بعدی **ClickHouse** و **Jaeger**) داخل Docker اجرا می‌شوند، اما کدهای اصلی (`core-api`, `bid-engine`, فرانت‌اندها) مستقیماً روی مک با Hot-Reload اجرا می‌شوند.
* **مزایا:** اجرای کل زیرساخت با یک دستور `pnpm infra:up`، تمیز ماندن سیستم‌عامل مک، ایزوله‌سازی نسخه‌ها، و آماده بودن برای تست فوری توسط کارفرما یا تیم فنی.

---

## ۷. وضعیت سیستم کاربر (بررسی شده)
* **Node.js:** `v22.23.1` (نصب و آماده)
* **pnpm:** `12.21.0` (نصب و آماده)
* **Go:** `go1.26.3 darwin/arm64` (نصب و آماده)
* **Git:** `2.50.1` (نصب و آماده)
* **Docker:** `28.4.0` نصب است (توجه: کاربر باید مطمئن شود Docker Desktop روشن/Running است).

---

## ۸. نقشه راه کامل ۷ فاز (با خروجی ملموس در هر فاز)

### فاز ۱: فونداسیون، مستندات AI، زیرساخت، قراردادها و Design System
* **گام ۱.۱:** ساخت اسکلت Monorepo (`package.json`, `pnpm-workspace.yaml`, `turbo.json`, `tsconfig.base.json`) و پوشه‌های `apps/`, `packages/`, `infra/`, `ai-context/`.
* **گام ۱.۲:** ایجاد `AGENTS.md` و پوشه `ai-context/`.
* **گام ۱.۳:** ساخت `infra/docker-compose.yml` (Postgres 16، Redis 7، Redpanda + Console روی `8080`، MinIO روی `9001`) + تست `pnpm infra:up`.
* **گام ۱.۴:** ساخت `packages/contracts` با Zod + TypeScript + تست واحد با Vitest.
* **گام ۱.۵:** ساخت `packages/ui-kit` با React + Tailwind + Storybook 8 (کامپوننت‌های `Button`, `AuctionCard`, `CountdownTimer`, `BidBadge`) و مشاهده روی `localhost:6006`.

### فاز ۲: هسته بک‌اند (`apps/core-api` با NestJS)
* **گام ۲.۱:** پیاده‌سازی Clean/Hexagonal Architecture برای ماژول Auth و کاتالوگ + اتصال به Postgres.
* **گام ۲.۲:** مستندسازی **Swagger UI** (`localhost:4000/api/docs`) و تست واقعی ثبت‌نام و ساخت حراجی.

### فاز ۳: فرانت‌اند اول (`apps/storefront` با Next.js)
* **گام ۳.۱:** صفحه کاتالوگ با SSR/ISR و کامپوننت‌های `ui-kit`.
* **گام ۳.۲:** صفحه جزئیات کالا و احراز هویت (خروجی قابل مشاهده روی `localhost:3000`).

### فاز ۴: موتور پیشنهاد قیمت زنده و فرانت دوم (`apps/bid-engine` با Go + `apps/live-auction`)
* **گام ۴.۱:** سرور WebSocket در Go + Redis Lock + ارسال رویداد `BidPlaced` به Redpanda (و نمایش در Redpanda Console).
* **گام ۴.۲:** فرانت‌اند `live-auction` با Web Worker و Optimistic UI (تست هم‌زمان در دو پنجره مرورگر روی `localhost:3001`).

### فاز ۵: مهندسی داده و فرانت سوم (`apps/analytics-worker` + `apps/backoffice`)
* **گام ۵.۱:** پایپ‌لاین مصرف رویدادها از Redpanda به ClickHouse.
* **گام ۵.۲:** پنل ادمین و داشبورد تحلیلی با Virtualized Grid و چارت زنده (`localhost:3002/admin`).

### فاز ۶: سرورلس و الگوی Saga
* **گام ۶.۱:** ورکر صدور خودکار فاکتور PDF و آپلود در MinIO پس از بسته شدن حراجی.
* **گام ۶.۲:** پیاده‌سازی Saga برای تسویه کیف پول و جبران خطا.

### فاز ۷: رصدپذیری کامل (Observability)
* **گام ۷.۱:** OpenTelemetry + Jaeger/Grafana برای دیدن تایم‌لاین کامل درخواست‌ها از فرانت تا دیتابیس.

---

## ۹. روش کار مورد توافق با کاربر
* کاربر می‌خواهد **مرحله به مرحله** جلو برود و قبل از هر گام یا ابزار جدید (مثل توضیحی که درباره Turborepo و Hashing دادیم)، مفاهیم را با مثال شفاف یاد بگیرد و سپس اجرا کند.
