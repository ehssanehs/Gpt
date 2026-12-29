# AI Development Management Orchestrator — Current State, Failure Analysis & Independent Review Handoff

- **Report date:** 2026-12-29 (UTC)
- **Prepared for:** independent review by ChatGPT (project supervisor / architecture reviewer / completion advisor)
- **Repository:** `/root/ai-development-orchestrator` — `https://github.com/ehssanehs/ai-development-orchestrator.git`
- **Branch / HEAD:** `main` @ `413bb6dce4796c79678c4eeab9febe904df31190` (2026-12-29 00:03:50 UTC), 27 commits, working tree clean (no modified/untracked files at report time)
- **Deployment:** `/opt/ai-development-orchestrator` (systemd), PostgreSQL 16
- **Scope:** investigation and diagnosis only. No code was modified, no migration/restart/deploy was run, no commit or push was performed, and no paid provider call was made for this report. All provider/agent actions referenced below are historical database/log records.

---

## 0. Methodology and verification rules used

Everything below is separated by evidence type:

| Tag | Meaning |
|---|---|
| **[VERIFIED]** | Read directly during this investigation from the repository, running services, or database. |
| **[CODE]** | Conclusion derived by reading the current source code. |
| **[RUNTIME]** | Observed in the production database, systemd logs, or live API/HTTP checks. |
| **[HYPOTHESIS]** | Plausible explanation not yet proven; listed with what evidence would confirm it. |
| **[UNKNOWN]** | Could not be determined safely or the data does not exist. |

Secrets were never printed. Config values are reported as **name + present/absent (+ length class where useful)** only.

### 0.1 Commands used (read-only)

```bash
# inventory
git status --short; git log --oneline -8; git remote -v; git branch --show-current
uname -a; node -v; npm -v; psql --version; uptime; free -h; nproc; df -h /
systemctl list-units --type=service --state=running | grep -Ei "orchestr|postgres|redis|nginx|hermes"
systemctl cat orchestrator-api orchestrator-worker orchestrator-web
ss -ltnp; ps -eo user,pid,etime,rss,cmd --sort=-rss | grep -E "orchestr|node|hermes|postgres"
cut -d= -f1 /etc/orchestrator/orchestrator.env            # variable NAMES only
awk -F= '/^TELEGRAM_POLLING=|^WORKER_CONCURRENCY=|.../{print $1"="$2}' /etc/orchestrator/orchestrator.env
ls -la /etc/orchestrator /var/lib/orchestrator /var/lib/orchestrator/hermes-home

# code inventory
find src -name "*.ts" | xargs wc -l; find tests -name "*.ts" | xargs wc -l
grep -rhoE "app\.(get|post|patch|put|delete)\('[^']+'" src/routes/*.ts
grep -n "jobTimeoutMs ?? 15" src/worker/worker.ts  etc.   # line references in Appendix A

# runtime / DB (read-only Prisma scripts)
# runs, tasks, attempts, reviews, findings, costs, artifacts, jobs, workspaces
# workflowEvent timeline for run cmy7srby90006o1pf878p4fvy
journalctl -u orchestrator-worker --since "2026-12-28 21:36" --until "2026-12-28 23:45" --no-pager
curl -s -m 5 http://127.0.0.1:4000/ready

# tests (separate database orchestrator_test, see §0.2)
npx vitest run --reporter=basic > /root/.hermes/cache/scratch/orchestrator-tests.log 2>&1
```

### 0.2 Tests were executed against an isolated database

`.env.test` points `DATABASE_URL`/`TEST_DATABASE_URL` at `orchestrator_test` (see `tests/setup.ts`); every test truncates only that database (`resetDb()` in `tests/helpers.ts`). The production database `orchestrator_dev` and the running services were untouched.

---

## 1. Executive summary

The Orchestrator is a **substantial, well-structured single-repository TypeScript system** (11.7k LOC backend, 3.3k LOC tests, 1.2k LOC Next.js dashboard) that implements the full intended workflow end to end: project intake → requirements → architecture → milestones → task decomposition → agent/provider/engine selection → implementation by a real Hermes coding agent → tests/reviews/security review → quality gate → remediation loops → GitHub PR (optional) → owner approval → delivery report. Providers, models, roles, agents and engines are **database-driven and configurable without code changes**; secrets are AES-GCM encrypted; a Postgres-backed durable job queue with `FOR UPDATE SKIP LOCKED`, optimistic workflow claims and a periodic reconciliation sweep exist.

**However, no real (non-mock) project has ever reached `COMPLETED`.** Of 18 workflow runs recorded in the database: 2 COMPLETED (both early mock/smoke runs), 14 FAILED, 1 CANCELLED, and 1 RUNNING (a new run started 00:07 UTC today, immediately before this investigation).

All 14 real failures end the same way: after several hours of real work with real OpenRouter models, the run stops with:

```
QUALITY_GATE_FAILED — "Quality gate failed: BLOCKING_FINDINGS_OPEN, REVIEWS_FAILED"
```

(or `REMEDIATION_EXHAUSTED` in two earlier runs). The orchestrator is **not crashing and not losing data**; the run terminates intentionally because the **quality gate never passes**. The immediate, confirmed mechanism is:

1. The coding agent does substantial, real work in a seeded workspace and reports success with a written summary that includes verification transcripts (e.g. `make verify` → exit 0, ruff/mypy output).
2. The independent reviewers (CODE/QA/SECURITY, run by `qwen/qwen4-35b-a3b`) fail the task whenever a claim is not backed by **recorded evidence artifacts**.
3. The evidence recorder (`collectTestEvidence`, plus the Hermes stream parser's `TEST_COMMAND` regex) only recognises a narrow set of commands (`npm test`, `pytest`, `unittest`, …). A composite command such as **`make verify`** and standalone `ruff`/`mypy`/`audit` runs are **not** recorded as `test_run` evidence.
4. The remediation loop therefore produces new remediation tasks that the agent fixes, but the same evidence-recording gap persists (and each remediation task is itself reviewed, generating fresh findings). Blocking findings per gate cycle in the latest failed run: **31 → 7 → 4 → 5 → 6 → 4 → 8** — it oscillates instead of converging.
5. After the configured loop bound (6; previously 2 and 4), the gate fails the run with `QUALITY_GATE_FAILED`.

**Secondary confirmed contributors:** no per-project `Budget` row exists, so cost enforcement is a **no-op** (§9.5); the worker's per-job timeout is 15 minutes (`src/worker/worker.ts:97`) while a task's agent timeout is 30 minutes (`prisma/schema.prisma:287`) — this caused 3 real job timeouts (`Job … timed out`) in the logs; `WORKER_CONCURRENCY` is declared but **never used**, so implementation is fully sequential (85 min for 27 tasks in the last failed run). The gate also treats a finding as resolved as soon as its remediation task reaches `IN_REVIEW` (i.e. before the remediation work itself is reviewed).

**Bottom line for the supervisor:** the architecture is sound and largely implemented; the system is currently blocked by an **evidence/verification loop design problem** rather than by a crash or by missing core features. Fixing the evidence capture + remediation convergence (and the queue/budget mismatches) is the shortest path to a first genuinely autonomous, multi-hour completion.

---

## 2. Current environment and project inventory

### 2.1 Repository

| Item | Value |
|---|---|
| Path | `/root/ai-development-orchestrator` |
| Remote | `https://github.com/ehssanehs/ai-development-orchestrator.git` (private repo; `origin`) |
| Branch | `main` |
| HEAD | `413bb6dce4796c79678c4eeab9febe904df31190` — "feat(executions): require real delivery (workspace change or passing test) before an attempt counts as SUCCEEDED" (2026-12-29 00:03:50 UTC) |
| Commits | 27 |
| Working tree | clean (0 modified, 0 untracked) |
| Backend | 66 `.ts` files in `src/`, 11,728 lines |
| Tests | 14 test files, 3,280 lines |
| Web UI | Next.js app in `web/` (1,183 lines TS/TSX across `app/`, `components/`, `lib/`) |
| Docs | `docs/` (architecture, deployment, integrations, milestones, operations, product, requirements, reports, security, testing, workflows) + `CHANGELOG.md`, `README.md`, `SECURITY.md`, `AGENTS.md` |

### 2.2 Project structure (relevant modules)

```
src/
  server.ts, worker.ts, runtime.ts, config/env.ts
  routes/            registry.ts, auth.ts, projects.ts, tasks.ts, workflow*.ts,
                     operations.ts, system.ts, approvals.ts, billing/costs.ts ...
  domain/            approvals/, cost/, quality/gate.ts, roles/, routing/,
                     tasks/state.ts, workflow/stages.ts
  adapters/
    providers/       openaiCompatible.ts (also openrouter, openai, deepseek,
                     self-hosted, custom), anthropic.ts, gemini.ts, mock.ts
    agents/          hermes.ts, cliGeneric.ts, mock.ts, contracts.ts
    engines/         local.ts (real subprocess), cloudroom.ts, mock.ts
  modules/
    auth/            service.ts (sessions, API tokens, RBAC)
    providers/       gateway.ts (retry/fallback/cost)
    agents/          selection.ts (capability-based routing)
    executions/      executor.ts, evidence.ts
    workflow/        coordinator.ts, steps.ts (all stages), types.ts
    recovery/        reconcile.ts
    memory/, costs/, audit/, notifications/, github/, telegram/
  observability/     logging, metrics, otel hooks
  db/                queue.ts (Postgres job queue), client.ts
prisma/              schema.prisma (736 lines; 20 models, 17 enums), migrations/
web/                 Next.js dashboard (9 pages: login, projects, project detail,
                     executions, reviews, approvals, costs, registry, settings)
tests/               unit / api / adapters / workflow / recovery / integration
deploy/              scripts (backup.sh etc.)
```

### 2.3 Operating system, runtime, resources, deployment

| Item | Value |
|---|---|
| OS | Ubuntu 22.04.5 LTS, Linux 5.15.0-208-generic x86_64 |
| Node | v26.12.1 (npm 11.20.0); app runtime `/opt/node/bin/node` |
| Database | PostgreSQL 16.16 (systemd `postgresql@16-main`), localhost:5432, database `orchestrator_dev` |
| CPU / RAM / disk (at 00:08 UTC) | 8 vCPU · 3.8 GiB RAM (≈2.5 GiB available) · 97 GiB disk, 56 GiB used (61%) · uptime 23h44m |
| Queue | **PostgreSQL-backed** own queue (`Job`/`JobExecution` tables). **No Redis, no BullMQ, no Docker/Compose running** (a `docker-compose.yml` exists in the repo but is not the active deployment) |
| Deployment | **systemd, native processes**, user `orchestrator` |
| Services running | `orchestrator-api.service` (node dist/server.js), `orchestrator-worker.service` (node dist/worker.js), `orchestrator-web.service` (next start -p 3000 -H 127.0.0.1), `postgresql@16-main.service`, `nginx.service` (serves unrelated sites; **no nginx site proxies the orchestrator**) |
| Listening ports (local) | 4000 API (127.0.0.1), 3000 web (127.0.0.1), 5432 Postgres, 9120 Hermes gateway (assistant install), 9749 codebase-memory MCP, 3306/33060 MySQL (other project), 80/443 nginx other vhosts, 22 ssh |
| Systemd hardening | `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome=true`, `PrivateTmp=true`, `ReadWritePaths=/var/lib/orchestrator`, `Restart=on-failure`, `RestartSec=5` |
| Working dirs | `/opt/ai-development-orchestrator` (API/worker), `/opt/ai-development-orchestrator/web` (Next), `/var/lib/orchestrator/{workspaces,artifacts,hermes-home}` |
| API/UI exposure | bound to loopback only; no public vhost in nginx for the orchestrator. Telegram works via **long polling** (`TELEGRAM_POLLING=true`) |

### 2.4 Configuration (names and status only — no values)

`/etc/orchestrator/orchestrator.env` (mode `600`, owner `orchestrator`) holds the API/worker environment:

| Variable | Status |
|---|---|
| `DATABASE_URL` | present |
| `ORCHESTRATOR_ENCRYPTION_KEY` | present (required, 32-byte base64) |
| `PORT` / `HOST` | `4000` / `127.0.0.1` |
| `NODE_ENV` / `LOG_LEVEL` | `production` / `info` |
| `PUBLIC_URL` / `WEB_ORIGIN` | `http://127.0.0.1:4000` / `http://127.0.0.1:3000` |
| `WORKSPACE_ROOT` / `ARTIFACT_ROOT` | present (`/var/lib/orchestrator/...`) |
| `WORKER_CONCURRENCY` | `2` — **declared in env schema but never read anywhere in code** |
| `WORKER_LEASE_SECONDS` | `120` |
| `RECONCILE_INTERVAL_SECONDS` | `30` |
| `STEP_TIMEOUT_MS` | `900000` (15 min per workflow step) |
| `BOOTSTRAP_TOKEN` | present (secret, 34 chars) |
| `GITHUB_TOKEN` | present (secret, 40 chars) |
| `TELEGRAM_BOT_TOKEN` | present (secret, 46 chars) |
| `TELEGRAM_WEBHOOK_SECRET` | present (secret, 32 chars) |
| `TELEGRAM_POLLING` | `true` |
| `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET` | **absent** (GitHub App auth unavailable; PAT mode only) |
| `TELEGRAM_ALLOWED_CHAT_IDS`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `DISABLE_RATE_LIMIT`, `LIVE_*_TESTS` | absent |

Hermes runtime environment for the coding agent: `/var/lib/orchestrator/hermes-home/.env` (mode `600`) contains provider keys such as `OPENROUTER_API_KEY`, `HERMES_CUSTOM_API_APINEX_BOND_API_KEY`, `HERMES_CUSTOM_API_TOKENROUTER_COM_API_KEY`, `HERMES_CUSTOM_ROUTER_BYNARA_ID_API_KEY`, `HF_TOKEN`, `BROWSERBASE_*`, `TERMINAL_TIMEOUT`, … (names only). **There is no `config.yaml` in `/var/lib/orchestrator/hermes-home`**; the orchestrator's Hermes invocations rely on explicit CLI flags (`--provider`, `--model`) plus this `.env`.

### 2.5 Hermes installation and how the Orchestrator talks to it

- Hermes is installed **independently on the server**: `/usr/local/lib/hermes-agent` (v1.1.1 / 2026.9.24 per root invocation; the orchestrator user sees a different version string `vunknown` from the same CLI path, likely because the CLI reports version from its install checkout), plus a long-running Hermes gateway process on 127.0.0.1:9120 (the assistant session's own gateway).
- The Orchestrator **does not use a Hermes HTTP/gateway API**. Its `HermesAgentAdapter` (`src/adapters/agents/hermes.ts`) spawns the CLI as a child process:
  `hermes chat --query-file - --oneshot --format stream-json --in <workspace> --max-turns <N> [--model <id>] [--provider <name>] --pass-session-id [--yolo]`, with `HERMES_HOME=/var/lib/orchestrator/hermes-home` in the environment and the task prompt on stdin.
- Output is a JSONL stream parsed tolerantly: texts, tool_use/tool_result records, token usage, `testsRun` (detected from shell commands matching a hard-coded regex, `src/adapters/agents/hermes.ts:197`), `changedFiles` (from file-tool inputs), and completion/turn-exit reason.

---

## 3. Architecture (as implemented)

### 3.1 Component diagram

```mermaid
flowchart TB
  subgraph Client
    UI[Next.js dashboard :3000]
    TG[Telegram bot long-poll]
  end
  subgraph API["Fastify API :4000 (systemd orchestrator-api)"]
    Auth[Auth: sessions + API tokens, RBAC VIEWER/OPERATOR/ADMIN/OWNER]
    Routes[REST /api/v1/*]
  end
  subgraph Worker["Worker (systemd orchestrator-worker)"]
    Loop[tick loop: claimNextJob FOR UPDATE SKIP LOCKED]
    H1[workflow.advance]
    H2[task.execute]
    H3[system.reconcile every 30s]
    HB[(Setting worker.heartbeat)]
  end
  PG[(PostgreSQL 16: 20 models / 17 enums)]
  subgraph Orchestration
    Coord[WorkflowCoordinator: optimistic version claim, step timeout 900s]
    Steps[steps.ts: 16 stage handlers]
    Sel[SelectionService: role→provider/model/agent/engine by capability]
    Exec[TaskExecutor: budget preflight, workspace, agent run, evidence]
  end
  subgraph Adapters
    PA[Provider adapters: openai-compatible/openrouter/anthropic/gemini/mock]
    AA[Agent adapters: hermes / cliGeneric / mock]
    EA[Engine adapters: local (spawn subprocess) / cloudroom / mock]
  end
  subgraph External
    LLM[OpenRouter API]
    HermesCLI[Hermes CLI + HERMES_HOME]
    GH[GitHub REST API]
    TGA[Telegram Bot API]
    FS[(/var/lib/orchestrator/workspaces, artifacts)]
  end
  UI --> API
  TG --> API
  API --> PG
  API --> Coord
  Loop --> PG
  Loop --> H1 --> Coord --> Steps --> Sel
  Steps --> Exec --> AA
  Exec --> EA --> FS
  H2 --> Exec
  Steps --> PA --> LLM
  AA --> HermesCLI --> FS
  Steps --> GH
  Worker --> TGA
  HB --> PG
```

### 3.2 Workflow state machine (declared and enforced — `src/domain/workflow/stages.ts:4`)

```mermaid
stateDiagram-v2
  [*] --> REQUEST_ANALYSIS
  REQUEST_ANALYSIS --> PRODUCT_REQUIREMENTS
  PRODUCT_REQUIREMENTS --> ARCHITECTURE
  ARCHITECTURE --> MILESTONE_PLANNING
  MILESTONE_PLANNING --> TASK_DECOMPOSITION
  TASK_DECOMPOSITION --> AGENT_SELECTION
  AGENT_SELECTION --> PROVIDER_MODEL_SELECTION
  PROVIDER_MODEL_SELECTION --> ENGINE_SELECTION
  ENGINE_SELECTION --> IMPLEMENTATION
  IMPLEMENTATION --> TESTING
  IMPLEMENTATION --> REMEDIATION
  TESTING --> INDEPENDENT_REVIEW
  INDEPENDENT_REVIEW --> SECURITY_REVIEW
  SECURITY_REVIEW --> QUALITY_GATE
  QUALITY_GATE --> GITHUB_PULL_REQUEST : passed
  QUALITY_GATE --> REMEDIATION : recoverable failures
  REMEDIATION --> IMPLEMENTATION
  GITHUB_PULL_REQUEST --> OWNER_APPROVAL
  OWNER_APPROVAL --> DELIVERY
  DELIVERY --> COMPLETED
  REQUEST_ANALYSIS --> FAILED
  PRODUCT_REQUIREMENTS --> FAILED
  ARCHITECTURE --> FAILED
  MILESTONE_PLANNING --> FAILED
  TASK_DECOMPOSITION --> FAILED
  AGENT_SELECTION --> FAILED
  PROVIDER_MODEL_SELECTION --> FAILED
  ENGINE_SELECTION --> FAILED
  IMPLEMENTATION --> FAILED
  TESTING --> FAILED
  INDEPENDENT_REVIEW --> FAILED
  SECURITY_REVIEW --> FAILED
  QUALITY_GATE --> FAILED
  REMEDIATION --> FAILED
  GITHUB_PULL_REQUEST --> FAILED
  OWNER_APPROVAL --> FAILED
  DELIVERY --> FAILED
  COMPLETED --> [*]
  FAILED --> [*]
```

Every transition is validated by `canTransitionWorkflow()`; illegal transitions fail the run with `INVALID_TRANSITION`; every advance is guarded by an optimistic `version` claim (`src/modules/workflow/coordinator.ts:125`) so concurrent `workflow.advance` jobs cannot double-advance. Each step runs under a 900 s abort timeout (`DEFAULT_STEP_TIMEOUT_MS`, `coordinator.ts:10`); a timeout aborts the step's emit channel and, for retryable classes, re-queues the same stage with backoff (up to `WorkflowRun.maxAttempts = 3`).

### 3.3 Major data entities (`prisma/schema.prisma`)

| Entity | Purpose | Key relations |
|---|---|---|
| `User`, `Session`, `ApiToken` | Auth (roles VIEWER/OPERATOR/ADMIN/OWNER), sessions (TTL default 7 days), hashed API tokens | User → Session/ApiToken |
| `Project` | Project record: name, slug, objective, policy JSON, repositoryUrl, defaultBranch, status, owner | owner, milestones, tasks, runs, memory, costs, budget, github |
| `Milestone` | Milestone plan per project | project |
| `Task` | Unit of work: role, description, acceptance criteria, status (`PENDING|READY|QUEUED|IN_PROGRESS|IN_REVIEW|DONE|FAILED|BLOCKED|CANCELLED`), retryCount/maxRetries(3), timeoutSeconds(1800), assignedAgentKey/providerKey/modelId/engineKey, parentTaskId (remediation), retryCount | project, milestone, dependencies, attempts, reviews, findings |
| `TaskDependency` | HARD/SOFT dependency edges | task ↔ dependsOnTask |
| `TaskAttempt` | One execution: status (`RUNNING|SUCCEEDED|FAILED|CANCELLED|TIMED_OUT|ERROR|ORPHANED`), tokens, cost, errorClass/errorMessage, outputArtifact (summary), durationMs | task, reviews, artifacts, costs |
| `Artifact` | Recorded evidence: `changed_files`, `test_run`, `workspace_files`, `delivery_report`, `pull_request` | project/task/attempt |
| `WorkflowRun` / `WorkflowEvent` | Durable run state (`stage`, `status`, `attempt`, `maxAttempts`, `state` JSON incl. `remediationLoops`, `version`) and an ordered event log (`seq`) | project, approvals |
| `Approval` | DELIVERY (and sensitive-action) approvals: PENDING/APPROVED/REJECTED | run/project |
| `Provider`, `Model` | Registry: provider kind, baseUrl, AES-GCM encrypted API key, enabled; model caps (tools/structured output/streaming), context window, pricing, `pricingKnown` | provider → models |
| `AgentRole` | 11 built-in roles with instructions, required capabilities, preferred provider/model/agent/engine | — |
| `CodingAgent`, `ExecutionEngine` | Adapter registry rows with `config` JSON and `concurrencyLimit` | — |
| `Workspace` | Per-attempt workspace path, branch, status | project/task/attempt |
| `Review` | CODE/QA/SECURITY independent review: PASS/FAIL, summary, findings | task/attempt |
| `Finding` | Review finding: severity, title/detail, status OPEN/RESOLVED/ACCEPTED, `remediationTaskId` | review |
| `CostEntry`, `Budget` | per-call token/cost ledger (provider/model/role); optional project budget (limitUsd, daily/monthly, hardLimit, warningThreshold) | project |
| `MemoryEntry` | Project-scoped persistent memory (kinds OBJECTIVE, REQUIREMENT, ARCHITECTURE, DECISION, CONSTRAINT, FINDING, NOTE), hard-filtered by projectId | project |
| `GithubIntegration` | Per-project repo, branch, authMode (APP/PAT) | project |
| `TelegramLink`, `Notification`, `Job`, `JobExecution`, `Setting`, `AuditLog`, `IdempotencyRecord` | integrations, durable queue + executions, heartbeat setting, audit trail, idempotency | — |

### 3.4 Job queue and recovery (Postgres)

- `claimNextJob` uses `SELECT … FOR UPDATE SKIP LOCKED` with `leaseExpiresAt = now() + leaseSeconds`; a `JobExecution` row is written per attempt; `failJob` re-queues with exponential backoff while `attempts < maxAttempts`, else `DEAD` (`src/db/queue.ts`).
- Recovery (`src/modules/recovery/reconcile.ts:30`) every 30 s: expired leases → PENDING/DEAD; attempts stuck `RUNNING` beyond 2× lease → `ORPHANED` and task retried (retryCount < maxRetries) or FAILED; engine adapter reconcile (in-memory running executions); deadlock/cycle detection → `BLOCKED`; **active runs with no pending advance job are re-enqueued** so a restarted worker resumes the current stage.
- Worker heartbeat: `Setting` key `worker.heartbeat` updated every 15 s; `/ready` checks DB + heartbeat freshness (`src/routes/system.ts`).

### 3.5 API surface (route files under `src/routes/`)

Auth: `POST /api/v1/auth/bootstrap`, `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`, `POST/GET/DELETE /api/v1/api-tokens`.
Projects: `GET/POST /api/v1/projects`, `GET/PATCH/DELETE /api/v1/projects/:id`, `/milestones`, `/tasks`, `/workflows`, `/memory`, `/reviews`, `/executions`, `/policy`, `/budget`, `/cost-summary`, GitHub link/unlink.
Tasks: `GET/PATCH /api/v1/tasks/:id`, `POST /api/v1/tasks/:id/{transitions,dependencies,retry,cancel}`.
Workflows: `GET /api/v1/workflows/:id`, `GET /api/v1/workflows/:id/events`, `POST /api/v1/workflows/:id/{advance,pause,resume,cancel}`.
Reviews/Findings/Approvals: `POST /api/v1/reviews/:id/findings`, `POST /api/v1/findings/:id/resolve`, `GET /api/v1/approvals`, `POST /api/v1/approvals/:id/decide`.
Registry: providers (`/api/v1/providers` + models, check), models, agent-roles (+ `seed-defaults`), coding-agents (+ discover), execution-engines, `POST /api/v1/routing/preview`, `GET /api/v1/registry/status`.
Executions: `GET /api/v1/executions/:id`, `POST /api/v1/executions/:id/cancel`, `GET /api/v1/executions/:id` logs.
Costs/audit/users/settings/telegram: `/api/v1/costs/usage`, `GET /api/v1/audit`, `/api/v1/users`, `/api/v1/settings`, `POST /api/v1/telegram/link-code`, `POST /api/v1/webhooks/{telegram,github}`.
System: `GET /health`, `GET /ready`, `GET /metrics`, `GET /api/v1/system/status`.

---

## 4. Implementation inventory (verified vs claimed)

| Component | Classification | Evidence |
|---|---|---|
| Project registry & lifecycle (create, list, archive, policy, budget, status) | **Fully implemented and verified** | `src/modules/projects`, routes, API tests (9 pass) |
| Requirements analysis, architecture, milestones, task decomposition | **Fully implemented and verified (degraded fallback exists)** | `steps.ts` `requestAnalysis/productRequirements/architecture/milestonePlanning/taskDecomposition`; run events show real outputs in ~2 min |
| Task dependencies & state machine | **Verified** | `src/domain/tasks/state.ts`; `tests/workflow/dependency-chain.test.ts` (2) |
| Workflow orchestration / coordinator | **Verified** (claimed-optimistic, events, timeouts, retries) | `tests/workflow/workflow.test.ts` (8), `step-timeout.test.ts` (6) |
| Provider Gateway (OpenAI-compatible, OpenRouter, Anthropic, Gemini, mock) | **Implemented; OpenRouter exercised in real runs** | `src/modules/providers/gateway.ts`; real runs billed on OpenRouter models |
| Model & provider selection / routing (DB-driven, capability-based, preview, preferred per role) | **Verified** | `AgentRole.preferred*` columns; `tests/adapters/adapters.test.ts` (26); `routing/preview` endpoint |
| Model routing escalation (cheap→strong fallback) | **Partially implemented** — provider retry/fallback exists in gateway; per-role "escalation ladder" does not | gateway retry ×3; no escalation policy in `domain/routing` |
| Agent registry & roles (11 roles) | **Verified** | DB `agentRole` (11 rows), seeded defaults endpoint |
| Coding-agent adapters: Hermes (real), generic CLI, mock | **Implemented; Hermes verified end-to-end (real runs); CLI-generic unverified** | `src/adapters/agents/hermes.ts`; 345 lines; 33,000+ tokens per attempt |
| Provider-independent agent abstraction | **Implemented, but Hermes is the only enabled agent; adapter contract leaks Hermes-specific config (`hermesHome`, `passProvider`)** | `codingAgent` rows show only `hermes` enabled |
| Execution engine: local (real subprocess; detached, kill on timeout/cancel) | **Verified** | `src/adapters/engines/local.ts`; attempts ran up to 1004 s and were killed |
| Cloudroom / hermes-standalone / mock engines | **Stub / disabled** (not enabled in DB; `cloudroom.ts` is 61 lines) | DB `executionEngine` rows |
| Workspace & repository isolation | **Implemented**: per-attempt workspace path under `/var/lib/orchestrator/workspaces/<project>/<attempt>`, path-escape guards, workspaces seeded from last successful attempt (new, 8118319) | `executor.ts:77`, `local.ts` `resolveWorkspacePath/resolveInsideWorkspace` |
| Shell/filesystem/tool access | **Implemented by the agent CLI**: Hermes `--yolo` runs with real shell & filesystem tools; `HOME` = workspace; env sanitised (`SENSITIVE_ENV_PARTS`) | `local.ts:311` `buildEnv`; `hermes.ts` argv |
| Git/GitHub integration (PAT or App): PR creation, branch, webhook ingest | **Implemented; only 1 PR artifact ever created (early run); App auth unconfigured** | `src/modules/github/client.ts`; `githubIntegration` 1 row (`ehssanehs/orchestrator-delivery-test`, PAT); `GITHUB_TOKEN` present |
| Branch/PR management | **Partially verified**: PR step is skipped when no GitHub integration; PR body counts `DONE` tasks but runs reach the PR stage with tasks IN_REVIEW (see §9.6) | `steps.ts:1046` |
| Build/test/QA/security review | **Implemented and exercised in real runs — but review verdicts are model-judged and the main failure source** | 693 reviews in DB; real run totals: CODE 11/15, QA 12/25, SECURITY 20/1 |
| Agent-to-agent handoff / communication | **No direct agent-to-agent messaging**; handoff is via task state + `MemoryEntry` + attempt summaries quoted into reviewer prompts | `steps.ts` `runTaskReview` |
| Project memory & context | **Implemented** (project-scoped DB memory; keyword context bundle passed to agent; no embeddings/vector retrieval) | `src/modules/memory/service.ts`; `memoryEntry` 70 rows |
| Persistent execution state | **Implemented** (all state in Postgres; no in-memory-only workflow state; engine running map is in-memory but reconciled) | schema, `reconcile.ts` |
| Cost and token tracking | **Implemented** (per-call ledger, per-project summary); **budget enforcement is optional/no-op when no Budget row** | `costs/service.ts:118-121`; `budget` table is **empty** |
| Retry / timeout / cancellation / recovery | **Implemented, one mismatch**: worker job timeout 15 min vs task agent timeout 30 min; `WORKER_CONCURRENCY` unused; `withTimeout` does not kill a running handler | `worker.ts:97`, `worker/worker.ts`, `env.ts:29` |
| Web UI (Next.js) | **Implemented (9 pages); not exercised in this investigation** | `web/app/**` |
| Telegram bot (menu, /status, /projects, /runs, /cost, /approvals, /new, /cancel, /pause, /resume, callbacks) | **Implemented & unit/integration tested**; polling enabled on worker | `src/modules/telegram/*`; `tests/integration/telegram.test.ts` (5) |
| Authentication/authorization/approvals (RBAC, sessions, API tokens, approval gates for delivery & sensitive actions) | **Implemented and verified by API tests** | `api.test.ts`; `domain/approvals/policy.ts` |
| Logging, monitoring, audit, error reporting | **Implemented**: pino JSON logs → journald, `/metrics`, `/health`, `/ready`, `AuditLog` (3,723 rows); OpenTelemetry optional, **not configured**; no alerting | `src/observability`, `auditLog` count |
| Durable delivery report artifact | **Implemented** (`delivery` step writes `delivery_report` artifact) — **never produced by a real run**, only 2 mock runs | `steps.ts:1154`; artifact kinds show 2 `delivery_report` |
| End-to-end "first real completion" | **Not achieved** | 14 FAILED vs 2 COMPLETED (both mock) |

---

## 5. Provider, model and agent integration status

### 5.1 Active registry state (from DB, 00:12 UTC)

Providers (4): `openrouter` (**enabled**, kind `openrouter`, base `https://openrouter.ai/api/v1`, API key present encrypted), `apinex` (disabled, `openai-compatible`, `https://api.apinex.bond/v1`), `tokenrouter` (disabled, `openai-compatible`), `mock` (disabled).

Enabled models (6):

| Provider | Model | Tools | Structured output | Pricing (per 1M) |
|---|---|---|---|---|
| openrouter | `deepseek/deepseek-v4.1-flash-1214` | ✓ | ✓ | $0.02 in / $0.10 out |
| openrouter | `qwen/qwen4-35b-a3b` | ✓ | ✓ | $0.02 in / $0.15 out |
| openrouter | `deepseek/deepseek-v4-flash-0731` | ✓ | ✓ | $0.06 / $0.18 |
| openrouter | `qwen/qwen3-coder-30b-a3b-instruct` | ✓ | ✓ | $0.15 / $0.60 |
| apinex (provider disabled) | `deepseek-v4.1-flash-1214`, `glm-5.3-flash` | ✓ | ✓ | (models stay enabled while provider disabled) |

Role → provider/model (11 roles): `developer`, `debugging` → `openrouter / deepseek/deepseek-v4.1-flash-1214`; the other 9 (`product_manager`, `project_manager`, `architect`, `code_reviewer`, `qa_engineer`, `security_reviewer`, `documentation`, `release_manager`, `cost_analyst`) → `openrouter / qwen/qwen4-35b-a3b`.

Coding agents (5): `hermes` **enabled** (`command=/usr/local/lib/hermes-agent/venv/bin/hermes`, config `{yolo:true, maxTurns:60, hermesHome:/var/lib/orchestrator/hermes-home, passProvider:true, providerName:"openrouter"}`, concurrencyLimit 1); `claude-code`, `codex`, `opencode`, `mock-agent` disabled.

Execution engines (4): `local` **enabled**; `hermes-standalone`, `cloudroom`, `mock-engine` disabled.

### 5.2 Integration matrix

| Integration | Adapter path | Protocol / SDK | Auth (method only) | Streaming | Tools | Structured JSON | Context handling | Rate limits | Timeout | Retry | Error normalisation | Cost tracking | Tested with real provider? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OpenRouter (LLM planning/reviews) | `src/adapters/providers/openaiCompatible.ts` (`createOpenRouterAdapter`) | HTTPS fetch, OpenAI chat-completions wire format | Bearer from encrypted `Provider.apiKeyEnc` | yes (request.text/stream passthrough) | yes (`tools` passthrough) | yes (`responseFormat` json) | model `contextWindow` in registry; no client-side truncation | `checkRateLimit` per provider config + 429 `retryAfterMs` | `AbortSignal.timeout(120_000)` for completions (10 s for health checks) | gateway max 3 attempts, exponential backoff (`retryBaseMs` default 100) | `normalizeError` → classes (TRANSIENT/PERMANENT/RATE_LIMITED/AUTH/…) | per call `CostEntry` with pricingKnown | **yes — all 14 real runs** |
| Apinex / TokenRouter | same openai-compatible adapter | HTTPS fetch | Bearer encrypted key | yes | yes | yes | – | `checkRateLimit` | same | same | same | yes | **not in the latest runs**; earlier runs used Apinex (see history §8.6) |
| Anthropic / Gemini | `anthropic.ts`, `gemini.ts` | vendor REST via fetch | provider key | yes | yes | yes | – | – | 120 s | gateway | same | yes | **no** |
| Mock | `mock.ts` | in-process | n/a | n/a | n/a | n/a | – | – | – | – | – | – | tests only |
| **Hermes coding agent** | `src/adapters/agents/hermes.ts` (345 lines) | CLI process, JSONL stream-json | inherits `HERMES_HOME/.env` (`OPENROUTER_API_KEY` etc.); `--provider openrouter --model <id>` | yes (parsed per line) | yes (Hermes built-ins; `--yolo`) | Hermes produces final text; orchestrator expects JSON answers only for *review/plan* calls, not for agent runs | `--max-turns 60`, Hermes auto-compaction; `maxTurns` config | Hermes/OpenRouter errors surface as text/exit code | task `timeoutSeconds` (1800) kills the process; **worker job timeout 900 s (see §9.2)** | task retry up to `maxRetries` (3) creates a new attempt | `emptyResult`, turn-exit reason parsing | `usage` from stream `result` event | **yes — real runs used it** |
| Generic CLI agent | `cliGeneric.ts` | CLI | – | – | – | – | – | – | – | – | – | – | no (disabled) |
| Local engine | `src/adapters/engines/local.ts` | `child_process.spawn`, detached, shell:false | n/a | captures stdout/stderr to artifact logs | n/a | n/a | n/a | n/a | `timeoutSeconds`; SIGKILL at timeout | n/a | – | n/a | yes |
| GitHub | `src/modules/github/client.ts` | REST via fetch | PAT (`GITHUB_TOKEN`) or App JWT (not configured) | n/a | n/a | n/a | n/a | 20 s HTTP timeout | no retry | `GithubApiError` | n/a | 1 PR artifact from an early run |
| Telegram | `src/modules/telegram/service.ts`, `poller.ts` | Bot API via fetch (webhook or long-poll) | bot token; linked chats | n/a | n/a | n/a | n/a | Telegram 429 handled in poller | – | – | – | – | tested with mocked fetch; real bot configured |

### 5.3 Answers to the focused integration questions

- **Multiple providers independently?** Yes — provider/model are per-role preferences plus per-task assignment, and the gateway resolves any enabled provider by kind. In practice one provider is enabled at a time.
- **Is OpenRouter optional/required?** Optional at the architecture level (any registered provider of kind openai-compatible/anthropic/gemini works); **currently OpenRouter is the only enabled provider**, so it is effectively required for live runs.
- **Models changeable without workflow code?** Yes (DB rows + role preferences; `routing/preview` proves resolution).
- **Escalation from cheap to stronger model?** Not as a workflow policy; only provider-level retry. **Missing feature** for "cheap-model-first with escalation".
- **Provider failure → safe recovery or corrupted state?** Gateway retries 3×, normalises errors; a step-level transient error re-queues the stage (maxAttempts 3) and aborts the step's events; run state is version-guarded. This part is well designed.
- **Does the Orchestrator actually control Hermes?** Yes — as a child process CLI with explicit `--provider/--model`, `--in workspace`, `HERMES_HOME` env and stdin prompt; yes, verified end-to-end in real runs (33M+ input tokens across the last run are Hermes+provider traffic).
- **Is Hermes integration verified end-to-end?** Yes for invocation, streaming parse, usage, evidence; **no for guaranteed provider correctness** — the provider flag/model are passed explicitly and are tied to the OpenRouter provider key in `hermes-home/.env`.
- **Tied to a Hermes version/CLI?** Yes: the adapter hard-codes CLI flags of Hermes (`chat --query-file - --oneshot --format stream-json --pass-session-id --yolo --max-turns --model --provider`), documented from Hermes v1.0.2/v1.1.1 behaviour (see comment `hermes.ts:64-66`). Any CLI flag change breaks invocation (fail-fast).
- **Is the coding-agent abstraction truly agent-independent?** Contract-wise yes (`AgentTaskInput` → `AgentInvocation`), but config leaks Hermes specifics (`hermesHome`, `passProvider`, `yolo`, `maxTurns`); other agents are disabled placeholders.

### 5.4 Cost/model observations

- Latest failed run (2 h 04 m): **36,018,114 input tokens / 1,210,898 output tokens; estimated $0.8814** across 114 cost entries (all `openrouter`; qwen/deepseek). Cost per attempt is low in real terms but **there is no project budget row, so nothing caps it**.
- Cost entries for orchestrator-driven review/planning calls record `providerKey`/`modelId` (e.g. `openrouter/qwen/qwen4-35b-a3b`), but several entries show `providerKey=null, modelId=null` for developer/debugging roles — **evidence of inconsistent cost attribution for Hermes agent runs** (the executor calls `costs.record()` without provider/model in `executor.ts`). `cost-summary` therefore under-reports attribution by model.

---

## 6. End-to-end lifecycle — what actually runs, stage by stage

Trace of "OpenRouter Live Run my7srbwc" (the latest failed run) from the `WorkflowEvent` timeline:

| Stage | Module / step | Role/model | Persists | Gate to advance | On failure | Automatic / approval | Real artifacts? | Independently verified? |
|---|---|---|---|---|---|---|---|---|
| REQUEST_ANALYSIS | `requestAnalysis` (product_manager) | qwen-4-35b | `state.analysis`, `MemoryEntry(NOTE)` | valid JSON with keys | degraded fallback (deterministic) or fail | automatic | no | n/a |
| PRODUCT_REQUIREMENTS | `productRequirements` (product_manager) | qwen | `state.requirements`, memory REQUIREMENT | ≥1 requirement | degraded | automatic | no | n/a |
| ARCHITECTURE | `architecture` (architect) | qwen | `state.architecture`, memory ARCHITECTURE | valid JSON | degraded | automatic | no | n/a |
| MILESTONE_PLANNING | `milestonePlanning` (project_manager) | qwen | `Milestone` rows | ≥1 milestone | degraded | automatic | no | n/a |
| TASK_DECOMPOSITION | `taskDecomposition` (project_manager) | qwen | `Task` rows + dependencies, `state.taskIds` | ≥1 task | fail `PLANNING_FAILED` | automatic | no | n/a |
| AGENT_SELECTION | `agentSelection` | – | task `assignedAgentKey` | enabled agents exist | fail | automatic | no | registry-driven |
| PROVIDER_MODEL_SELECTION | `providerModelSelection` | – | task `providerKey`/`modelId` | enabled models exist | fail | automatic | no | capability check |
| ENGINE_SELECTION | `engineSelection` | – | task `engineKey` | enabled engines exist | fail | automatic | no | registry-driven |
| IMPLEMENTATION | `implementation` + `TaskExecutor` | developer/debugging → deepseek-v4.1 | `TaskAttempt`, `Workspace`, artifacts (`changed_files`, `test_run`, `workspace_files`), `CostEntry` | all tasks `DONE`/`IN_REVIEW` | failed tasks → remediation task/loop; agent retries up to 3 | automatic (approval not required) | **yes** — real Python project (routing layer, 340+ pytest tests, Makefile, docs) in the workspace; ~121 MB incl. pip cache | only via later reviews |
| TESTING | `testing` (QA review per task) | qa_engineer (qwen) | `Review(FAIL/PASS)`, `Finding` rows | — | continue | automatic | reads workspace excerpts | **partial** (evidence-strict) |
| INDEPENDENT_REVIEW | `independentReview` (CODE) | code_reviewer (qwen) | `Review`, `Finding` | — | continue | automatic | reads workspace excerpts | partial |
| SECURITY_REVIEW | `securityReview` (SECURITY) | security_reviewer (qwen) | `Review`, `Finding` | — | continue | automatic | partial | partial |
| QUALITY_GATE | `qualityGate` (`gate.ts`) | – | `QUALITY_GATE_EVALUATED` event, run state `gate` | all tasks done/review-complete; **no OPEN CRITICAL/HIGH findings**; required reviews PASS; budget not blocked | → REMEDIATION if recoverable, else FAIL `QUALITY_GATE_FAILED` | automatic | – | yes (deterministic rule engine) |
| REMEDIATION | `remediation` (debugging) | debugging (deepseek) | one remediation task per cycle, findings linked via `remediationTaskId` | remediation tasks run → loop back to IMPLEMENTATION | `REMEDIATION_EXHAUSTED` if none left | automatic | yes (edits in seeded workspace) | only via next gate |
| GITHUB_PULL_REQUEST | `githubPullRequest` | – | `Artifact(pull_request)` | skipped if no integration | logged `GITHUB_STAGE_SKIPPED`/`FAILED` and advance | automatic | **not yet for real runs** | – |
| OWNER_APPROVAL | `ownerApproval` | – | `Approval(DELIVERY, PENDING)` | policy.deliveryApproval ≠ false → wait for decision | wait | **approval-gated** | – | – |
| DELIVERY | `delivery` | – | `delivery_report` artifact file under artifacts/reports/<project> | – | – | automatic after approval | yes (markdown report) | – |

**Stages that are simulated, weak, or skipped in practice:** the three selection stages are pure DB reads (fine but trivial); `GITHUB_PULL_REQUEST` is functionally skipped for the test runs (no repo configured); `OWNER_APPROVAL`/`DELIVERY` have never been reached by a real run; planning "degraded" fallbacks produce generic placeholder content if a provider call fails (they avoid failing the run but weaken planning quality). The reviews are the only independent verification, and they are the bottleneck.

---

## 7. Latest failed execution — investigation

### 7.1 Identity

| Field | Value |
|---|---|
| Workflow run | `cmy7srby90006o1pf878p4fvy` |
| Project | `cmy7srbwx0003o1pf058qfic4` — "OpenRouter Live Run my7srbwc"; `repositoryUrl: null`; `policy: {maxRemediationLoops: 6}` |
| Kind | `NEW_PROJECT` |
| Started / finished | 2026-12-28 21:36:17 UTC → 23:40:42 UTC (**2 h 04 m 25 s**) |
| Final status/stage | `FAILED` / `FAILED` |
| Error | `{"code":"QUALITY_GATE_FAILED","class":"POLICY","message":"Quality gate failed: BLOCKING_FINDINGS_OPEN, REVIEWS_FAILED"}` (reported by the WORKFLOW coordinator in `qualityGate` step) |
| Remediation loops | 6 (cap reached; policy 6) |
| Tasks | 27, **all `IN_REVIEW`** |
| Attempts | 27 SUCCEEDED (avg 145 s, max 682 s), 2 FAILED (avg 950 s) |
| Reviews | 84 total: CODE 11 PASS / 15 FAIL; QA 12 PASS / 25 FAIL; SECURITY 20 PASS / 1 FAIL |
| Open findings | 4 CRITICAL, 61 HIGH, 115 MEDIUM, 106 LOW, 131 INFO (417 open) |
| Events | 685 (248 `EXECUTIONS_PENDING`, 248 `WAITING_EXTERNAL`, 48 `STAGE_ADVANCED`, 36 `STAGE_COMPLETED`, 84 `REVIEW_CREATED`, 7 `QUALITY_GATE_EVALUATED`, 6 `REMEDIATION_CREATED`/`STARTED`, 1 `RUN_FAILED`) |
| Cost | $0.8814 estimated; 36,018,114 input / 1,210,898 output tokens; 114 entries |
| Artifacts / workspaces | 77 artifacts, 29 workspaces (each ~10–120 MB; workspace files really exist, e.g. `att_ff56c5e8…` contains routing/validator/telemetry Python modules, `tests/` with 340+ pytest tests, Makefile, docs) |
| Recoverable? | **Not resumable as-is**: run status is terminal `FAILED`; the work remains in the last workspaces and DB; a new run on the same project would start over (planning is not re-used unless same run state). No resume endpoint for FAILED runs. |

### 7.2 Timeline (UTC, from `WorkflowEvent.seq`)

| Time | Event |
|---|---|
| 21:36:17 | `RUN_CREATED` |
| 21:36:51 → 21:37:59 | planning stages (analysis → requirements → architecture → milestones → tasks → agent → provider/model → engine), all in **1 m 42 s**; 27 tasks created |
| 21:37:59 → 23:03:14 | **IMPLEMENTATION: 85 m 15 s** (27 tasks, sequential, one worker loop, single agent concurrency) |
| 23:03:14 → 23:07:12 | TESTING (QA reviews) |
| 23:07:12 → 23:14:29 | INDEPENDENT_REVIEW (CODE) |
| 23:14:29 → 23:16:11 | SECURITY_REVIEW |
| 23:16:11 | **Gate 1**: failed, `BLOCKING_FINDINGS_OPEN`,`REVIEWS_FAILED`, loops 0, **31 blocking findings** |
| 23:16:11 – 23:20:50 | Remediation cycle 1 (1 debugging task) |
| 23:21:43 | **Gate 2**: 7 blocking (loops 1) |
| 23:23:54 | **Gate 3**: 4 blocking (loops 2) |
| 23:29:23 | **Gate 4**: 5 blocking (loops 3) |
| 23:34:11 | **Gate 5**: 6 blocking (loops 4) |
| 23:37:00 | **Gate 6**: 4 blocking (loops 5) |
| 23:40:42 | **Gate 7**: 8 blocking (loops 6) → not recoverable → `RUN_FAILED` (`QUALITY_GATE_FAILED`) |

For context, earlier same-day runs ended the same way: `cmy7l6ib9…` (18:04→19:08, 4 loops, 153 blocking → CRIT), `cmy7ecih1…` (14:52→16:20, 4 loops), `cmy7ioqz9…` (16:54→17:25, `REMEDIATION_EXHAUSTED`), `cmy7cvpj8…` (14:11→14:23, `REMEDIATION_EXHAUSTED`), `cmy6zabuz…` (07:51→10:07, 4 loops). The pattern is consistent.

### 7.3 What the agent actually did (verified)

- Sample attempt (`att_ff56c5e8…`, a remediation cycle 6, 23:37–23:39 UTC, deepseek-v4.1):
  - `changed_files` evidence: real files inside the workspace (e.g. `tools/verification_gate.py`, `Makefile`, `tests/test_verification_gate.py`, `docs/verification-runbook.md`; another attempt shows absolute workspace paths from the agent's own tool calls).
  - `test_run` evidence: real pytest output (345 passed).
  - `workspace_files`: includes `.cache/pip/...` (pip cache inside the HOME=workspace) — evidence noise.
  - Summary includes verification transcript: `make verify` → `MAKE_VERIFY_EXIT=0`, `ruff check .` → `All checks passed!`, `mypy .` → `Success: no issues found in 41 source files`, audit script → `0 findings`.

### 7.4 Why the gate still failed — the final 8 blocking findings (verbatim titles)

| Severity | Title |
|---|---|
| HIGH | Attempt recorded as SUCCEEDED but produced no repository changes toward the task |
| HIGH | `make verify` ruff/mypy/audit success claimed again with zero recorded output |
| HIGH | `make verify` / ruff / mypy / audit success is again claimed with zero recorded evidence (acceptance criteria …) |
| HIGH | Repo-wide lint/type cleanliness claim remains unsupported by recorded output (acceptance criterion 4 unmet) |
| HIGH | No recorded ruff/mypy/audit evidence — findings #2, #4, #5 unresolved |
| HIGH | `make verify` claim has zero recorded evidence — finding #2 unresolved |
| HIGH | No recorded run shows pytest + ruff + mypy + audit exiting 0; the four-gate transcript exists only as summary |
| HIGH | Repo-wide ruff/mypy cleanliness claim remains unsupported and tests/test_docs.py is still absent from the change set |

Representative reviewer text (CODE, 23:39:50): *“Three of the seven blocking findings (#2, #4, #5) are not resolved. The implementer's summary claims `make verify` → exit 0 …, but the recorded `test_run.json` bundle contains ONLY …”*

So the agent's work and transcript exist, but **the orchestrator did not record the composite verification commands as evidence**, so the reviewer — correctly following its prompt *“a completion claim without evidence is a FAIL finding”* — keeps failing the tasks. Each remediation round repairs a few findings, then the reviews of the remediation task itself (which is a new task with the same required reviews) create new ones, sometimes with the same "no recorded evidence" theme.

---

## 8. Root-cause analysis

### 8.1 Primary (confirmed)

**Evidence-capture gap + evidence-strict reviewers creates a non-converging gate loop.**

Evidence chain:
1. Verification commands used by the agent are recognised only by (a) the Hermes stream parser regex `TEST_COMMAND` (`hermes.ts:197`: `pytest|py.test|unittest|npm test|npx vitest|jest|…|make test|node --test|python3 -m pytest|unittest`) — **`make verify`, `ruff`, `mypy`, project audit scripts are not matched**; and (b) `collectTestEvidence` (`evidence.ts:116`), which only runs `npm test` (package.json), `python3 -m pytest -q`, or `python3 -m unittest discover -q` after an attempt. Neither records `make verify` or ruff/mypy output.
2. The reviewer prompts make "completion claim without evidence" a FAIL, and reviewers consistently emitted **HIGH** findings for the missing verification artifacts.
3. `evaluateQualityGate` (`gate.ts`) blocks on any open CRITICAL/HIGH; the remediation loop is bounded (6); gate outcomes oscillated 31→7→4→5→6→4→8; at the bound the run fails with `QUALITY_GATE_FAILED`.
4. Each cycle's work is real and improves the repo (the project accumulated 300+ passing pytest tests), which is why cost/time grow without a pass.

**Why the gate cannot pass as currently designed:** the only way to satisfy these reviewers is for `test_run` artifacts to contain the exact verification commands' output, but the orchestrator never records them. (A model that simply didn't ask for evidence would pass — but the current strict prompt is arguably the correct behaviour; the missing piece is on the orchestrator's evidence side.)

### 8.2 Secondary (confirmed)

- **Remediation findings are marked JSON "effectively resolved" as soon as their remediation task reaches `IN_REVIEW`** (`steps.ts:884-894`) — i.e. before that remediation is reviewed. It does not *produce* new blocking findings by itself (the new findings come from reviews of the remediation task), but it weakens the gate's meaning: old finding titles disappear while new ones are created, so the "blocking count" trend is partially an accounting effect.
- **Worker job timeout 900 s < task agent timeout 1800 s.** `Worker.tick` wraps every handler in `withTimeout(handler, 15 min)` (`worker.ts:97`); `withTimeout` rejects but does **not** stop the running handler (`worker.ts:129-141`). The job is marked `DEAD`/failed (`maxAttempts` for `task.execute` is 1) while the agent legitimately runs up to 30 min. Runtime proof: 3 `Job … timed out` worker errors in journald (22:29:43 and 22:46:36 in the last run; 02:59:34 earlier), 2 of them during documentation tasks whose attempt 1 finished FAILED after 1004 s and whose attempt 2 later succeeded. Consequence: wasted work, false failures, potential duplicate execution, noisy audit trail.
- **`WORKER_CONCURRENCY` is unused** (`env.ts:29`; no read in `src/`). The worker is a single sequential loop (`worker.ts` `runOnce(20)`), so 27 tasks took 85 min; horizontal throughput does not scale with the env value. Also `codingAgent.concurrencyLimit` is `1`.
- **No budget enforcement in practice.** `costs.assertBudget` returns immediately when no `Budget` row exists (`costs/service.ts:121`), and the `Budget` table is empty for all projects. A run can burn tokens until the gate/loop stops; there is no per-run wall-clock or spend cap. The only stop is the remediation loop bound.
- **Cost attribution incomplete:** `executor.ts` records cost entries without provider/model (null in 4 role-group rows), so per-model cost reporting for coding-agent traffic is inaccurate.

### 8.3 Contributing (confirmed by code)

- **Acceptance criteria that cannot be verified offline**: earlier runs (e.g. `cmy7l6ib9…`) produced criteria requiring live API keys, an upstream repository, or owner-supplied ground truth; the agent honestly reported `BLOCKED`, and reviewers generated CRITICAL "unmet acceptance criterion". The task-decomposition prompt was changed (commit `8118319`) to require offline-checkable criteria; the latest failed run still shows one CRITICAL of this class, fewer than before (49 → 4 CRITICAL). So this is improved but not eliminated.
- **Workspace seeding** (commit `8118319`): before it each attempt had an empty workspace and reviewers saw zero files (49 CRITICAL, "workspace contains zero files"). After it, empty workspaces went 7→0 and CRITICAL went 49→4 in the next run. This is working; it also means the seeded workspace contains `.cache/pip` and other generated files (noise), and seeding picks the most recent successful attempt regardless of task relationship.
- **Review prompt strictness** is a double-edged sword: the latest prompt amendment (commit `8118319`) told QA not to raise CRITICAL/HIGH for evidence that the attempt itself concedes as BLOCKED, which addresses class (c) but not the `make verify` class.
- **Hermes/proxy behaviour**: the `hermes --provider openrouter` invocation happens through the custom `HERMES_HOME` with no `config.yaml`; only explicit CLI flags + env make it work. If the provider key in `hermes-home/.env` differs from the gateway's DB key, the agent's model calls and the reviewer calls could diverge (not observed as an error, but a fragility).
- **`--yolo` + full shell**: the agent can run arbitrary commands, including installing packages (pip cache inside workspace, 121 MB), which is intentional for autonomy but see §10 security.

### 8.4 What did NOT cause the failure (verified negative results)

- No crash of API or worker: both systemd units active, no restart-loop entries around 21:36–23:45; `/ready` ready; worker heartbeat fresh.
- No queue deadlock: `PENDING`/`RUNNING` jobs present and consumed; events kept advancing until 23:40:42.
- No provider outage: the run made 114 paid calls and 685 events with normal cost/token growth; every attempt completed in seconds-to-minutes (except 2 timeouts described above).
- No database corruption: `WorkflowEvent.seq` contiguous, event counts consistent, tasks/attempts relationally intact.
- No out-of-disk event: 37 GB free at 00:08.

### 8.5 Reproducibility

**Confirmed reproducible**: every real run since 07:51 UTC has failed with the same class (14/14 FAILED); the trigger is deterministic given the strict evidence rules and the narrow evidence capture. A reproduction requires only one new `NEW_PROJECT` run with the current configuration — it costs ~$0.9 and ~2 h, so it was **not** repeated for this report.

### 8.6 Failure history (all runs in DB, newest first)

| Created (UTC) | Run | Project | Result | Duration | Loops | Blocking at last gate | Cost |
|---|---|---|---|---|---|---|---|
| 00:07:55 (29 Dec) | `cmy7y6c9e…` | OpenRouter Live Run my7y6c77 | **RUNNING** | — | — | — | $0.035 (partial) |
| 21:36:17 | `cmy7srby9…` (this section) | OpenRouter Live Run my7srbwc | FAILED `QUALITY_GATE_FAILED` | 2 h 04 m | 6 | 8 (4 CRIT+61 HIGH open) | $0.88 |
| 18:04:08 | `cmy7l6ib9…` | OpenRouter Live Run my7l6i9r | FAILED `QUALITY_GATE_FAILED` | 1 h 04 m | 4 | 153 (49 CRIT+104 HIGH) | $0.46 |
| 16:54:20 | `cmy7ioqz9…` | APINEX Live Run my7ioqxg | FAILED `REMEDIATION_EXHAUSTED` | 31 m | 2 | — | $0.51 |
| 14:52:51 | `cmy7ecih1…` | APINEX Live Run my7ecif3 | FAILED `QUALITY_GATE_FAILED` | 1 h 28 m | 4 | 26 | $1.43 |
| 14:33:33 | `cmy7dnpea…` | APINEX Live Run my7dnpcd | CANCELLED (operator) | 10 m | — | — | — |
| 14:11:47 | `cmy7cvpj8…` | APINEX Live Run my7cvph8 | FAILED `REMEDIATION_EXHAUSTED` | 11 m | 5 | — | — |
| 07:51:15 | `cmy6zabuz…` | OpenRouter Live Run my6zabtf | FAILED `QUALITY_GATE_FAILED` | 2 h 16 m | 4 | — | — |

Two earlier runs (27 Dec 19:24 "Live Smoke Project", 22:09 "GitHub Delivery Live Project") are `COMPLETED` — the first used the mock model (`mock-model` tasks), the second has tasks with no agent/model and **zero `TaskAttempt` rows** (an API-driven delivery-path test); no real-LLM run has ever completed.

---

## 9. Long-running workflow reliability analysis

Legend: **C** = confirmed (code/DB/log evidence), **P** = probable (strong indirect evidence), **?** = possible (needs the listed test).

| # | Area / potential issue | Finding | Status | Operational consequence |
|---|---|---|---|---|
| 1 | Worker crash / process restart | systemd `Restart=on-failure`; worker rebuilds on restart; runs re-enqueued by `reconcile` (active run without pending job → enqueue advance current stage). Verified `reconcile` logic and `RECONCILE_INTERVAL_SECONDS=30`. | **C (design), P (behaviour)** — no crash occurred in observed window | After a crash, the current stage re-runs (steps are written to be idempotent by state checks; planning steps re-query existing rows). Not exercised by an integration test that kills the worker mid-run (no such test exists). |
| 2 | Job lease expiry | `claimNextJob` sets `leaseExpiresAt`; `recoverExpiredLeases` returns expired leases to PENDING; 1 `DEAD task.execute … lease expired` job seen (14:43). | **C** | A job stuck > lease is retried (if attempts remain) — for `task.execute` maxAttempts=1 it becomes DEAD and the task attempt ends via retry logic. |
| 3 | 15-min job timeout vs 30-min agent | `worker.ts:97` default 900 000 ms; task `timeoutSeconds` default 1800 (`schema.prisma:287`); not overridden in `src/worker.ts:9`. | **C** — 3 `Job … timed out` errors, 2 in the latest failed run | Agent work beyond 15 min is abandoned by the queue (attempt marked FAILED later by the engine timeout); wasted spend and false failures for documentation tasks; can fire the task retry path. **Must be aligned.** |
| 4 | `WORKER_CONCURRENCY` ignored | Declared (`env.ts:29`) but never used; worker loop sequential; agent `concurrencyLimit=1`. | **C** | 27 tasks sequentially → 85 min implementation; throughput does not scale; "4-hour" projects are largely serial agent time. |
| 5 | Duplicate task execution | Guard: `executeTask` returns SKIPPED unless task is READY/QUEUED; active-job check in `implementation` step; no overlapping attempts found in DB (0 overlaps across 288 tasks). Timeout does not cancel the handler, so a retried job could start while the first agent is still finishing (dedupe keys + task status mitigate). | **P (risk), C (no duplicates observed)** | Possible duplicated agent runs after timeout; would double spend and confuse evidence. |
| 6 | Lost task ownership / in-memory state | All state in Postgres; only engine's running-executions map is in-memory (reconciled). | **C (fine)** | — |
| 7 | Heartbeat / progress | Worker heartbeat (Setting, 15 s) + `/ready` check. **No per-run or per-task progress heartbeat**; the dashboard/Telegram show stage and event tail only (no ETA, no "last progress at"). | **C** | Long stages (85 min) look idle to an operator; no alert if a stage silently stalls (the reconcile re-queues if no job exists, but a long-running job is invisible). |
| 8 | Step timeout / abandoned work | 900 s `withTimeout` aborts the step's emit channel and rejects; step promises that ignore the signal keep running (AbortController passed to `ctx.signal`; provider calls receive it via `ctx.signal`; `collectTestEvidence` and agent processes do not receive it). | **C (partial)** | After a step timeout, a provider call may still finish (billing) and the retry job re-runs the step — duplicate LLM calls in the same stage. |
| 9 | Retry correctness | `scheduleRetry` increments `attempt` (max 3 per stage) and re-enqueues with backoff up to 5 min; `failJob` re-queues `workflow.advance` jobs with backoff (max 3). | **C** | Works as designed; bounded. |
| 10 | Provider retry / rate limit / timeouts | 3 attempts, backoff 100 ms·2^n with `retryAfterMs`; 120 s HTTP timeout for completions; 10 s for health checks. | **C** | A slow model can fail a review call after 120 s and be retried; if all attempts fail, `aiJsonOrDegraded` falls back to deterministic planning (for planning only; review calls fail → verdict FAIL). |
| 11 | Context window exhaustion | Models have 1M context in registry; agent uses `--max-turns 60` and Hermes auto-compaction; prompt sizes bounded (evidence excerpts 12×1800 → amended to 20×2500 / 15,000 total; memory 5000 chars; metadata clipped to 1500). | **P** — no direct observation of truncation; Hermes handles compaction | Large workspaces could overflow review prompts gradually; reviewer sees truncated evidence and may file "no evidence". |
| 12 | Agent tool-call loops | Hermes max turns 60; `turnExitReason` parsed and a failed one-shot (e.g. `max_iterations_reached`) is treated as FAILED (commit `a789b26`). | **C** | A stuck agent ends after 60 turns and becomes a FAILED attempt → retry (3) → remediation task. |
| 13 | Infinite remediation loop | Bounded by `maxRemediationLoops` (default 6; `gate.ts:85`, `steps.ts:1025`), explicit `REMEDIATION_LIMIT`/`REMEDIATION_EXHAUSTED` fail codes. | **C** | Bounded but oscillating (31→7→4→5→6→4→8) → consumes up to 6 cycles of agent+review cost. |
| 14 | Cancellation | `POST /workflows/:id/cancel` sets status; `cancelAttempt` wired to engine cancel (SIGKILL detached process), Telegram `/cancel`; a cancelled run does not continue. | **C (code), P (real path not observed except one CANCELLED run)** | Cancellation likely works; `cancelAttempt` for in-flight jobs is via `WorkflowCoordinator.cancelAttempt` (needs verification test). |
| 15 | Workflow state transitions / deadlock | Strict transition table; dependency cycle detection; `detectBlockedTasks`; adapter reconcile; no cycle observed. | **C** | — |
| 16 | Result loss between agents | Results persisted as Attempt.outputArtifact, artifacts, tasks state; reviewer prompts embed summary + artifact metadata + workspace files; memory entries. | **C** | Observed weaknesses: artifact metadata clipped to 1500 chars per artifact (evidence truncation), and `changed_files` absolute vs relative inconsistency between attempts. |
| 17 | Run-level wall-clock/spend cap | **None.** Only step timeout, job timeout, retry count, loop count. No max duration/预算 per run. | **C** | A stubborn loop can run for hours (observed 2 h 16 m) and spend without a ceiling; no automatic escalation/abort on stagnating gate. |
| 18 | "Accepted/running/completed/failed/unknown" distinction | `RunStatus` PENDING/RUNNING/PAUSED/WAITING_APPROVAL/COMPLETED/FAILED/CANCELLED; `WorkflowCoordinator` returns `outcome: 'noop'` when a claim is stale, and `'unknown'` status in some no-op returns (e.g. `staleClaim` returns `status:'unknown'` in the AdvanceResult, not persisted). DB status is always one of the enums. | **C** | Reasonable distinction; `AdvanceResult.status` can be `'unknown'` only in the API return, not in DB. |
| 19 | Recovery checkpoints / resumability | The workflow re-executes the **current stage** after restart, not from a checkpoint mid-stage; stage steps are designed idempotent (query/ensert). A failed run is **not resumable**. | **C** | After a crash the whole current stage re-runs (e.g. re-reviewing all 27 tasks); a terminal FAILED run must be restarted from scratch. |
| 20 | Database transaction problems | Job claim + JobExecution create are in a `$transaction`; coordinator claim is a single `updateMany` with version check; steps do multiple writes without a single transaction (e.g. task update + enqueue). | **P** | A crash between task update and enqueue is repaired by reconcile ("active runs with no job"), so mostly safe; but multi-write steps are not atomic. |
| 21 | Session expiration | User sessions TTL 7 days; API tokens hashed; Telegram link persists. Hermes agent sessions stored in hermes-home (per `--pass-session-id`). | **C** | Not a live-run risk. |
| 22 | Network interruption / provider quota | Gateway 3 retries then normalised error; planning falls back to degraded; review failures → FAIL verdict → findings → remediation. | **C (code)** | A provider outage during review turns into quality-gate failures with `REVIEWS_FAILED`, indistinguishable from real review failures; a transient outage could therefore fail an otherwise good run. |

---

## 10. Security, isolation and operational risk

| Area | Finding | Evidence / classification |
|---|---|---|
| Project isolation | All API queries filter by project where required (API test "isolates projects: lists and memory never leak"); memory queries hard-filter by `projectId`; workspaces are per-attempt under `WORKSPACE_ROOT/<project>/<attempt>` with path-escape guards (`local.ts resolveWorkspacePath/resolveInsideWorkspace`). | **C — implemented & tested** (API test) |
| Execution isolation | **Weak by design**: the agent is a host child process running as the `orchestrator` user with `--yolo`; `HOME` = workspace; no container, no cgroup, no seccomp, no per-project OS user; it can read/write anything the `orchestrator` user can (including `/var/lib/orchestrator/artifacts`, other projects' workspaces, hermes-home with provider keys and the orchestrator's own `.env` through filesystem permissions). The systemd hardening (`ProtectSystem=strict`, `ProtectHome=true`, `ReadWritePaths=/var/lib/orchestrator`) limits system paths but not `/var/lib/orchestrator`. | **C — code + permissions** |
| Arbitrary shell commands | Allowed (Hermes terminal tool, `shell:false` spawning only; arguments uncontrolled). `allowedPaths`/`deniedPaths` policy exist but the local engine only writes `HOME`/`TMPDIR`; **they are not enforced on agent tool calls**. | **C** |
| Provider credentials | Stored AES-256-GCM (`encryptSecret`, `ORCHESTRATOR_ENCRYPTION_KEY`), write-only API (never returned; API test). But agent processes inherit `HERMES_HOME` env which contains `OPENROUTER_API_KEY`, `HERMES_CUSTOM_*`, `HF_TOKEN`, `BROWSERBASE_*`; and the orchestrator `.env` is readable by the same OS user (the agent's shell runs as that user). | **C** — key protection at rest ok; **runtime exposure through same-user shell is a real risk** |
| Untrusted project code access to network/host | No network restriction (policy `allowNetwork` is not used to sandbox the agent; `allowedNetwork` only passed to engine; local engine ignores). No CPU/memory/disk quotas. | **C** |
| GitHub least privilege | PAT stored in env; the client only creates branches/PRs (no merges); PAT scope not verified in this investigation (unknown token scopes). App auth not configured. | **C (code), U (token scopes)** |
| Approval gates | Delivery approval (default on), sensitive-action list (deploy, destructive data op, protected-branch merge, external permission change, unapproved spend, irreversible infra change, out-of-scope action, sensitive data op), spend threshold configurable. Approvals are OWNER-only (`requiresApproval`). | **C (code & API test)** |
| Logs may contain secrets | pino logger redacts configured paths (`src/lib/logger.ts:3` — authorization/cookie headers, apiKey/apiKeyEnc/password/token/secret keys) for **log records**. But **evidence is not redacted**: `evidence.ts` stores up to 40 KB of raw command output; Hermes output is saved in `attempt.outputArtifact`; retry/test snippet fields are persisted into artifacts and embedded into reviewer prompts. If an agent prints an env var or token it lands in DB/artifacts. `audit` stores metadata only. | **C (logging redaction exists; evidence redaction absent); P (leak path)** |
| Failed/compromised agent affecting the whole orchestrator | Shared OS user + shared DB access via API (the agent has no DB credentials directly, but can read `/etc/orchestrator/orchestrator.env`? Mode is `600 orchestrator:orchestrator` and the agent runs as `orchestrator` → **yes, it can read the orchestrator's `.env`, including DB URL, encryption key, GitHub/Telegram tokens**). | **C — high severity** |
| Multi-project concurrency | Single active workflow run is processed by one worker loop; `active runs without pending job` re-queued. Projects are isolated in DB and disk; concurrent runs would share the single worker and the concurrency-1 agent. No per-project resource quotas. | **C** |
| Rate limiting | `DISABLE_RATE_LIMIT` absent (so rate limiting active) — not tested here. Webhook signature verification for GitHub (secret absent, no App). Telegram webhook secret present (polling used). | **C (config), U (behaviour)** |

---

## 11. Critical blockers and prioritised capability gaps

| Priority | Finding | Why it prevents real-world operation |
|---|---|---|
| **Critical blocker** | **Evidence capture cannot recognise the project's own verification commands (`make verify`, ruff, mypy, audit), while reviewers fail any claim lacking recorded evidence → the quality gate never passes (14/14 real runs).** | No real project can ever be delivered; 2-hour runs always end `QUALITY_GATE_FAILED`. |
| **Critical blocker** | **Remediation loop does not converge** (31→7→4→5→6→4→8); each remediation adds a reviewed task that spawns new findings; the only exits are the loop cap (fail) or luck. | Even after the evidence fix, loops must be shown to converge; otherwise "autonomous" projects burn budget and fail. |
| **High** | Worker job timeout (15 min) < task agent timeout (30 min); timeout does not cancel work; 3 `Job … timed out` events caused wasted/failed attempts. | Long agent runs are killed/duplicated; reliability of multi-hour sessions is impaired. |
| **High** | No enforcement of budget or run wall-clock (Budget table empty; `assertBudget` no-op). | Unbounded spend and duration; no automatic stop for runaway runs. |
| **High** | Agent process shares the orchestrator OS user and can read its `.env` (DB URL, encryption key, provider/GitHub/Telegram tokens); no sandbox/quotas; `allowedPaths` not enforced on agent tools. | A misbehaving or prompt-injected agent can exfiltrate credentials or damage other projects → unsafe for multi-tenant/autonomous use. |
| **High** | `WORKER_CONCURRENCY` ignored (single sequential worker), `codingAgent.concurrencyLimit=1`. | 27-task implementation alone takes 85 min; long sessions become impractical; "several hours" is the norm for small projects. |
| **High** | Findings marked "effectively resolved" when the remediation task reaches `IN_REVIEW` (not by re-review); cost entries for agent runs are unattributed (provider/model null). | Gate semantics are weaker than stated; cost/attribution reporting is inaccurate → hard to trust dashboards/audits. |
| **Medium** | No checkpoint/resume mid-stage; FAILED runs cannot resume; a crash re-runs the whole stage. | Wasted spend; poor operator experience. |
| **Medium** | Review verdicts are model judgments on truncated evidence (metadata clipped at 1500 chars/artifact; workspace excerpt budget 20×2500 chars; review prompt has no requirement to cite evidence). | False negatives (as seen) dominate; review quality varies by model. |
| **Medium** | No run/task progress heartbeat or stall alert; observability limited to logs/metrics endpoints (no OTel exporter, no alerting, no dashboards). | Operators cannot distinguish "working" from "stuck" during multi-hour runs. |
| **Medium** | Planning "degraded" fallback silently substitutes placeholder plans if the provider call fails. | A provider hiccup can produce a generic, misleading plan recorded as if valid. |
| **Medium** | GitHub stage: PR body counts `DONE` tasks but runs reach it with `IN_REVIEW` tasks; PR step skips without integration; App auth unconfigured; webhook secret absent. | PRs will be empty/incorrect; GitHub integration effectively unverified. |
| **Medium** | No secret redaction in recorded evidence/logs; agent output can persist secrets into DB. | Data exposure risk in artifacts and prompts. |
| **Medium** | Cost entries unattributed for agent runs (see above) and pricing currency handling (`pricingKnown`) — reviewed but not solved for all providers. | Under-reported costs. |
| **Low** | `changed_files` path format inconsistent (absolute vs relative); workspace listing includes `.cache/pip` noise; artifact metadata truncation. | Reviewer noise / misleading evidence. |
| **Low** | No tests for: worker crash/restart mid-run, duplicate execution under lease expiry, long-running (>15 min) job, real provider adapter against live API, GitHub stage, delivery report from a real run, cost cap. Test suite is mock/integration-heavy (111 tests, 14 files, all green). | Regressions in exactly these areas are invisible. |
| **Low** | Documentation claims (FINAL-ACCEPTANCE-REPORT, PRODUCTION-READINESS) vs runtime: only mock runs completed; no production-readiness evidence for real multi-hour runs. | Overstated readiness. |
| **Future** | Model escalation ladder (cheap → strong), embeddings-based memory retrieval, multi-agent parallel execution with quotas, sandboxed per-project execution (containers/namespaces), per-run spend/duration policy, approval UI in Telegram has it (exists). | Needed for scale/cost/quality. |

---

## 12. Recommended next steps (no implementation in this task)

### A. Immediate diagnosis and stability fixes (this week)

| # | Problem | Proposed solution | Dependencies | Risk | Acceptance criteria | How to verify |
|---|---|---|---|---|---|---|
| A1 | Evidence capture gap | Make evidence capture **command-agnostic**: after each attempt, run the project's own verification (e.g. `policy.testCommands` or a detected `make verify` / `scripts.verify`) and record its full output as `test_run` evidence; additionally record every shell command the agent ran that matches a broader verification regex (make/ruff/mypy/audit/npm/pytest/python -m…) with its exit code and output tail. Keep `collectTestEvidence` for npm/pytest. | None | Low | A test project's `make verify` output appears in `test_run` artifact metadata and in reviewer prompt; gate findings of the "no recorded evidence" class drop to zero in a fresh run. | New 2-hour live run with a project whose verification command is `make verify`; inspect `test_run` artifact; gate pass or findings absent. |
| A2 | Reviewer evidence truncation/inconsistency | Normalise evidence: relative paths only; exclude `.cache`, `.venv`, `node_modules`, `dist`, `__pycache__` from workspace listings; raise/cap metadata per artifact; ensure reviewer prompt shows full `test_run` output tail (e.g. last 4000 chars each command). | A1 | Low | Reviewer prompt shows relative paths and complete verification output; no "workspace contains zero files" findings when files exist. | Unit tests for evidence formatting; inspect a review prompt in a mock run. |
| A3 | Worker timeout vs agent timeout | Align `jobTimeoutMs` with task `timeoutSeconds` (or derive it), and make `withTimeout` abort the handler (AbortSignal → kill agent process) so the job and the attempt agree; for `task.execute` jobs use a timeout slightly above the task's `timeoutSeconds`. | None | Medium (cancellation semantics) | No `Job … timed out` while an attempt is still RUNNING; a timed-out job kills the agent child; test reproduces 15-min mismatch and shows alignment. | Unit test with a slow mock handler; inspect systemd logs for zero `timed out` during a long run. |
| A4 | No budget/run cap | Create a default `Budget` row per new project (hard limit from policy) **or** enforce a default cap in `assertBudget`; add `maxRunDurationMinutes` / `maxProjectSpendUsd` policy and enforce at gate/step boundaries (fail with a POLICE-class code). | A1/A3 conceptually independent | Low | A run exceeding spend or duration fails with `BUDGET_BLOCKED`/`RUN_LIMIT_EXCEEDED` before the loop cap; existing tests for budget cover the new default. | Unit + integration test; rerun one live project capped low and observe it stops early. |
| A5 | Gate accounting semantics | Do not treat OPEN findings as RESOLVED merely because the remediation task is IN_REVIEW; require the remediation task's own required reviews to PASS (or explicitly record a resolution decision) before clearing. | None | Medium (may lengthen loops) | Old findings only clear when remediation reviews pass; blocking count monotonic per cycle. | Unit test on evaluateQualityGate input mapping; live run observer. |

### B. Core architecture / workflow changes

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| B1 | Loop convergence | Cap loops by **stagnation** (if blocking count doesn't decrease over N cycles, fail fast) and dedupe near-duplicate findings by (task, severity, title-normalised); use the same evidence set for reviewers and remediation. | A1, A5 | Low | A run either converges (blocking count decreases each cycle) or stops early; no full 6-cycle oscillation. | Live run; check gate counts per cycle. |
| B2 | Planning quality | Reduce/degrade planning only on transient errors; if the AI planning fails, fail the run rather than silently proceed with placeholders; add acceptance-criteria linter (reject criteria mentioning live API keys, upstream repo, owner documents). | None | Low | Degraded flag surfaced; criteria linter rejects → planner regenerates; no CRITICAL "unverifiable criterion" findings. | Unit test for linter; mock run. |
| B3 | Review verification | Require each reviewer finding to cite evidence refs (artifact id/file/line); reject findings that contradict recorded evidence (or ask reviewer twice). Optionally have the orchestrator attach the exact verification transcript to the review prompt. | A1 | Medium | Reviewer output includes citations; false "no evidence" findings vanish. | Reviewer prompt tests (mock provider captures). |
| B4 | Cost attribution & provider/model routing audit | Pass provider/model into every `CostEntry` (including agent runs); add model-escalation policy (role → ordered fallback list) evaluated when a review keeps failing for the same evidence class. | None | Low | `cost-summary` groups by model for all entries; escalation policy config exists. | SQL check; unit test for escalation selection. |
| B5 | Resume & checkpoints | Store a per-stage checkpoint (tasks reviewed, gate snapshot) and allow `POST /workflows/:id/resume` from FAILED; re-use planning artifacts on a new run for the same project via idempotency. | A1 | Medium | Failed run can resume from quality gate; new run on same project skips planning if `kind=CONTINUE`. | Integration test; API test. |

### C. Long-running execution reliability

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| C1 | Throughput | Implement `WORKER_CONCURRENCY` (N parallel claim loops) and per-project concurrency limits; respect `codingAgent.concurrencyLimit`. | A3 | Medium (needs locking audit) | 27-task run wall time drops proportionally; no duplicate executions in DB. | Perf test with mock agent; overlap query = 0. |
| C2 | Lease & timeout | Session-level heartbeat per long job (extend lease while running); ensure external process kill on timeout/cancel; make `reconcile` handle truly orphaned attempts. | A3 | Medium | No job expires while the agent is alive; cancelled runs kill children; orphan sweep verified by test. | Test with long mock handler; kill worker test. |
| C3 | Observability | Add per-run progress heartbeat (last event age, current stage duration), stall alert, OTel exporter configuration, and a metrics endpoint for run durations/gate outcomes/blocking counts. | None | Low | `/metrics` exposes run-stage-age; alerts configured for stall > N min; a dashboard shows live progress. | Manual check; metrics query. |
| C4 | Idempotency | Ensure `executionId` (attempt id) is used as idempotency key for the engine and provider; record command line + cwd for audit. | C1 | Low | Duplicate execute calls return same attempt. | Unit test. |

### D. End-to-end autonomous project creation

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| D1 | First real completion | After A1 + B1, run one small real project (3–5 tasks) through to COMPLETED; capture gate pass, PR (if GitHub configured), approval, delivery report. | A1, B1, A4 | Low | Run reaches COMPLETED; `delivery_report` artifact exists; cost within cap. | Live run record + artifact check. |
| D2 | Delivery step correctness | Fix PR body task filter (IN_REVIEW→DONE happens at delivery); record PR artifact; make delivery report cite evidence (test_run, changed_files) and include repo commit SHA. | None | Low | PR lists delivered tasks; report references evidence and commit. | Code review + mock run. |
| D3 | GitHub integration | Create a real repo/integration and verify branch+PR; document PAT scopes; add webhook secret handling. | D1 | Medium | PR created automatically; webhook processed. | API/GitHub UI check. |

### E. Security & isolation

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| E1 | Agent can read orchestrator `.env`/hermes-home secrets (same OS user) | Run agent subprocesses as a dedicated unprivileged user / in a container or namespace; restrict read access to `/etc/orchestrator` and `hermes-home/.env`; pass only the provider key it needs (scoped env) via `HERMES_HOME` copy per project; `allowedPaths` enforced by OS-level sandbox; quotas (CPU/mem/disk/network) per workspace. | C1 | High effort | Agent shell cannot read orchestrator `.env`/other projects; policy paths enforced; network restricted unless `allowNetwork`. | Attempt to read `.env` from workspace in a run (expect failure); permissions audit. |
| E2 | Redaction | Add a secret redaction pass before persisting stdout/stderr/summaries/logs (pattern list + env-value matching). | None | Low | No plaintext tokens in DB artifacts after a test run that prints one. | Test. |
| E3 | Approval coverage | Verify delivery approval path exists in UI/Telegram; add approval for sensitive actions enforcement (policy list is defined but only DELIVERY is wired in steps). | None | Low | Approving/rejecting gates the run. | API test exists; verify run path. |

### F. Testing & verification

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| F1 | Missing long-run tests | Add tests: job timeout > 15 min (mock), worker crash mid-run + reconcile, duplicate execution under lease expiry, run wall-clock cap, evidence capture of `make verify`, gate convergence with stagnation, resume from FAILED. | A1–A5 | Low | New tests green; CI runs them. | `npm test` count grows; targeted tests pass. |
| F2 | Live provider smoke | Add an optional `LIVE_PROVIDER_TESTS=1` suite for one cheap OpenRouter call per adapter and a Hermes CLI smoke. | None | Low cost | Suite runs manually and in a nightly opt-in job. | Test log. |
| F3 | Production-readiness evidence | Produce a "real run report" artefact (run id, cost, duration, gate events) from the first passing live run and store it in `docs/reports/`. | D1 | Low | Report present with evidence links. | file exists. |

### G. Deployment & production readiness

| # | Problem | Solution | Deps | Risk | Acceptance | Verify |
|---|---|---|---|---|---|---|
| G1 | No backup/restore test in practice | `tests/integration/backup-restore.test.ts` exists (3 tests); verify a real restore of Postgres and artifacts; document RPO/RTO. | None | Low | Restore drill documented with timings. | Drill log. |
| G2 | Public access | Current exposure is loopback + Telegram polling only; if remote access is needed, add nginx+TLS with auth, not a bare port. | None | Low | `PUBLIC_URL`/WEB_ORIGIN correct; only TLS vhost exposed. | `ss`/nginx config. |
| G3 | Multi-project operation | After C1, validate two projects running concurrently: isolation, quotas, queue fairness. | C1 | Medium | Two concurrent runs complete with per-project caps. | Run observation. |
| G4 | Docs alignment | Reconcile `FINAL-ACCEPTANCE-REPORT.md` / `PRODUCTION-READINESS.md` with actual state (no real completion yet; enumerate known gaps). | None | Low | Docs list open gaps accurately. | Doc diff. |

**Priority order:** A1 → B1 → A3 → A4 → D1 → C1 → E1 → rest. Fixing the evidence loop is the precondition for every other "completion" item.

---

## 13. Open questions and unknowns

1. **[UNKNOWN]** Whether the orchestrator's Hermes home provider key and the gateway's DB provider key point to the same OpenRouter credential (both present; not compared without exposing secrets). A mismatch could silently bill a different account or fail the agent while reviews use the DB key.
2. **[UNKNOWN]** Real-world behaviour under worker crash/restart mid-agent-run: `reconcile` logic is clear in code, but no live incident or test observed; the re-execution of the whole implementation stage may create duplicate workspaces and extra cost.
3. **[UNKNOWN]** GitHub PAT scopes and whether the single `githubIntegration` row still works (token age unknown); the App path is entirely unconfigured.
4. **[UNKNOWN]** Whether the two earlier `COMPLETED` runs reflect the real delivery code path (mock adapters) — their `delivery_report` artifacts exist (2) and a PR artifact exists (1); they were not inspected in depth.
5. **[HYPOTHESIS]** If the evidence gap is fixed (A1), the gate would pass on the current project snapshot — the remaining 4 CRITICAL are: 2 evidence contradictions (make verify / no repo change), 1 "no golden fixtures", 1 "SUCCEEDED with no artifact". Each needs confirmation in a fresh run; not proven.
6. **[HYPOTHESIS]** The reviewers (qwen-4-35b) are unduly strict because of prompt phrasing; a cap on HIGH findings or evidence-citation requirement might shorten cycles — untested (and could mask real defects; needs care).
7. **[UNKNOWN]** Whether any previous real run would have passed with loops > 6; the trend 31→7→4→5→6→4→8 suggests not without the evidence fix.
8. **[UNKNOWN]** Exact per-run dollar costs are estimates (pricing table + `pricingKnown`), not provider invoices.
9. **[UNKNOWN]** Whether `TELEGRAM_ALLOWED_CHAT_IDS` being absent means any chat that obtains a link code can control the bot; `link-code` endpoint is authenticated by OWNER, so likely only owner-linked chats — not audited here.

---

## 14. ChatGPT handoff checklist

- [x] **Repo**: path, remote, branch, HEAD commit, clean tree, commit count, LOC (§2.1)
- [x] **Environment**: OS, Node, Postgres, CPU/RAM/disk, systemd units, ports, users, log locations (§2.3)
- [x] **Config inventory**: every env key name with present/absent status, secrets never printed (§2.4)
- [x] **Hermes install**: version, install path, HERMES_HOME, CLI invocation contract (§2.5, §5.2)
- [x] **Architecture diagram** (mermaid, components) (§3.1)
- [x] **Workflow state machine** (mermaid + transitions file ref) (§3.2)
- [x] **Data model**: entities, relations, important columns/enums (§3.3)
- [x] **API endpoints** grouped (§3.5)
- [x] **Component inventory** with implemented/tested/real classification (§4)
- [x] **Integration matrix** providers / agent / engines / GitHub / Telegram (§5.2) + answers (§5.3)
- [x] **Latest failed execution investigation**: IDs, timings, error, stage timeline, counts, cost, final blocking findings (§7)
- [x] **Root cause analysis** with confirmed/negative findings (§8)
- [x] **Reliability audit table** (22 items, status + consequence + evidence) (§9)
- [x] **Security/isolation assessment** (§10)
- [x] **Test evidence** from a run executed during this investigation: 111 passed / 14 files / 339 s, isolated DB (§15)
- [x] **Critical blockers & priorities** (§11)
- [x] **Roadmap A–G with acceptance criteria** (§12)
- [x] **Open questions/unknowns** (§13)
- [x] **Code references with line numbers** (Appendix A)
- [x] **DB runtime statistics** (Appendix B), event log excerpt (Appendix C), failure history (§8.6)
- [ ] **Not available**: provider invoices, GitHub PAT scopes, absence of any prior live success, negative test of agent sandbox escape (not performed for safety), historical Hermes session transcripts (stored under hermes-home; not needed for this diagnosis).

---

## 15. Testing and verification status (evidence)

**Executed during this investigation** (2026-12-29 00:09:48 → 00:15:28 UTC, 339.49 s, `npx vitest run`, database `orchestrator_test`, exit code 0): **14 files, 111 tests passed, 0 failed, 0 skipped.**

| Test file | Tests | Kind | Pass |
|---|---|---|---|
| `tests/adapters/adapters.test.ts` | 26 | adapter/domain contracts (mock provider, engine, routing, cost) | ✓ |
| `tests/domain/domain.test.ts` | 15 | domain state machine, gate rules, budget eval, routing selection | ✓ |
| `tests/recovery/recovery.test.ts` | 12 | lease recovery, orphan attempts, blocked/dependency cycles, requeue | ✓ |
| `tests/api/api.test.ts` | 9 | HTTP API auth/RBAC/isolation/providers/approvals/audit | ✓ |
| `tests/workflow/workflow.test.ts` | 8 | durable E2E mock workflow, idempotency, failures, pause/resume/cancel | ✓ |
| `tests/adapters/hermes-stream.test.ts` | 8 | Hermes JSONL stream parsing (tool calls, tests, exit reasons) | ✓ |
| `tests/integration/stack.test.ts` | 7 | gateway/costs/tasks/isolation/jobs | ✓ |
| `tests/workflow/step-timeout.test.ts` | 6 | step timeout/abort behaviour | ✓ |
| `tests/integration/telegram.test.ts` | 5 | Telegram menu/status/callbacks/poller | ✓ |
| `tests/integration/evidence.test.ts` | 4 | evidence artifacts, workspace seeding, no-delivery failure, review prompt | ✓ |
| `tests/workflow/remediation-cap.test.ts` | 3 | remediation task per gate cycle, bound by policy | ✓ |
| `tests/integration/backup-restore.test.ts` | 3 | backup/restore ops scripts | ✓ |
| `tests/integration/test-evidence.test.ts` | 3 | orchestrator-run test evidence | ✓ |
| `tests/workflow/dependency-chain.test.ts` | 2 | dependency chains | ✓ |

**What the suite covers well:** mock workflow lifecycle, API RBAC/isolation, state machine, recovery primitives, Hermes stream parsing, remediation bound, evidence plumbing, Telegram surface, backup scripts.

**Gaps (no test exists):** real provider live call; real Hermes invocation; multi-hour run; job timeout vs task timeout; duplicate execution under timeout/lease; worker crash mid-run; gate convergence over multiple real cycles (loop behaviour); GitHub PR stage with a real repo; delivery report from a real run; budget enforcement when no Budget row; secret redaction in evidence; agent filesystem/shell sandbox boundaries; concurrent multi-project runs.

Log location: `/root/.hermes/cache/scratch/orchestrator-tests.log` (this investigation). Earlier suite runs in the repository history: 99/13, 106/14, 108/14, 110/14, 111/14 — all green (consistent with the current 111/111).

---

## Appendix A — code references (line numbers as of HEAD `413bb6d`)

| Topic | Reference |
|---|---|
| Worker job timeout (15 min) | `src/worker/worker.ts:97` |
| Worker handler timeout does not abort the handler | `src/worker/worker.ts:129` (`withTimeout` wrapper) |
| `WORKER_CONCURRENCY` declared, never used | `src/config/env.ts:29`; no usage in `src/` |
| Worker construction (no `jobTimeoutMs` override) | `src/worker.ts:9` |
| Step timeout default (900 s) | `src/modules/workflow/coordinator.ts:10`; applied at `coordinator.ts:178` |
| Optimistic workflow claim (version guard) | `src/modules/workflow/coordinator.ts:125` |
| Allowed stage transitions | `src/domain/workflow/stages.ts:4-30` |
| Task transitions/isExecutable | `src/domain/tasks/state.ts:18-39` |
| Gate: reasons, blocking = CRITICAL/HIGH, loop bound default 6 | `src/domain/quality/gate.ts:44-96` (maxLoops line 85) |
| Gate step: effective resolution by remediation task IN_REVIEW | `src/modules/workflow/steps.ts:884-894` |
| Gate step entry / pass branch | `src/modules/workflow/steps.ts:870` |
| Remediation step, loop limit, `REMEDIATION_EXHAUSTED` | `src/modules/workflow/steps.ts:1017-1044` (1033) |
| Remediation task creation (one per cycle) | `src/modules/workflow/steps.ts:963-1000` |
| GitHub PR step (skips without integration; `status: 'DONE'` filter) | `src/modules/workflow/steps.ts:1046-1111` |
| Owner approval / delivery report | `src/modules/workflow/steps.ts:1113`, `1154` |
| Task decomposition prompt (offline-verifiable criteria rule) | `src/modules/workflow/steps.ts:321` |
| QA reviewer instruction (evidence accuracy) | `src/modules/workflow/steps.ts:823` |
| Review prompt assembly (`reviewTask`) | `src/modules/workflow/steps.ts:642` (evidence text, summary, constraints) |
| Implementation step: dependency-ready + enqueue `task.execute` (maxAttempts 1) | `src/modules/workflow/steps.ts:471-560` |
| Hermes adapter: CLI argv, HERMES_HOME, `--provider`/`--model` | `src/adapters/agents/hermes.ts:54-104` |
| Hermes stream parser; `TEST_COMMAND` regex | `src/adapters/agents/hermes.ts:184-320` (regex line 197) |
| Evidence: `collectTestEvidence` (npm/pytest/unittest only) | `src/modules/executions/evidence.ts:116` |
| Evidence: `collectChangedFiles` (git, own repo only) | `src/modules/executions/evidence.ts:87` |
| Workspace seeding from last successful attempt | `src/modules/executions/executor.ts:77` (call ~line 307) |
| Workspace snapshot/diff for changed files + delivery check | `src/modules/executions/executor.ts:113`, `:440-465` (noDelivery line 450) |
| Task execution: budget preflight, attempt creation, agent call, evidence, finish | `src/modules/executions/executor.ts:185-470` |
| Task timeout default 1800 s, retries 3 | `prisma/schema.prisma:287`, `:285` |
| WorkflowRun maxAttempts 3 | `prisma/schema.prisma:388` |
| Queue claim/lease, retry backoff, failJob, recoverExpiredLeases | `src/db/queue.ts` (`claimNextJob` ~line 40) |
| Reconcile sweep | `src/modules/recovery/reconcile.ts:30` (orphan attempts, blocked tasks, requeue runs) |
| Provider gateway: 3 attempts, backoff, cost record | `src/modules/providers/gateway.ts:104-156` |
| Provider adapters factory (kinds) | `src/adapters/providers/index.ts:19-35` |
| Cost budget no-op when no Budget row | `src/modules/costs/service.ts:118-122` (line 121) |
| Local engine env sanitisation, workspace path guards | `src/adapters/engines/local.ts:311` (buildEnv), `~60-90` (resolve) |
| Workflow transitions + terminal stages | `src/domain/workflow/stages.ts:46-61` |

## Appendix B — database snapshot (read-only, 00:12–00:16 UTC)

```
user=1  project=18  workflowRun=18  task=318  taskAttempt=353  review=693
finding=3891  artifact=526  workspace=353  memoryEntry=70  costEntry=1077
approval=2  auditLog=3723  provider=4  model=32  agentRole=11  codingAgent=5
executionEngine=4  githubIntegration=1  telegramLink=1
job=7354  jobExecution=7346

runs by status: COMPLETED 2 ("Live Smoke Project" 27 Dec 19:24, mock-model tasks;
                "GitHub Delivery Live Project" 27 Dec 22:09, tasks without agent/model
                and zero attempts — API-driven delivery test), FAILED 14,
                CANCELLED 1, RUNNING 1 (cmy7y6c9e…, started 00:07:55Z)

attempts: SUCCEEDED 276 (avg 101 s, max 682 s), FAILED 75 (avg 146 s, max 1004 s),
          ORPHANED 1, RUNNING 1; 0 overlapping attempts in 288 tasks

artifacts by kind: test_run 141, workspace_files 225, changed_files 164,
                   delivery_report 2, pull_request 1

jobs: DONE 7351 (reconcile 3433, workflow.advance 3560, task.execute 348),
      PENDING 7, RUNNING 1, DEAD 4 (all task.execute)
DEAD task.execute lastError:
  - "INTERNAL: Job job_057f7b60d38841ba98405a5a timed out" (22:29:43Z)
  - "INTERNAL: Job job_ff5865e9b8ef483bbcb02a60 timed out" (22:46:36Z)
  - "INTERNAL: Job job_4ed8546642f54aa080fca978 timed out" (02:59:34Z)
  - "lease expired" (14:43:23Z)

running run at report time: cmy7y6c9e0006o127ssbk7suy (00:07:55Z),
  stage IMPLEMENTATION, tasks 13 PENDING / 2 QUEUED / 1 IN_PROGRESS / 3 IN_REVIEW
```

## Appendix C — event excerpt for the latest failed run (UTC)

```
21:36:17 RUN_CREATED
21:36:51 REQUEST_ANALYSIS -> PRODUCT_REQUIREMENTS
21:37:02 PRODUCT_REQUIREMENTS -> ARCHITECTURE
21:37:22 ARCHITECTURE -> MILESTONE_PLANNING
21:37:29 MILESTONE_PLANNING -> TASK_DECOMPOSITION
21:37:58 TASK_DECOMPOSITION -> AGENT_SELECTION -> PROVIDER_MODEL_SELECTION -> ENGINE_SELECTION
21:37:59 ENGINE_SELECTION -> IMPLEMENTATION
23:03:14 IMPLEMENTATION -> TESTING
23:07:12 TESTING -> INDEPENDENT_REVIEW
23:14:29 INDEPENDENT_REVIEW -> SECURITY_REVIEW
23:16:11 SECURITY_REVIEW -> QUALITY_GATE
23:16:11 QUALITY_GATE_EVALUATED passed=false reasons=[BLOCKING_FINDINGS_OPEN, REVIEWS_FAILED] loops=0 blocking=31
23:16:11 REMEDIATION_CREATED -> REMEDIATION -> IMPLEMENTATION
23:21:43 QUALITY_GATE_EVALUATED loops=1 blocking=7
23:23:54 QUALITY_GATE_EVALUATED loops=2 blocking=4
23:29:23 QUALITY_GATE_EVALUATED loops=3 blocking=5
23:34:11 QUALITY_GATE_EVALUATED loops=4 blocking=6
23:37:00 QUALITY_GATE_EVALUATED loops=5 blocking=4
23:40:42 QUALITY_GATE_EVALUATED loops=6 blocking=8
23:40:42 RUN_FAILED {"code":"QUALITY_GATE_FAILED","class":"POLICY",
           "message":"Quality gate failed: BLOCKING_FINDINGS_OPEN, REVIEWS_FAILED"}
```

## Appendix D — event type counts for that run

`RUN_CREATED 1 · STAGE_COMPLETED 36 · STAGE_ADVANCED 48 · EXECUTIONS_PENDING 248 · WAITING_EXTERNAL 248 · REVIEW_CREATED 84 · QUALITY_GATE_EVALUATED 7 · REMEDIATION_CREATED 6 · REMEDIATION_STARTED 6 · RUN_FAILED 1`

## Appendix E — practical notes on how to inspect further (read-only)

- Latest failed run: `SELECT * FROM "WorkflowEvent" WHERE "runId"='cmy7srby90006o1pf878p4fvy' ORDER BY seq;`
- Blocking findings at any gate: `WorkflowEvent.payload->'blockingFindingIds'` → `Finding` rows.
- Workspaces for the run: `/var/lib/orchestrator/workspaces/cmy7srbwx0003o1pf058qfic4/` (29 dirs). The most recent contain the complete Python routing project (340+ pytest tests, `Makefile` with `verify`, docs, `tools/verification_gate.py`).
- Hermes stream/session logs sit under `/var/lib/orchestrator/hermes-home/` (sessions, state.db) — not analysed for this report.
