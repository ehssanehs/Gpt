# AI Development Orchestrator — Installation, Upgrade and Configuration

This guide covers a local development install, a production install with systemd and PostgreSQL, the
configuration that must exist before the first run, and the routine operations (upgrade, backup,
restore, key rotation). Commands assume Linux and a Bash shell.

## 1. Prerequisites

| Component | Requirement |
|---|---|
| Node.js | 22 or newer (26 is verified on the reference host) |
| PostgreSQL | 16 (local package or Docker) |
| npm | bundled with Node |
| Build tools | none beyond npm (esbuild bundles the server and worker) |
| Optional | Docker / Docker Compose, systemd, nginx as a reverse proxy, a Telegram bot token, a GitHub token or GitHub App |

A coding agent to execute tasks: Hermes CLI (`hermes chat --query-file - --oneshot --format stream-json`)
installed on the same host or reachable by the worker, or any command-line agent described by a
`cli-generic` coding-agent record. For offline or test runs the `mock` provider, agent and engine need
nothing.

## 2. Environment file

All configuration is environment-driven and validated at boot (`src/config/env.ts`); the process exits
on a missing or invalid required value. Copy `.env.example` and edit it:

| Variable | Default | Meaning |
|---|---|---|
| `NODE_ENV` | `development` | `development` / `test` / `production` |
| `DATABASE_URL` | — (required) | PostgreSQL URL, e.g. `postgresql://orchestrator:pass@127.0.0.1:5432/orchestrator` |
| `TEST_DATABASE_URL` | — | dedicated database for the test suite; never point it at production |
| `PORT` | `4000` | API listen port |
| `HOST` | `127.0.0.1` | API bind address |
| `WEB_ORIGIN` | `http://127.0.0.1:3000` | CORS allowlist for the dashboard |
| `PUBLIC_URL` | `http://127.0.0.1:4000` | outbound callback base URL (Telegram webhook, links) |
| `ORCHESTRATOR_ENCRYPTION_KEY` | — (required) | base64 32-byte key for AES-256-GCM secret storage (`openssl rand -base64 32`) |
| `BOOTSTRAP_TOKEN` | — | one-time token required by the owner bootstrap |
| `WORKSPACE_ROOT` | `./.data/workspaces` | per-attempt workspace jail |
| `ARTIFACT_ROOT` | `./.data/artifacts` | artifacts (attempt output, delivery reports) |
| `LOG_LEVEL` | `info` | pino level; request and secret paths are redacted |
| `WORKER_CONCURRENCY` | `2` | parallel claim loops in the worker (1–64) |
| `WORKER_LEASE_SECONDS` | `120` | job lease; an expired lease is reclaimed by recovery |
| `RECONCILE_INTERVAL_SECONDS` | `30` | recovery sweep cadence |
| `STEP_TIMEOUT_MS` | `900000` | wall-clock budget for one workflow step |
| `WORKER_JOB_TIMEOUT_MS` | `3000000` | wall-clock budget for one job (covers a 30-minute task attempt) |
| `DEFAULT_PROJECT_BUDGET_USD` | `25` | hard USD budget applied to every new project |
| `DEFAULT_RUN_MAX_MINUTES` | `240` | wall-clock ceiling for one run |
| `SESSION_TTL_HOURS` | `168` | JWT session lifetime |
| `GITHUB_TOKEN` | — | personal access token (alternative to a GitHub App) |
| `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_INSTALLATION_ID` | — | GitHub App credentials (preferred) |
| `GITHUB_WEBHOOK_SECRET` | — | HMAC secret for `POST /api/v1/webhooks/github` |
| `GITHUB_API_BASE` | `https://api.github.com` | API base (GitHub Enterprise) |
| `TELEGRAM_BOT_TOKEN` | — | Telegram bot token |
| `TELEGRAM_WEBHOOK_SECRET` | — | secret for the webhook endpoint |
| `TELEGRAM_POLLING` | `false` | `true` = long polling (`getUpdates`) instead of a public webhook |
| `TELEGRAM_ALLOWED_CHAT_IDS` | — | comma-separated allowlist of chat ids |
| `TELEGRAM_API_BASE` | `https://api.telegram.org` | Telegram API base |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | — | optional OTLP endpoint |
| `DISABLE_RATE_LIMIT` | `false` | tests only |
| `LIVE_PROVIDER_TESTS`, `LIVE_HERMES_TESTS`, `LIVE_GITHUB_TESTS`, `LIVE_TELEGRAM_TESTS` | `false` | opt-in live test gates |

