# M1.10.1-B3-B2 — Session Service Lines & Financial Integrity Design Audit

**READ-ONLY.** No source, schema, migration, test, documentation, dependency, commit, or branch changes were made.

---

## 1. Git Preflight

```text
Repository              /root/beauty-platform
Current branch          fix/m1.10.1-b3b-session-authorization
Current HEAD            eea13c03b5b921a22ec229633bcb4740b26b71ca
origin/main             2dcc687f5941d7094d3d20d9047697f77a1f17f8
Expected main commit    2dcc687f5941d7094d3d20d9047697f77a1f17f8
Expected is ancestor    YES
PR #19                  MERGED
PR #19 merge commit     2dcc687f5941d7094d3d20d9047697f77a1f17f8
PR #19 merged at        2026-12-03T01:33:29Z
```

The local branch was not switched. Its tree equals `origin/main`:

```text
HEAD tree               e46d0c00f9645f6518cdd332829e413bd5097de6
origin/main tree        e46d0c00f9645f6518cdd332829e413bd5097de6
```

Working tree:

```text
 M tests/architecture/postgresql-privileges/results-audit-correlation.json
 M tests/architecture/postgresql-privileges/results-enforce-correlation.json
```

No staged changes. Both harness files retain their original modifications:

```text
Numstat:
2   2   results-audit-correlation.json
19  19  results-enforce-correlation.json

SHA-256:
29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015
364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad
```

---

## 2. Actual Current Architecture

### 2.1 Data model

`CustomerSession` — `packages/db-tenant/prisma/schema.prisma:291-327`:

```text
customerId, appointmentId?, employeeId?, branchId?,
status, startedAt, endedAt?, durationMin?,
subtotal, discount, tax, total,
paymentStatus, nextVisitAt?, notes?,
createdBy?, createdAt, updatedAt, deletedAt?
```

`SessionService` — `schema.prisma:329-347`:

```text
id, sessionId, serviceId?, serviceName, quantity,
unitPrice, discount, lineTotal, employeeId?, createdAt
```

`Service` — `schema.prisma:547-570`:

```text
durationMin, bufferBeforeMin, bufferAfterMin,
price DECIMAL(14,0), taxRate DECIMAL(5,2),
isActive, deletedAt
```

`EmployeeService` — `schema.prisma:744-759` provides:

```text
priceOverride, durationOverrideMin
```

These overrides are not used by the current appointment implementation; appointments snapshot `services.price` and `services.tax_rate` directly (`appointments.service.ts:848-873`).

`AppointmentService` — `schema.prisma:720-742` is the existing precedent for an immutable service snapshot:

```text
serviceName, durationMin, bufferBeforeMin, bufferAfterMin,
price, taxRate, sortOrder
```

`Payment` — `schema.prisma:622-653`:

```text
sessionId?, customerId, type (payment|deposit|refund|adjustment),
amount, status, refundedAmount, refundOfId?
```

### 2.2 Session API and service

Controller: `apps/api/src/tenant/business/sessions.controller.ts:13-118`.

Current routes:

```text
GET    /api/v1/sessions              session:read
POST   /api/v1/sessions              session:write
GET    /api/v1/sessions/:id          session:read
PATCH  /api/v1/sessions/:id          session:write
POST   /api/v1/sessions/:id/complete session:write
POST   /api/v1/sessions/:id/cancel   session:write
```

There is no service-line route in the controller, despite the documented routes at `docs/architecture/api-design.md:322-324`.

Service entry points:

```text
getSession       sessions.service.ts:95-104
listSessions     sessions.service.ts:112-183
createSession    sessions.service.ts:188-... 
updateSession    sessions.service.ts:273-...
completeSession  sessions.service.ts:358-391
cancelSession    sessions.service.ts:394-...
```

Creation currently accepts only:

```text
customerId, employeeId?, startedAt, notes?, nextVisitAt?, status?
```

See `sessions.service.ts:193-228`. It creates the session with zero totals and no lines (`sessions.service.ts:249-258`).

The response view exposes no lines and no paid amount:

```text
sessions.service.ts:604-620
```

### 2.3 Transactions, locks, and ETags

Reads use `withGatedClient`; mutations use `withGatedTransaction` (`sessions.service.ts:99-102`, `230`, `308`, `363`, `399`; `schema-gate.wrapper.ts:120-139`).

Session mutations do not lock the session row. Completion and cancellation use a read followed by an unconditional update:

```text
sessions.service.ts:365-379
sessions.service.ts:401-408
```

Payments use a different pattern:

- lock session first — `payments.service.ts:185-189`
- lock payment on refund — `payments.service.ts:278-289`
- conditional state checks — `payments.service.ts:302-320`

### 2.4 Financial accounting

`apps/api/src/tenant/common/session-accounting.ts:61-100`:

```text
storedTotal = customer_sessions.total
derivedTotal = SUM(session_services.line_total)
sessionTotal = storedTotal > 0 ? storedTotal : derivedTotal
paidTotal = SUM(payment_amount - refunded_amount) for payment|deposit
balanceDue = GREATEST(sessionTotal - paidTotal, 0)
priced = sessionTotal > 0
```

This helper never writes `customer_sessions.total`. The sessions API never calls it.

### 2.5 Customer statistics

`schema.prisma:222-225`:

```text
firstVisitAt, lastVisitAt, totalVisits, totalSpent
```

`customers.service.ts:803-805` reads `total_visits`, `total_spent`, `last_visit_at`.

`customers.service.ts:832-835` exposes only:

```text
stats: { totalVisits, totalSpent, lastVisitAt }
```

`firstVisitAt` is stored but not exposed by the customer view.

There are no writers for:

```text
total_visits
last_visit_at
first_visit_at
```

`total_spent` is written only by payments:

