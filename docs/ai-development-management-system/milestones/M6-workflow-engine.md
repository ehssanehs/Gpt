# M6 — Workflow Engine

Status: **Complete**

## Implemented
- Durable coordinator (`src/modules/workflow/coordinator.ts`): run creation with idempotency keys, stage
  claiming with optimistic version checks, validated transitions, pause/resume/cancel, event append,
  approvals lifecycle, job enqueue for the next stage (dedupe per run+stage).
- Stage graph (`src/domain/workflow/stages.ts`) and 17 handlers (`src/modules/workflow/steps.ts`) for
  NEW_PROJECT and CHANGE_REQUEST: analysis/requirements → architecture → planning/milestones → task
  creation → execution → independent review → remediation → verification → owner approval → delivery →
  documentation → completion. Degraded modes are explicit and recorded in run state (`degraded`).
- Approval records with payload snapshots; OWNER-only decisions; rejection aborts delivery.
- Bounded remediation loop with re-review; repeated failure ends in explicit FAILED, never success.
- Budget policy enforcement (per-run/per-project limits from project policy/settings).

## Verification
- `tests/workflow/workflow.test.ts` (8 E2E tests) — full NEW_PROJECT to delivery with approval; rejection
  path; remediation + re-review + finding resolution; repeated failure never marked success; pause/resume/
  cancel; budget policy; idempotent claim; idempotent run creation.
- Live smoke over HTTP + worker + Postgres: `NEW_PROJECT` run reached `OWNER_APPROVAL`, was approved and
  completed `COMPLETED` with 2 milestones, 3 tasks DONE, 8 reviews, 10 audit entries, estimated cost
  $0.006653, no unknown-pricing entries (mock adapters, dev database).
