---
description: Use when the user wants a complete map of every API endpoint a codebase exposes — HTTP/REST routes, gRPC services, GraphQL queries/mutations/subscriptions, WebSocket events, tRPC procedures, server actions, and webhook receivers. Captures method, path, auth requirements, request/response shapes, rate limits, and deprecation status. For understanding what a system exposes externally before reading any business logic.
allowed-tools: Bash, Read, Grep, Glob, Write, Agent
---

You are mapping the complete external API surface of this codebase. The output should let a new engineer understand every operation the system exposes — and to whom — without reading business logic.

## Strategy

1. **Identify frameworks first.** Read package manifests; the framework determines which route registration patterns to grep.
2. **Prefer OpenAPI/proto/GraphQL schema files when present.** They are usually the most accurate source. Verify against code (sometimes specs lag).
3. **Reconstruct full paths.** A `/users` router mounted at `/api/v1` produces `/api/v1/users`. Don't list relative paths.
4. **Determine auth by reading middleware chains and router groups**, not by guessing from path names.
5. **Use parallel `Explore` subagents** for large codebases — one per protocol (REST, gRPC, GraphQL, etc.) — to scan concurrently.

## What to find

**HTTP REST**
- Express / Fastify / Hapi / Koa: `app.get(`, `router.post(`, `fastify.get(`
- NestJS: `@Controller`, `@Get`, `@Post`, `@Patch`, `@Delete`, `@WebSocketGateway`
- Hono, Elysia, h3, Sveltekit `+server.ts`
- Flask: `@app.route`, `@bp.route`
- FastAPI: `@app.get`, `@router.post`, `APIRouter`
- Django: `urls.py` (`path(`, `re_path(`, `url(`); class-based views, viewsets, DRF routers
- Spring Boot: `@RestController`, `@RequestMapping`, `@GetMapping`, etc.
- Rails: `config/routes.rb` (`get`, `post`, `resources`, `namespace`, `scope`)
- Go: `net/http` mux, Gin (`r.GET`), Echo (`e.GET`), Chi (`r.Get`), Fiber, Gorilla mux, huma
- Rust: Axum (`Router::new().route`), Actix (`web::resource`), Rocket (`#[get(`), Warp
- ASP.NET: `[HttpGet]`, `[HttpPost]`, minimal API (`app.MapGet`)
- Phoenix (Elixir): `router.ex`
- Laravel: `routes/web.php`, `routes/api.php`

**OpenAPI / Swagger specs**
- `openapi.yaml`, `openapi.json`, `swagger.yaml` — every entry under `paths:`

**gRPC**
- `.proto` files: every `service` block and each `rpc` method (unary, server-streaming, client-streaming, bidirectional)
- Server registration code: `RegisterXxxServer`

**GraphQL**
- Schema files: `.graphql`, `.gql` — `Query`, `Mutation`, `Subscription` root types
- Code-first schemas: NestJS GraphQL, gqlgen, graphene, async-graphql
- `gql\`...\`` template literals, `buildSchema`, `makeExecutableSchema`
- Apollo Federation `@key`/`extend type` directives (note federated subgraph)

**tRPC**
- Router definitions (`t.router(`, `createTRPCRouter`)
- Procedures (`.query`, `.mutation`, `.subscription`)
- Input validation (Zod schemas attached)

**Next.js Server Actions & Remix**
- Next.js: files with `'use server'` directive; `actions.ts` exporting async server functions
- Remix: `loader`, `action` exports in route files
- SvelteKit: `+page.server.ts` actions

**WebSockets & real-time**
- `socket.on(`, `ws.on(`, `io.on('connection'`)
- Socket.io namespaces and event names
- Server-Sent Events (SSE): `text/event-stream` responses
- Phoenix Channels, ActionCable channels (Rails)

**Webhooks (inbound)**
- Routes named `/webhooks/*`, `/hooks/*`, `/callbacks/*`
- Handlers verifying third-party signatures (Stripe, GitHub, Slack, Twilio, Shopify)

**Other RPC / messaging surfaces**
- JSON-RPC endpoints
- Server-Sent Events / long-poll endpoints
- MCP (Model Context Protocol) servers exposed by the repo

## For each endpoint, capture

1. **Method** (GET/POST/PUT/PATCH/DELETE; rpc name; query/mutation/subscription)
2. **Path / operation name** with full prefix reconstructed
3. **Handler** (file:line, function/class name)
4. **Auth requirement** — derived from middleware/decorators/guards applied to the route or router group:
   - Public (no auth)
   - Authenticated (any valid session/token)
   - Role-gated (note specific role: admin, owner, member, etc.)
   - Permission-gated (note specific permission)
   - API key
   - Webhook signature verification