```text
payments.service.ts:214-217
payments.service.ts:322-327
payments.service.ts:550-559
```

It means **net paid money**, not completed-session revenue.

### 2.6 Employee authorization

PR #19 is present in main. Current helpers:

```text
resolveEmployeeScope:
  unrestricted | { employeeId } | empty
employee-scope.ts:20-54

linkedCustomerIds:
  DISTINCT live-session customer IDs
employee-scope.ts:61-68
```

Session authorization:

***
by-id predicate: sessions.service.ts:435-443
create customer scope: sessions.service.ts:230-248
employee reassignment guard: sessions.service.ts:311-327
```

The previous empty-scope bypass is fixed: empty scope returns 404 for get, update, complete, and cancel, and no rows for list.

### 2.7 Audit

Session mutations write `audit_logs` in the same transaction:

```text
sessions.service.ts:553-577
```

Actions currently used:

```text
session.created
session.updated
session.completed
session.canceled
```

Audit view includes customer, employee, status, times, duration, and notes (`sessions.service.ts:539-551`). It does not include line items or totals.

### 2.8 Documentation versus implementation

`docs/architecture/api-design.md:312-375` documents a richer contract than the code:

| Documented | Actual |
|---|---|
| line add/update/delete routes | absent |
| `POST /sessions` accepts `branchId`, `appointmentId`, `services`, `discount` | all rejected by allowlist |
| response includes customer/employee names, lines, paid/balance | not returned |
| `session.completed` outbox event and receipt SMS | only audit row; no outbox |
| `allowCredit` completion rule | absent |
| `GET /sessions/:id/receipt` | absent |

---

## 3. Existing Implementation Gaps

1. **No write path for `session_services`.** The table exists; the sessions service never inserts, updates, or reads rows into its response.
2. **No multi-service session API.** `POST /sessions` rejects `services`; there are no line routes.
3. **No price/duration/tax snapshot at session level.** `serviceName` and `unitPrice` are the only snapshot fields; duration and tax are missing.
4. **Totals are never calculated.** `subtotal`, `discount`, `tax`, and `total` remain zero. `ck_cs_total` holds trivially.
5. **No server-side tax or discount engine.**
6. **Weak line constraints.** Only `quantity > 0` is enforced. Negative prices, excessive discounts, and inconsistent `line_total` are allowed.
7. **No session-level discount API.**
8. **No customer visit-statistics maintenance.**
9. **Completion is not concurrency-safe.** Two concurrent completions can both observe `in_progress` and both write audit rows.
10. **No ETag on complete/cancel; PATCH If-Match is optional and accepts `*`.**
11. **Completed and canceled sessions remain mutable.** `PATCH` allows `startedAt`, `employeeId`, and notes changes with no terminal-state guard.
12. **Scheduled sessions are not completable.** Creation allows `scheduled`; no route transitions it to `in_progress`; `complete` requires `in_progress`.
13. **Free/zero-total sessions are treated as unpriced.** `priced = sessionTotal > 0` means a legitimate zero-price service cannot move through the normal payment-status logic.
14. **Employee service-line scope is unimplemented.** There are no line operations yet, and no session-level use of `employee_services`.
15. **Documentation overstates current capability.**

---

## 4. Proposed API Contract

### 4.1 Design choice: individual line endpoints, nested array only at creation

Recommended:

- `POST /sessions` accepts an optional `services` array for atomic initial creation.
- Once the session exists, lines are managed through individual endpoints.
- Do not add a `PUT /sessions/:id/services` full-replacement endpoint in the first implementation.

Why:

- Individual endpoints produce precise audit events.
- Full replacement makes concurrent edits lossy: one client can remove another client’s line.
- Individual line IDs support safe update/delete and idempotent client rendering.
- Creation still needs one transaction so the session and its initial lines cannot diverge.

### 4.2 Routes

```text
POST   /api/v1/sessions
       session:write
       optional services[]

GET    /api/v1/sessions
       session:read
       summary rows (no line expansion)

GET    /api/v1/sessions/:id
       session:read
       full session + lines + totals

PATCH  /api/v1/sessions/:id
       session:write
       existing fields + discount
       If-Match required for discount; recommended required for all mutations

POST   /api/v1/sessions/:id/services
       session:write
       add a line

PATCH  /api/v1/sessions/:id/services/:lineId
       session:write
       update quantity, discount, employeeId

DELETE /api/v1/sessions/:id/services/:lineId
       session:write
       remove a line

POST   /api/v1/sessions/:id/complete
       session:write
       complete and freeze financial history

POST   /api/v1/sessions/:id/cancel
       session:write
       cancel; financial history frozen
