# Proposed Step 3.2.6 — Session & Payment Integration Specification

**Assessment-only.** No production code, schema, migration, test, documentation, branch, PR, or commit was created. The repository was inspected at:

```text
origin/main = 4f0197eccc94070e67cfc4fed6be917066d3d84d
PR #28 merged
```

Local `main` was behind and was fast-forwarded to that SHA before inspection. The working tree contains only the two protected harness modifications. No tests were run because this is a source-level assessment.

---

## 1. Current-State Assessment

### 1.1 Session lifecycle

| Behavior | Current implementation | Evidence |
|---|---|---|
| `scheduled → in_progress` | `startSession()`; `STARTABLE = {"scheduled"}` | `apps/api/src/tenant/business/sessions.service.ts:832`, `:63` |
| `in_progress → completed` | `completeSession()` sets `endedAt` and `durationMin` | `sessions.service.ts:863` |
| `scheduled|in_progress → canceled` | `cancelSession()` | `sessions.service.ts:905`, `:64` |
| Terminal restrictions | `completed`/`canceled` reject `startedAt`/`employeeId` edits and all service-line mutations | `sessions.service.ts:68`, `:788`, `:1241` |
| `no_show` | Not startable/completable/cancelable; service-line mutation returns invalid transition. It is **not** in the terminal set, so `startedAt`/`employeeId` PATCH behavior differs from completed/canceled. | `sessions.service.ts:61-68`, `:788` |

**Important finding:** `completeSession()` validates only:

- session row lock;
- employee scope;
- `If-Match`;
- current status is `in_progress`;
- `endedAt >= startedAt`.

It does **not**:

- inspect service lines;
- inspect payments or refunds;
- compute `paidTotal` or `balanceDue`;
- read `business_settings.allow_credit`;
- verify `requires_service_lines`.

Evidence: `apps/api/src/tenant/business/sessions.service.ts:863-903`.

### 1.2 Session service lines

Implemented in `sessions.service.ts`:

- Add: `:176-309`
- Edit: `:312-469`
- Remove: `:477-572`
- Service-line read projection: `getSession()` at `:150`
- Financial snapshots are derived from the live `Service` catalog.
- Financial calculations use `apps/api/src/tenant/common/session-financials.ts`.
- All line mutations:
  - require `If-Match` (`:1228`);
  - lock the session `FOR UPDATE` (`:1306`);
  - lock service-line rows (`:1209`);
  - reject terminal sessions (`:241`);
  - reject sessions with any payment/refund (`:1195-1205`);
  - reject incomplete legacy snapshots (`:1244-1250`).
- Last-line deletion is blocked when a non-zero session discount would be stranded; zero-discount last-line deletion sets all session totals to zero.
- Remaining line tax amounts are recalculated after Add/Edit/Delete.
- Financial snapshots of remaining lines are preserved, except derived `tax_amount`.

Current persisted session response fields:

```text
id, customerId, employeeId, status, startedAt, endedAt, durationMin,
nextVisitAt, notes, paymentStatus,
totals: { subtotal, discount, tax, total },
createdAt, updatedAt
```

Evidence: `sessions.service.ts:1452-1467`.

**Missing:**

- `paidAmount`
- `balanceDue`
- any session-level accounting summary

The API design document shows `paidAmount` and `balanceDue` in the session response (`docs/architecture/api-design.md:365-366`), but `SessionsService.view()` does not emit them.

### 1.3 Payment integration

Implemented in `apps/api/src/tenant/business/payments.service.ts`:

- `POST /api/v1/payments` at `:161`
- `POST /api/v1/payments/:id/refund` at `:242`
- Payment creation requires `Idempotency-Key`.
- Session association is optional but validated against the customer relationship.
- Session row is locked before accounting (`:185-190`).
- Multiple partial payments are supported; paid amounts are summed by `computeSessionAccounting()`.
- `recalculateSessionStatus()` (`:527`) derives:

```text
paidTotal <= 0                 → unpaid
0 < paidTotal < sessionTotal   → partial
paidTotal >= sessionTotal      → paid
```

