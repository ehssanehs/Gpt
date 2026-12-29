# AI Development Orchestrator — Features and Capabilities

This guide describes what the Orchestrator does, what it is made of, and what it deliberately does
not do. It is current for repository HEAD `2f2ac47` (December 2026).

## 1. What the Orchestrator is

The AI Development Orchestrator is a self-hosted, multi-project **AI development management system**.
You hand it an outcome ("build this", "change this existing repository") and it runs the whole
engineering loop by itself: requirements, architecture, milestones, task decomposition, coding-agent
execution, independent review, remediation, quality gate, optional pull request, owner approval and
delivery. Every step is recorded in PostgreSQL, so a run can be inspected, paused, resumed, audited and
costed after the fact.

It is an independent product. No provider, coding agent or execution engine is hard-coded: they are rows
in registry tables and are resolved per role. OpenRouter, Anthropic, Gemini, OpenAI-compatible
(DeepSeek, self-hosted, custom), Hermes CLI, Codex, Claude Code, OpenCode, local processes and mock
adapters are all adapters behind the same contracts.

## 2. Capability map

### 2.1 Projects and requests

- **Project** = a name, an objective, an optional policy, an optional repository URL, a budget and its
  own memory, milestones, tasks, reviews, findings and runs.
- **Run kinds**: `NEW_PROJECT` (plan and build from the objective), `FEATURE`, `BUGFIX`, `REMEDIATION`,
  `DELIVERY`. For every kind except `NEW_PROJECT`, the change text comes from the run input
  (`input.request`), so a follow-up run plans only the change on top of what already exists.
- **Idempotent run creation**: `idempotencyKey` on a run start returns the existing run instead of
  creating a duplicate.
- **Project memory** (`OBJECTIVE`, `REQUIREMENT`, `ARCHITECTURE`, `DECISION`, `FINDING`, `CONSTRAINT`,
  `REPORT`, `NOTE`) is written both by planners/reviewers and by you: a note you add becomes context
  for later planning and implementation.

### 2.2 The workflow pipeline

Stages run in order, each one is a durable step with its own timeout, attempt counter and event trail:

`REQUEST_ANALYSIS` → `PRODUCT_REQUIREMENTS` → `ARCHITECTURE` → `MILESTONE_PLANNING` →
`TASK_DECOMPOSITION` → `AGENT_SELECTION` → `PROVIDER_MODEL_SELECTION` → `ENGINE_SELECTION` →
`IMPLEMENTATION` → `TESTING` → `INDEPENDENT_REVIEW` → `SECURITY_REVIEW` → `QUALITY_GATE` →
`GITHUB_PULL_REQUEST` → `OWNER_APPROVAL` → `DELIVERY` → `COMPLETED`

- `REMEDIATION` sits between `QUALITY_GATE` and `IMPLEMENTATION`: the gate creates **one**
  remediation task per cycle covering all blocking findings, then the run goes back through
  implementation, testing and review.
- `QUALITY_GATE`, `REMEDIATION`, `OWNER_APPROVAL` and `COMPLETED` are recorded as stage events in the
  order they were executed; a run can also be paused, resumed or cancelled between steps.
- A run has a wall-clock ceiling (`DEFAULT_RUN_MAX_MINUTES`, default 240) and a remediation budget
  (`maxRemediationLoops`, default 6, per project policy).

### 2.3 Task execution and workspaces

- Each task attempt gets its own workspace directory under `WORKSPACE_ROOT`; the workspace of a
  successful attempt seeds the next one, so a project accumulates code across tasks and runs.
- For a repository-backed project the local engine clones the repository (unauthenticated, so the
  repository must be public) and the clone is preserved while changes accumulate on top of it.
- **Coding agents**: `hermes` (Hermes CLI, supports yolo mode, maxTurn limits, custom Hermes home and
  provider pass-through), `cli-generic` (any command-line coding agent described by configuration),
  `mock` (tests).
- **Execution engines**: `local` (child process with path jail, env whitelist and timeout),
  `cloudroom` (boundary adapter), `mock`.