```

### 4.3 Create request

```json
{
  "customerId": "uuid",
  "employeeId": "uuid",
  "startedAt": "2026-12-03T09:30:00.000Z",
  "status": "in_progress",
  "notes": "optional",
  "nextVisitAt": null,
  "discount": 0,
  "services": [
    {
      "serviceId": "uuid",
      "quantity": 1,
      "discount": 0,
      "employeeId": "uuid"
    },
    {
      "serviceId": "uuid",
      "quantity": 2,
      "discount": 500000,
      "employeeId": "uuid"
    }
  ]
}
```

The browser sends only references and explicit fixed discounts. The server derives:

```text
serviceName
unitPrice
durationMin
taxRate
lineTotal
taxAmount
subtotal
tax
total
```

### 4.4 Add line request

```http
POST /api/v1/sessions/:id/services
If-Match: "176..."
Content-Type: application/json
```

```json
{
  "serviceId": "uuid",
  "quantity": 1,
  "discount": 0,
  "employeeId": "uuid"
}
```

Response: `201`

```json
{
  "data": {
    "id": "session-uuid",
    "status": "in_progress",
    "lines": [
      {
        "id": "line-uuid",
        "serviceId": "service-uuid",
        "serviceName": "کوتاهی مو",
        "quantity": 1,
        "unitPrice": "3500000",
        "discount": "0",
        "lineTotal": "3500000",
        "durationMin": 45,
        "taxRate": "9.00",
        "taxAmount": "315000",
        "employeeId": "employee-uuid"
      }
    ],
    "totals": {
      "subtotal": "3500000",
      "discount": "0",
      "tax": "315000",
      "total": "3815000"
    },
    "payment": {
      "paidAmount": "0",
      "balanceDue": "3815000",
      "status": "unpaid"
    }
  }
}
```

Response header:

```text
ETag: "176..."
```

All money values are decimal strings in JSON, preserving the existing convention and avoiding JS precision loss.

### 4.5 Update line request

```http
PATCH /api/v1/sessions/:id/services/:lineId
If-Match: "176..."
```

Allowed fields:

```json
{
  "quantity": 2,
  "discount": 250000,
  "employeeId": "uuid"
}
```

`serviceId` is **not** mutable. Changing the service means delete the line and add a new one. This keeps the snapshot and audit trail unambiguous.

### 4.6 Delete line

```http
DELETE /api/v1/sessions/:id/services/:lineId
If-Match: "176..."
```

Returns `200` with the updated session, totals, lines, and new ETag. It does not return `204`, because the session aggregate changed and the client needs the new totals.

### 4.7 Session discount

Recommended:

```http
PATCH /api/v1/sessions/:id
If-Match: "176..."
```

```json
{ "discount": 1450000 }
```

`discount` is a fixed IRR amount, not a percentage. It must be an integer between 0 and the current subtotal.

### 4.8 Response shape

`GET /sessions/:id` and all mutation responses:

```text
data:
  id, customerId, employeeId, status,
  startedAt, endedAt, durationMin,
  nextVisitAt, notes,
  lines: [...],
  totals: { subtotal, discount, tax, total },
  payment: { paidAmount, balanceDue, status },
  createdAt, updatedAt
```

`GET /sessions` summary:

```text
data: [
  { id, customerId, employeeId, status, startedAt, endedAt,
    serviceCount, totals, payment: { status, ... }, createdAt, updatedAt }
]
```

Do not expand all lines in the list query. Use the detail endpoint for lines.

### 4.9 Status codes

```text
201  line added
200  session read/updated, line updated/deleted, discount changed,
     completed, canceled
400  VALIDATION_FAILED
403  SESSION_EMPLOYEE_SCOPE
404  SESSION_NOT_FOUND
404  SERVICE_NOT_FOUND
404  SESSION_SERVICE_NOT_FOUND
404  EMPLOYEE_NOT_FOUND
409  SESSION_NOT_EDITABLE
409  SESSION_INVALID_TRANSITION
409  SESSION_HAS_PAYMENTS
412  PRECONDITION_FAILED
422  EMPLOYEE_NOT_ASSIGNED
428  PRECONDITION_REQUIRED
```

For absent, deleted, inactive, or cross-tenant services, use `404 SERVICE_NOT_FOUND` to match the existing appointment `liveServices` behavior. A 409 `SERVICE_INACTIVE` is only worth adding if the UI needs to distinguish it and the product accepts that information exposure.

### 4.10 ETag and concurrency policy

Recommended target:

- `GET /sessions/:id` returns `ETag`.
- `POST /sessions` returns `ETag`.
- All line mutations, discount changes, completion, and cancellation require `If-Match`.
- Missing or empty `If-Match` returns `428 PRECONDITION_REQUIRED`.
- Stale `If-Match` returns `412 PRECONDITION_FAILED`.
- The existing PATCH endpoint should remain backward-compatible for notes-only callers during rollout, but any request containing `discount` requires `If-Match`.

Every line or total mutation must update `customer_sessions.updated_at` in the same transaction so the session ETag changes.

### 4.11 Authorization for every line operation

For every operation, in this order:

1. Resolve the employee scope.
2. Load the session and apply `assertEmployeeMaySee`.
3. Verify the session is editable.
4. Verify service and employee references in the current tenant.
5. Verify employee service assignment.
6. Lock the session row.
7. Validate `If-Match`.
8. Mutate and recalculate.
9. Audit in the same transaction.

Employee rules:

```text
employee principal:
  session must be own session
  line employeeId must be self
  service must be permitted by employee_services when that service has assignments
  cannot add/modify a line assigned to another employee

owner/admin/manager/custom unrestricted:
  may assign any live employee
  must still respect employee_services assignment rules for the chosen employee
  may leave employeeId null only where the product permits it
```

PR #19 protections are preserved:

- unresolved employee scope still fails closed,
- session creation still requires a linked customer,
- employee reassignment restrictions remain in force.

---

## 5. Proposed Database Changes

### 5.1 Add snapshot columns to `session_services`

```text
duration_min   INTEGER NULL
tax_rate       DECIMAL(5,2) NULL
tax_amount     DECIMAL(14,0) NULL
sort_order     INTEGER NOT NULL DEFAULT 0
```

Why:

- `duration_min` preserves the service duration used at the time of the session.
- `tax_rate` preserves the rate applied at the time.
- `tax_amount` preserves the exact tax after deterministic rounding.
- `sort_order` gives stable line ordering independent of database insertion order.

`serviceName`, `unitPrice`, line `discount`, and `lineTotal` already exist.

Suggested line semantics:

```text
lineTotal = quantity * unitPrice - lineDiscount
```

`lineTotal` is before session-level discount and before tax.

### 5.2 Add constraints

Line checks:

```text
quantity > 0
quantity <= 1000                                  (proposed upper bound)
unit_price >= 0
discount >= 0
discount <= quantity * unit_price
line_total = quantity * unit_price - discount
line_total >= 0
duration_min IS NULL OR duration_min > 0
tax_rate IS NULL OR (tax_rate >= 0 AND tax_rate <= 100)
tax_amount IS NULL OR (tax_amount >= 0 AND tax_amount <= line_total)
```

Session checks:

```text
subtotal >= 0
discount >= 0
discount <= subtotal
tax >= 0
total >= 0
total = subtotal - discount + tax       (existing ck_cs_total)
```

The existing migration only has:

```text
ck_ss_quantity  quantity > 0
ck_cs_total     total = subtotal - discount + tax
```

No line total or non-negative price checks exist today.

### 5.3 Indexes

Recommended:

```text
CREATE INDEX session_services_session_sort_idx
  ON session_services(session_id, sort_order);

