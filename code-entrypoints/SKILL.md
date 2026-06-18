---
description: Use when the user wants to inventory every deployable, runnable process, or entrypoint in a codebase — services, APIs, workers, queue consumers, cron jobs, scheduled tasks, lambdas, serverless functions, CLI tools, scripts, and binaries. Produces a complete catalog of "what this system actually runs" for onboarding to an unfamiliar repo.
allowed-tools: Bash, Read, Grep, Glob, Write, Agent
---

You are performing a systematic, exhaustive scan to identify every deployable entrypoint in this codebase — every independently runnable process, service, job, or binary. Your goal is a complete inventory that a new engineer can use to understand what this system actually runs end-to-end.

## Strategy

1. **Detect the stack first.** Read package manifests (`package.json`, `go.mod`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `pom.xml`, `Gemfile`, `composer.json`, `mix.exs`) to identify languages and frameworks. The stack determines which patterns to grep for.
2. **Scan in parallel.** For broad scans, spawn an `Explore` agent for each category below to search concurrently — this is significantly faster on large repos than sequential greps.
3. **Read, don't just list.** For each candidate, open the file and confirm what it actually is. A `main()` in a test helper is not a service. A `Dockerfile` whose CMD is `["sleep", "infinity"]` is a dev shim, not a deployable.
4. **Deduplicate.** The same logical entrypoint often appears in multiple places (a binary defined in `cmd/api/main.go`, referenced in `Dockerfile`, run by `docker-compose.yml`, deployed via a Kubernetes `Deployment`). Catalog it once with all references.

## What to find

**Application servers & long-running processes**
- `main()` in Go, Java, Rust, C/C++, Kotlin (verify it starts a server/loop, not a test helper)
- Python `if __name__ == "__main__":` that starts servers, workers, or long-running loops
- Node/Bun/Deno server starts: `app.listen`, `server.listen`, `createServer`, `serve(`, `Bun.serve`
- Framework app entries: FastAPI `app = FastAPI()`, Flask `app = Flask()`, Express `app = express()`, NestJS `NestFactory.create`, Spring Boot `@SpringBootApplication`, Django `wsgi.py`/`asgi.py`, Phoenix `Endpoint`, Rails `config.ru`
- Hono, Elysia, h3, Hapi, Koa, Gin, Echo, Chi, Actix, Axum, Rocket server bootstrap

**Background workers & message consumers**
- Celery workers (`celery -A ... worker`, `@app.task`), Celery Beat schedulers
- Sidekiq, Resque, Bull, BullMQ, Bee-Queue workers
- Kafka consumers (`KafkaConsumer`, `consumer.subscribe`, `@KafkaListener`)
- RabbitMQ/AMQP consumers (`channel.consume`, `@RabbitListener`)
- AWS SQS pollers, GCP Pub/Sub subscribers, Azure Service Bus consumers
- gRPC server bootstrap, WebSocket server bootstrap, MQTT subscribers
- Temporal/Cadence workers, Airflow operators, Dagster jobs, Prefect flows

**Scheduled jobs & cron**
- Cron expressions in code or YAML (5-field or 6-field formats)
- Celery Beat schedules, APScheduler, node-cron, `node-schedule`, Quartz (Java)
- Kubernetes `CronJob` manifests
- GitHub Actions `schedule:` triggers (if they invoke app code, not just CI)
- Cloudflare Workers `crons`, Vercel cron config
- Rails `whenever` gem, Laravel `app/Console/Kernel.php` schedule

