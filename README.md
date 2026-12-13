# Pedro Pereira

**Backend Software Engineer** building distributed payment systems, billing engines, and financial infrastructure in B2B SaaS & Fintech.

Currently at **Controlle** (35+ microservice financial management platform), working across payment gateways, event-driven workflows, and PostgreSQL performance. Outside of work, I build and operate production SaaS/ERP products in **Go**.

---

### Selected Impact

- **Payments & Billing Infrastructure:** Built and evolved Billing V2 across microservices (digital sub-accounts, PIX/boleto/credit card, installments, scheduled transfers, versioned JSONB fee rules) with hybrid HTTP + RabbitMQ ledger sync.
- **Payment Reliability:** Implemented end-to-end `Idempotency-Key` guards (`claim/replay/conflict`) and webhook deduplication, eliminating duplicate charges and retry race conditions.
- **Recurring Subscriptions:** Architected (via cross-service RFCs) and shipped the migration to native recurring subscriptions across 6 microservices.
- **PostgreSQL Performance:** Cut annual cash-flow report latency by **67%** (`19.8s → 6.6s`; up to `9.6x` faster on sparse periods) through SQL decomposition, `O(1)` in-memory indexing, query parallelization, and pool tuning.
- **Fintech APIaaS & Escrow:** Previously helped restructure an automotive fintech platform into an APIaaS and built an automated vehicle-sale escrow service (Bun, Elysia, RabbitMQ/BullMQ, AWS Lambda).

---

### Building in Production (Go)

- **Arch Office** — B2B management SaaS for architecture studios (pricing/quoting engine, project hours & cost tracking). Built with **Go** (`Gin`, `pgx`, `sqlc`, `goose`), PostgreSQL 16, GCS, and React 19 + TanStack.
- **Matearia Pereira** — Internal operations & financial ERP (purchasing, inventory/lot allocation, costing). Built with **Go** (`Huma` + OpenAPI codegen, `pgx`, `sqlc`), PostgreSQL 16, and React/TypeScript.

---

### Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Core Backend (Daily)** | TypeScript, Node.js, NestJS, Express, Bun, Elysia |
| **Production Side Projects** | Go (`Gin`, `Huma`, `pgx`, `sqlc`, `goose`), React, TanStack, Next.js |
| **Data & Messaging** | PostgreSQL *(raw SQL & query tuning)*, Redis, RabbitMQ, BullMQ, MongoDB |
| **Cloud & Infra** | Docker, Kubernetes (GKE), GCP, AWS (Lambda, SES), GitLab CI, GitHub Actions, Grafana, Prometheus |
| **Domain** | Payment Gateways (PIX, Boleto, Cards), Idempotency, Webhooks, Subscriptions, Split/Escrow, RFCs & System Design |

---

### Connect

[![Website](https://img.shields.io/badge/pedropereira.dev-111827?style=flat-square&logo=googlechrome&logoColor=white)](https://pedropereira.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/pedropereiradev)
[![X](https://img.shields.io/badge/@pedropereiradev-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/pedropereiradev)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:devpereirapedro@gmail.com)
