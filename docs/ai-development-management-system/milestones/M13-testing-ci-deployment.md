# M13 — Testing, CI & Deployment Assets

Status: **Complete**

## Implemented
- Test suites (6 files, 74 tests, all passing in 99.77s on PostgreSQL 16):
  - `tests/domain/domain.test.ts` (14)
  - `tests/adapters/adapters.test.ts` (26)
  - `tests/integration/stack.test.ts` (7)
  - `tests/workflow/workflow.test.ts` (8)
  - `tests/api/api.test.ts` (9)
  - `tests/recovery/recovery.test.ts` (10)
  - Test DB safety guard: refuses to run unless the database name ends in `_test`.
- CI workflow `.github/workflows/ci.yml`: Postgres 16 service, migrate deploy, `tsc --noEmit`, `npm run build`,
  full vitest run, production dependency audit, plus a separate web build job.
- Deployment: multi-stage `Dockerfile` (non-root runtime, prisma client from build stage), `web/Dockerfile`,
  `docker-compose.yml` (postgres/api/worker/web + one-shot `migrate` profile), `.env.example`,
  `.dockerignore`, `deploy/orchestrator-api.service`, `deploy/orchestrator-worker.service`,
  `deploy/backup.sh`, `deploy/restore.sh`.
- Scripts: `src/scripts/bootstrap.ts`, `src/scripts/rotate-key.ts`.

## Verification
- Commands and output recorded in `docs/testing/test-evidence.md`.
- `npm run build` → `dist/server.js` + `dist/worker.js` produced (esbuild, external packages).
