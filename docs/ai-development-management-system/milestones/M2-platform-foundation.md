# M2 — Platform Foundation

Status: **Complete**

## Implemented
- PostgreSQL 16 schema (`prisma/schema.prisma`, migration `0001_init`) with unique constraints for
  idempotency keys, dedupe keys, (provider, model) pairs, (task, attempt) pairs, role keys; indexes for queue
  claiming and project lookups.
- Fastify 5 API (`src/app.ts`) with plugins: CORS, rate-limit, raw-body preservation for webhooks, auth
  decorators (`requireAuth(role)`), zod validation, structured error handler (`{error:{code,message,details}}`),
  pino redaction of secrets, `/health`, `/ready`, `/metrics`.
- Runtime dependency graph (`createRuntime`) shared by API, worker and tests; validated env (`src/config/env.ts`).
- Domain utilities: state machines for tasks and workflow runs, approvals policy, cost/pricing formatting.
- Audit service (append-only), settings service, base repositories.

## Verification
- `tests/domain/domain.test.ts` (14 tests) — task transitions, cycle detection, stage graph, approval policy,
  pricing/unknown-pricing, role defaults.
- `tests/api/api.test.ts` — health/metrics endpoints, auth guards.