- `customers.total_spent` is incremented atomically for `payment` and `deposit`, not `adjustment` (`:216-218`, `:551`).
- Refunds:
  - create an independent refund row;
  - lock session then payment (`:270-288`);
  - update cumulative `refunded_amount`;
  - decrement `customers.total_spent`;
  - recalculate session payment status;
  - do **not** change `customer_sessions.total`.
- Adjustment rows:
  - do not affect `paidTotal`, `balanceDue`, or `total_spent`;
  - do trigger `recalculateSessionStatus()` for the linked session because all session payments take that path (`:210-214`), which can update `payment_status`/`updated_at` even though the accounting value is unchanged.

Accounting helper:

`apps/api/src/tenant/common/session-accounting.ts:61-100`

```text
sessionTotal = stored total when > 0, else SUM(session_services.line_total)
paidTotal    = SUM(amount - refunded_amount) over payment/deposit rows
balanceDue   = GREATEST(sessionTotal - paidTotal, 0)
```

Refund rows are deliberately not counted again; the original payment’s `refunded_amount` is authoritative.

### 1.4 Explicit answers to the architectural questions

#### Can a session be completed while it has an outstanding balance?

**Currently: yes.**

`completeSession()` does not call `computeSessionAccounting()` and does not read `allow_credit`. A session with `total = 10,000,000`, `paidTotal = 0` can be completed. Its `payment_status` remains `unpaid`.

**Documented rule:** the opposite:

> “A session cannot be completed with `balanceDue > 0` unless `allowCredit` is true for the tenant.”

Evidence: `docs/architecture/api-design.md:442`.

This is a concrete documentation/implementation contradiction. It requires a Product Owner decision before behavior changes.

#### Should overpayment be allowed?

**Currently: yes, without limit.**

`parseCreate()` validates only that `amount` is a positive safe integer within `DECIMAL(14,0)` (`payments.service.ts:790-815`). It does not compare the payment to the session `total` or `balanceDue`. If the client sends more than the session total:

- the payment is recorded;
- `paidTotal` exceeds `sessionTotal`;
- `balanceDue` is clamped to zero (`session-accounting.ts:90`);
- `customers.total_spent` increases by the full amount.

There is no separate overpayment, tip, or customer-credit ledger. This is a product decision, not a safe assumption.

#### Can a session receive multiple partial payments?

**Yes.** `computeSessionAccounting()` sums all `payment` and `deposit` rows net of their own refunded amounts. `recalculateSessionStatus()` produces `partial` until the total is covered. There is no maximum payment count and no per-payment cap. Current behavior should be preserved unless the Product Owner says otherwise.

#### What happens when a refund is issued after session completion?

**Currently, the refund is allowed.**

`refundPayment()` does not inspect the linked session’s status. The owner-only refund path:

- creates a refund row;
- updates the original payment’s cumulative `refunded_amount`;
- decrements `customers.total_spent`;
- recalculates the session’s `payment_status` to `partial` or `unpaid`;
- leaves the session status as `completed`.

Therefore a completed session can move from `paid` to `partial`/`unpaid` after completion. That directly interacts with any future “no balance at completion” rule.

#### Should a completed session ever be financially editable?

**Current behavior is split:**

- Service-line add/edit/remove: **blocked** by `SESSION_TERMINAL`.
- `startedAt`/`employeeId`: **blocked** for completed/canceled.
- `notes`/`nextVisitAt`: still editable.
- Payments: **still creatable** against a completed session; payment creation never checks session status.
- Refunds: **still allowed** for completed sessions.
- Session totals: no endpoint directly edits them.

This is not a single coherent policy. The Product Owner must decide whether completed sessions may receive payments/refunds, and whether a refund may reopen a balance.

#### How should adjustments affect session totals and customer spending?

**Current M1.6 behavior:**

- `adjustment` rows do not affect `paidTotal`, `balanceDue`, gross/net summary, or `customers.total_spent`.
- They are accounting notes only.
- They can still cause a session `payment_status` recalculation and `updated_at` update because the recalculation path is shared.