Secrets (`*_TOKEN`, `*_SECRET`, `ORCHESTRATOR_ENCRYPTION_KEY`, the private key) belong in the
environment file with mode `0600`, owned by the service user.

## 3. Local development install

```bash
cp .env.example .env
# edit .env: DATABASE_URL, ORCHESTRATOR_ENCRYPTION_KEY, BOOTSTRAP_TOKEN
npm ci
npx prisma migrate deploy
npm run build            # dist/server.js and dist/worker.js
npm test                 # needs TEST_DATABASE_URL pointing at a separate database

npm start                # terminal 1: API on :4000
npm run start:worker     # terminal 2: worker

cd web && npm ci && npm run build && npm start    # terminal 3: dashboard on :3000
```

Create the first owner account (one-time, requires `BOOTSTRAP_TOKEN` in the environment):

```bash
npx tsx src/scripts/bootstrap.ts --email you@example.com --name "Your Name" --password '<strong-password>'
```

The dashboard reads the API base from `NEXT_PUBLIC_API_URL` (default `http://127.0.0.1:4000`); set it
before `npm run build` when the API is not on that address.

## 4. Production install (systemd, single host)

Layout used by the shipped unit files:

| Path | Contents |
|---|---|
| `/opt/ai-development-orchestrator` | application code, built `dist/`, built web app |
| `/etc/orchestrator/orchestrator.env` | environment file (mode 0600) |
| `/var/lib/orchestrator` | `workspaces/`, `artifacts/`, `reports/` (writable by the service user) |
| `/var/backups/orchestrator` | backups written by the backup unit |

```bash
# 1. service user and directories
useradd -r -m -d /var/lib/orchestrator -s /usr/sbin/nologin orchestrator
install -d -o orchestrator -g orchestrator /opt/ai-development-orchestrator \
  /var/lib/orchestrator/workspaces /var/lib/orchestrator/artifacts /var/lib/orchestrator/reports \
  /var/backups/orchestrator
install -d -m 0750 -o root -g orchestrator /etc/orchestrator

# 2. database
sudo -u postgres createuser --pwprompt orchestrator
sudo -u postgres createdb -O orchestrator orchestrator

# 3. code
git clone https://github.com/ehssanehs/ai-development-orchestrator.git /opt/ai-development-orchestrator
cd /opt/ai-development-orchestrator
cp .env.example /etc/orchestrator/orchestrator.env && chmod 0600 /etc/orchestrator/orchestrator.env
# edit /etc/orchestrator/orchestrator.env: DATABASE_URL, ORCHESTRATOR_ENCRYPTION_KEY, WORKSPACE_ROOT,
# ARTIFACT_ROOT, PUBLIC_URL, WEB_ORIGIN, provider keys only if you use a static GitHub token, ...

# 4. dependencies, schema, build (as root or the service user; keep ownership on /opt)
npm ci
set -a && . /etc/orchestrator/orchestrator.env && set +a
npx prisma migrate deploy
npm run build
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator

# 5. web dashboard
cd web
NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm ci
NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm run build
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator/web

# 6. services
install -m 0644 deploy/orchestrator-api.service deploy/orchestrator-worker.service \
  deploy/orchestrator-web.service deploy/orchestrator-backup.service deploy/orchestrator-backup.timer \
  /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now orchestrator-api orchestrator-worker orchestrator-web
systemctl enable --now orchestrator-backup.timer

# 7. checks
curl -s http://127.0.0.1:4000/health
curl -s http://127.0.0.1:4000/ready          # {"status":"ready","components":{...}}
curl -s http://127.0.0.1:4000/metrics | head
```

The API and the worker run as the same unprivileged user with `ProtectSystem=strict`,
`ProtectHome=true`, `PrivateTmp=true` and `ReadWritePaths=/var/lib/orchestrator`. The dashboard binds
to `127.0.0.1:3000`; expose it through a reverse proxy (nginx) and keep the API on `127.0.0.1:4000`
unless you front it with TLS.