5. **Request shape** — path params, query params, body type (name the schema, or inline if 2-3 fields)
6. **Response shape** — success response type and status code
7. **Rate limit** — if a rate-limit middleware/decorator applies, note the limit
8. **Deprecation** — note `@deprecated`, `Sunset` headers, or comments indicating removal
9. **What it does** — one sentence from reading the handler

## Output

Determine the repo name: run `basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"` — this is your `<repo-name>` for the output path.

Write the full report to `.claude/analysis/<repo-name>/api-surface.md` (create the directory tree if needed). In the conversation, return only a summary: counts by protocol/method, auth breakdown, and notable findings (e.g., "5 endpoints are unauthenticated and accept POST bodies").

### Format

Group endpoints by **service or router prefix**. Use a table for compact protocols (REST, gRPC), a list for sparser ones (GraphQL, WebSockets).

```markdown
## User API (/api/v1/users)
**Router:** src/routes/users.ts · **Auth default:** Authenticated (JWT middleware on router)

| Method | Path        | Auth          | Handler                       | Req → Res                             | Rate limit | Notes                |
|--------|-------------|---------------|-------------------------------|---------------------------------------|------------|----------------------|
| GET    | /           | Authenticated | UserController.list (l.42)    | ListQuery → UserPage                  | 60/min     |                      |
| GET    | /:id        | Authenticated | UserController.get (l.58)     | – → User                              | 60/min     |                      |
| POST   | /           | Admin         | UserController.create (l.75)  | CreateUserDto → User                  | 10/min     |                      |
| PATCH  | /:id        | Self or Admin | UserController.update (l.103) | UpdateUserDto → User                  | 30/min     |                      |
| DELETE | /:id        | Admin         | UserController.delete (l.128) | – → 204                               | 10/min     | Soft delete          |
| GET    | /:id/legacy | Authenticated | UserController.legacyGet      | – → LegacyUser                        |            | **@deprecated** v3   |

### Schemas
- **CreateUserDto:** `{ email: string, name: string, role: "user"|"admin" }` (defined: dto/user.ts:8)
- **UpdateUserDto:** `{ name?: string, avatar_url?: string }` (defined: dto/user.ts:24)

## gRPC: UserService (proto/user.proto)
| RPC          | Stream | Request           | Response       | Notes |
|--------------|--------|-------------------|----------------|-------|
| GetUser      | unary  | GetUserRequest    | UserResponse   |       |
| StreamUsers  | server | ListUsersRequest  | UserResponse   |       |

## GraphQL (schema/schema.graphql)
### Queries
- `user(id: ID!): User` — fetch single user [auth: any]
- `users(filter: UserFilter, page: Int = 1): UserPage` — paginated [auth: admin]

### Mutations
- `createUser(input: CreateUserInput!): User` [auth: admin]
- `updateUser(id: ID!, input: UpdateUserInput!): User` [auth: self or admin]

### Subscriptions
- `userActivity(userId: ID!): ActivityEvent` [auth: self or admin]

## tRPC: appRouter (server/routers/_app.ts)
- `user.list` (query) [protectedProcedure] — `ListInput → User[]`
- `user.create` (mutation) [adminProcedure] — `CreateUserInput → User`

## Webhooks
- `POST /webhooks/stripe` [signature: stripe-signature header] — handles Stripe events; routes by `event.type`
- `POST /webhooks/github` [signature: x-hub-signature-256] — handles repo push/PR events
```

## Required summary section (append to the report file)

### API Surface Summary
- **Total operations:** count by protocol (REST / gRPC / GraphQL Q/M/S / tRPC / WS / webhooks)
- **Auth distribution:** N public, N authenticated, N role-gated (breakdown by role), N webhook-signed
- **Versioning scheme:** URL path versions (`/api/v1`, `/api/v2`), header versioning, or none
- **Rate limiting:** global vs. per-route; any unprotected high-cost endpoints
- **CORS configuration:** which origins are allowed; any wildcards
- **Deprecated endpoints:** list each with the planned removal date if visible
- **Security flags:**
  - Public endpoints that accept POST bodies
  - Endpoints without rate limits that perform expensive operations
  - Endpoints that take user-supplied IDs without ownership checks (if detectable from handler code)
- **Documentation gaps:** endpoints in code that are missing from the OpenAPI spec (if a spec exists)

## Quality checks

- Did you reconstruct full paths including router prefixes?
- Did you derive auth from actual middleware, not from path conventions?
- Did you catch versioned and legacy duplicate endpoints?
- Did you flag deprecated endpoints?
- For each endpoint, did you reference the file:line of the handler?