This matches the M1.6 decision record (`docs/implementation/m1.6-decision-record.md` §2) and should remain unchanged unless the Product Owner explicitly changes adjustment semantics.

#### How should legacy sessions without complete service-line snapshots behave?

**Current behavior:**

- They are readable; NULL `durationMin`/`taxRate`/`taxAmount` are preserved.
- Any service-line add/edit/remove is rejected with `SESSION_LEGACY_LINES` (`sessions.service.ts:1244`).
- Completion does not inspect service lines or snapshots.
- `requires_service_lines` was backfilled to `false` for pre-0006 sessions; new sessions default to `true` (`packages/db-tenant/prisma/migrations/0006_session_requires_service_lines/migration.sql`).
- No historical financial values are backfilled.

A future completion gate must explicitly skip the line-count requirement when `requiresServiceLines = false`.

---

## 2. Existing Behavior That Must Remain Unchanged

Unless the Product Owner explicitly decides otherwise, preserve:

1. Lifecycle transitions and terminal behavior:
   - `scheduled → in_progress`
   - `scheduled|in_progress → canceled`
   - `in_progress → completed`
   - completed/canceled terminal line-mutation behavior.
2. Mandatory `If-Match` for `start`, `complete`, `cancel`, and all service-line mutations.
3. Error semantics:
   - `428 PRECONDITION_REQUIRED`
   - `412 PRECONDITION_FAILED`
   - `409 SESSION_TERMINAL`
   - `409 SESSION_INVALID_TRANSITION`
4. Response compatibility:
   - `start` returns `{ data: session }`
   - `complete` and `cancel` keep the historical bare session body
   - `ETag` and `X-Tenant-Id` remain present.
5. Service-line behavior:
   - server-side catalog pricing;
   - integer/BigInt money;
   - financial snapshots;
   - last-line discount protection;
   - line mutation blocked after any payment/refund;
   - legacy snapshot protection.
6. Payment/refund behavior:
   - payment idempotency;
   - session → payment → customer lock order;
   - cumulative refund validation;
   - audit in the same transaction;
   - `session.total` never modified by payment or refund;
   - `customers.total_spent` net payment/deposit behavior;
   - adjustment rows do not change financial totals or customer spending.
7. Tenant isolation and employee own-scope rules.
8. No schema or migration change is required for the proposed core work; the required marker (`requires_service_lines`) and setting (`allow_credit`) already exist.

---

## 3. Identified Gaps and Risks, Ranked

### CRITICAL

#### C-1. Completion bypasses the documented balance rule

`completeSession()` has no accounting check. An unpaid or partially paid session can become `completed`, and `payment_status` remains `unpaid`/`partial`.

Evidence:

- `apps/api/src/tenant/business/sessions.service.ts:863-903`
- `docs/architecture/api-design.md:442`

Impact: financial integrity, reporting, receipt generation, and any UI that treats completed as settled.

#### C-2. `requires_service_lines` is never consumed

The column exists and is migrated to `false` for legacy sessions and `true` for new sessions, but there are **zero production references** to `requiresServiceLines`/`requires_service_lines` outside schema, migrations, and tests.

Evidence:

- `packages/db-tenant/prisma/schema.prisma:300`
- `packages/db-tenant/prisma/migrations/0006_session_requires_service_lines/migration.sql`
- `grep` finds no use in `sessions.service.ts`.

Impact: a newly created session can be completed with zero service lines, despite the Step 3.2.0 compatibility design.

#### C-3. Completion has no multi-table consistency point

`completeSession()` locks the session but does not lock/read service lines or payment aggregates. It cannot distinguish an empty session, an unpaid session, or a concurrently changing session. It currently does not fail on any of these conditions.

### HIGH

#### H-1. Completion versus payment has no invariant, only serialization

Both paths lock the session first, so they serialize, but completion does not inspect the payment state. Both can succeed; a payment can be recorded immediately after completion.

Evidence:

- completion lock: `sessions.service.ts:867`
- payment lock: `payments.service.ts:185-190`