Create the owner account with the bootstrap script (run it from `/opt/ai-development-orchestrator`
with the environment file loaded).

### Docker Compose (alternative)

```bash
cp .env.example .env    # set POSTGRES_PASSWORD, ORCHESTRATOR_ENCRYPTION_KEY, BOOTSTRAP_TOKEN
docker compose up -d --build postgres api worker web
docker compose run --rm migrate
```

## 5. First-run configuration (nothing is seeded except role profiles)

1. **Provider** — `POST /api/v1/providers` with `{key, name, kind, config, apiKey}`. Kinds:
   `openrouter`, `anthropic`, `gemini`, `openai`, `openai-compatible`, `deepseek`, `self-hosted`,
   `custom`, `mock`. The API key is encrypted; `POST /api/v1/providers/:key/check` validates it.
2. **Models** — `POST /api/v1/models` with `{providerKey, modelId, displayName, inputCostPer1M,
   outputCostPer1M, supportsTools, supportsStructuredOutput, enabled}`. Disable a model rather than
   deleting it if you want history to keep working.
3. **Agent roles** — `POST /api/v1/agent-roles/seed-defaults` creates the 11 default role profiles
   (developer, debugging, qa_engineer, code_reviewer, security_reviewer, architect, product_manager,
   project_manager, documentation, cost_analyst, release_manager). Use `POST /api/v1/routing/preview`
   to see which model a role resolves to.
4. **Coding agent** — `POST /api/v1/coding-agents` with `kind: hermes | cli-generic | mock` and a
   `config` object. For Hermes:

   ```json
   {
     "key": "hermes", "name": "Hermes CLI", "kind": "hermes", "enabled": true,
     "config": {
       "yolo": true,
       "maxTurns": 60,
       "hermesHome": "/var/lib/orchestrator/hermes-home",
       "passProvider": true,
       "providerName": "openrouter"
     }
   }
   ```

   `yolo` runs the CLI without interactive prompts, `maxTurns` caps the agent loop, `hermesHome` keeps
   the agent's own configuration away from the service home, `passProvider`/`providerName` add
   `--provider <name>` to the CLI invocation.
5. **Execution engine** — `POST /api/v1/execution-engines` with `kind: local | cloudroom | mock`.
   `local` runs the agent as a child process inside the workspace jail with an env whitelist.
6. **GitHub (optional)** — `PUT /api/v1/projects/:id/github` with `{repoFullName, defaultBranch,
   authMode}`. Authentication comes from `GITHUB_TOKEN` in the environment, or from the GitHub App
   variables; a per-project token can also be supplied in the request body (encrypted at rest).
7. **Telegram (optional)** — create a bot with BotFather, set `TELEGRAM_BOT_TOKEN`, set
   `TELEGRAM_POLLING=true` (no public webhook needed) or configure a webhook with
   `TELEGRAM_WEBHOOK_SECRET`. Issue a link code from the API (`POST /api/v1/telegram/link-code`) and
   send `/link <CODE>` to the bot.
8. **Project policy** — per project `policy` JSON: `maxRemediationLoops` (default 6), `testCommands`,
   `maxRunMinutes`, `approvals.deliveryApproval`, `approvals.unapprovedSpendThresholdUsd`,
   `approvals.requiredFor`, `allowedPaths`, `deniedPaths`, `allowNetwork`, `defaultEngine`,
   `maxConcurrentTasks`. A project budget is set with `PUT /api/v1/projects/:id/budget`
   (`{limitUsd, hardLimit}`).

## 6. Upgrade

Take a backup first; the database is the only state that cannot be rebuilt from files.

```bash
BACKUP_DIR=/var/backups/orchestrator DATABASE_URL="…" ./deploy/backup.sh
cd /opt/ai-development-orchestrator
git pull --ff-only origin main
npm ci
set -a && . /etc/orchestrator/orchestrator.env && set +a
npx prisma migrate deploy
npm run build
(cd web && npm ci && NEXT_PUBLIC_API_URL=http://127.0.0.1:4000 npm run build)
chown -R orchestrator:orchestrator /opt/ai-development-orchestrator
systemctl restart orchestrator-api orchestrator-worker orchestrator-web
curl -s http://127.0.0.1:4000/ready
```

