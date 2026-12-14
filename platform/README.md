# Welcome Platform Engineering Product Exercise

````
TIMEBOX:    2 days max. We mean it! ⏱
LANGUAGES:  TypeScript, Go
RUNTIMES:   NodeJS, Deno, Bun, or Go
FRAMEWORKS: Express, Koa, Nestjs, Hono, net/http, Gin, Echo, ...
DATABASE:   Postgres (provided via docker compose)
IAC:        OpenTofu (Terraform-compatible HCL). Not applied, tested with mocked providers
AI TOOLS:   Allowed and encouraged. See "On using AI" below
TESTS:      expected. Cover the concurrency and failure cases described below
DOCS:       DECISIONS.md, RUNBOOK.md, GAMEDAY.md, and AI_USAGE.md are required
````

## Overview

This role is roughly **60% platform, 40% software engineering**, and this exercise is weighted the same way. You'll build a small service. It's deliberately small, because most of the work is in what comes next: describing how it runs in AWS as code, shipping it through a pipeline, migrating its database under load, breaking it on purpose, and showing that someone can operate it at 3am.

The application logic is not hard. The interesting problems are where the code meets the infrastructure. What happens with two workers instead of one? When a deploy kills a process mid-flight? When the ERP is down for ten minutes? When a schema change has to land while the queue is busy? When the alert fires and the person on call didn't write the code?

We are **NOT** testing how well you know a particular framework, cloud console, or ORM. If you want to impress us, build something that is **correct under concurrency, safe to deploy, and debuggable at 3am by someone who didn't write it** :smiley:

### Suggested time budget

Two days is not enough for everything below, on purpose. As a guide, spend about **40% of your time on Part 1 (the service)** and **60% on Parts 2–3 (running it)**. A smaller service with real IaC, a real migration under load, and a real game day beats a polished service with ops described only in prose. Tell us in `DECISIONS.md` what you cut.

## On using AI

Use whatever AI tooling you like. We do. Two conditions:

1. **You must be able to defend every line.** We'll walk through your submission together and ask why things are the way they are. "The model wrote it" is a fine origin story and a bad answer.
2. **Include an `AI_USAGE.md`** describing what you used it for, where it helped, and, most usefully, **where it was wrong and how you caught it.** We find this genuinely interesting, and a candid answer here counts in your favour.

Fair warning: naive generated code gets several of the requirements below wrong. This applies to IaC and migrations as much as to application code. Read them carefully.

## Context & Scenario

ZOLO users (order takers) process incoming WhatsApp orders on our dashboard. When an order taker has checked the items, quantities, and pricing, they click **"Confirm & Sync Order"**, which pushes the order into the customer's ERP system.

Today this happens inline: the HTTP request calls the ERP directly and blocks. When the ERP is slow, order takers stare at spinners. When it's down, orders are silently lost. When someone double-clicks, the ERP receives the order twice.

Your job is to build the replacement, an asynchronous, durable, observable sync pipeline, and to make it operable in production.

---

## Part 1 — The Service (~40%)

Build two processes. They may live in one repo and one image with different entrypoints.

### The API

**`POST /orders/:id/sync`**

- Looks up the confirmed order, validates it, and durably enqueues a sync job. **Do not call the ERP from the request path.**
- Returns `202 Accepted` with something the caller can poll.
- Is **idempotent**: an order taker double-clicking, or a client retrying, must not produce two ERP submissions. Decide where you enforce this and explain why in `DECISIONS.md`.

**`GET /orders/:id/sync`** returns the current sync state and, on failure, a human-readable reason suitable for showing an order taker (not a stack trace).

**`GET /healthz`, `GET /readyz`, `GET /metrics`**: see Part 2.

### The Worker

Claims jobs from the queue and sends them to the ERP.