#### H-2. Overpayment is unrestricted and invisible

There is no `amount <= balanceDue` check and no overpayment field. `balanceDue` is clamped to zero, while `total_spent` includes the entire amount. The system cannot distinguish a tip, a prepayment, or a data-entry error.

#### H-3. Payments and refunds are allowed on completed/canceled sessions

`createPayment()` and `refundPayment()` do not check session status. A refund can turn a completed session from `paid` to `partial`/`unpaid`. There is no definition of whether that is allowed or whether the session should reopen.

#### H-4. The documented `allow_credit` rule cannot be configured through the API

`allow_credit` is exposed in the settings view but is absent from `SETTINGS_PATCH_ALLOWLIST`:

- `business-settings.service.ts:45-49`
- `:106`

If completion enforcement is added with the default `false`, tenants cannot opt into credit without a direct database change. This is a blocker for the documented behavior.

#### H-5. Session detail has no payment summary

`GET /sessions/:id` returns totals and `paymentStatus` but not `paidAmount`/`balanceDue`. A UI must either:

- make a second `GET /payments?sessionId=…` call, or
- have the session endpoint expose the accounting summary.

The API design sample already promises these fields (`docs/architecture/api-design.md:365-366`).

### MEDIUM

#### M-1. `session.completed` outbox event is documented but absent

The API design says completion emits `session.completed` and triggers a receipt SMS (`docs/architecture/api-design.md:373`), but `completeSession()` only writes an audit row (`sessions.service.ts:893`). No outbox row is created.

This may be outside Step 3.2.6, but it is part of the session/payment/receipt workflow and should not be silently assumed complete.

#### M-2. `POST /sessions` documentation does not match the implementation

`docs/architecture/api-design.md:330-338` advertises:

- `branchId`
- `appointmentId`
- `services`
- `discount`

The actual create allowlist is only:

```text
customerId, employeeId, startedAt, notes, nextVisitAt, status
```

Evidence: `sessions.service.ts:656-715`.

The documented response uses `lines`, while the implementation uses `serviceLines`. This is contract drift, not a reason to invent a bulk-create endpoint in Step 3.2.6.

#### M-3. No session/payment frontend exists

Both pages are placeholders:

- `apps/web/app/(app)/sessions/page.tsx:1-12`
- `apps/web/app/(app)/payments/page.tsx:1-12`

There are no session or payment clients in `apps/web/lib/api`; only auth, customers, and services exist. The navigation exposes routes (`apps/web/components/layout/navigation.ts:30-32`), but no functional UI.

This is a real workflow gap but may belong to a separate frontend milestone.

#### M-4. No receipt endpoint despite the API table

`GET /sessions/:id/receipt` appears in `docs/architecture/api-design.md` but is not present in the controller or route matrix. Do not implement it in Step 3.2.6 unless the Product Owner expands scope.

#### M-5. Employee financial visibility is unresolved

Employees have `session:read` for their own sessions but no `payment:read` (`docs/architecture/security-architecture.md:96-108`). Adding `paidAmount`/`balanceDue` to session detail would expose payment amounts to employees through the session endpoint. This may be acceptable because totals and `paymentStatus` are already visible, or it may require hiding the payment summary from employees. Needs an explicit security decision.

### LOW

- `no_show` is not in `TERMINAL`; it is not transitionable but `startedAt`/`employeeId` can still be patched.
- `GET /sessions` does not expose payment summary. Adding it to every list row would require a batch aggregate to avoid N+1; do not add it casually.
- Payment docs show status `"completed"` while the schema defaults to `paid`.
- `POST /sessions` docs show `customer`/`employee` nested objects and `lines`, while the actual response is a flat session with `serviceLines`.

---

## 4. Proposed API Contract and Data-Flow Changes

### 4.1 Recommended minimal scope

The smallest safe implementation that completes the session/payment workflow is **server-side only**:

1. Add an atomic completion guard to `POST /sessions/:id/complete`.
2. Add `paidAmount` and `balanceDue` to `GET /sessions/:id`.
3. Align the existing API documentation with the actual contract.
4. Do **not** add a new endpoint, a new financial model, a new schema table, or frontend code in Step 3.2.6.

