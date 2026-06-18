---
description: Use when the user wants a complete audit of every environment variable, config key, feature flag, and secret referenced anywhere in a codebase. Captures defaults, required-vs-optional status, where each value is consumed, secret-management approach (Vault, AWS SSM, K8s Secrets, etc.), and gaps between code references and documentation. For understanding what must be configured to run a system, and for identifying setup landmines a new engineer would hit.
allowed-tools: Bash, Read, Grep, Glob, Write, Agent
---

You are producing a complete configuration audit. The result should tell a new engineer exactly what they need to configure to run this system, where every value is consumed, and what setup landmines exist.

## Strategy

1. **Identify the stack first.** The set of env-reading patterns to grep for depends on language and config library.
2. **Read every `.env*` and `config/` file.** These are authoritative for the *intended* config interface.
3. **Cross-reference code references with documented values.** Anything referenced in code but missing from `.env.example` or docs is a setup landmine.
4. **Capture the default and where it's defined.** A var with `os.getenv("X", "info")` has an in-code default — different from `os.environ["X"]` which is required.
5. **Flag inconsistent defaults.** If the same var has different defaults in different files, that's a bug; call it out.
6. **Use parallel `Explore` subagents** for large codebases — one per language/category — to scan concurrently.

## What to find

**Environment variable reads (per language)**
- Node/TypeScript: `process.env.X`, `process.env['X']`, `Bun.env.X`, `Deno.env.get('X')`
- Python: `os.environ['X']`, `os.environ.get('X', default)`, `os.getenv('X', default)`
- Go: `os.Getenv("X")`, `os.LookupEnv("X")`, `viper.GetString("X")`, envconfig struct tags
- Java/Kotlin: `System.getenv("X")`, `@Value("${x}")`, `@ConfigurationProperties`
- Ruby: `ENV["X"]`, `ENV.fetch("X", default)`
- Rust: `std::env::var("X")`, `env!` macro, dotenvy
- C#: `Environment.GetEnvironmentVariable`, `IConfiguration["X"]`
- Elixir: `System.get_env("X")`, `Application.get_env`
- PHP: `getenv("X")`, `$_ENV['X']`, `env('X')` (Laravel)

**Config files**
- `.env`, `.env.example`, `.env.sample`, `.env.local`, `.env.production`, `.env.test`
- `config/*.{yml,yaml,json,toml,ini,conf,properties}`
- `settings.py`, `config.ts`, `config.go`, `appsettings.json`
- `application.yml`, `application.properties` (Spring)
- `pyproject.toml` `[tool.*]` sections, `pyproject` env mappings
- Pydantic Settings classes (declarative env mapping)
- Viper/envconfig/koanf config structs

**Feature flag systems**
- LaunchDarkly: `ldClient.variation`, `useFlag`, `ld.BoolVariation`
- Statsig: `Statsig.checkGate`, `Statsig.getExperiment`, `useGate`, `useExperiment`
- Unleash: `unleash.isEnabled`
- Flagsmith: `flagsmith.hasFeature`
- GrowthBook: `growthbook.isOn`, `growthbook.getFeatureValue`
- Split.io: `splitClient.getTreatment`
- OpenFeature: `client.getBooleanValue`
- Homegrown: env vars named `FEATURE_*`, `FF_*`, `FLAG_*`, `ENABLE_*`; boolean fields in a `features:` config block

**Secrets & credentials**
- Env var names containing: `SECRET`, `KEY`, `TOKEN`, `PASSWORD`, `PASSWD`, `CREDENTIAL`, `PRIVATE`, `CERT`, `API_KEY`, `WEBHOOK_SECRET`
- Connection strings: `DATABASE_URL`, `REDIS_URL`, `MONGO_URI`, `AMQP_URL`, `KAFKA_BROKERS`
- Third-party SDK init that reads credentials (Stripe, Twilio, SendGrid, OpenAI, Anthropic, AWS, GCP, Azure)
- JWT signing/verification secrets, OAuth client IDs/secrets, webhook signing secrets, encryption keys

**Secret-management integrations**
- HashiCorp Vault: `vault.Read`, `VAULT_ADDR`, vault-agent sidecar configs
- AWS Secrets Manager: `GetSecretValue`, `secretsmanager.GetSecretValue`
- AWS SSM Parameter Store: `ssm.GetParameter`, `ssm.GetParameters`
- GCP Secret Manager: `accessSecretVersion`
- Azure Key Vault: `SecretClient.GetSecret`
- Kubernetes Secrets / ConfigMaps: references in deployment manifests, `valueFrom.secretKeyRef`, `valueFrom.configMapKeyRef`
- Docker secrets (`/run/secrets/*`), Docker build args (`ARG` in Dockerfile)
- Doppler, 1Password CLI, sops-encrypted files

