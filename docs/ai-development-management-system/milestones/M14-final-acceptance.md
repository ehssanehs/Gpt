# M14 — Final Verification & Acceptance

Status: **Complete with documented live-credential gaps** (see `docs/FINAL-ACCEPTANCE-REPORT.md`)

## What was verified by execution
- Type-check: clean. Builds: server bundles and web production build succeed.
- Tests: 6 files / 74 tests pass on PostgreSQL 16 (`docs/testing/test-evidence.md`).
- Live smoke (API + worker + PostgreSQL + mock adapters): login → role seed → provider/model/agent/engine
  registration → project → `NEW_PROJECT` workflow → `OWNER_APPROVAL` → approve → `COMPLETED`; 2 milestones,
  3 tasks DONE, 8 reviews, 10 audit entries, estimated cost recorded, no unknown-pricing entries.
- Live readiness: `/health` 200, `/ready` 200 after worker heartbeat, `/metrics` exposes counters.
- Web: production build + `next start` serving 200s on `/`, `/login`, `/registry`.
- Hermes CLI: version + help flags verified on host; gateway flag/stream-json schema differences found and
  corrected in the adapter.

## Remaining external dependencies (owner action)
- Telegram bot token for the Orchestrator (live Bot API delivery).
- A real provider API key for the Orchestrator (live model call through the Provider Gateway).
- GitHub credentials/repository authorization for a real branch/PR delivery.
- Cloudroom deployment (optional; boundary adapter is explicit about unavailability).

Details, risk notes and acceptance matrix: `docs/FINAL-ACCEPTANCE-REPORT.md`.
