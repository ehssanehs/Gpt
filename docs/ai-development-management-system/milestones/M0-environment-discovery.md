# M0 — Environment Discovery Report

- **Date:** 2026-12-27 (Asia/Tehran)
- **Scope:** read-only discovery of the host, the standalone Hermes installation, and the external integrations available to the Orchestrator.
- **Status:** COMPLETE
- **Constraints respected:** no changes to the existing Hermes configuration, no Cloudroom installation, no credential values recorded, no modification of unrelated services.

## 1. Host

| Item | Observed value |
| --- | --- |
| OS | Ubuntu 22.04.5 LTS (jammy), kernel 5.15.0-204-generic |
| CPU | 8 vCPU |
| Memory | 3.8 GiB total, ~1.8 GiB available |
| Disk | 97 GiB root volume, 46 GiB free (51 % used) |
| systemd | present, state `degraded` (unrelated units) |
| Firewall | no ufw/iptables rules surfaced by discovery |
| Listening ports | 22, 80, 443, 9090 (public); 5432, 3306, 3100 + several localhost ports (127.0.0.1) |
| Other services | Docker daemon active; many unrelated containers (beauty-platform, newmob, s3mock, redis, pgbouncer) — left untouched |

### Runtimes

| Tool | Version |
| --- | --- |
| Node.js | v26.12.1 |
| npm | 12.2.2 |
| pnpm | 12.15.0 |
| Python | 3.14.9 (Hermes bundled: /root/.hermes/tools/python-3.14.9+20261021-linux-x64) |
| Git | 2.34.1 |
| Docker | 29.1.3 |
| Docker Compose | v2.40.3 |
| PostgreSQL | 16.16 — server active on 127.0.0.1:5432 and unix socket; databases: `postgres`, `newmob` |
| Redis | not installed natively; `redis:8-alpine` image and running containers exist for other projects |
| GitHub CLI | `gh` authenticated as `ehssanehs` |

## 2. Standalone Hermes installation

- **Binary:** `/usr/local/lib/hermes-agent/.hermes/bin/hermes` (wrapper over the bundled Python 3.14).
- **Version:** Hermes Agent v1.0.2 (2026.9.24) · stable · local `750c82d8c6ea`.
- **Install dir:** `/usr/local/lib/hermes-agent`; config dir `/root/.hermes`.
- **Gateway:** running, Telegram platform connected, home chat `85499139`.
- **Configured model:** `model.default` is a plain string (`deepseek-v4.1-flash-free`), provider `opencode-zen`, OpenAI-compatible `chat_completions` mode. No OpenRouter dependency.
- **Provider list:** multiple independent providers (api.tokenrouter.com, OpenCode Zen, Hugging Face, Nous Portal, OpenRouter, api.apinex.bond, Codex subscription, router.bynara.id).
- **Not configured / absent:** Cloudroom (not installed, not referenced); no webapp listener configured (`webapp` empty); `gateway.api_server.max_concurrent_runs = 10` exists in config but no HTTP API listener is bound for this profile (gateway runs under its normal listener).
- **Existing user data:** `/root/.hermes/state.db` (SQLite), sessions mirror, skills; preserved untouched.
- **Model/provider configuration:** file `/root/.hermes/config.yaml`, read-only inspection only; the Orchestrator will maintain its own independent configuration and credentials.

### Verified integration surface

Hermes exposes a documented CLI with a non-interactive single-query mode:

```
hermes chat -q <query> --query-file <path> --oneshot --format stream-json \
  --model <id> --provider <name> [--in <dir>] [--max-turns N] \
  [--run-budget SECONDS] [--pass-session-id] [-Q]
```

- `--format stream-json` emits newline-delimited JSON events (implies quiet) for machine parsing.
- `--query-file -` reads the prompt from stdin with no shell interpretation (safe for arbitrary text).
- `--run-budget` provides a hard wall-clock ceiling; `--max-turns` caps tool iterations.
- `--pass-session-id` exposes the Hermes session id for traceability.
- `hermes send` can deliver messages without the gateway, but the Orchestrator owns its own notification path.
- Gateway HTTP/WS exists (`hermes gateway run --listen HOST:PORT`, `hermes gateway attach` tickets) but is an operator/webapp surface with ticket auth; the CLI is the least fragile officially supported contract for spawning tasks from another process.
- Concurrency behaviour is **not assumed**: the Orchestrator adapter will serialize Hermes runs per profile by default, record a concurrency limit, and treat `max_concurrent_runs` as operator-configurable.

## 3. GitHub

- `gh` CLI authenticated as `ehssanehs`; token scopes were not readable via `gh auth status` output (no scopes line) — live capability verified by successfully creating the dedicated repository.
- Dedicated repository created: **`ehssanehs/ai-development-orchestrator`** (private). Not reused from any unrelated product repository.
- Reporting repository: `ehssanehs/Gpt` exists locally at `/root/Gpt` with `docs/` structure; milestone reports will be published there under `docs/ai-development-management-system/` with `.sha256` companions.

## 4. Telegram

- Hermes has a Telegram bot configured for its own gateway (home chat `85499139`).
- The Orchestrator must own its own bot token (BotFather) — reusing the Hermes bot token would create polling contention and would couple the products. The Telegram adapter is therefore built to the Bot API contract and covered by mock tests; live activation is a documented owner action (provide `TELEGRAM_BOT_TOKEN` and authorised chat ids). No token reuse, no credential output.