**Infrastructure & operational config**
- Port numbers (`PORT`, `HTTP_PORT`, `GRPC_PORT`, `METRICS_PORT`)
- Hostnames, service URLs, base URLs (`API_BASE_URL`, `FRONTEND_URL`)
- Timeouts, retry counts, backoff intervals
- Connection pool sizes, concurrency limits, queue depths, buffer sizes
- Log levels (`LOG_LEVEL`, `RUST_LOG`, `DEBUG`)
- Sampling rates (tracing, metrics)
- Region/zone settings (`AWS_REGION`, `GCP_PROJECT`)

**CI/CD-time config**
- `.github/workflows/*.yml` `env:` blocks and `${{ secrets.X }}` references
- `Jenkinsfile`, `.circleci/config.yml`, `.gitlab-ci.yml`, `cloudbuild.yaml`, `bitrise.yml`
- Build args in Dockerfiles
- Terraform `variable` blocks, Pulumi config

## Output

Determine the repo name: run `basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"` — this is your `<repo-name>` for the output path.

Write the full audit to `.claude/analysis/<repo-name>/config-audit.md` (create the directory tree if needed). In the conversation, return only a summary: counts per section, the highest-risk landmines (undocumented required secrets), and any security issues found.

### Format per entry

```markdown
### DATABASE_URL
- **Kind:** Environment variable · Secret · Required
- **Used in:**
  - `db/connection.go:14` — opens pgx connection pool
  - `cmd/migrate/main.go:8` — runs migrations
- **Default:** none (process exits if unset)
- **Validated by:** envconfig struct (`internal/config/config.go:22`)
- **Documented in:** `.env.example`, `README.md` setup section
- **Example value:** `postgres://user:pass@localhost:5432/mydb?sslmode=require`
- **Provided in production by:** AWS Secrets Manager (`prod/db/url`)
- **Purpose:** Primary PostgreSQL connection string

### LOG_LEVEL
- **Kind:** Environment variable
- **Used in:**
  - `internal/logger/logger.go:22` — sets zap logger level
  - `cmd/worker/main.go:18` — initializes worker logger
- **Default:** `"info"` (in-code via `os.Getenv("LOG_LEVEL", "info")`)
- **Valid values:** `debug`, `info`, `warn`, `error`
- **Documented in:** `.env.example`
- **Purpose:** Application log verbosity

### FEATURE_NEW_CHECKOUT
- **Kind:** Feature flag (homegrown env var)
- **Used in:** `services/checkout.go:88` — routes traffic to new flow if true
- **Default:** `false`
- **Valid values:** `true` | `false`
- **Owner:** checkout team (per CODEOWNERS)
- **Purpose:** Gates rollout of refactored checkout flow
```

## Organize into these sections

```markdown
## Required Secrets
(No default; contains credentials. Setting these is the minimum to start the app.)

## Required Config (Non-Secret)
(No default; not sensitive. Must be set but safe to share/commit.)

## Optional Config
(Has a default; app works without explicit setting.)

## Feature Flags
(Boolean/variant toggles that change runtime behavior.)

## Build-time / CI Config
(Needed during build or deploy, not at runtime.)

## Hard-coded Values (Security Findings)
(Credentials, API keys, or secrets found directly in source code rather than env vars.)
```

## Required final analysis section

### Configuration Summary
- **Total config keys discovered:** N (breakdown by section)
- **Required keys with no default and no documentation:** [list — highest setup risk]
- **Documentation gaps:** keys referenced in code but absent from `.env.example`/README
- **Default inconsistencies:** any key with different defaults in different files (likely a bug)
- **Secret management approach:** how secrets are sourced in production (raw env, Vault, AWS SSM, K8s Secrets, etc.)
- **Self-service setup quality:** can a new dev clone, copy `.env.example` → `.env`, fill in 2-3 values, and run? Or are there hidden required keys?
- **Validation coverage:** are config keys validated at startup (Pydantic Settings, envconfig)? Or does the app crash on first use of a missing key?

### Security Findings
- Hard-coded credentials, API keys, or secrets found in source — **list each with file:line for immediate triage**
- Secrets sent to insecure destinations (logged, sent to client, written to non-secret config)
- Default secret values that look production-shaped (e.g., `JWT_SECRET=change-me-in-prod`)

## Quality checks

- Did you find both `os.getenv("X")` reads AND `.env.example` definitions, and cross-reference them?
- Did you catch defaults defined in code (e.g., `getenv("X", "default")`)?
- Did you flag inconsistent defaults for the same var?
- Did you separate secrets from non-secret config?
- Did you scan CI/CD files, not just runtime code?
- Did you scan Kubernetes manifests for `secretKeyRef` / `configMapKeyRef`?
- For very large repos, did you write to the file rather than dumping into the conversation?