CREATE INDEX session_services_employee_idx
  ON session_services(employee_id);

CREATE INDEX session_services_service_idx
  ON session_services(service_id);

CREATE INDEX customer_sessions_completed_visit_idx
  ON customer_sessions(customer_id, started_at DESC)
  WHERE status = 'completed' AND deleted_at IS NULL;
```

The first index replaces the need for the existing single-column `session_services_session_id_idx`; keep both only if the migration cost is acceptable.

### 5.4 No changes to payment or customer tables

`payments` already has amount, refunded amount, type, status, session/customer linkage. `customers` already has the four statistics fields. No new payment model is needed.

### 5.5 Legacy rows

Existing `session_services` rows, if any, have:

```text
duration_min = NULL
tax_rate = NULL
tax_amount = NULL
sort_order = 0
```

They identify themselves as pre-snapshot rows. Do not invent historical tax or duration values. New lines require the snapshot fields at the application layer.

---

## 6. Financial Calculation Specification

### 6.1 Conventions

```text
Currency        IRR
Storage         integer DECIMAL(14,0)
Tax rate        DECIMAL(5,2), percent
Discounts       fixed IRR amounts, never percentages
Line unit price snapshot from the service at line creation
```

Do not convert IRR to Toman. Do not introduce a floating-point money type.

### 6.2 Recommended formula

For each line `i`:

```text
gross_i          = quantity_i * unit_price_i
line_discount_i  = fixed IRR amount
line_total_i     = gross_i - line_discount_i
```

Session:

```text
subtotal = SUM(line_total_i)
```

Session discount `D` is a fixed amount:

```text
0 <= D <= subtotal
```

Allocate `D` proportionally across line totals using integer largest-remainder:

```text
raw_i     = D * line_total_i / subtotal
alloc_i   = floor(raw_i)
remainder = D - SUM(alloc_i)
```

Distribute the remainder one IRR at a time to the lines with the largest fractional remainders, ties broken by `sort_order`, then line id. This guarantees:

```text
SUM(alloc_i) = D
0 <= alloc_i <= line_total_i
```

Taxable amount and tax per line:

```text
taxable_i = line_total_i - alloc_i
tax_i     = half-up-round(taxable_i * tax_rate_i / 100)
```

Using basis points (`900` for 9.00%):

```text
tax_i = floor((taxable_i * tax_bp_i + 5000) / 10000)
```

Session totals:

```text
tax   = SUM(tax_i)
total = subtotal - D + tax
```

This applies tax **after all discounts**, including the session-level discount. It also avoids allocating tax by a single blended rate when lines have different tax rates.

### 6.3 Worked example

Inputs:

```text
Line A: service price 3,500,000; quantity 2; line discount 500,000; tax 9.00%
Line B: service price 8,000,000; quantity 1; line discount 0;       tax 9.00%
Session discount D = 1,450,000
```

Calculations:

```text
Line A:
  gross       = 2 × 3,500,000 = 7,000,000
  line total  = 7,000,000 − 500,000 = 6,500,000

Line B:
  gross       = 1 × 8,000,000 = 8,000,000
  line total  = 8,000,000

subtotal = 6,500,000 + 8,000,000 = 14,500,000
```

Session discount allocation:

```text
A allocation = floor(1,450,000 × 6,500,000 / 14,500,000) = 650,000
B allocation = floor(1,450,000 × 8,000,000 / 14,500,000) = 800,000
remainder    = 0
```

Tax:

```text
A taxable = 6,500,000 − 650,000 = 5,850,000
A tax     = 5,850,000 × 9% = 526,500

B taxable = 8,000,000 − 800,000 = 7,200,000
B tax     = 7,200,000 × 9% = 648,000

tax   = 1,174,500
total = 14,500,000 − 1,450,000 + 1,174,500 = 14,224,500
```

Payment example:

```text
paidAmount  = 10,000,000
balanceDue  = 14,224,500 − 10,000,000 = 4,224,500
status      = partial
```

If a refund of 2,000,000 is recorded:

```text
paidAmount  = 8,000,000
balanceDue  = 6,224,500
status      = partial
```

If payment reaches 14,224,500:

```text
balanceDue = 0
status     = paid
```

Rounding example:

```text
taxable = 1,000,005; rate = 9.00%
tax = floor((1,000,005 × 900 + 5,000) / 10,000)
    = floor(90,000.45) = 90,000

