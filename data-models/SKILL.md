---
description: Use when the user wants a complete catalog of every data model, schema, class, interface, type definition, or struct in a codebase. Covers ORM models, API/serialization schemas, language type definitions, protobuf/avro messages, database migrations, and raw SQL schema. Produces a domain-grouped directory with fields, relationships, and a full entity-relationship map for onboarding to a new codebase.
allowed-tools: Bash, Read, Grep, Glob, Write, Agent
---

You are producing an exhaustive catalog of every data model, schema, and type definition in this codebase. The output should let a new engineer understand the entire domain model — what entities exist, what fields they have, how they relate, and where each lives — without reading any business logic.

## Strategy

1. **Identify the stack first.** Read package manifests to determine languages and ORMs/schema tools in use.
2. **Treat migrations and SQL files as authoritative for DB schema.** When code and migrations disagree, the migrations are usually correct. Catalog both, but note divergences.
3. **Distinguish entity classes from transport/utility classes.** Capture domain entities, ORM models, request/response DTOs, event payloads. Skip pure utility classes (loggers, clients, factories) — they aren't data models.
4. **Use parallel `Explore` subagents** for large codebases — one per category or major directory — to scan concurrently.
5. **Read each file to extract fields.** A filename list isn't a catalog; the user needs field-level detail.

## What to find

**Database schema (authoritative sources)**
- Migration files: Alembic (`alembic/versions/`), Django migrations, Rails `db/migrate/`, Flyway `V*.sql`, Liquibase, Prisma `migrations/`, Knex, golang-migrate, sqlx-cli, Diesel
- Raw SQL schema: `schema.sql`, `init.sql`, `*.ddl`, files containing `CREATE TABLE`
- Database introspection files (e.g., `schema.rb`, `structure.sql`)

**ORM models**
- Python: SQLAlchemy (`Base`, `DeclarativeBase`), Django (`models.Model`), Tortoise, Peewee, SQLModel
- TypeScript/JavaScript: Prisma `model` blocks, TypeORM `@Entity`, Mongoose `new Schema(`, Sequelize, MikroORM, Drizzle (`pgTable`, `mysqlTable`, `sqliteTable`), Kysely table definitions
- Go: GORM structs (with `gorm:` tags), Ent schemas, SQLBoiler models, sqlc-generated structs
- Java/Kotlin: JPA/Hibernate `@Entity`, Spring Data `@Document`, Exposed table objects
- Ruby: ActiveRecord (`ApplicationRecord` subclasses), Sequel models
- Rust: Diesel `table!` and `#[derive(Queryable)]`, SeaORM entities, sqlx structs
- C#: EF Core `DbSet<T>` and entity classes
- Elixir: Ecto schemas (`use Ecto.Schema`)
- PHP: Eloquent (Laravel), Doctrine entities

**API & serialization schemas**
- Pydantic (`BaseModel`), Marshmallow, attrs, dataclasses with `@dataclass`
- Zod (`z.object`), Yup, Joi, io-ts, Valibot, ArkType, Effect Schema
- JSON Schema files, OpenAPI/Swagger schema sections
- GraphQL SDL (`type`, `input`, `interface`, `union`, `enum`)
- Protobuf (`message`, `enum`, `service` definitions)
- Avro `.avsc`, Thrift `.thrift`
- FlatBuffers, Cap'n Proto

**Language-level type definitions**
- TypeScript: `interface`, `type` aliases for object shapes, `enum`
- Go: `struct` and `interface` types (especially in `models/`, `types/`, `domain/`, `entities/`)
- Rust: `struct`, `enum`, `trait` (data-shape traits)
- Java/Kotlin: `data class`, `record`, sealed classes
- C#: `record`, `class`, `struct` in model/domain namespaces
- Python: `@dataclass`, `TypedDict`, `NamedTuple`, Pydantic models
- Swift: `struct`, `class`, `protocol` (data-shape protocols)

**Event & message schemas**
- Kafka/AVRO schemas, CloudEvents definitions
- Internal event classes (often suffixed `Event`, `Message`, `Command`)
- Webhook payload types (Stripe events, GitHub events, etc.)

**Config & contract types**
- Settings classes (Pydantic Settings, Viper structs, config dataclasses)
- DTOs at service boundaries (often in `dto/`, `contracts/`, `api/v1/types/`)

## Output

Determine the repo name: run `basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"` — this is your `<repo-name>` for the output path.

Write the full catalog to `.claude/analysis/<repo-name>/data-models.md` (create the directory tree if needed). In the conversation, return only a summary: total model count, count per category, and any notable findings (e.g., "auth domain has both DB models and DTOs that diverge").

### Format per model

```markdown
### Order
- **File:** internal/models/order.go:24
- **Kind:** GORM model (DB-backed)
- **Table:** orders
- **Represents:** A customer's purchase commitment, from creation through fulfillment.
- **Fields:**
  - `id` uuid (PK, auto)
  - `user_id` uuid (FK → users.id, NOT NULL)
  - `status` enum (`pending`, `paid`, `shipped`, `cancelled`)
  - `total_cents` int (NOT NULL)
  - `currency` char(3) default `"USD"`
  - `created_at`, `updated_at` timestamptz (auto)
  - `deleted_at` timestamptz (soft delete via gorm)
- **Relationships:**
  - belongs_to: User (via user_id)
  - has_many: OrderItem (via order_id)
  - has_one: Payment
- **Indexes:** (user_id, created_at DESC); (status) partial WHERE deleted_at IS NULL
- **Used by:** services/order.go, handlers/order_handler.go, workers/fulfillment.go
- **Notes:** Migration 20240312 added `currency`. Schema in models/ matches current migration state.
```

## Organize by domain

Group related entities (User domain, Order domain, Payment domain, Auth domain, Catalog domain). If domain boundaries are unclear, group by service or top-level package. Within each domain, list:
- **Core entities** (DB-backed, persistent)
- **Value objects** (immutable data carriers, no identity)
- **DTOs** (transport-only, API request/response shapes)
- **Event payloads** (messages on queues/topics)

This separation matters: the user cares most about core entities; DTOs are interchangeable plumbing.

## Required sections after the catalog

### Entity Relationship Map

Use this notation:
- `A 1—* B` for "A has many B"
- `A *—* B` for many-to-many
- `A 1—1 B` for one-to-one
- `A —> B` for "A references B (foreign key)"

Example:
```
User 1—* Order 1—* OrderItem *—1 Product
                └─ 1—1 Payment —> StripeCharge (external)
User 1—* Address
User *—* Role (via UserRole join table)
```

### Type Hierarchy

Inheritance chains and interface implementations:
```
BaseEntity (abstract)
  ├── User
  ├── Product
  └── Order
      └── SubscriptionOrder
```

### External Contract Models

Models that mirror external systems (third-party API responses, webhook payloads). Flag these — they should not be modified freely since they're shaped by an external contract.

### Schema/Code Divergences

Any case where the migrations and the ORM code disagree on shape. These are bugs waiting to bite.

### Uncategorized

Anything you found but couldn't confidently classify. Include rather than omit.

## Quality checks

- Did you read the migrations, not just the model code?
- Did you separate domain entities from DTOs?
- Did you capture indexes and constraints, not just columns?
- For each model, did you list at least one consumer (where it's used)?
- For very large catalogs (>50 models), did you write to the file rather than to the conversation?
