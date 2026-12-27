# Final acceptance report — AI Development Management System (v0.1.0)

Date: 2026-12-27 · Repo: `ehssanehs/ai-development-orchestrator` (private) · Owner: Ehsan

## 1. Summary

A complete, self-hosted, multi-project AI Development Management System was built from zero and validated by
execution: requirements and architecture, PostgreSQL/Prisma foundation, Fastify API with auth/RBAC, a
provider gateway with multiple vendor adapters, DB-driven role/agent/model/engine selection, durable
workflow orchestration with approvals, quality gates and cost accounting, GitHub/Telegram integrations,
recovery/reconciliation, a Next.js dashboard, CI, container/systemd deployment assets and an operations
runbook.

Verification executed in this environment:

| Gate | Result |
| --- | --- |
| Type-check (`tsc --noEmit`) | clean |
| Tests (`vitest run`, 6 suites) | **74 / 74 passing**, 99.77s, PostgreSQL 16 |
| Server bundle (`npm run build`) | `dist/server.js` + `dist/worker.js` produced |
| Web build (`next build`) + `next start` | 10 routes built; `/`, `/login`, `/registry` → 200 |
| Prisma migrations | up to date |
| Live smoke (HTTP API + worker + Postgres, mock adapters) | full `NEW_PROJECT` run → `COMPLETED` after one owner approval |
| Readiness | `/health` 200, `/ready` ready with worker heartbeat, `/metrics` counters |
| Hermes CLI probe (v1.0.2) | flags/schema verified; two defects found and fixed |

## 2. Requirement → implementation → evidence

| Requirement area | Implementation | Evidence |
| --- | --- | --- |
| Multi-project management | Project/Milestone/Task/TaskDependency/ProjectMemory isolated by `projectId` | `tests/api` isolation test; live smoke project |
| Reproducible workflow | Durable coordinator + 17 stage handlers + event stream | `tests/workflow` (8 E2E), live smoke |
| Approvals (owner gate) | Approval rows, OWNER-only decide, rejection aborts delivery | `tests/workflow`, `tests/api`, live smoke |
| Independent review & remediation | Review/Finding, blocking severity gate, bounded remediation loop + re-review | `tests/workflow` remediation test, `tests/domain` gate test |
| Quality verification | Tests-run evidence recorded; missing evidence ≠ success | `tests/workflow` failure-path test |
| Providers (multi-vendor, no lock-in) | Registry + gateway with OpenAI-compatible/Anthropic/Gemini/OpenRouter/DeepSeek/self-hosted/mock | `tests/adapters` wire tests, `tests/integration` retry/fallback |
| Coding agents (no Hermes assumption) | Hermes (live-verified CLI), generic CLI, mock adapters | `tests/adapters`; live Hermes probe |
| Execution engines (no Cloudroom assumption) | Local engine (jail/env/timeout/cancel) + Cloudroom boundary (`available:false`) + mock | `tests/adapters` engine tests |
| Role profiles | 11 default roles seeded idempotently | `tests/domain`, `tests/adapters` selection |
| Selection from DB only | Selection Service + routing preview | `tests/adapters`, `docs/architecture/adr/0004,0005` |
| Cost accounting & budgets | Pricing registry with explicit unknown pricing, CostEntry, budget hard-block | `tests/integration`, `tests/workflow`, live smoke cost |
| Security | argon2/bcrypt passwords, JWT sessions, hashed API tokens, 4-role RBAC, ownership checks, zod, rate limits, timing-safe webhooks, AES-256-GCM secrets, key rotation script, audit log | `tests/api` RBAC/secrets, `tests/recovery` webhook checks |
| Durable queue without Redis | PostgreSQL queue with SKIP LOCKED, leases, dedupe, attempt accounting | `docs/architecture/adr/0006`, `tests/recovery` |
| Recovery | Lease recovery, orphan attempts, blocked dependencies, lost-run requeue, worker heartbeat | `tests/recovery` (10), live readiness |
| GitHub | REST client (App JWT or PAT), branch/PR/issue/status, webhook verification | `tests/recovery` wire tests |
| Telegram | Bot service, link codes, owner commands, notification rows without throwing | `tests/recovery` (fake Bot API shape), Telegram service tests |
| Web dashboard | Next.js 15 + React 19 + Tailwind 4, 10 routes | build + HTTP 200 checks |
| Operations | Docker compose (4 services + migrate profile), Dockerfiles, systemd units, backup/restore, runbook, key rotation, bootstrap script | files exist and reviewed; scripts syntax-checked |
| CI | GitHub Actions: Postgres service, migrate, typecheck, build, tests, web build | `.github/workflows/ci.yml` |
| Documentation | PRD, architecture (6 docs), 12 ADRs, security model, testing strategy, deployment strategy, integrations, runbook, deployment guide, M0–M14 reports, this report | `docs/` |

