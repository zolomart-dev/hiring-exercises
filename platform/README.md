# Welcome Platform Engineering Product Exercise

````
TIMEBOX:    2 days max. We mean it! ⏱
LANGUAGES:  TypeScript, Go
RUNTIMES:   NodeJS, Deno, Bun, or Go
FRAMEWORKS: Express, Koa, Nestjs, Hono, net/http, Gin, Echo, ...
DATABASE:   Postgres (provided via docker compose)
AI TOOLS:   Allowed and encouraged — see "On using AI" below
TESTS:      expected — cover the concurrency and failure cases described below
DOCS:       DECISIONS.md, RUNBOOK.md, and AI_USAGE.md are required
````

## Overview

This role is a hybrid: you will write application code **and** own how it runs. This exercise is built the same way. You'll build a small service — deliberately small — and then do the work that turns it from "runs on my laptop" into "runs unattended with two replicas and survives a deploy."

The application logic here is not hard. The interesting problems live at the seam between the code and the infrastructure: what happens when there are two workers instead of one, when a deploy kills a process mid-flight, when the ERP is down for ten minutes, when a single malformed order arrives and never succeeds.

We are **NOT** testing how well you know any particular framework, cloud, or ORM. If you want to impress us, build something that is **correct under concurrency, safe to deploy, and debuggable at 3am by someone who didn't write it** :smiley:

## On using AI

Use whatever AI tooling you like — we do. Two conditions:

1. **You must be able to defend every line.** We'll walk through your submission together and ask why things are the way they are. "The model wrote it" is a fine origin story and a bad answer.
2. **Include an `AI_USAGE.md`** describing what you used it for, where it helped, and — most usefully — **where it was wrong and how you caught it.** We find this genuinely interesting, and a candid answer here counts in your favour.

Fair warning: several requirements below are ones that naive generated code gets wrong. Read them carefully.

## Context & Scenario

ZOLO users (order takers) process incoming WhatsApp orders on our dashboard. When an order taker verifies the items, quantities, and pricing, they click **"Confirm & Sync Order"**, which pushes the order into the customer's ERP system.

Today this happens inline: the HTTP request calls the ERP directly and blocks. When the ERP is slow, order takers stare at spinners. When it's down, orders are silently lost. When someone double-clicks, the ERP receives the order twice.

Your job is to build the replacement — an asynchronous, durable, observable sync pipeline — and to make it operable.

## Part 1 — The Service

Build two processes (they may live in one repo and one binary/image with different entrypoints):

### The API

**`POST /orders/:id/sync`**

- Looks up the confirmed order, validates it, and durably enqueues a sync job. **Do not call the ERP from the request path.**
- Returns `202 Accepted` with something the caller can poll.
- Is **idempotent**: an order taker double-clicking, or a retrying client, must not produce two ERP submissions. Decide where you enforce this and say why in `DECISIONS.md`.

**`GET /orders/:id/sync`** — returns current sync state and, on failure, a human-readable reason suitable for showing an order taker (not a stack trace).

**`GET /healthz`, `GET /readyz`, `GET /metrics`** — see Part 2.

### The Worker

Claims jobs from the queue and dispatches them to the mock ERP.

- **Retries** transient failures (`5xx`, timeouts, connection errors) with exponential backoff and jitter. Bounded — a job may not retry forever.
- **Does not retry** deterministic failures (`400`, validation errors). These fail fast.
- **Dead-letters** jobs that exhaust their retry budget, into a state an operator can inspect and replay. Replay may be a script or an endpoint; it must exist.
- **Is safe to run with `replicas: 2`.** This is the crux of the exercise. Two workers must never dispatch the same order twice, and a job claimed by a worker that then dies must eventually be picked up by another.
- **Drains on `SIGTERM`.** On shutdown, finish or safely release in-flight work within a grace period, then exit. A deploy must not lose or duplicate an order.

### The Queue

Use **Postgres** as the queue — an outbox/jobs table. No Redis, SQS, or RabbitMQ.

This is intentional. We want to see how you reason about claiming, visibility timeouts, and lock contention in a database you're already running, rather than delegating those semantics to a broker. If you believe a broker is the right call in production, argue for it in `DECISIONS.md` — that's a legitimate position, well made.

### Tenant Mapping

Two tenants, two ERP shapes. Keep this pluggable enough that a third tenant is a new file, not a new `if` branch in the dispatch loop.

Input payload:

```json
{
  "order_id": "ord_998123",
  "tenant_id": "tenant_alpha",
  "confirmed_at": "2026-07-22T08:00:00Z",
  "currency": "MYR",
  "customer": { "phone": "+60123456789", "external_ref": "CUST-882" },
  "items": [
    { "sku": "SKU-MILO-1KG",     "qty": 10, "unit_price": 18.5, "discount_percent": 10 },
    { "sku": "SKU-NESTUM-500G",  "qty": 5,  "unit_price": 12.0, "discount_percent": 0 }
  ]
}
```