No migration is expected: `requires_service_lines` and `allow_credit` already exist.

### 4.2 Completion contract

```text
POST /api/v1/sessions/:id/complete
Permission: session:write
If-Match: mandatory
Request body: none
Success: 200 + bare session + ETag + X-Tenant-Id
```

No response-shape change; preserve the historical bare-session contract.

Proposed new deterministic errors, pending Product Owner approval:

```text
409 SESSION_SERVICE_LINES_REQUIRED
  requires_service_lines = true and the session has zero lines

409 SESSION_BALANCE_DUE
  balanceDue > 0 and business_settings.allow_credit = false
```

Both errors must be raised inside the transaction before any update. `meta` may include only the minimum safe values:

```json
{ "code": "SESSION_BALANCE_DUE", "status": 409,
  "meta": { "sessionId": "…", "balanceDue": "11000000" } }
```

Do not include customer payment details beyond the session balance.

### 4.3 Completion algorithm

```text
withGatedTransaction
  lock customer_sessions FOR UPDATE
  resolve employee scope
  assert employee may see this session
  require If-Match
  require status = in_progress
  lock session_services FOR UPDATE
  load service lines / count
  if requiresServiceLines && count == 0:
      throw SESSION_SERVICE_LINES_REQUIRED
  read business_settings.allow_credit
  computeSessionAccounting(sessionId)
  if accounting.balanceDue > 0 && !allowCredit:
      throw SESSION_BALANCE_DUE
  update status=completed, endedAt, durationMin, updatedAt
  audit session.completed
  commit
```

Notes:

- The session lock already serializes service-line and payment mutations.
- Locking service lines makes the line-count decision explicit and preserves the established order.
- `computeSessionAccounting()` is a read; no payment row lock is needed because payment/refund paths lock the session first.
- Completion must not write `session.total`, `payment_status`, or customer spending.
- `requiresServiceLines = false` (legacy) skips the line-count check.
- A zero-total free-service session with at least one line is allowed.
- A session with `allow_credit = true` may complete with a positive balance; `payment_status` remains `partial`/`unpaid`.

### 4.4 Session detail contract

Add to `GET /sessions/:id` using the existing accounting helper:

```json
{
  "data": {
    "id": "…",
    "paymentStatus": "partial",
    "totals": { "subtotal": "…", "discount": "…", "tax": "…", "total": "…" },
    "paidAmount": "4000000",
    "balanceDue": "6000000",
    "serviceLines": []
  }
}
```

- Use decimal strings, consistent with session `totals`, not JavaScript numbers.
- Compute inside the existing `getSession()` gated transaction, which already takes `FOR SHARE` on the session and reads service lines.
- Do not add these fields to `GET /sessions` in this step; if the list later needs debt, add a batched aggregate, not a per-row query.
- Do not add a separate `/sessions/:id/accounting` endpoint; that would duplicate the existing detail surface.

### 4.5 Payment contract

No change to `POST /payments` or `POST /payments/:id/refund` in the recommended scope.

Only if the Product Owner chooses to reject overpayment:

```text
422 PAYMENT_EXCEEDS_BALANCE
```

That would require comparison with `balanceDue` after the session lock. It is **not** proposed as an automatic decision.

---

## 5. Transaction and Row-Locking Strategy

### Completion

```text
customer_sessions FOR UPDATE
→ employee scope / If-Match / status check
→ session_services FOR UPDATE
→ business_settings read
→ accounting read
→ session update
→ audit insert
```

This preserves the established `session → service lines → payment side effects` order used by Add/Edit/Delete and avoids a cycle with:

- Payment create: `session → payment → customer`
- Refund: `session → payment`
- Completion: `session → service lines → accounting read`

### No new locking primitives

- No advisory lock is needed.
- No payment row `FOR UPDATE` is needed for the accounting read; the session lock excludes payment/refund writers.
- No queue, worker, or outbox change is required for the core gate.
- Do not hold a lock while calling external services.

