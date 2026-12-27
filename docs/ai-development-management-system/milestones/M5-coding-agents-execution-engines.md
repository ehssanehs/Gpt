# M5 — Coding Agents & Execution Engines

Status: **Complete** (Hermes adapter validated against installed Hermes v1.0.2 CLI; local engine tested
with real child processes; Cloudroom boundary explicit)

## Implemented
- `CodingAgentAdapter` contract: `validateConfig`, `discover`, `buildInvocation`, `parseResult`.
- **Hermes adapter** — one-shot `hermes chat --query-file - --oneshot --format stream-json --in <workspace>
  --max-turns N --pass-session-id [--model] [--provider]`. Tolerant JSONL parser (session id, usage from
  `tokens`/`usage`, result text preference, changed files, test results).
- **CLI generic adapter** — argv template with `{prompt_file}` / `{workspace}` placeholders for other
  coding CLIs.
- **Mock adapter** — deterministic outputs for tests and labelled smoke runs.
- `ExecutionEngineAdapter` contract + **LocalExecutionEngine** (spawn with argv only, workspace jail with
  path traversal rejection, whitelisted env, process-group kill on timeout/cancel, stdout/stderr capture,
  duration, exit code) and **Cloudroom** boundary adapter (`available: false` with message until a
  deployment is configured).
- Discovery endpoints for coding agents; adapter availability surfaced to the UI.

## Live validation notes
- `hermes --version` → `Hermes Agent v1.0.2 (2026.9.24) · stable · local 750c82d8c6ea`.
- Probe run revealed the gateway rejects `--run-budget` (`Unsupported gateway CLI options: --run-budget`)
  and emits `result` events with `tokens: {input, output, total, cache_read, cache_write}`. Adapter and
  parser were corrected (flag opt-in, schema accepted) and covered by tests.

## Verification
- `tests/adapters/adapters.test.ts` — Hermes argv/stdin/parsing (incl. real v1.0.2 result event shape),
  CLI generic, mock; local engine timeout/cancel/jail/env whitelist/prompt file.
