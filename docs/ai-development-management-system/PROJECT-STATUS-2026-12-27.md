# AI Development Orchestrator — Project Status Report

- **Date:** 2026-12-27 (Asia/Tehran), snapshot taken 21:31 UTC
- **Scope:** deployment state, repository state, first live end-to-end run on a free TokenRouter model, test suite state, outstanding defects.
- **Status:** deployed and running; live run reached the quality gate and failed on a step timeout. Not yet acceptable.

## 1. Runtime (systemd, this host)

| Service | State | Bind | Notes |
| --- | --- | --- | --- |
| `orchestrator-api` | active | 127.0.0.1:4000 | `/ready` → `{"status":"ready", ...}` |
| `orchestrator-worker` | active | 127.0.0.1:4000 | heartbeat fresh; Telegram long polling enabled |
| `orchestrator-web` | active | 127.0.0.1:3000 | `GET /` → 200 |

- Code deployed at `/opt/ai-development-orchestrator` (copy of the working tree), runtime env at `/etc/orchestrator/orchestrator.env` (owner `orchestrator`, mode 600).
- Node runtime installed at `/opt/node` (v26.12.1); unit files in `deploy/` are the installed source of truth.
- Worker restarted at 21:31 UTC after the bundle was rebuilt, so the running process contains the Telegram poller and the `STEP_TIMEOUT` path.

## 2. Repository state

- Working tree: `/root/ai-development-orchestrator`, branch `main`, HEAD `091c2e2`.
- No GitHub remote is configured; the private repository `ehssanehs/ai-development-orchestrator` does not exist yet (GraphQL: `Could not resolve to a Repository`).
- Uncommitted (local only): `deploy/orchestrator-api.service`, `deploy/orchestrator-worker.service`, `deploy/orchestrator-web.service`, `src/config/env.ts`, `src/worker.ts`, `src/modules/telegram/poller.ts`, `tests/setup.ts`, `tests/helpers.ts`, `tests/recovery/recovery.test.ts`.

## 3. First live run on a free TokenRouter model

Project `cmy6ah61l0003o13apke83xxl`, run `cmy6ah62p0006o13ar46vtex7`, model `deepseek/deepseek-v4.1-flash-1214-free` on provider `tokenrouter`.

- Stages reached and completed: request analysis, product requirements, architecture, milestone planning, task decomposition, agent/provider/engine selection, implementation, testing, independent review, security review, quality gate, remediation (×2).
- Output produced: 2 milestones, 15 tasks, 55 reviews, 106 workflow events.
- Token usage: 85 cost entries — TokenRouter 54 entries, 23,737 tokens in / 37,975 out; mock provider 13 entries; 18 entries with null provider (internal accounting). Estimated cost USD 0.0067, of which the TokenRouter share is 0 (free tier pricing).
- Outcome: `FAILED`, stage `FAILED`, error `{code: INTERNAL, class: UNKNOWN, message: STEP_TIMEOUT}` at 20:38:41 UTC, attempt 3 of 3.

## 4. Defects found by the live run

| # | Severity | Defect | Evidence |
| --- | --- | --- | --- |
| D1 | HIGH | The per-step timeout is a fixed 180 s (`withTimeout(step(ctx), this.deps.stepTimeoutMs ?? 180_000, 'STEP_TIMEOUT')` in `src/modules/workflow/coordinator.ts`), while `testing()` and `independentReview()` loop over every task in the project and call the provider once per task. With 15 tasks one step needs far more than 180 s, so TESTING and INDEPENDENT_REVIEW timed out on all three attempts and the run ended `FAILED`. | `workflowRun.error` STEP_TIMEOUT, attempt 3/3, retry jobs `retry:TESTING:*` and `retry:INDEPENDENT_REVIEW:*` |
| D2 | HIGH | `withTimeout` rejects but does not cancel the abandoned step: the original work keeps running, keeps calling the provider and keeps writing events, while the retry job starts the same stage again. Two advance executions for one run then allocate the same event sequence: Prisma logged `Unique constraint failed on the fields: (runId, seq)` at 20:35:41 UTC. | worker journal 20:35:41 `prisma:error`; retry job `wf:…:retry:INDEPENDENT_REVIEW:3:v25` created at the same second |
| D3 | MEDIUM | A run keeps mutating after it is terminal. `RUN_FAILED` is sequence 100 at 20:38:41 UTC; sequences 101–106 (20:38:53 – 20:40:17) are later `REVIEW_CREATED` events and two `STAGE_COMPLETED INDEPENDENT_REVIEW {tasks: 15}` events written by advance executions that were already in flight. | `workflowEvent` rows 100–106 |
| D4 | MEDIUM | Remediation amplification. The mock coding engine produces no changed files or test evidence, so every review returns FAIL with CRITICAL findings and remediation adds a task per finding: 2 planned tasks became 15 (13 remediation tasks). The loop bound exists, but the run then has to review 15 tasks, which is what pushes D1 over the timeout. | 13 `Remediate CRITICAL: …` tasks, 55 of 55 reviews FAIL |

## 5. Test suite

- `vitest run`: 6 files, 76 tests, all passing, 103 s.
- Two tests were failing before this session's fix because the developer's exported `.env` leaked into the test process: `tests/setup.ts` now scrubs messenger/VCS credentials, `tests/helpers.ts` declares them as `undefined` in `testEnv()`, and `src/config/env.ts` skips `dotenv` when `NODE_ENV=test` or `VITEST` is set.
- The uncommitted work adds two integration tests for the Telegram long-poll transport (`tests/recovery/recovery.test.ts`, from 10 to 12 cases); the recovery, concurrency, orphaned-attempt, blocked-dependency, lost-advance-job, cancellation and notification cases are already in the committed suite.

## 6. Integrations

- Telegram: bot token and webhook secret configured in the service env; long polling is active. `TelegramLink` has 0 rows, so no chat can issue owner commands until the first `/link <code>` from the owner account.
- GitHub delivery: a throwaway private repository `ehssanehs/orchestrator-delivery-test` exists with an initial commit (`8352658`) for the branch → commit → PR verification. No project has a `GithubIntegration` row yet and no PR has been created by the orchestrator.
- The orchestrator repository itself still has no remote.

## 7. Recommended next steps

1. Fix D1: make the step timeout configurable (`STEP_TIMEOUT_MS`) with a larger default, and stop running an unbounded number of provider calls inside one step; advance per task or size the budget against the task count.
2. Fix D2/D3: pass an `AbortSignal` into the provider calls and stop the step when the timeout fires; refuse to append events or write outcomes once the run is terminal; allocate the event sequence inside a transaction with a run row lock, or retry on unique violation.
3. D4: cap remediation at one remediation task per gate cycle and stop after N loops with an explicit `GATE_BLOCKED` error instead of growing the task list.
4. Commit the deployment and test-hermeticity changes on a branch, then create the private repository and push.
5. Finish the Telegram link and run the live GitHub delivery test on `orchestrator-delivery-test`.