### Deadlock assessment

Current paths all acquire the session first. Adding the completion line lock does not introduce a reverse ordering. The only new lock is on service-line rows, which are also acquired after the session by Add/Edit/Delete. No new deadlock path is apparent.

### Retry behavior

A concurrent payment or line mutation changes `updated_at` and therefore the session ETag. A client holding an old ETag must receive `412 PRECONDITION_FAILED` and refetch. This is already the established pattern and must not be weakened.

---

## 6. Tenant Isolation and Employee Authorization

Preserve:

- Tenant database selection only from trusted `TenantContext`; never from body/query.
- `sessionId`/`lineId` UUID validation and 404 behavior for foreign/unknown rows.
- Employee own-scope (`resolveEmployeeScope`, `assertEmployeeMaySee`).
- Employee cannot assign a session or line to another employee.
- `payment:record` remains denied for employees; `payment:refund` remains owner-only.
- A completion attempt by an employee on another employee’s session remains `404 SESSION_NOT_FOUND`, not an information leak.
- Payment/session relationship check remains:
  - session must belong to the supplied customer;
  - appointment must match when supplied.

Open security decision:

- If `paidAmount`/`balanceDue` are added to session detail, confirm whether employees with `session:read` may see payment amounts. Current session totals and `paymentStatus` are already visible, but `payment:read` is denied for employees. Do not assume that `session:read` implies permission to see payment records.

---

## 7. Financial Invariants and Accounting Rules

Preserve all existing invariants:

```text
session.total = session.subtotal - session.discount + session.tax
```

- Money remains integer/decimal; no floating-point calculations.
- Service-line money uses the existing financial primitives and snapshot rules.
- `session.total` is never modified by a payment or refund.
- `paidTotal` is the sum of `amount - refunded_amount` over `payment`/`deposit` rows.
- Refund rows are not added to `paidTotal`; the original row’s cumulative `refunded_amount` is authoritative.
- `balanceDue = max(sessionTotal - paidTotal, 0)`.
- `session.paymentStatus` is derived, not manually edited by completion.
- `customers.total_spent` is net paid: payment/deposit increase; refunds decrease; adjustments do not affect it.
- Session line mutations after any payment/refund remain blocked.
- Legacy NULL snapshots are never silently backfilled or coerced.
- Last-line deletion with a non-zero session discount remains rejected.

Additional rule if the completion gate is approved:

```text
completed requires:
  (requiresServiceLines = false OR service-line count >= 1)
  AND
  (balanceDue = 0 OR allow_credit = true)
```

`allow_credit` does not change totals, payment status, customer spending, or line editing rules. It only permits completion with a positive balance.

Potential accounting ambiguity requiring a decision:

- Overpayment currently increases `total_spent` but produces no credit balance or overpayment field.
- A refund after completion can make a completed session `partial`/`unpaid`.
- An adjustment after completion does not change the balance but may update the session’s `payment_status`/`updated_at` through the shared recalculation path.

None of these should be “fixed” by assumption in Step 3.2.6.

---

## 8. Required Tests

### Unit tests

`apps/api/src/tenant/business/sessions.service.spec.ts`

- Completion with `requiresServiceLines = true` and zero lines → `SESSION_SERVICE_LINES_REQUIRED`.
- Completion with `requiresServiceLines = false` and zero lines → allowed.
- Completion with a zero-total/free line → allowed.
- Completion with unpaid balance and `allowCredit = false` → `SESSION_BALANCE_DUE`.
- Completion with unpaid balance and `allowCredit = true` → allowed.
- Completion with full payment → allowed.
- Partial payment → rejected when credit disabled.
- Completed/canceled/scheduled transitions unchanged.
- Audit event written only on successful completion; failure leaves status/endedAt/totals unchanged.
- Session detail emits `paidAmount`/`balanceDue`; legacy/unpriced sessions return consistent values.

`apps/api/src/tenant/business/sessions.controller.spec.ts`

- Completion preserves the bare session body, `ETag`, `X-Tenant-Id`, and `If-Match`.
- New 409 errors propagate through the existing `SessionsProblemError` contract.