- **Retries** transient failures (`5xx`, timeouts, connection errors) with exponential backoff and jitter. Retries are bounded: a job may not retry forever.
- **Does not retry** permanent failures (`400`, validation errors). These fail fast.
- **Dead-letters** jobs that use up their retry budget, into a state an operator can inspect and replay (see Part 3g).
- **Is safe to run with `replicas: 2`.** This is the crux of the exercise. Two workers must never send the same order twice, and a job claimed by a worker that then dies must eventually be picked up by another.
- **Drains on `SIGTERM`.** On shutdown, it finishes or safely releases in-flight work within a grace period, then exits. A deploy must not lose or duplicate an order.

### The Queue

Use **Postgres** as the queue, as an outbox/jobs table. No Redis, SQS, or RabbitMQ.

This is intentional. We want to see how you reason about claiming, visibility timeouts, and lock contention in a database you're already running, rather than leaving those semantics to a broker. If you believe a broker (for example SQS FIFO) is the right call in production, argue for it in `DECISIONS.md`. That's a legitimate position, if you make it well.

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

- `Customer_ID`: use `external_ref`. If it's missing, fall back to the phone number with `+` and spaces removed.
- Prices are in **integer cents**. Apply `discount_percent` to each line item *before* converting.
- `18.50 × 0.90 × 10 = 166.50 → 16650` cents. Get this exactly right. Float arithmetic will drift by a cent, and a cent of drift across a year of orders becomes a reconciliation ticket someone has to work.

**`tenant_beta` → `POST /api/v2/odoo-adapter/sales-order`**

- `partner_id`: the integer extracted from `external_ref` (`"CUST-882"` → `882`). If extraction fails, fail the job as a validation error **without calling the ERP**.
- Add a static **8% SST** to the header total. Line items stay tax-exclusive.

### The Mock ERP (provided)

We provide a mock ERP in [`mock-erp/`](./mock-erp). Copy it into your repo and add it to your compose stack. You don't need to build one. It accepts both tenant endpoints above and has a control API:

| Endpoint | Purpose |
|---|---|
| `POST /_control/mode` `{"mode": "ok" \| "error_500" \| "refuse" \| "validation_400" \| "slow", "for_seconds"?, "probability"?, "delay_ms"?}` | Switch failure mode, optionally for a limited time or for a fraction of requests |
| `GET /_control/received` | Every request received, plus a `duplicates` list. Use it to assert an order was booked **exactly once** |
| `POST /_control/reset` | Clear recorded requests and return to `ok` mode |

Send the order id in an `X-Order-Id` header (or an `order_id` body field) so it can detect duplicates. Read [`mock-erp/README.md`](./mock-erp/README.md), especially what `slow` mode does. You may extend the mock if you need something it doesn't do. Say what you changed in `DECISIONS.md`.

---

## Part 2 — Running It Locally (~15%)

### Container & Compose

- Multi-stage `Dockerfile`, non-root user, pinned base image (by digest), no build toolchain in the final layer.
- `docker compose up` starts Postgres, the API, the worker, and the mock ERP, and the system works with **no manual steps**. We will literally run this one command.
- Compose runs the worker with **2 replicas**.
- **Migrations run safely when both replicas start at the same time.** Two processes racing the same migration is a real outage and a very common miss.

### Health & Readiness

`/healthz` and `/readyz` must mean different things, and you should be able to say what. A readiness probe that returns `200` while the connection pool is exhausted keeps the load balancer sending traffic into a black hole. We care about this distinction more than the specific implementation. In `DECISIONS.md`, say which one your ECS/ALB setup (Part 3a) uses, and for what.

### Observability

- **OpenTelemetry tracing** that follows one order from the API request through the database, every worker attempt, and the ERP call, to its final state. Export traces somewhere viewable in compose (for example Jaeger or an OTel collector writing to stdout). Don't spend long on this.
- **Structured JSON logs** that include the `trace_id`, so logs and traces can be joined.
- **`/metrics`** (Prometheus format preferred) exposing at least: jobs enqueued, dispatched, failed, dead-lettered; retry counts; queue depth; and **oldest pending job age**, the single most useful number for spotting a stalled pipeline.

---

## Part 3 — Platform (~45%)

### 3a. Infrastructure as Code

Write the **OpenTofu** to run this service on AWS. **We will not apply it, and you don't need an AWS account.**

