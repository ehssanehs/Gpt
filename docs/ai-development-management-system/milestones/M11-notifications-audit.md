# M11 — Notifications & Audit

Status: **Complete**

## Implemented
- Audit log for security-relevant events: login/bootstrap, user and token changes, provider/registry
  changes, approvals decisions, run pause/resume/cancel, task retry/cancel, secret writes, key rotation.
  Readable by ADMIN+ only; not deletable through the API.
- Notification rows for approval requests and delivery events, with status, attempts and `lastError`.
- Structured logging (pino) with redaction of authorization headers, tokens and secrets.

## Verification
- `tests/api/api.test.ts` — audit endpoint restricted to ADMIN+; entries present after actions.
- `tests/recovery/recovery.test.ts` — notification FAILED/SENT paths without throwing.
- Live smoke: 10 audit entries recorded across a full run.