### PostgreSQL integration tests

Extend `apps/api/src/tenant/business/sessions.integration.spec.ts` or add a focused `sessions-payment.integration.spec.ts`:

- Real completion with zero lines for a new session → 409.
- Legacy session (`requires_service_lines = false`) with zero lines → allowed.
- Real lines + no payment + `allow_credit = false` → 409, status remains `in_progress`.
- Directly enable `allow_credit` for the disposable tenant → completion allowed; totals/payment status unchanged.
- Full payment then completion → allowed; `payment_status = paid`.
- Partial payment then completion → 409 by default.
- Payment creation and completion concurrently:
  - session lock serializes;
  - no partial state;
  - retries use fresh ETags;
  - no deadlock.
- Completion versus Add/Edit/Delete:
  - exactly one mutation wins;
  - stale operation gets `412`;
  - line count and financial totals remain consistent.
- Refund then completion:
  - balance is recalculated;
  - completion follows the approved credit policy.
- Completion versus refund:
  - no partial financial state;
  - session status and payment status remain coherent.
- Cross-tenant session completion → 404.
- Employee own-scope completion; other employee → 404.
- Audit rollback when completion audit fails; session remains `in_progress`.
- Payment/refund regression (`m16-payments`, `m16-refunds`) remains green.

Concurrency tests must use real PostgreSQL and `Promise.allSettled`, not sleeps. Assert:

- exactly one winner where an ETag race exists;
- loser code `PRECONDITION_FAILED` and status 412;
- one successful audit row only;
- persisted line count, session totals, payment rows, and `total_spent` all consistent.

### Contract/documentation tests

- Route matrix unchanged unless a route is added.
- API documentation tests or explicit review for:
  - `POST /sessions` actual allowlist;
  - response `serviceLines` naming;
  - session payment fields;
  - `POST /payments` status `paid`, not `completed`;
  - completion error codes.

### Validation gates

```text
Focused sessions unit tests
Sessions PostgreSQL integration
Payment/refund integration
Full API suite
pnpm build
pnpm lint
git diff --check
```

Protected harness files must be hash-checked before and after; they must remain untouched.

---

## 9. Proposed Implementation Phases

Each phase should be independently reviewable and mergeable only after Product Owner approval of the relevant decisions.

### Phase 3.2.6-A — Read-only session payment summary

Files:

- `apps/api/src/tenant/business/sessions.service.ts`
- `apps/api/src/tenant/business/sessions.service.spec.ts`
- `apps/api/src/tenant/business/sessions.integration.spec.ts`
- `docs/architecture/api-design.md`

Scope:

- Add `paidAmount` and `balanceDue` to `GET /sessions/:id`, using `computeSessionAccounting()`.
- Keep `GET /sessions` unchanged to avoid N+1.
- Keep all lifecycle/financial behavior unchanged.

Why first: zero behavioral risk, closes the documented response gap, and gives the frontend a stable read contract.

### Phase 3.2.6-B — Completion service-line gate

Files:

- `sessions.service.ts`
- `sessions.service.spec.ts`
- `sessions.integration.spec.ts`
- `docs/architecture/api-design.md`

Scope:

- Consume `requiresServiceLines` in completion.
- Lock `session_services` in the established order.
- Return `409 SESSION_SERVICE_LINES_REQUIRED` for new sessions with no lines.
- Skip the check for legacy `requiresServiceLines = false`.
- Update existing completion tests that create empty sessions.

This is independently testable without any balance policy.

### Phase 3.2.6-C — Completion balance and credit gate

Prerequisite: Product Owner decides the completion/credit policy and how `allow_credit` is configured.

Files:

- `sessions.service.ts`
- `sessions.service.spec.ts`
- `sessions.integration.spec.ts`
- `business-settings.service.ts` / spec, **only if** `allowCredit` becomes patchable
- `docs/architecture/api-design.md`

Scope:

