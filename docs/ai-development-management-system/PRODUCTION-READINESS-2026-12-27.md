# Production readiness — AI Development Orchestrator (v0.1.0)

- **Date:** 2026-12-27 (late), snapshot 22:45 UTC
- **Repo:** `ehssanehs/ai-development-orchestrator` (private), branch `main`, CI green
- **Host:** `/opt/ai-development-orchestrator`, systemd units, PostgreSQL 16 at 127.0.0.1:5432

## 1. What is running

| Unit | State | Bind / schedule |
| --- | --- | --- |
| `orchestrator-api` | enabled, active | 127.0.0.1:4000 (`/health`, `/ready`, `/metrics`) |
| `orchestrator-worker` | enabled, active | queue + Telegram long polling |
| `orchestrator-web` | enabled, active | 127.0.0.1:3000 |
| `orchestrator-backup.timer` | enabled, active | daily 02:30 UTC, `Persistent=true` |

Code at `/opt/ai-development-orchestrator` is an rsync of the working tree; `dist/server.js` and
`dist/worker.js` are rebuilt in place. Runtime configuration is `/etc/orchestrator/orchestrator.env`
(owner `orchestrator`, mode 600, `HOST=127.0.0.1`, `STEP_TIMEOUT_MS=900000`).

## 2. Verified on this host

| Check | Result |
| --- | --- |
| API readiness | `GET /ready` → `{"status":"ready","components":{"database":true,"worker":{"heartbeatFresh":true,...}}}` |
| Dashboard | `GET /` → 200 |
| Backup | `systemctl start orchestrator-backup.service` → dump 209K + matching `.sha256`, `pg_restore --list` shows `TABLE DATA` |
| Restore drill | restored the dump into a fresh database: 32 tables, 4 projects, `WorkflowRun` statuses matching the live database |
| Telegram | bot `@Orchest_ai_bot`, chat `85499139` linked to `owner@orchestrator.local`; `sendMessage` OK (message_id 3); `/status` command returns the run list |
| GitHub delivery | project `cmy6eimtp0003o1n0vn1d4bfw` → PAT integration on `ehssanehs/orchestrator-delivery-test`; the delivery step opened PR #1 (`https://github.com/ehssanehs/orchestrator-delivery-test/pull/1`), approval requested → APPROVED → run `COMPLETED` with a `delivery_report` artifact |
| Real provider | TokenRouter free model `deepseek/deepseek-v4.1-flash-1214-free` drove a full workflow: 11 planned tasks, 38 reviews, 3 quality-gate evaluations, 2 remediation cycles (one task each), final state `FAILED / QUALITY_GATE_FAILED` with reasons `BLOCKING_FINDINGS_OPEN, REVIEWS_FAILED`; 42 cost entries, 62,121 tokens in / 46,245 out, estimated USD 0 (free tier), no `STEP_TIMEOUT`, no duplicate `(runId, seq)` |
| CI | `.github/workflows/ci.yml` on push: type-check, migrate, build, full suite (90 tests), web build — **success** |

The `QUALITY_GATE_FAILED` outcome is the honest result for that stack: the workflow used the `mock` coding
engine, which produces no changed files or test evidence, and the gate refuses to pass without evidence. It is
not a crash: the run is bounded, the reason is recorded, and the event stream has no writes after the failure.

## 3. Defects found and fixed while bringing the system up

1. `STEP_TIMEOUT` on long task lists — the step budget was a fixed 180 s while review stages call the provider
   once per task. `STEP_TIMEOUT_MS` (default 900 s) is now configurable and a timeout aborts the step.
2. Timeout abandoned the step without cancelling it; concurrent advances collided on `workflowEvent.seq` and
   wrote events after `RUN_FAILED`. Event appends now lock the run row, reject a superseded claim version and
   reject writes on a terminal run; outcomes use version-guarded updates.
3. Remediation created one task per finding (2 planned tasks became 15). Now one remediation task per gate
   cycle; at the loop limit the run fails with `QUALITY_GATE_FAILED`.
4. A HARD dependency required `DONE`, which deadlocked dependency chains in IMPLEMENTATION because reviews run
   stage-wide after implementation. Dependencies are satisfied by `DONE` or `IN_REVIEW`.
5. Backup/restore passed Prisma connection strings to libpq (`invalid URI query parameter: "schema"`) and
   `restore.sh` gave `pg_restore` the database twice. Both fixed in `deploy/lib/pg-url.sh` + scripts.
6. `npm run build` invoked `node node_modules/esbuild/bin/esbuild`, which is a native binary after `npm ci` on
   Linux; it now calls the CLI through the npm script path.
7. Tests hardcoded `/root/...` for workspaces (EACCES on CI runners) and drained the queue without treating
   delayed jobs as due (timing-dependent failures). Both fixed; CI is green.

## 4. Remaining gaps before a *self-completed* delivery

1. **Coding agent.** With `mock` as the coding agent every review fails for lack of artifacts, so a live run
   can never reach delivery on its own. Register a real coding agent: the Hermes adapter is validated against
   Hermes v1.0.2 but a one-shot turn queues behind the host's interactive gateway (one gateway per host), so it
   needs a dedicated Hermes host/container; alternatively register a `cli-generic` agent with an argv template.
2. **Public exposure.** The API, worker and dashboard bind to loopback. Exposing the dashboard needs a reverse
   proxy with TLS (nginx/Caddy) and `WEB_ORIGIN`/`PUBLIC_URL` updated; the dashboard keeps its bearer token in
   `localStorage` (httpOnly cookie is the recommended hardening if it leaves a trusted network).
3. **Cloudroom** stays a declared boundary (`available: false`).
4. **Key custody.** Backup the `ORCHESTRATOR_ENCRYPTION_KEY` outside the host; provider keys in a dump are
   unreadable without it.

## 5. Status

The deployment, operations assets, CI, backup/restore and the external integrations (Telegram live, provider
live, GitHub delivery live) are working and evidenced. Gate level "production ready" is met for running the
system and its integrations; an unattended end-to-end delivery still depends on gap 1 (a real coding agent).