- **Task attempts** carry exit code, duration, token usage, cost estimate, output artifact and
  evidence. Retries are bounded per task (`retryCount`), failed tasks can be retried, cancelled and
  blocked-by-dependency are all explicit statuses.
- **Dependencies**: `HARD` and `SOFT` task dependencies gate when a task becomes `READY`; the workflow
  re-evaluates them every pass.

### 2.4 Verification evidence

Every attempt produces machine-collected evidence, not just the agent's claim:

- `test_run` artifacts: each verification command with exit code, timeout flag, output tail and a
  SHA-256 hash (explicit `policy.testCommands`, Makefile targets such as `verify`/`test`/`check`/`lint`,
  `npm test`, `pytest`/`unittest`, lint/typecheck commands found in the project).
- `changed_files` and `workspace_files` artifacts (tool and cache directories such as `.cache`,
  `.local`, `.ruff_cache`, `.pytest_cache`, `node_modules`, `venv`, `dist`, `coverage` are excluded).
- Reviewers receive the evidence rendered per command (command, exit code, source, output tail).

A success claim with no delivered file and no passing test is recorded as a failed attempt.

### 2.5 Independent review and findings

- Three review kinds: `CODE`, `SECURITY`, `QA`. Each role declares which reviews it requires
  (developers: CODE + QA + SECURITY, documentation: CODE + QA, others: QA).
- Reviews produce findings with severity `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`, and a verdict
  `PASS` or `FAIL`. Findings are de-duplicated by normalised title per task.
- A finding is resolved when its remediation task lands or when a later review of the same task and
  kind passes; a review that could not be performed (provider timeout) is retried on the next review
  pass instead of being recorded as a blocking verdict.
- The quality gate blocks on: tasks not done, **open CRITICAL/HIGH findings**, missing or effectively
  failed required reviews, and a blocked budget. A `FAIL` verdict that shows no open CRITICAL/HIGH
  finding does not block.
- **Convergence guards**: the gate keeps a history of blocking counts; two consecutive cycles without
  a decrease stop the run with `REMEDIATION_STAGNATED` instead of burning the whole budget. When only
  reviews fail and no remediation task exists, a fresh review pass is scheduled instead of failing.

### 2.6 Cost control

- Every provider call writes a cost entry (provider, model, role, task, attempt, tokens in/out,
  estimated USD, optional actual USD). Unknown pricing is surfaced as unknown instead of invented.
- Per-project **budget** with an optional hard limit; every new project gets a default hard budget
  (`DEFAULT_PROJECT_BUDGET_USD`, default 25 USD) so a runaway loop cannot spend without bound.
- Cost summaries per project (`GET /api/v1/projects/:id/cost-summary`) and global usage
  (`GET /api/v1/costs/usage`); the Telegram bot has `/cost`.

### 2.7 Governance, security and approvals

- **RBAC** with four roles: `OWNER`, `ADMIN`, `OPERATOR`, `VIEWER`; every route declares the minimum
  role and object ownership is checked.
- **Authentication**: JWT sessions (`SESSION_TTL_HOURS`, default 168 h) and hashed API tokens with
  scopes (`POST /api/v1/api-tokens`).
- **Approvals**: a delivery approval is required by default before `DELIVERY`
  (`policy.approvals.deliveryApproval` can disable it), and sensitive actions (`PRODUCTION_DEPLOY`,
  `DESTRUCTIVE_DATA_OPERATION`, `PROTECTED_BRANCH_MERGE`, `EXTERNAL_PERMISSION_CHANGE`,
  `UNAPPROVED_SPEND`, `IRREVERSIBLE_INFRA_CHANGE`, `OUT_OF_SCOPE_ACTION`, `SENSITIVE_DATA_OPERATION`)
  always raise an approval request. Spend above `unapprovedSpendThresholdUsd` also raises one.
- **Secrets are write-only**: provider API keys and GitHub tokens are encrypted at rest with
  AES-256-GCM (`ORCHESTRATOR_ENCRYPTION_KEY`), never returned by any endpoint, and the key can be
  rotated with `npm run rotate-key`.