- Read `allow_credit` after the session lock.
- Reuse `computeSessionAccounting()`.
- Return `409 SESSION_BALANCE_DUE` when required.
- Preserve bare completion response, ETag, audit, and transaction boundaries.
- Add concurrency tests for completion versus payment, refund, and line mutation.

### Phase 3.2.6-D — Optional financial policy hardening

Only after explicit decisions:

- overpayment rejection or an explicit overpayment/credit representation;
- completed-session payment/refund policy;
- adjustment behavior after completion;
- `session.completed` outbox/receipt behavior.

Do not bundle these into A–C unless the Product Owner approves.

### Phase 3.2.6-E — Frontend integration

Separate milestone. Use the existing payment and session APIs; do not create a parallel client or duplicate backend calculations. The current session/payment pages are placeholders and no clients exist.

---

## 10. Product Owner Decisions Required Before Implementation

No production implementation should begin until these are explicit:

1. **Completion with debt**
   - Enforce the documented rule: block when `balanceDue > 0` unless `allow_credit = true`.
   - Or preserve current behavior and allow completion with debt.
   - If enforced, does this apply to legacy sessions and to partial payments?

2. **Service-line completion requirement**
   - Enforce `requiresServiceLines = true` for new sessions.
   - Confirm legacy `false` sessions may complete with zero lines.
   - Approve the error code (`SESSION_SERVICE_LINES_REQUIRED` proposed).

3. **`allow_credit` configuration**
   - Should owners be able to enable it through `PATCH /tenant/settings`?
   - If not, what is the supported configuration mechanism?
   - This is currently impossible through the API.

4. **Overpayment**
   - Reject payments above `balanceDue`.
   - Allow them as tips/prepayment.
   - Allow them only with an explicit overpayment/credit field.
   - Current behavior is unrestricted allowance.

5. **Multiple partial payments**
   - Confirm current support is intended and should remain.
   - Define whether payments may be recorded on scheduled sessions, not only in-progress ones.

6. **Payments and refunds after completion**
   - Allow corrections after completion (current behavior).
   - Block them.
   - Reopen the session on refund.
   - Define the expected `payment_status` and whether a completed session may carry a balance.

7. **Completed-session financial editability**
   - Confirm that service lines and totals remain immutable.
   - Confirm whether notes/nextVisitAt remain editable.
   - Confirm whether payments/refunds remain allowed.

8. **Adjustment semantics**
   - Confirm adjustments continue to have no effect on totals, balance, or `total_spent`.
   - Confirm whether they may be recorded after completion.

9. **Employee visibility of payment summary**
   - Allow employees with `session:read` to see `paidAmount`/`balanceDue`.
   - Or hide payment summary from employees despite `payment:read` being denied for them.

10. **Legacy sessions**
    - Confirm `requiresServiceLines = false` may complete with no lines.
    - Confirm whether the balance/credit rule applies to legacy sessions.
    - Confirm no backfill or snapshot repair in this milestone.

11. **Session completion event/receipt**
    - Is `session.completed` outbox and receipt SMS part of Step 3.2.6, or deferred?
    - The API design documents the event, but no session outbox writer exists.

12. **`POST /sessions` contract**
    - Correct the documentation to the actual `customerId`/`employeeId`/`startedAt`/`notes`/`nextVisitAt`/`status` allowlist.
    - Or approve a future bulk-create contract with services/discount/branch/appointment.
    - Do not silently add a duplicate creation path.

---

## Assessment Conclusion

The session and service-line implementation is mature, but the **completion boundary is not financially integrated**:

- completion currently ignores debt and the new-session service-line marker;
- the documented completion rule is not enforced;
- `allow_credit` is not configurable;
- overpayment and post-completion financial operations are undefined;
- session detail lacks the accounting fields the documentation and UI require.

The smallest safe next step is not a large payment feature. It is:

1. read-only payment summary on session detail;
2. an atomic completion guard for service lines;
3. a separately approved balance/credit guard and the setting required to operate it.

No code has been changed, no branch or PR has been created, and the protected harness hashes remain:

```text
29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015
364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad
```

**Status: assessment complete — awaiting Product Owner approval before implementation.**