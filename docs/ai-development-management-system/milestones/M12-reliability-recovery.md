# M12 — Reliability, Recovery & Operations

Status: **Complete**

## Implemented
- Durable queue: `FOR UPDATE SKIP LOCKED` claiming, lease expiry recovery, attempt accounting,
  dedupe keys, retry with max attempts → `DEAD`, per-status indexes.
- Reconciler (`src/modules/recovery/reconcile.ts`): expired leases → PENDING; stale `RUNNING` attempts →
  `ORPHANED` + task back to `READY` (retry +1) with a recovery job; tasks blocked by failed dependencies →
  `BLOCKED` with explicit error; active runs missing their advance job → re-enqueued; runs `FAILED`/`CANCELLED`
  untouched. Runs periodically (`system.reconcile` job, `RECONCILE_INTERVAL_SECONDS`) and at worker start.
- Worker publishes heartbeat on start and every 15s; `/ready` reports database + fresh heartbeat.
- Ops: `deploy/backup.sh`, `deploy/restore.sh` (refuses to overwrite a non-empty schema), systemd units,
  runbook, health/readiness/metrics endpoints, `/api/v1/system/status`.

## Verification
- `tests/recovery/recovery.test.ts` — lease expiry recovery with attempt accounting; concurrent claims
  (only one worker wins); stale attempt recovery; dependency-blocked detection; run requeue; cancellation
  no-op advance.
- Live: `/ready` returned `{"status":"ready"}` after worker restart with idle heartbeat.
