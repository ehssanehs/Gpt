# M4 — Agent Roles & Selection Service

Status: **Complete**

## Implemented
- 11 default role profiles (`src/domain/roles/defaults.ts`): product_manager, architect, planner, developer,
  reviewer, qa_engineer, security_reviewer, debugger, documentation, devops, release_manager — each with
  responsibilities, instructions, required capabilities, output format, acceptance criteria, retry/escalation
  policies and security restrictions. Seeded idempotently (`POST /api/v1/agent-roles/seed-defaults`).
- Selection Service (`src/modules/agents/selection.ts`): resolves provider → model → coding agent → engine
  for a role from DB rows only. Priority: role's preferred provider/model/agent/engine, then enabled entries
  matching required capabilities, then deterministic ordering. No vendor names in code.
- Routing preview endpoint `POST /api/v1/routing/preview` (what would be selected and why).

## Verification
- `tests/adapters/adapters.test.ts` — selection prefers role prefs, falls back to capability match, skips
  disabled rows, reports explicit errors when nothing matches.
- `tests/workflow` E2E — every executed task shows recorded agent/provider/model/engine.