taxable = 1,000,006; rate = 9.00%
tax = 90,001  (half-up)
```

### 6.4 Validation limits

- `quantity` integer from 1 to 1,000.
- `unit_price` integer from 0 to the service API maximum (1,000,000,000,000).
- `quantity * unit_price` must not exceed `99,999,999,999,999`.
- Line discount must not exceed `quantity * unit_price`.
- Session discount must not exceed subtotal.
- Tax rate from 0.00 to 100.00.
- All money calculations use `BigInt` or PostgreSQL `numeric`; reject values exceeding `Number.MAX_SAFE_INTEGER` before converting to JSON numbers.
- All totals must be non-negative.

### 6.5 Service changes after creation

The line stores:

```text
serviceName
unitPrice
durationMin
taxRate
lineTotal
taxAmount
```

If the catalog service changes price, tax, duration, or name after line creation, the stored snapshot remains unchanged. If the service is soft-deleted, the line remains. If the service row is physically deleted, `serviceId` becomes null while the snapshot remains.

Editing a line changes quantity, discount, or employee only. Changing the service requires delete plus add.

### 6.6 Employee price overrides

`EmployeeService.priceOverride` and `durationOverrideMin` exist but are not used by current appointments. Recommended default for the first implementation:

- Use the catalog `services.price` and `services.duration_min`.
- Snapshot those values.
- Treat employee-specific overrides as a separate product decision.

If the product requires employee overrides, the effective price/duration must be derived server-side and snapshotted; clients must never submit them.

---

## 7. Session Lifecycle and Concurrency Design

### 7.1 Proposed state rules

```text
scheduled:
  creation allowed only if a start path exists
  no financial line mutations unless the product explicitly allows prep
in_progress:
  line add/update/delete allowed
  session discount allowed
  completion allowed
completed:
  financial fields and lines immutable
  no employee, startedAt, or discount changes
  notes-only correction may be allowed with audit
canceled:
  financial fields and lines immutable
  no automatic refund
```

Current gap: creation allows `scheduled`, but no endpoint moves it to `in_progress`. Either add an explicit start transition or reject `scheduled` for this workflow. Recommended default: add one explicit start action before the UI ships, or restrict line creation to `in_progress` sessions and document that scheduled sessions are preparation-only.

### 7.2 Mutations

Every line or financial mutation:

1. Start a gated transaction.
2. Load the session.
3. Authorize the employee/session relationship.
4. `SELECT ... FOR UPDATE` the session row.
5. Verify editable status.
6. Verify `If-Match` against the locked session ETag.
7. Check payments policy.
8. Validate service/employee references.
9. Modify the line and/or session discount.
10. Recompute line totals and session totals from persisted snapshots.
11. Update the session row with totals and `updated_at`.
12. Recalculate payment status through the existing accounting helper.
13. Write one audit event.
14. Commit.

Lock order must be consistent with payments: session first, then payment, then customer. This prevents deadlocks with payment/refund operations.

### 7.3 Completion

Recommended completion statement:

```sql
UPDATE customer_sessions
   SET status = 'completed',
       ended_at = $endedAt,
       duration_min = $duration,
       updated_at = now()
 WHERE id = $id
   AND status = 'in_progress'
   AND updated_at = $expectedUpdatedAt
RETURNING *
```

If zero rows update:

- if the row is missing or deleted → `404`
- if the status is terminal → `409 SESSION_INVALID_TRANSITION`
- if only the version changed → `412 PRECONDITION_FAILED`

Before completing:

- recompute totals from the locked lines
- validate totals and constraints
- optionally require at least one service line, per product decision
- do not change payment status automatically beyond the existing accounting derivation

Only the transaction that changes `in_progress → completed` may write:

```text
session.completed audit
customer visit statistics
```

The second concurrent request waits, sees `completed`, and returns `409`; it writes no audit and no statistics.

### 7.4 Cancellation

Cancellation follows the same lock and conditional-state pattern.

Recommended:

- allowed from `scheduled` or `in_progress`
- financial totals remain as recorded
- no automatic refund
- no visit credit
- if payments exist, either require explicit refund before cancellation or retain the current behavior and document that refund is manual

### 7.5 Immutability after completion/cancellation

Reject:

```text
line add/update/delete
session discount changes
startedAt changes
employeeId changes
```

Notes correction can be allowed if product needs it, with an audit row. Do not allow `startedAt` or financial changes after completion unless a dedicated correction operation later recalculates all dependent statistics and audits the old/new values.

### 7.6 ETag

Extend ETag support to:

```text
GET detail
POST create
all line mutations
session discount
complete
cancel
```

`updated_at` must change on every successful financial mutation, even if the computed total happens to equal the previous total, so clients cannot reuse a stale precondition.

### 7.7 Payment-state changes during line edits

Recommended policy:

- Before any payment or refund exists: line and discount edits are allowed while `in_progress`.
- Once any payment or refund exists: reject financial line/discount edits with `409 SESSION_HAS_PAYMENTS`; require a refund or explicit correction workflow first.

This avoids overpayment, underpayment, and refund-limit inconsistencies without inventing a credit system.

---

## 8. Customer Statistics Design

### 8.1 Authoritative visit definition

Recommended:

```text
A visit = one non-deleted session with status = 'completed'
```

Use `started_at` as the visit date:

```text
firstVisitAt = MIN(started_at) over completed, non-deleted sessions
lastVisitAt  = MAX(started_at) over completed, non-deleted sessions
totalVisits  = COUNT(*) of those sessions
```

Do not count:

```text
scheduled
in_progress
canceled
no_show
deleted
```

If the product wants one visit per calendar day rather than one visit per session, that is a separate decision. Default is one session = one visit.

### 8.2 Recompute transactionally

On completion, inside the same transaction:

```sql
WITH agg AS (
  SELECT
    count(*)::int AS visits,
    min(started_at) AS first_visit,
    max(started_at) AS last_visit
  FROM customer_sessions
  WHERE customer_id = $1
    AND status = 'completed'
    AND deleted_at IS NULL
)
UPDATE customers
   SET total_visits = COALESCE(agg.visits, 0),
       first_visit_at = agg.first_visit,
       last_visit_at = agg.last_visit,
       updated_at = now()
  FROM agg
 WHERE customers.id = $1;