## 5. Targets for the new product

- Working directory: `/root/ai-development-orchestrator` (dedicated).
- Database: new Postgres role `orchestrator` + databases `orchestrator_dev` and `orchestrator_test` on the local 5432 server. No existing database is touched.
- No port conflicts on candidate ports 4000 (API), 3000 (web), 9464 (metrics).

## 6. Risk register (initial)

| ID | Risk | Severity | Mitigation |
| --- | --- | --- | --- |
| R1 | 3.8 GiB RAM shared with other projects; Next.js build can be memory-heavy | HIGH | limit Node heap, build web with `NODE_OPTIONS=--max-old-space-size=1536`, avoid running production build together with tests |
| R2 | Hermes concurrency semantics unverified | HIGH | adapter serialises per-profile runs via configurable limit; verified with a real one-shot run during M5 |
| R3 | No dedicated Telegram bot token for the Orchestrator | MEDIUM | mock-tested Bot API adapter; owner action documented; notifications failure-isolated from workflow state |
| R4 | Shared Postgres instance | MEDIUM | dedicated role/databases, scoped privileges, no superuser use; connection pool limits |
| R5 | No native Redis; BullMQ would add a container dependency | MEDIUM | ADR-0006: durable Postgres-backed queue with `FOR UPDATE SKIP LOCKED`; Redis optional |
| R6 | Real provider credentials for the Orchestrator do not exist yet | MEDIUM | provider gateway fully tested with mock + wire-format fixtures; live activation via owner-provided keys, never copied from Hermes config |
| R7 | GitHub live mutations (PRs) require repo permissions | MEDIUM | GitHub adapter supports App and PAT auth; live read verified; write paths mock-tested, one live round-trip annotated in M12 |
| R8 | Prompt injection through repository content / issue text | HIGH | agent output and repo content treated as untrusted; tool permissions and approval policies enforced; secrets never passed to agent processes |

## 7. Repository plan

```
ai-development-orchestrator/
  docs/            product, architecture (+ADR), requirements, security, integrations,
                   workflows, operations, deployment, testing, milestones, reports
  prisma/          schema + migrations
  src/
    config/        env schema, config loading
    db/            Prisma client, repositories
    domain/        state machine, policies, role definitions, routing
    modules/       projects, tasks, workflow, memory, quality, cost, approvals, audit,
                   auth, backup, github, telegram
    adapters/
      providers/   provider-neutral gateway + openai-compatible, anthropic, gemini, mock
      agents/      coding-agent contract + hermes, claude-code, codex, mock
      engines/     execution contract + local, hermes-standalone, cloudroom(boundary), mock
    app.ts         Fastify application factory
    server.ts      API entrypoint
    worker.ts      durable worker entrypoint
  web/             Next.js admin UI
  tests/           unit / integration / e2e / recovery / concurrency
  deploy/          systemd units, backup + restore scripts, runbooks
  Dockerfile, docker-compose.yml, .env.example, CI workflow
```

## 8. Milestone roadmap

| Milestone | Scope | Gate |
| --- | --- | --- |
| M0 | Environment discovery | this report |
| M1 | Architecture & design docs (PRD, HLD, ADRs, schema, API contracts, adapter contracts, workflow, security, testing, deployment) | docs reviewed for accidental hard dependencies |
| M2 | Foundation: repo, config, Prisma, Fastify, worker, auth, logging, health, docker-compose | app boots, health green, unit tests pass |
| M3 | Projects, milestones, tasks, dependencies, state transitions, durable events, project memory | multi-project isolation tests |
| M4 | AI provider gateway + registries + cost/usage + health + fallback | provider independence demonstrated with ≥2 adapters |
| M5 | Coding agent registry + roles + Hermes adapter | agent replaceability + one verified Hermes CLI run (subject to cost approval) |
| M6 | Execution engine: local isolated, workspaces, timeouts, cancellation, recovery | isolation + timeout + cancel tests |
| M7 | AI workflow coordination (roles, remediation, delivery) | full mock workflow run |
| M8 | Quality, security, gates, audit, access control | gate + remediation tests |
| M9 | GitHub integration | live read + mocked write paths |
| M10 | Web UI + Telegram bot | UI build & API smoke; Telegram mock |
| M11 | Routing, budgets, recovery, reconciliation, deadlock detection | failure-injection tests |
| M12 | End-to-end validation | representative project workflow |
| M13 | Production readiness | compose config, monitoring, backup/restore, runbooks |
| M14 | Final delivery package | acceptance report |

## 9. Immediate assumptions (documented, non-critical)

- **A1:** Postgres-backed durable queue instead of Redis/BullMQ (ADR-0006).
- **A2:** Hermes adapter uses the documented CLI one-shot mode; the gateway HTTP/WS surface is not used for task dispatch.
- **A3:** The Orchestrator's own Telegram bot will be provisioned by the owner; until then the adapter is exercised against a mock Bot API.
- **A4:** The Orchestrator stores its own provider credentials encrypted with an application key; it never reads Hermes credentials.
- **A5:** Cloudroom is a future adapter boundary only and is not reported as integrated.

## 10. Next step

Proceed to M1 (architecture and design), then M2 foundation.