**Infrastructure & deployment manifests**
- `Dockerfile` — CMD and ENTRYPOINT directives (note the actual command, not just the image)
- `docker-compose.yml` / `docker-compose.*.yml` — every `services:` entry with its `command:` and depends_on
- Kubernetes: `Deployment`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob` kinds — extract name, image, command/args
- Helm `templates/` and `values.yaml`
- `Procfile`, `app.json` (Heroku/Render-style)
- `fly.toml`, `render.yaml`, `railway.toml`, `vercel.json`, `netlify.toml`, `app.yaml` (GAE), `serverless.yml`
- Terraform `aws_lambda_function`, `aws_ecs_service`, `google_cloud_run_service`, etc.
- AWS CDK / Pulumi / SST stacks that define services or functions
- Skaffold, Garden, Tilt configs

**Scripts & CLI binaries**
- `package.json` `scripts:` — start/serve/worker/dev/run entries (exclude pure build/lint/test)
- `Makefile` targets that run processes (not build steps)
- Shell scripts in `scripts/`, `bin/`, `cmd/` that are invocation entrypoints
- Python `console_scripts` in `setup.py`/`pyproject.toml`
- Click, Typer, Fire, argparse-based CLIs
- Go `cmd/<name>/` subdirectories — each is typically a separate binary
- Cobra/urfave-cli command definitions (Go)
- Rust binaries: `src/bin/*.rs` and `[[bin]]` in `Cargo.toml`
- Rake tasks (Ruby), Mix tasks (Elixir), Cargo subcommands
- Composer scripts (PHP), npm/pnpm/yarn workspace scripts

**Serverless & edge functions**
- AWS Lambda handlers (`exports.handler`, `def handler`, `func Handle`)
- GCP Cloud Functions / Cloud Run functions
- Azure Functions (`function.json` bindings)
- Vercel/Netlify `/api/*` and `functions/` files
- Cloudflare Workers (`addEventListener('fetch'`, `export default { fetch }`)
- Deno Deploy, Bun edge functions
- Supabase Edge Functions

**Desktop & mobile entrypoints (if applicable)**
- Tauri `src-tauri/src/main.rs`, Electron `main.js`
- iOS `AppDelegate`/`SceneDelegate`, Android `MainActivity`
- React Native `index.js` entry

## Output

Determine the repo name: run `basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"` — this is your `<repo-name>` for the output path.

Write the full report to `.claude/analysis/<repo-name>/code-entrypoints.md` (create the directory tree if needed). In the conversation, return only a brief summary: the counts per category and any surprising findings. The file should be persistent and easy to reference later.

Structure the report:

```markdown
# Entrypoints — <repo name>

Generated: <date>
Total entrypoints: N (X services, Y workers, Z jobs, ...)

## Services
### api-server
- **Type:** HTTP service
- **Entry:** cmd/api/main.go:1
- **Start:** `go run ./cmd/api` · `docker-compose up api` · K8s Deployment `api`
- **Image:** `myorg/api:<tag>` (Dockerfile.api)
- **Port:** 8080
- **Depends on:** Postgres, Redis
- **Does:** REST API for user-facing requests; mounts routes from internal/handlers/

## Workers
### payment-processor
- **Type:** Kafka consumer
- **Entry:** workers/payment_processor.py:42
- **Start:** `celery -A workers worker -Q payments`
- **Consumes:** Kafka topic `payments.requested`
- **Produces:** Kafka topic `payments.completed`; writes to `payments` table
- **Does:** Processes payment events; charges via Stripe API

## Cron Jobs
### nightly-billing
- **Type:** Cron (K8s CronJob)
- **Schedule:** `0 2 * * *` (02:00 UTC daily)
- **Entry:** cmd/billing/main.go:1
- **Manifest:** k8s/cron/billing.yaml
- **Does:** Aggregates usage and bills accounts

## Scripts & CLI Tools
## Serverless Functions
## Desktop / Mobile (if applicable)
```

## Quality checks before finishing

- Did you deduplicate? (Same entrypoint should appear once with all its references)
- Did you read each candidate, or just list filenames?
- Did you capture queue/topic dependencies for async workers?
- Did you skip dev-only/test-only entrypoints, or mark them clearly?
- If you found something ambiguous (could be an entrypoint, could be a library), include it with a `[?]` note.

Missing an entrypoint is worse than including an uncertain one.