```

If no rows match, set `0`, `NULL`, `NULL`.

Recompute again when a relevant correction occurs:

- completed session `startedAt` correction
- completed session deletion/restore
- explicit administrative repair

Do not use increment-only updates. Recompute from the authoritative completed-session set so retries and duplicate completions cannot double count.

### 8.3 `totalSpent`

Do not silently change the current meaning.

Current behavior:

```text
totalSpent = net paid amount
```

It is maintained by payments and refunds:

```text
payment/deposit  → total_spent + amount
refund           → total_spent - refunded_amount
adjustment       → no change
```

If the product wants `totalSpent` to mean completed-session revenue, introduce that as a separate, explicit decision with a migration/backfill and reconciliation. Do not change it during the line implementation.

### 8.4 Inconsistency cases to handle

- duplicate or concurrent completion,
- payment/refund transaction failure,
- historical correction of `startedAt`,
- session soft deletion,
- legacy sessions with zero totals and no lines,
- direct SQL status changes outside the service,
- sessions completed before statistics existed,
- visit definitions changing from session-based to day-based.

---

## 9. Payments Compatibility

### 9.1 Existing accounting semantics

`session-accounting.ts:61-100`:

```text
sessionTotal = stored total when > 0, else SUM(line_total)
paidTotal    = SUM(amount - refunded_amount) over payment/deposit
balanceDue   = max(sessionTotal - paidTotal, 0)
```

Payment status:

```text
paidTotal <= 0            → unpaid
0 < paidTotal < total     → partial
paidTotal >= total        → paid
refunded original rows    → refund status handling
```

### 9.2 Integration rules

- Session totals are stored on `customer_sessions`; payment accounting uses the stored total when positive.
- Line calculation and session total writes occur in the session transaction.
- After a line/discount mutation or completion, call the same accounting helper and update `payment_status` in that transaction.
- Do not auto-mark a session paid on completion. Payment status remains payment-driven.
- Deposits continue to count as paid money.
- Refunds continue to reduce paid money and customer `total_spent`.
- A refund does not rewrite session totals; it changes the paid side only.
- Canceling a paid session does not automatically refund. Either require explicit refund or document manual handling.
- Financial line/discount edits after any payment/refund should be blocked by default; this prevents overpayment and refund-limit contradictions.

### 9.3 Zero-total sessions

Current `priced = sessionTotal > 0` is ambiguous for legitimate zero-price services.

Recommended decision:

- Define `priced` by the presence of service lines, not by total amount, or
- explicitly reject payments on sessions with no service lines.

If zero-price services are valid, they need a deliberate payment-status definition. Do not silently treat them as unpriced forever.

### 9.4 Completion and credit

The documentation claims completion is blocked when `balanceDue > 0` unless `allowCredit` is true. The implementation does not enforce this. Recommended for the backend design:

- Do not add a new payment/credit subsystem.
- Retain payment status as `unpaid|partial|paid`.
- Either allow completion with a balance and leave it collectible, or add an explicit product policy before implementation.
- Do not implement a fake `allowCredit` flag unless the product defines it.

---

## 10. Authorization and Tenant Isolation

PR #19’s protections must remain unchanged:

- unresolved employee scope → 404 for by-id session access,
- linked-customer requirement on employee session creation,
- employee cannot unassign or reassign a session.

For service-line operations:

- Load the session through the tenant schema gate; cross-tenant IDs naturally resolve to 404.
- Apply `assertEmployeeMaySee` before any line mutation.
- Employee-role caller can operate only on their own session.
- Employee-role caller cannot create or update a line assigned to another employee.
- If the service has `employee_services` rows, the selected employee must be assigned to that service; otherwise return `422 EMPLOYEE_NOT_ASSIGNED` (matching appointments).
- If the service has no assignment rows, it is unrestricted under the existing appointment rule.
- Owner/admin/manager/custom unrestricted principals may assign any live employee, but still cannot bypass service assignment restrictions for that employee.
- Missing, soft-deleted, inactive, or cross-tenant services are rejected for **new** lines. Historical lines remain readable after service edits/deletion.
- Missing employees are rejected.
- A session with no employee cannot be accessed by an employee principal; it remains owner/manager-only unless the session is explicitly assigned.
- Customer scope does not need a second query for line operations because the session already establishes the customer relationship; the session’s customer must be live and the session must remain visible under the existing predicate.
- No browser-supplied tenant ID is accepted.

Open product question: whether an employee assigned to a line but not the session should have read access to that line. Recommended default: session-level visibility; the session employee sees all lines, and line-level employee assignment does not grant a separate access path.

---

## 11. Audit Event Design

### 11.1 Events

Recommended:

```text
session.created
  after: session snapshot, line count, totals
  metadata: serviceCount, lineIds, totals

session.service_line.added
  before: null
  after: line snapshot
  metadata: { sessionId, lineId, serviceId, totals }

session.service_line.updated
  before: changed line fields
  after: changed line fields
  metadata: { sessionId, lineId, changedFields, totals }

session.service_line.removed
  before: removed line snapshot
  after: null
  metadata: { sessionId, lineId, totals }

session.discount_changed
  before: { discount, subtotal, tax, total }
  after: { discount, subtotal, tax, total }

session.completed
  before: status/timing
  after: status, endedAt, durationMin, totals, serviceCount

session.financials_recalculated
  only for administrative repair/backfill or explicit correction
  before/after totals