**`tenant_alpha` → `POST /api/v1/sap-adapter/orders`**

- `Customer_ID`: use `external_ref`; fall back to the phone number with `+` and spaces stripped.
- Prices in **integer cents**. Apply `discount_percent` per line item *before* converting.
- `18.50 × 0.90 × 10 = 166.50 → 16650` cents. Get this exactly right — float arithmetic will drift a cent, and a cent of drift across a year of orders is a reconciliation ticket someone has to work.

**`tenant_beta` → `POST /api/v2/odoo-adapter/sales-order`**

- `partner_id`: integer extracted from `external_ref` (`"CUST-882"` → `882`). If extraction fails, fail the job as a validation error **without calling the ERP**.
- Add a static **8% SST** to the header total; line items stay tax-exclusive.

### The Mock ERP

Ship a mock ERP as part of your compose stack. It must be able to simulate, on demand:

- Success.
- `500` / connection refused (transient — should be retried).
- `400 VALIDATION_ERROR` (permanent — should not be retried).
- Slow responses that exceed your client timeout.
- **Duplicate detection**: it records what it received, so your tests can assert an order was submitted *exactly once*.

## Part 2 — Running It

### Container & Compose

- Multi-stage `Dockerfile`, non-root user, pinned base image, no build toolchain in the final layer.
- `docker compose up` starts Postgres, the API, the worker, and the mock ERP, and the system is functional with **no manual steps**. We will literally run this one command.
- Compose runs the worker with **2 replicas**.
- **Migrations run safely when both replicas start simultaneously.** Two processes racing the same migration is a real outage and a very common miss.

### Health & Readiness

`/healthz` and `/readyz` must mean different things, and you should be able to say what. A readiness probe that returns `200` while the connection pool is exhausted keeps the load balancer feeding traffic into a black hole — we care about this distinction more than the specific implementation.

### Observability

- **Structured JSON logs** with a correlation id that follows an order from API request through every worker retry to final state.
- **`/metrics`** (Prometheus format is fine, hand-rolled JSON is acceptable) exposing at minimum: jobs enqueued, dispatched, failed, dead-lettered; retry counts; queue depth; and **oldest pending job age** — the single most useful number for spotting a stalled pipeline.
- **One SLO** written down, with the alert that would page on it. One well-reasoned SLO beats a dashboard full of noise.

### CI

A GitHub Actions workflow (or equivalent) that runs tests, lints, and builds the image. It should be green on your default branch.

### Deployment (prose, not code)

**No Terraform or Kubernetes manifests required.** In `DECISIONS.md`, describe in a few paragraphs how you'd run this in production: where the processes live, how you'd scale the worker and on what signal, how a deploy rolls out without dropping in-flight syncs, how secrets reach the containers, and what your rollback looks like. We'd rather read clear reasoning than grade boilerplate HCL.

## Deliverables

- [ ] API + worker, running via `docker compose up` with zero manual steps
- [ ] Postgres-backed durable queue with retries, backoff, DLQ, and replay
- [ ] Mock ERP with configurable failure modes and duplicate detection
- [ ] **Tests that prove the hard parts**, specifically:
  - [ ] Two concurrent workers process each order **exactly once**
  - [ ] `SIGTERM` mid-dispatch neither loses nor duplicates an order
  - [ ] Idempotent double-submit results in one ERP call
  - [ ] Transient failures retry with backoff; permanent failures don't
  - [ ] A poison job dead-letters instead of spinning forever
  - [ ] Cents arithmetic is exact
- [ ] Structured logs, `/metrics`, health/readiness endpoints
- [ ] CI workflow, green
- [ ] `DECISIONS.md` — queue and claiming design, idempotency strategy, shutdown semantics, adding a third tenant, production deployment story, and **what you cut and why**
- [ ] `RUNBOOK.md` — how an on-call engineer diagnoses "orders are piling up in PENDING": what to look at, in what order, and how to safely replay a dead-lettered order
- [ ] `AI_USAGE.md` — as described above

## Evaluation Criteria

- _Correctness under concurrency_: does the exactly-once claim survive two workers and a `SIGTERM`, and do your tests actually demonstrate it rather than assert the happy path?
- _Operational judgment_: readiness vs liveness, migration safety, drain behaviour, the metrics you chose to expose, the SLO you chose to defend.
- _Software design_: is the tenant mapping genuinely pluggable? Is the job state machine explicit and easy to reason about?
- _Debuggability_: could a teammate follow one order end-to-end through your logs at 3am, using only your `RUNBOOK.md`?
- _Communication_: `DECISIONS.md` is weighted heavily. Two days is not enough time. We want to see what you chose *not* to do, and why.

## Submitting your exercise

1. See [instructions for submitting your work](https://github.com/zolomart-dev/hiring-exercises/blob/master/README.md#general-instructions)