Rollback: stop the services, `git checkout <previous-tag-or-sha>`, reinstall dependencies, rebuild,
and — only when the release added migrations — restore the database dump taken before the upgrade
(`DATABASE_URL="…" ./deploy/restore.sh /var/backups/orchestrator/orchestrator-<stamp>.dump`), then run
`npx prisma migrate deploy` and start the services again. Running runs are durable across the restart:
the worker claims their queued jobs again on startup.

## 7. Backup, restore, key rotation

- **Backup** — `deploy/backup.sh` dumps the database (custom format), tars `ARTIFACT_ROOT`, writes a
  `.sha256` sidecar and keeps the newest 14 dumps. `deploy/orchestrator-backup.timer` runs it nightly
  at 02:30 (with a randomized delay).
- **Restore** — `deploy/restore.sh <dump>` restores into a fresh database and refuses to overwrite an
  existing schema unless `FORCE=1`. After a restore run `prisma migrate deploy` and smoke-test
  `/health` and `/ready`.
- **What to back up** — the database dump, `WORKSPACE_ROOT` if you need historical workspaces,
  `ARTIFACT_ROOT`, and the environment file (specifically `ORCHESTRATOR_ENCRYPTION_KEY`: without it the
  stored provider keys cannot be decrypted).
- **Encryption key rotation** — generate a new key and run:

  ```bash
  ORCHESTRATOR_OLD_ENCRYPTION_KEY='<old>' ORCHESTRATOR_ENCRYPTION_KEY='<new>' npm run rotate-key
  ```

  then update the environment file and restart the services.

## 8. Health, logs, and everyday checks

| Check | Command |
|---|---|
| Liveness | `curl -s http://127.0.0.1:4000/health` |
| Readiness (database + fresh worker heartbeat) | `curl -s http://127.0.0.1:4000/ready` |
| Metrics | `curl -s http://127.0.0.1:4000/metrics` |
| System status (queue, worker, providers, recent jobs) | `GET /api/v1/system/status` |
| Logs | `journalctl -u orchestrator-api -u orchestrator-worker -u orchestrator-web -f` |
| Queue and job state | `GET /api/v1/system/status` → `queue`, `recentJobs` |
| Audit trail | `GET /api/v1/audit` |

## 9. Troubleshooting

| Symptom | Where to look | Typical cause and fix |
|---|---|---|
| `/ready` returns not ready | `components.database`, `components.worker` | database unreachable, or the worker is not running / heartbeat stale — `systemctl status orchestrator-worker` |
| `TASKS_NOT_DONE` at the gate | `GET /api/v1/projects/:id/tasks` | a task failed its attempts or is `BLOCKED` on a dependency; retry it or fix the dependency |
| `BLOCKING_FINDINGS_OPEN` | `GET /api/v1/projects/:id/reviews` | CRITICAL/HIGH findings without a landed remediation; let a remediation cycle run or resolve the finding |
| `REMEDIATION_STAGNATED` | gate history in the run state | blocking findings did not decrease for two cycles; inspect the findings, adjust the request or the workspace policy, then resume |
| `BUDGET_BLOCKED` | `GET /api/v1/projects/:id/cost-summary` | the project budget is exhausted; raise `limitUsd` or lower model cost |
| Provider `401` / `403` | `POST /api/v1/providers/:key/check` | wrong or expired key; keys are write-only, re-save the provider to change it |
| Model error "not available on provider" | `POST /api/v1/routing/preview` | the role routed to a model the provider does not serve, or to a disabled model |
| A review says "could not be performed" | workflow events | the provider call timed out or failed; the orchestrator retries unavailable reviews on the next pass |
| Telegram bot silent | `TELEGRAM_POLLING`, `TELEGRAM_BOT_TOKEN`, link state | bot token wrong, polling disabled and no webhook, or the chat is not linked (`/link`) |
| PR creation fails | run state `github.reason`, audit `GITHUB_PR_FAILED` | missing integration, token scope, or the repository does not exist |