```

For creation, do not emit both `session.created` and one `service_line.added` per initial line. `session.created` includes the line snapshot summary, which avoids duplicate audit noise. Post-create line changes use the line events.

### 11.2 Resource identity

Use `resourceType = "customer_sessions"` and `resourceId = sessionId` for line events, with `lineId` in `metadata`. This keeps all session history queryable under one resource while preserving the line identity.

### 11.3 Duplicate prevention

- Audit inside the same transaction as the mutation.
- Do not write an audit row for a no-op.
- Use a row lock and conditional completion so only one concurrent completion writes `session.completed`.
- With stale `If-Match`, return 412 before any audit write.
- For exact-once line-add retries, either add an `Idempotency-Key` to line additions or require the client to refetch the ETag after an uncertain response. A retry with a stale ETag cannot duplicate a line.
- If a client retries after refetch, it is a new explicit action and may legitimately create a new line; the UI should prevent accidental repeat submission with a pending lock.

---

## 12. Migration and Backward-Compatibility Strategy

### 12.1 Migration 0005

Additive only:

```text
session_services.duration_min   INTEGER NULL
session_services.tax_rate       DECIMAL(5,2) NULL
session_services.tax_amount     DECIMAL(14,0) NULL
session_services.sort_order     INTEGER NOT NULL DEFAULT 0
```

Add constraints as `NOT VALID` first where existing data could violate them, backfill/audit, then validate.

### 12.2 Legacy session lines

Existing lines:

- keep existing `serviceName`, `unitPrice`, `discount`, `lineTotal`;
- leave the new snapshot fields null;
- set `sort_order` deterministically from `created_at, id`;
- do not recalculate tax or create synthetic duration values.

If existing rows have inconsistent `lineTotal`, do not silently rewrite them. Mark the session/line as legacy, report it, and exclude it from new calculation until an explicit correction.

### 12.3 Legacy sessions with zero totals and no lines

Do not rewrite them.

The read model should return:

```text
lines: []
totals: zero
pricingState: "legacy_unpriced"
```

or an equivalent explicit marker. A completed legacy session remains immutable and unpriced. An in-progress legacy session may gain lines; once it does, it moves to the new pricing model.

Do not present a zero-total legacy session as a free service. The UI must distinguish “no service lines recorded” from “services recorded with zero price.”

### 12.4 Customer statistics backfill

Existing `totalVisits`, `firstVisitAt`, and `lastVisitAt` are zero/null because no writer exists.

Recommended:

- Add a one-time, audited backfill from completed, non-deleted sessions.
- Dry-run and report counts before applying.
- Do not alter `totalSpent`; it has a different payment-based meaning.
- Keep the backfill separate from the schema migration so it can be reviewed and rerun safely.

### 12.5 API compatibility

- Existing `POST /sessions` and `PATCH /sessions/:id` remain valid.
- New line endpoints are additive.
- New `services` on create is optional.
- `If-Match` must be required for new financial endpoints.
- For legacy PATCH clients, keep missing `If-Match` accepted only for non-financial fields during a deprecation window. Any request with `discount` requires it.
- Existing completed sessions with no lines remain readable.

### 12.6 No destructive migration

Do not:

- drop sessions,
- rewrite completed totals,
- infer historical tax,
- infer historical duration,
- recalculate existing line totals without review,
- delete legacy rows.

---

## 13. Detailed Implementation Breakdown

### Step 1 — Financial primitives and tests

- Add a pure integer money/tax/allocation module.
- Implement basis-point parsing, BigInt rounding, largest-remainder discount allocation.
- Unit tests for rounding, allocation, max values, zero totals.
- No API or schema changes.

### Step 2 — Migration 0005 and model updates

- Add snapshot columns, constraints, indexes.
- Backfill `sort_order`; leave legacy snapshot fields null.
- Add migration-chain test for an existing tenant.
- Keep all changes additive.

### Step 3 — Read model and creation with lines

- Extend the session view with `lines`, `totals`, `payment`.
- `POST /sessions` accepts optional `services`.
- Insert session and lines in one transaction.
- Snapshot name, price, duration, tax rate.
- Calculate totals.
- Extend `session.created` audit data.

### Step 4 — Line add endpoint

- `POST /sessions/:id/services`.
- Session lock, employee/session scope, editable status, If-Match.
- Service live/active validation, employee assignment validation.
- Snapshot and totals.
- Audit line added.

### Step 5 — Line update and delete endpoints

- `PATCH /sessions/:id/services/:lineId`.
- `DELETE /sessions/:id/services/:lineId`.
- Quantity/discount/employee only; service changes use delete/add.
- Recalculate and audit.
- Reject edits on completed/canceled sessions and sessions with payments.

### Step 6 — Session discount and payment status

- Add `discount` to PATCH with mandatory If-Match.
- Allocate session discount, recompute tax/total.
- Recalculate payment status through existing accounting helper.
- Audit `session.discount_changed`.

### Step 7 — Completion, cancellation, and statistics

- Add row locks and conditional state transitions.
- Require If-Match on complete/cancel.
- Freeze financial history.
- Recompute customer statistics in the same transaction.
- Ensure one audit/statistics effect under concurrency.

### Step 8 — Legacy handling, documentation, and integration coverage

- Add explicit legacy read behavior.
- Update API documentation to match actual routes and behavior.
- Add concurrency tests using independent gated stacks.
- Add migration/backfill tests.
- Do not start frontend UI until the line, totals, and statistics contracts are stable.

### Deferred

- Photo API corrections.
- Frontend session-history UI.
- Percentage discounts.
- Multi-currency.
- Receipt PDF generation.
- Outbox/SMS receipt side effects.
- Employee price-override policy, unless separately approved.

---

## 14. Test Matrix

```text
ID  Area                         Case / assertion
1   Create with lines            0, 1, and 5 lines; response and totals
2   Create snapshots             service name, price, duration, tax persisted
3   Service edit                 edit price/tax/duration after line creation;
                                 line snapshot unchanged
4   Service deletion             soft delete and physical delete;
                                 historical line survives, serviceId null
