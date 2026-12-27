# Test evidence

Environment: Ubuntu, PostgreSQL 16 (local), Node 26 (`/root/.hermes/tools/node-26.12.1-linux-x64/bin/node`),
test database `orchestrator_test` (guard enforced), `DISABLE_RATE_LIMIT=1`, mock adapters.

## Full suite

Command:

```bash
set -a && . ./.env && set +a && node node_modules/vitest/vitest.mjs run
```

Observed (2026-12-27):

```
 Test Files  6 passed (6)
      Tests  74 passed (74)
   Duration  99.77s
```

Per-file: `domain` 14 · `adapters` 26 · `integration/stack` 7 · `workflow` 8 · `api` 9 · `recovery` 10.

## Type-check and builds

| Gate | Command | Result |
| --- | --- | --- |
| TypeScript | `node node_modules/typescript/lib/tsc.js -p tsconfig.json --noEmit` | exit 0, no diagnostics |
| Server bundle | `npm run build` | `dist/server.js` 204.0kb, `dist/worker.js` 204.0kb (esbuild) |
| Web build | `cd web && npm run build` | success — 10 routes compiled and type-checked |
| Migrations | `node node_modules/prisma/build/index.js migrate deploy` | “No pending migrations to apply” |

## Live smoke (real HTTP + real worker + real PostgreSQL, mock adapters)

Server/worker started from source; owner bootstrapped via `src/scripts/bootstrap.ts`. Then
`.data/smoke.mjs` (labelled harness, not committed) ran:

```
login: ok
seed: roles + mock provider/model/agent/engine
project: cmy68lo1y0003o121j0p59ybi live-smoke-project
workflow started: cmy68lo3a0006o121dz2n1si3
run status after first phase: WAITING_APPROVAL stage: OWNER_APPROVAL
run status: COMPLETED stage: COMPLETED
{
  "finalRunStatus": "COMPLETED", "finalStage": "COMPLETED", "projectStatus": "COMPLETED",
  "milestoneCount": 2, "taskCount": 3, "reviews": 8, "approvalsDecided": 1,
  "costEstimatedUsd": 0.006653, "unknownPricing": 0, "auditEntries": 10,
  "stateKeys": ["github","taskIds","analysis","approval","degraded","deliveredAt","architecture","milestoneIds","requirements"],
  "error": null
}
last tasks: [{"title":"Implement increment 1","status":"DONE","error":null},
             {"title":"Implement increment 2","status":"DONE","error":null},
             {"title":"Document the delivered increments","status":"DONE","error":null}]
```

`.data/owner-credentials.txt` holds the smoke owner credential (gitignored, local only).

Health/readiness during the smoke:

```
GET /health -> {"status":"ok","uptimeSeconds":9,"version":"0.1.0"}
GET /ready  -> {"status":"ready","components":{"database":true,"worker":{"heartbeatFresh":true,"ageMs":8712,"workerId":"worker-2888458-1"}}}
```

Web (`next start -p 3000`): `/` 200, `/login` 200, `/registry` 200; HTML contains the dashboard title.

## Hermes CLI live probe (host, Hermes Agent v1.0.2)

- `hermes --version` → `Hermes Agent v1.0.2 (2026.9.24) · stable · local 750c82d8c6ea`.
- `hermes chat --query-file - --oneshot --format stream-json --in <ws> --max-turns 2 --run-budget 90
  --pass-session-id` → **exit 2**:
  `{"type":"system","subtype":"init",...}` then
  `{"type":"result","session_id":"","exit_code":2,"text":"","tokens":{"input":0,"output":0,"total":0,...},
  "error":"Unsupported gateway CLI options: --run-budget. ... use `agent.run_budget_seconds` in config.yaml"}`
- Without `--run-budget`, the one-shot session was accepted and produced a response
  (`gateway.log`: `response ready: platform=local ... api_calls=1 response=65 chars`), but the nested
  invocation was interrupted at the harness timeout because the shared Hermes gateway was busy with the
  interactive session running this build.
- Consequence: adapter no longer passes `--run-budget` by default; `parseResult` accepts the real `tokens`
  object; both covered by tests replicating the observed event shape.

## Not covered by live execution

Real Telegram Bot API delivery, real LLM provider calls from the Orchestrator, real GitHub branch/PR
delivery and Cloudroom dispatch — no credentials/deployment exist in this environment. Covered instead by
wire-level/mock tests and explicit failure semantics; see `docs/FINAL-ACCEPTANCE-REPORT.md`.