## 3. Defects found and fixed during validation

1. **Hermes adapter passed `--run-budget`** — rejected by Hermes v1.0.2 gateway
   (`Unsupported gateway CLI options: --run-budget`). Fixed: opt-in only (`passRunBudget: true`), wall-clock
   enforced by the engine timeout. Tests added.
2. **Hermes stream-json parser ignored the real `tokens` object** (`{input, output, total, cache_read}`) and
   could duplicate assistant + result text. Fixed: both usage conventions accepted; `result`/`final` text
   preferred. Test added with the observed event shape.
3. **Worker heartbeat only written while processing a job** — an idle healthy worker made `/ready` report
   `not_ready`. Fixed: heartbeat at start and every 15s; verified live (`/ready` → `ready`).

## 4. Honest limitations

- **Trusted-child isolation**: the local engine isolates processes (jail, env whitelist, process-group kill)
  but is not a kernel sandbox. Recommended: run the worker in a container for untrusted repositories.
- **No live validation of external services that require credentials not present here**: Telegram Bot API,
  a real LLM provider from inside the Orchestrator, GitHub write delivery, Cloudroom. Those paths have
  wire-level/mock coverage and explicit failure semantics (no fabricated success, no silent fallback).
- **Nested Hermes run inside the shared gateway** completed only after the interactive session yielded;
  a dedicated Hermes profile or a second gateway instance is the recommended deployment for parallel agent
  execution (documented in `docs/integrations/README.md`).
- **Web token storage**: bearer token in `localStorage`; httpOnly cookie session is a recommended hardening
  step if the dashboard is exposed beyond a trusted network.
- **Redis/BullMQ absence** is deliberate (ADR-0006): the queue is PostgreSQL-based with lease recovery.

## 5. Owner actions to close the live gaps

1. **Telegram**: create a bot with @BotFather → set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_WEBHOOK_SECRET`,
   register the webhook at `https://<api>/api/v1/telegram/webhook`, generate a link code from the dashboard
   and send `/link <code>` to the bot. Expected result: `/new`, `/approvals`, `/approve` operate live.
2. **Provider**: provide one API key (e.g. OpenRouter/OpenAI/Anthropic/Gemini) → register via
   `POST /api/v1/providers` with `apiKey` and a model → run a `NEW_PROJECT` workflow; expected result: real
   planning/analysis/review with recorded token usage and costs.
3. **GitHub**: either a GitHub App (id, private key, installation id) or a PAT plus a target repository
   `owner/name` on the project. Expected result: delivery stage creates a branch/PR instead of recording the
   "GitHub not configured" degradation.
4. **Cloudroom** (optional): if a Cloudroom deployment exists, register an execution engine of kind
   `cloudroom`; otherwise the boundary stays explicit.

## 6. Acceptance statement

All functional requirements in `docs/product/prd.md` that do not depend on credentials absent from this
environment are implemented and verified by executed tests and a live end-to-end smoke run. The four gaps in
§4 are external-credential/deployment dependencies, are documented with expected observable outcomes, and do
not rely on placeholders or fabricated results. The system is ready to deploy (compose or systemd) and to
be completed by the owner actions in §5.