- **Scope.** ECS Fargate services for the API and the worker, built from **one reusable module** (not two copy-pasted blocks). Also RDS Postgres, an ALB in front of the API only, secrets from SSM Parameter Store or Secrets Manager, and CloudWatch log groups.
- **Assume the network exists.** Take the VPC id and subnet ids as inputs, as if a separate foundation layer owns them. Don't build a VPC.
- **Least privilege.** The API and worker get separate task roles and security groups. The worker should not be reachable from the ALB. Neither role should be able to read the other's secrets unless it needs to.
- **Deploy behaviour is configuration.** Set the ECS deployment settings that make your SIGTERM drain actually work (for example `stopTimeout` compared with your drain grace period, the deployment circuit breaker, and min/max healthy percent) and explain your choices in comments or in `DECISIONS.md`.
- **Tests.** CI runs `tofu fmt -check`, `tofu validate`, and `tofu test` using [mock providers](https://opentofu.org/docs/cli/commands/test/#the-mock_provider-blocks). Write at least one test that asserts something you'd be upset to see regress, such as "the worker security group has no ingress" or "stopTimeout ≥ drain grace period".

State backend, Terragrunt layering, and multi-environment setup can be described rather than built. Tell us how you'd structure them.

### 3b. Online Migration Under Load

After your first schema ships, product asks for two changes:

1. A new **`NOT NULL`** column `erp_reference` on your jobs (or orders) table, populated from the ERP response for new jobs and backfilled for existing ones.
2. An index on `(tenant_id, status)` to support a new ops dashboard.

Write these as migrations that are **safe to apply while both workers are processing a backlog**. Provide a script (`make migrate-under-load` or similar) that:

- loads a backlog of a few thousand jobs,
- starts the migration while workers are claiming,
- shows that claiming never stalled (for example, max claim latency during the migration, or `pg_locks` / `pg_stat_activity` samples).

In `DECISIONS.md`, explain the lock each step takes and why it's safe. We expect to see you think about `lock_timeout`, `CREATE INDEX CONCURRENTLY` (and why it can't run inside a transaction), and how to add a `NOT NULL` constraint without a long `ACCESS EXCLUSIVE` lock.

### 3c. Postgres Evidence

In `DECISIONS.md`, include:

- `EXPLAIN (ANALYZE, BUFFERS)` output for your **claim query** with ~100k rows in the table (mostly finished, some pending), and why your index fits it.
- A short paragraph on **bloat and autovacuum** for a queue table with this much churn: what happens to finished jobs, and what you'd tune or change if throughput grew 100×.

### 3d. CI/CD

A GitHub Actions workflow (or equivalent) that's **green on your default branch** and:

- runs lint, unit tests, and **integration tests against real Postgres** (a service container or Testcontainers),
- runs the IaC checks from 3a,
- builds the image **once**, tags it with the commit SHA, and scans it (for example with Trivy). Fail the build on critical vulnerabilities,
- has a **deploy job** that promotes that **same image digest** to `staging` and then to `production` behind a manual approval (GitHub environments). The deploy step itself may be stubbed (`echo "would run: ..."`), but the promotion flow must be real.

In `DECISIONS.md`, also cover:

- How long your pipeline takes, and one thing you did to make it faster.
- **Rollback**, including the hard case: a bad deploy that shipped with a migration. What can you roll back, what can't you, and how does your migration approach (3b) make this safer?

### 3e. SLO & Alerting

- Write down **one SLO** and why you chose it. One well-reasoned SLO beats a dashboard full of noise.
- Define the alert that would page on it **as code**: a Prometheus alerting rule, or a CloudWatch alarm in your OpenTofu. Use a **multi-window burn-rate** alert rather than a static threshold, or argue why not.
- The alert's description should **point toward the cause** and link to the relevant section of `RUNBOOK.md`.

### 3f. Game Day (`GAMEDAY.md`)

Break your own system on purpose and write it up.

Provide a script (`make chaos` or similar) that, under a steady stream of orders, does all of the following:

1. Puts the mock ERP into `error_500` or `refuse` mode for ~10 minutes (shorten it if you need to, but say so).
2. Runs `kill -9` on one worker mid-dispatch.
3. Does a rolling restart of the workers (a simulated deploy).

Then check: every order reached a final state, and the mock ERP's `/_control/received` shows **no duplicates**.

Write `GAMEDAY.md` as a short **blameless postmortem**: timeline, what your metrics and alert showed and when, whether `RUNBOOK.md` was enough to diagnose it, what surprised you, and what you'd fix next. An honest "the alert fired 6 minutes late because…" is worth more than a clean run.

### 3g. Ops Tooling with Guardrails

Replay of dead-lettered jobs must exist. Build it as part of a small **ops CLI**:

- Read-only commands: `queue-stats`, `inspect <order_id>` (state, attempts, last error, trace id), and anything else you'd want at 3am.
- `replay <order_id>` (and optionally bulk replay by tenant or error class) that **defaults to a dry run** and requires explicit confirmation to execute. Replay must not create a duplicate ERP submission if the original actually succeeded.

**Stretch:** expose the read-only commands as an **MCP server** so an AI agent can triage a backlog. Agents may *propose* a replay, but cannot execute one without human approval. Explain in `DECISIONS.md` how you enforce that.

---

## Deliverables

- [ ] API + worker, running via `docker compose up` with zero manual steps
- [ ] Postgres-backed durable queue with retries, backoff, DLQ, and replay
- [ ] **Tests that prove the hard parts**, specifically:
  - [ ] Two concurrent workers process each order **exactly once**
  - [ ] `SIGTERM` mid-dispatch neither loses nor duplicates an order
  - [ ] Idempotent double-submit results in one ERP call
  - [ ] Transient failures retry with backoff; permanent failures don't
  - [ ] A poison job dead-letters instead of spinning forever
  - [ ] Cents arithmetic is exact
- [ ] OTel traces, structured logs, `/metrics`, health/readiness endpoints
- [ ] OpenTofu for ECS/RDS/ALB/IAM/secrets, with `tofu test` passing in CI
- [ ] Online migration with a script that demonstrates it under load
- [ ] CI: tests, lint, IaC checks, image build + scan, digest promotion with approval. Green.
- [ ] SLO + burn-rate alert as code
- [ ] `make chaos` + `GAMEDAY.md`
- [ ] Ops CLI with read-only inspection and guarded replay
- [ ] `DECISIONS.md`: queue and claiming design, idempotency strategy, shutdown semantics, adding a third tenant, IaC structure and least-privilege choices, migration locking, `EXPLAIN` + vacuum notes, rollback story, rough monthly cost of your AWS setup and what you'd right-size first, how secrets rotate without a redeploy, and **what you cut and why**
- [ ] `RUNBOOK.md`: how an on-call engineer diagnoses "orders are piling up in PENDING": what to look at, in what order, and how to safely replay a dead-lettered order
- [ ] `AI_USAGE.md`, as described above

## Evaluation Criteria

| Weight | Area | What we look at |
|---|---|---|
| **25%** | _Correctness under concurrency and failure_ | Does the exactly-once claim survive two workers, `kill -9`, and a rolling deploy? Do your tests demonstrate it, rather than only asserting the happy path? |
| **30%** | _Infrastructure & delivery_ | Is the OpenTofu module reusable and least-privilege? Do the ECS settings match your drain behaviour? Is the migration actually online? Does CI promote one artifact, and is the rollback story honest? |
| **25%** | _Operability_ | Readiness vs liveness, the metrics you chose, the SLO and alert you'd defend, whether the game day found something real, and whether a teammate could follow one order end-to-end at 3am using only `RUNBOOK.md` and your tooling. |
| **20%** | _Communication_ | `DECISIONS.md` is weighted heavily. Two days is not enough time. We want to see what you chose *not* to do, and why. |

Software design still matters. We'll look at whether the tenant mapping is genuinely pluggable and whether the job state machine is explicit, but we'll look at it through the questions above.

## Submitting your exercise

1. See [instructions for submitting your work](https://github.com/zolomart-dev/hiring-exercises/blob/master/README.md#general-instructions)