- **Hardening**: zod-validated input on every route, rate limiting (disable only for tests with
  `DISABLE_RATE_LIMIT`), timing-safe webhook verification (`GITHUB_WEBHOOK_SECRET`,
  `TELEGRAM_WEBHOOK_SECRET`), audit log of every privileged action, workspace path jail and
  environment whitelisting for agent processes.
- **Trust boundary**: a local agent process is a trusted child (shell policy, path jail, env
  whitelist), not a hostile-child container sandbox. Run the worker in a container when repository
  content is untrusted.

### 2.8 GitHub integration and delivery

- Integration is registered per project (`PUT /api/v1/projects/:id/github`) with `repoFullName`,
  `defaultBranch` and auth mode; credentials come from `GITHUB_TOKEN` (PAT, scopes `repo`,
  `workflow`, `gist`, `read:org`) or a GitHub App (`GITHUB_APP_ID`, private key, installation id).
- At `GITHUB_PULL_REQUEST` the delivered workspace is committed to a branch
  `orchestrator/run-<suffix>` on top of the default branch through the Git Data API (tree, commit,
  branch/ref update) and a pull request is opened with the completed task list in its body. The PR
  number, URL, branch, file count and commit are stored on the run and as a `pull_request` artifact.
- Projects without an integration skip the PR stage and still produce a `delivery_report` artifact.

### 2.9 Interfaces

- **REST API** (`Fastify`, prefix `/api/v1`) — projects, runs, tasks, reviews, findings, approvals,
  costs, budgets, memory, registry (providers, models, agent roles, coding agents, execution engines),
  users, API tokens, audit, system status, GitHub and Telegram webhooks. Health: `/health`, `/ready`,
  `/metrics`.
- **Web dashboard** (Next.js App Router) — projects, registry, reviews, executions, approvals, costs
  and system status.
- **Telegram bot** (`@Orchest_ai_bot` style, token owned by the Orchestrator; long polling or
  webhook) — `/new`, `/change`, `/projects`, `/runs`, `/status`, `/cost`, `/approvals`, `/approve`,
  `/reject`, `/pause`, `/resume`, `/cancel`, `/link`, `/menu`, `/help`. Identity is bound through a
  one-time link code; Telegram only calls the same services as the API.

### 2.10 Durability and recovery

- The queue is a PostgreSQL table (no Redis/BullMQ): jobs are enqueued with a dedupe key, claimed with
  a lease, retried with backoff and timed out per kind.
- A worker heartbeat is exposed on `/ready`; the reconciler detects expired leases, marks stale
  attempts `ORPHANED`, re-queues tasks, promotes tasks blocked by a cleared dependency, re-queues runs
  that lost their advance job, and never kills an execution owned by the live worker.
- `POST /api/v1/workflows/:id/pause`, `/resume`, `/cancel`; `POST /api/v1/workflows/:id/resume` on a
  failed run clears the error, resets the remediation budget and re-enters at the right stage.
- Workflow events are sequenced per run (`GET /api/v1/workflows/:id/events`), so the whole history is
  reconstructable.

## 3. What the Orchestrator does not do (by design or today)

- It does not merge pull requests or push to protected branches; delivery stops at the PR and the
  owner's approval.
- Private repositories cannot be cloned yet (the local engine clones without credentials).
- Coding-agent process isolation is a trusted-child boundary, not a container sandbox.
- It does not invent vendor pricing; unknown model prices are reported as unknown.
- It does not manage a deployment or a production environment for the delivered project.
- Review prompts include at most 16 files / 12 KB of evidence per file set; very large repositories
  need chunking (not implemented yet).
- Cost entries for Hermes-CLI attempts are attributed to the role and task but not to a provider or
  model id.
- The web dashboard shows the stored project status (`ACTIVE`, `COMPLETED`, …); the effective status
  of the latest run is shown by the Telegram bot and `GET /api/v1/workflows`.
