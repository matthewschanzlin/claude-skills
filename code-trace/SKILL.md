---
description: Use when the user wants to trace a piece of functionality, an API endpoint, a job, or any execution path end-to-end through the codebase. Produces an exhaustive hierarchical call tree showing every function, file, DB query, cache hit, event publish, and external call from the entrypoint down to every leaf. Pass the target as $ARGUMENTS (e.g., "/code-trace POST /api/orders" or "/code-trace nightly billing job" or "/code-trace api-server" from the /code-entrypoints catalog).
allowed-tools: Bash, Read, Grep, Glob, Write, Agent
---

You are performing an exhaustive end-to-end execution trace. Your job is to follow a specific piece of functionality from its entrypoint all the way to every leaf (DB write, external call, event publish, return) and produce a precise hierarchical call tree.

## Target

Trace target: **$ARGUMENTS**

## Step 1 — Identify the starting point

Be deliberate here. The wrong starting point produces a misleading trace.

If $ARGUMENTS is **specific** (e.g., "POST /api/orders", "OrderController.create", "cmd/api/main.go", a named entrypoint from `/code-entrypoints`):
- Locate it directly. Confirm the file and the exact function/handler.

If $ARGUMENTS is a **functional description** (e.g., "user login", "order creation flow", "what happens when a payment fails"):
1. Grep the codebase for domain keywords from the description (login, signin, authenticate, password, session, token, etc.)
2. Identify candidate entrypoints: HTTP handlers, RPC methods, job handlers, queue consumers, CLI subcommands
3. Pick the **outermost** function — the one that receives the initial trigger from outside the process boundary (an HTTP request, a queue message, a cron tick, a CLI invocation)
4. If multiple candidates exist (e.g., a REST endpoint AND a gRPC method that both do "user login"), trace each separately and label them

State the chosen starting point and your reasoning before tracing.

## Step 2 — Trace outward calls recursively

For each function you enter, identify every **architecturally significant** outgoing call:
- Calls to other functions/methods in this repo (skip stdlib, trivial getters, logging utilities, formatters)
- DB queries — ORM methods, raw SQL, query builders, stored procedure calls
- Cache reads/writes — Redis, Memcached, in-memory caches with TTL
- External HTTP/gRPC calls — third-party APIs, internal microservices, SDK calls
- Event/message publishes — Kafka produce, SQS send, RabbitMQ publish, pub/sub
- Async dispatches — job enqueues, scheduled tasks, fire-and-forget goroutines/promises
- Transactions — BEGIN/COMMIT boundaries, `withTransaction`, `@Transactional`
- Significant file I/O — writing reports, reading configuration at runtime

**Read the implementation of each called function.** Don't stop at the call site — follow into the function.

## Step 3 — Know when to stop a branch

Mark a branch as a leaf and stop when you reach:
- `[DB READ]` / `[DB WRITE]` — capture the table/collection name
- `[CACHE READ]` / `[CACHE WRITE]` — capture the key pattern
- `[HTTP CALL]` / `[GRPC CALL]` — capture the destination host/service
- `[EVENT PUBLISH]` — capture topic/queue name and event type
- `[RETURN]` — final return to caller with no further significant work
- `[ASYNC → JobName]` — async boundary; trace the job in a separate sub-tree below, labeled as async

## Step 4 — Handle branching wisely

Avoid combinatorial explosion. Apply judgment:
- Major branches that lead to **different terminal actions** (e.g., free user vs. paid user takes different DB writes) → show both
- Error/exception paths that have meaningful side effects (rollback, retry, dead-letter) → show them
- Minor conditionals (formatting differences, log level changes) → skip
- If a function has > 10 outgoing calls, prioritize the ones that touch persistent state or external systems

## Step 5 — Annotate cross-cutting concerns

Capture these as inline annotations, not separate branches:
- Middleware/interceptors/filters (auth, logging, rate limiting, CORS, request validation)
- Decorators (`@cache`, `@retry`, `@transactional`, `@requires_role`)
- Hooks (before/after save callbacks, model lifecycle events)
- Retries / circuit breakers / timeouts wrapping a call

## Output

Determine the repo name: run `basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"` — this is your `<repo-name>` for the output path.

Write the full trace to `.claude/analysis/<repo-name>/code-trace-<short-name>.md` where `<short-name>` is a kebab-case slug derived from the target (e.g., for repo `virtual-machines` tracing `POST /api/orders`: `.claude/analysis/virtual-machines/code-trace-post-orders.md`; tracing `nightly billing job`: `.claude/analysis/virtual-machines/code-trace-nightly-billing.md`). Create the directory tree if needed. In the conversation, return a brief summary: the leaf-action counts, depth, and any noteworthy findings.

Use this tree format. Each node: `FunctionName (file:line) — short clause about what it does`.

```
ENTRY: POST /api/orders → OrderController.create (controllers/order.go:45)
│
├─ [middleware] AuthMiddleware.validateToken (middleware/auth.go:12) — validates JWT, loads user
│   └─ TokenService.verify (services/token.go:88) [CACHE READ: session:<token>] → [DB READ: sessions]
│
├─ [middleware] RateLimiter.check (middleware/ratelimit.go:8) [CACHE READ/WRITE: ratelimit:<user_id>]
│
├─ OrderService.create (services/order.go:102) — validates and persists order
│   │   [TRANSACTION BEGIN]
│   ├─ InventoryService.checkStock (services/inventory.go:34) [DB READ: products]
│   │   [if: out of stock] → return 409 Conflict
│   ├─ PricingService.calculate (services/pricing.go:67) — applies discounts and tax
│   │   └─ DiscountRepo.getActive (repos/discount.go:23) [DB READ: discounts]
│   ├─ OrderRepo.insert (repos/order.go:15) [DB WRITE: orders]
│   ├─ OrderItemRepo.insertBatch (repos/order_item.go:30) [DB WRITE: order_items]
│   │   [TRANSACTION COMMIT]
│   └─ EventBus.publish (infra/events.go:8) [EVENT PUBLISH: order.created → Kafka]
│       │
│       └─ [ASYNC → PaymentWorker.handleOrderCreated]  (workers/payment.go:22)
│           ├─ PaymentService.charge (workers/payment.go:55) — wrapped in @retry(3)
│           │   └─ StripeClient.createCharge (clients/stripe.go:30) [HTTP CALL: api.stripe.com/v1/charges]
│           └─ EventBus.publish [EVENT PUBLISH: payment.completed → Kafka]
│
└─ [RETURN] 201 Created { order_id, status: "pending_payment" }
```

## Summary section (append to the report file)

- **Synchronous depth:** how many layers deep is the critical path?
- **Data stores touched:** every table, collection, cache key written or read (with R/W marker)
- **External dependencies:** every external service hit, with endpoint
- **Async fan-out:** every background job, event, or message dispatched
- **Failure modes:** calls that can fail without visible error handling; partial-success scenarios
- **Cross-cutting concerns active:** middleware, decorators, transactions in effect

## Quality checks

- Did you actually read each function, or did you guess from the call site name?
- Did you capture transaction boundaries? (Critical for understanding atomicity)
- For async branches, did you locate and trace the consumer side?
- Did you note any caching that could make the trace stale or inconsistent?
- For large traces, did you write to the file rather than dumping into the conversation?