5   Add line                     line ID returned; totals recalculated; audit
6   Update quantity              lineTotal and session totals update
7   Update discount              line discount and tax recalculated
8   Update employee              employee scope and assignment validated
9   Change serviceId             rejected; delete/add required
10  Delete line                  totals and tax recalculated; audit
11  Quantity validation          zero, negative, fractional, > limit rejected
12  Discount validation         negative, > gross, > subtotal rejected
13  Max amount                   overflow / > DECIMAL(14,0) rejected
14  Tax rounding                 half-up cases and exact boundary cases
15  Session discount allocation  proportional allocation sums exactly to D
16  Total reconciliation         total = subtotal - discount + tax
17  Line total constraint        DB rejects inconsistent line_total
18  ETag missing                 line/discount mutation returns 428
19  ETag stale                   mutation returns 412; no write/audit
20  Concurrent line update       one succeeds; one conflicts; no lost update
21  Concurrent line add          row lock serializes; totals consistent
22  Concurrent complete          one completed, one 409; one audit/stats effect
23  Completed immutability       line/discount/startedAt/employee rejected
24  Canceled immutability        financial edits rejected
25  Payment before completion    partial/paid balance; status correct
26  Payment after lines          status recalculated from stored total
27  Refund                        paid decreases; balance and status correct
28  Edit after payment            rejected 409 SESSION_HAS_PAYMENTS
29  Zero-total service            product-defined pricing state
30  Customer stats                totalVisits/firstVisitAt/lastVisitAt from completed
31  Canceled session stats        not counted
32  Deleted session stats         not counted
33  Stats correction              recompute after allowed correction
34  Legacy session read           lines [], zero totals, explicit legacy marker
35  Legacy in-progress edit       lines can be added; moves to priced model
36  Employee unresolved           by-id access 404 for all four operations
37  Employee other session        404
38  Employee own session          line operations allowed
39  Employee unrelated customer   create denied as before
40  Employee line assignment      self only; foreign rejected
41  Service assignment            unassigned employee → 422
42  Inactive/deleted service      new line rejected; historical line readable
43  Cross-tenant IDs              session/service/employee 404
44  Audit added/updated/removed   before/after and totals; single event
45  Audit rollback                audit failure rolls back line/totals
46  No-op update                  no audit, no ETag change
47  Migration existing tenant     legacy rows preserved; constraints valid
48  Tenant isolation              another tenant cannot read or mutate lines
```

Integration tests should use independent gated stacks for concurrency, matching the existing appointment/payment concurrency patterns. No tests were executed during this read-only audit.

---

## 15. Risks and Unresolved Product Decisions

1. **Tax base and session discount**  
   Recommendation: tax after all discounts using pro-rata session-discount allocation. Alternative: tax only after line discounts and treat session discount as a post-tax adjustment. This must be confirmed by the product/accounting owner.

2. **Employee price/duration overrides**  
   Recommendation: use catalog `services.price`/`duration_min` for v1. Existing appointments do not consume `EmployeeService.priceOverride`, so introducing it only for sessions would create inconsistency.

3. **Scheduled sessions**  
   Current API can create `scheduled` sessions that cannot be started or completed. Recommendation: add an explicit start transition, or reject `scheduled` creation until that exists.

4. **Financial edits after payments**  
   Recommendation: block line/discount edits after the first payment or refund. Alternative: allow them and add a credit/overpayment model. Blocking is smaller and safer.

5. **Canceling paid sessions**  
   Current behavior does not auto-refund. Recommendation: keep manual refunds, or require a refund before cancellation. Do not silently void money.

6. **Zero-total/free services**  
   Current `priced = total > 0` treats free services as unpriced. Recommendation: determine `priced` from the presence of lines, or define an explicit free-service status.

7. **Session-level discount semantics**  
   Recommendation: fixed IRR amount, with deterministic allocation. Percentage discounts are deferred.

8. **Visit definition**  
   Recommendation: one completed, non-deleted session = one visit. Counting one per day is a separate product decision.

9. **`totalSpent` semantics**  
   Keep net-paid. A completed-session revenue figure should be a separate field or report, not a silent redefinition.

10. **Requiring If-Match**  
    New endpoints can require it immediately. Making it mandatory on legacy PATCH is a breaking change; stage it with a deprecation window.

11. **Line-add retries**  
    ETag prevents stale writes but does not provide exact-once retry semantics. If the UI can retry after a lost response, add an idempotency key or client line ID.

12. **Legacy data**  
    Existing sessions cannot be reconstructed into valid service/tax snapshots. Do not fabricate history. Show legacy unpriced state.

13. **Tax rounding jurisdiction**  
    The proposed half-up-per-line rule is deterministic but must match the business’s actual tax treatment.

---

## 16. Final Recommendation

Implement the session service-line and financial integrity work in small backend steps:

1. Add the financial primitives and tests.
2. Add the additive migration and snapshot fields.
3. Add session creation with lines and the full read model.
4. Add individual line endpoints with ETag, row locks, employee scope, validation, and audit.
5. Add session discount, tax calculation, and payment-status recalculation.
6. Make completion/cancellation concurrency-safe and recompute customer statistics.
7. Add legacy handling, documentation, and integration coverage.

Do not begin the session-history UI until the line contract, totals, payment status, and statistics behavior are stable. Do not combine this with photo fixes or unrelated authorization work.

The recommended default financial model is:

- fixed-amount discounts,
- line discounts applied before tax,
- session discount allocated proportionally before tax,
- per-line half-up tax rounding,
- integer IRR only,
- server-derived snapshots,
- completed/cancelled history immutable,
- row-locked, ETag-protected mutations.

No files, schemas, migrations, tests, documentation, dependencies, commits, or branches were modified in this audit. The working tree still contains only the two pre-existing harness modifications, with unchanged numstat and hashes.