# M1.10.1-B3-B — Session Backend Discovery Audit  
**READ-ONLY — no implementation, no schema changes, no migrations, no commits, no PR**

---

## 1. Git Preflight

```text
Repository              /root/beauty-platform
Current branch          feat/m1.10.1-b3a-services-ui
Current HEAD            bf7815f3002e725d3de97c57db430afabf069c21
origin/main             09db749876048c7578c2b942fbd5576cd836301e
Expected commit         09db749876048c7578c2b942fbd5576cd836301e
Expected is ancestor    YES (git merge-base --is-ancestor exit 0)
PR #18 state            MERGED
PR #18 merge commit     09db749876048c7578c2b942fbd5576cd836301e
PR #18 merged at        2026-12-03T00:09:47Z
```

The local branch was not switched. The feature branch HEAD remains the parent of the PR #18 merge commit.

Working tree before and after the audit:

```text
 M tests/architecture/postgresql-privileges/results-audit-correlation.json
 M tests/architecture/postgresql-privileges/results-enforce-correlation.json
```

No staged changes. The two harness files were not touched.

```text
Harness numstat, unchanged:
2   2   tests/architecture/postgresql-privileges/results-audit-correlation.json
19  19  tests/architecture/postgresql-privileges/results-enforce-correlation.json

Hashes, unchanged before and after:
29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015  results-audit-correlation.json
364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad  results-enforce-correlation.json
```

No branch switch, checkout, reset, rebase, stash, commit, push, or PR creation was performed.

---

## 2. Current Session Architecture

### Data model

`packages/db-tenant/prisma/schema.prisma:50-57` defines `SessionStatus`:

```text
scheduled, in_progress, completed, canceled, no_show
```

`packages/db-tenant/prisma/schema.prisma:291-327` defines `CustomerSession`:

```text
id, customerId, appointmentId?, employeeId?, branchId?,
status, startedAt, endedAt?, durationMin?,
subtotal, discount, tax, total,
paymentStatus, nextVisitAt?, notes?, createdBy?,
createdAt, updatedAt, deletedAt?
```

`packages/db-tenant/prisma/schema.prisma:329-347` defines `SessionService`:

```text
id, sessionId, serviceId?, serviceName, quantity,
unitPrice, discount, lineTotal, employeeId?, createdAt
```

Key relationships:

- `CustomerSession.customer` → `Customer`, `onDelete: Restrict`  
  `schema.prisma:313`
- `CustomerSession.employee` → `Employee`, `onDelete: SetNull`  
  `schema.prisma:315`
- `CustomerSession.appointment` → `Appointment`, `onDelete: SetNull`  
  `schema.prisma:314`
- `SessionService.session` → `CustomerSession`, `onDelete: Cascade`  
  `schema.prisma:341`
- `SessionService.service` → `Service`, `onDelete: SetNull`  
  `schema.prisma:342`
- `SessionService.employee` → `Employee`, `onDelete: SetNull`  
  `schema.prisma:343`

Migration equivalents:

```text
customer_sessions table      0001_tenant_init/migration.sql:211-234
session_services table       0001_tenant_init/migration.sql:237-250
customer FK                  0001_tenant_init/migration.sql:689
session/service/employee FKs 0001_tenant_init/migration.sql:701-707
constraints                 0001_tenant_init/migration.sql:878-887
```

Existing constraints are limited:

```sql
ck_ss_quantity  CHECK (quantity > 0)
ck_cs_time      CHECK (ended_at IS NULL OR ended_at >= started_at)
ck_cs_total     CHECK (total = subtotal - discount + tax)
```

There is no constraint on:

- `unit_price >= 0`
- `discount >= 0`
- `discount <= unit_price * quantity`
- `line_total = unit_price * quantity - discount`
- `line_total >= 0`
- `tax_rate` or `tax_amount` validity

### Execution path

Controller: `apps/api/src/tenant/business/sessions.controller.ts:13-118`

Service: `apps/api/src/tenant/business/sessions.service.ts:89-623`

Tenant scope is enforced through `TenantSchemaGateService`, with reads using `withGatedClient` and mutations using `withGatedTransaction`:

- `getSession` — `sessions.service.ts:95-104`
- `listSessions` — `112-183`
- `createSession` — `188-279`
- `updateSession` — `283-371`
- `completeSession` — `375-408`
- `cancelSession` — `411-437`

Each mutation creates its audit row in the same transaction:

- create audit — `sessions.service.ts:270-276`
- update audit — `362-368`
- complete audit — `398-405`
- cancel audit — `427-434`

The audit resource type is `customer_sessions`; actions are `session.created`, `session.updated`, `session.completed`, and `session.canceled`.

### Status lifecycle

Actual transitions:

```text
create → in_progress (default)
create → scheduled (optional)

scheduled   → canceled
in_progress → completed
in_progress → canceled
completed   → terminal
canceled    → terminal
```

Important findings:

- `no_show` exists in the enum and list-filter allowlist, but **no API transition sets it**.
- `scheduled` sessions cannot be started or completed through the API. `PATCH` rejects `status`; `complete` requires `in_progress`. A scheduled session can only be canceled.
- There is no session delete endpoint. `deletedAt` is checked on reads but no code sets it.
- `cancelSession` does not set `endedAt` or `durationMin`.
- `completeSession` sets `endedAt` and `durationMin`, but does not calculate or write financial totals.
- `updateSession` has no terminal-state guard. Completed and canceled sessions can still have `notes`, `nextVisitAt`, `startedAt`, and `employeeId` changed.

### Transaction and concurrency behavior

The session service does not lock the session row.

`requireExisting` uses `findUnique` followed by a status check:

```text
sessions.service.ts:510-515
sessions.service.ts:380-397 (complete)
sessions.service.ts:416-426 (cancel)
```

`withGatedTransaction` uses the existing gate transaction wrapper without a custom isolation level:

```text
apps/api/src/tenant/migration/schema-gate.wrapper.ts:132-139
```

Two concurrent `complete` requests can both read `in_progress` before either update lands, both update the row, and both write `session.completed` audit rows. The second sequential request gets `409`, but concurrent requests are not serialized.

Payment code does use row locks:

```text
apps/api/src/tenant/business/payments.service.ts:185-189
apps/api/src/tenant/business/payments.service.ts:278-289
```

Session completion and cancellation do not use the same pattern.

### Tenant context and permissions

Tenant identity comes only from the verified principal:

```text
apps/api/src/auth/tenant-context.decorator.ts:18-56
```

No browser-supplied tenant ID is accepted.

Route declarations:

```text
GET    /api/v1/sessions              session:read
POST   /api/v1/sessions              session:write
GET    /api/v1/sessions/:id          session:read
PATCH  /api/v1/sessions/:id          session:write
POST   /api/v1/sessions/:id/complete session:write
POST   /api/v1/sessions/:id/cancel   session:write
```

The route authorization matrix records these as `ownerOnly: false`, relying on service-level predicates:

```text
apps/api/src/auth/route-authorization.matrix.spec.ts:81-121
```

---

## 3. Current API Contracts

There are no formal DTO classes. The controller receives `unknown`, casts to `Record<string, unknown>`, and `SessionsService` performs inline allowlist validation. This is an implementation detail but explains several documentation mismatches.

### Contract summary

```text
GET /api/v1/sessions
Permission: session:read
Query:
  filter[status]     scheduled|in_progress|completed|canceled|no_show
  filter[customerId] UUID; validates a live customer
  sort               startedAt|-startedAt|createdAt|-createdAt
  page               default 1
  pageSize           default 20, maximum 100
Response:
  { data: SessionView[], meta: { page, pageSize, total, totalPages } }
Headers:
  X-Tenant-Id
Employee behavior:
  role=employee ⇒ own sessions only; unresolved employee ⇒ zero rows

POST /api/v1/sessions
Permission: session:write
Allowed fields:
  customerId, employeeId?, startedAt, notes?, nextVisitAt?, status?
Rejected fields:
  branchId, appointmentId, services, discount, totals, paymentStatus
Response:
  201 { data: SessionView }
Headers:
  X-Tenant-Id, ETag

GET /api/v1/sessions/:id
Permission: session:read
Response: { data: SessionView }
Headers: X-Tenant-Id, ETag

PATCH /api/v1/sessions/:id
Permission: session:write
Allowed fields:
  notes, nextVisitAt, employeeId, startedAt
If-Match:
  optional; "*" bypasses the version check
Response: { data: SessionView }
Headers: X-Tenant-Id, ETag

POST /api/v1/sessions/:id/complete
Permission: session:write
Request body: none
Allowed current status: in_progress
Response: 200 { data: SessionView }
If-Match: not supported

POST /api/v1/sessions/:id/cancel
Permission: session:write
Request body: none
Allowed current status: scheduled|in_progress
Response: 200 { data: SessionView }
If-Match: not supported

DELETE /api/v1/sessions/:id
Not implemented.
```

### Error responses

`SessionsProblemError` produces:

```json
{
  "type": "CODE",
  "title": "Title",
  "status": 400,
  "detail": "Detail",
  "meta": { "code": "CODE", "...": "..." }
}
```

Codes observed:

```text
VALIDATION_FAILED             400   includes meta.fields
CUSTOMER_NOT_FOUND            404
EMPLOYEE_NOT_FOUND            404
SESSION_NOT_FOUND             404
SESSION_EMPLOYEE_SCOPE        403
SESSION_INVALID_TRANSITION    409   includes meta.status
PRECONDITION_FAILED           412
```

### Documentation mismatches

The API documentation describes a richer contract than the implementation:

| Documentation | Actual implementation |
|---|---|
| `POST /sessions` accepts `branchId`, `appointmentId`, `services`, `discount` (`docs/architecture/api-design.md:327-342`) | `createSession` rejects every field outside `customerId`, `employeeId`, `startedAt`, `notes`, `nextVisitAt`, `status` (`sessions.service.ts:193-197`) |
| Response contains customer/employee names, `lines`, `paidAmount`, `balanceDue` (`api-design.md:347-367`) | `view()` returns a flat session with no customer/employee names, no lines, and zero totals (`sessions.service.ts:606-622`) |
| `POST /sessions/:id/services` exists (`api-design.md:322`) | No controller route |
| `PATCH /sessions/:id/services/:lineId` exists (`api-design.md:323`) | No controller route |
| `DELETE /sessions/:id/services/:lineId` exists (`api-design.md:324`) | No controller route |
| `GET /sessions/:id/receipt` exists (`api-design.md:325`) | No controller route |
| Complete emits `session.completed` to the outbox and may send receipt SMS (`api-design.md:370`) | Complete writes an audit row only; no outbox write |
| Completing with `balanceDue > 0` requires `allowCredit` (`api-design.md:374`) | No balance or credit check in `completeSession` |
| Prices are snapshotted at creation (`api-design.md:375`) | No service line API exists and totals remain at zero |

---

## 4. Capability Matrix

```text
Capability                                      Status
Multiple services in one session data model     SUPPORTED IN DB, MISSING IN API
Service name snapshot                           SUPPORTED (session_services.service_name)
Service unit price snapshot                     SUPPORTED (session_services.unit_price)
Service duration snapshot                       MISSING
Service tax-rate snapshot                       MISSING
Service line discount                           SUPPORTED (amount only)
Session subtotal/tax/total storage              PARTIAL (columns + CHECK, no writes)
Server-side financial calculation               MISSING for sessions
Price/tax historical correctness                PARTIAL; duration/tax are not preserved
Add services after session creation             MISSING
Remove services after session creation          MISSING
Modify service lines after completion           MISSING; no API, no terminal guard in DB
Customer totalVisits                            NOT MAINTAINED
Customer totalSpent                             PARTIAL: net payments, not completed sessions
Customer lastVisitAt                            NOT MAINTAINED
Employee own-session read                       SUPPORTED except empty-scope bug
Employee own-session update/complete/cancel     SUPPORTED except empty-scope bug
Employee create for unrelated customer          MISSING ENFORCEMENT
Employee service-line scope                     NOT APPLICABLE YET; no line API
Session ETag on GET/create                      SUPPORTED
Mandatory If-Match on PATCH                     NOT ENFORCED (optional)
If-Match on complete/cancel                     NOT SUPPORTED
Session delete/restore                          MISSING
Tenant isolation                                SUPPORTED via schema gate
Audit on session mutations                      SUPPORTED
Audit on financial/stat changes                 NOT APPLICABLE; no such writes
Photo upload/presign                            SUPPORTED
Photo retrieval (clean only)                    SUPPORTED
Photo before/after kind persistence             BROKEN
Photo customer/session relationship validation  MISSING
Photo confirm idempotency                       MISSING
Photo internal key exposure                     PRESENT
```

### Multi-service gap in detail

The data model is capable of multiple service lines per session:

- `SessionService.sessionId` is not unique.
- `@@index([sessionId])` supports multiple rows.
- `serviceName` and `unitPrice` are snapshotted.
- `serviceId` is nullable and `ON DELETE SET NULL`, so deleting the catalog service does not erase the line.

However:

1. No API writes `session_services`.
2. No API reads `session_services` into the session response.
3. `POST /sessions` rejects a `services` array.
4. `PATCH` has no service-line fields.
5. There are no line add/remove/modify endpoints.
6. `SessionService` has no `durationMin`, `taxRate`, or line tax amount.
7. The only code referencing `session_services` outside migrations/tests is the read-only accounting fallback in `apps/api/src/tenant/common/session-accounting.ts:61-100`.

Because `serviceId` is `SET NULL` and `serviceName`/`unitPrice` survive a physical service deletion, historical **name and price** are preserved. Historical **duration and tax** are not. If the service’s duration or tax rate changes, there is no snapshot to reconstruct what was true at service time.

Changing or soft-deleting a service does not affect existing `session_services` rows because the only FK action is on physical deletion and the business API uses soft deletion.

---

## 5. Financial Integrity Findings

### Currency and storage

```text
Business currency        IRR
business_settings.currency default 'IRR'
business_settings.currency schema.prisma:154
Payments summary         hardcoded "IRR"
payments.service.ts:515
```

There is no currency conversion and no Toman conversion. The existing convention is integer IRR.

Monetary columns:

```text
customer_sessions.subtotal   DECIMAL(14,0)
customer_sessions.discount   DECIMAL(14,0)
customer_sessions.tax        DECIMAL(14,0)
customer_sessions.total      DECIMAL(14,0)
session_services.unit_price  DECIMAL(14,0)
session_services.discount    DECIMAL(14,0)
session_services.line_total  DECIMAL(14,0)
services.price               DECIMAL(14,0)
services.tax_rate            DECIMAL(5,2) percent
payments.amount              DECIMAL(14,0)
```

`services.service.ts:96-97` limits API price input to `1,000,000,000,000` IRR; the database column supports 14 digits. `taxRate` is a percentage number from 0 to 100.

### Existing calculation behavior

`createSession` writes only:

```text
customerId, employeeId, status, startedAt, nextVisitAt, notes, createdBy
```

See `sessions.service.ts:259-268`.

It does not write `subtotal`, `discount`, `tax`, or `total`; all remain database defaults of zero.

`completeSession` writes only:

```text
status, endedAt, durationMin
```

See `sessions.service.ts:394-397`.

It does not calculate or finalize any financial amount.

`session-accounting.ts:61-100` provides a read-only accounting helper:

```text
sessionTotal = stored total when > 0, else SUM(session_services.line_total)
paidTotal    = SUM(amount - refunded_amount) over payment/deposit rows
balanceDue   = GREATEST(sessionTotal - paidTotal, 0)
```

This helper does not write `customer_sessions.total`. It is used by the payments service, not by the sessions controller.

### Financial defects and gaps

1. **No server-side session pricing.**  
   A session can be created and completed with zero totals even when it should contain services. The server never calculates subtotal, discount, tax, or total.

2. **No service line API means no real line totals.**  
   `session_services` supports `line_total`, but no current endpoint can create one.

3. **No duration snapshot.**  
   `SessionService` does not store the service duration that applied at the time of service.

4. **No tax snapshot.**  
   `SessionService` does not store the tax rate that applied. `services.taxRate` can change later, so historical tax cannot be reconstructed.

5. **No line-level tax amount.**  
   `customer_sessions.tax` is a single amount. With multiple services and different tax rates, there is no line-level tax field to preserve exact results.

6. **Weak line integrity constraints.**  
   The database only checks `quantity > 0`. It permits negative prices, negative discounts, discounts larger than the line, and inconsistent `line_total`.

7. **No deterministic rounding policy.**  
   There is no tax calculation, so no rounding policy exists. The accounting helper uses JavaScript `Number` and `Math.round` (`session-accounting.ts:86-110`), but that is read logic, not a pricing engine.

8. **No completed-session financial snapshot enforcement.**  
   The `ck_cs_total` CHECK enforces the formula when a total is written, but nothing requires or writes a nonzero total for a completed session.

9. **`totalSpent` is not session revenue.**  
   It is net paid money and is adjusted by payment/refund operations, not session completion (`payments.service.ts:214-217`, `324-327`, `550-559`).

### Recommended minimal calculation model

Use integer IRR throughout, no floating-point money arithmetic.

Suggested line calculation:

```text
lineBase    = quantity * unitPrice
lineTotal   = lineBase - lineDiscount
lineTax     = deterministic rounded (lineTotal * taxRate / 100)
```

Suggested session calculation:

```text
subtotal    = SUM(lineTotal)
discount    = session-level discount amount
tax         = SUM(lineTax)
total       = subtotal - discount + tax
```

Calculate the entire result on the server inside the same transaction that writes the lines. Do not accept client-calculated totals. Use `BigInt` or PostgreSQL `numeric` for intermediate multiplication and rounding to avoid precision loss beyond `Number.MAX_SAFE_INTEGER`.

Store on each line:

```text
duration_min
tax_rate
tax_amount
```

`service_name`, `unit_price`, `quantity`, and line `discount` are already present. The line should remain the historical source of truth; the session totals are the aggregate snapshot used by history and payments.

---

## 6. Customer Visit Statistics

### Current implementation

Customer statistics columns:

```text
customers.first_visit_at  schema.prisma:222
customers.last_visit_at   schema.prisma:223
customers.total_visits    schema.prisma:224
customers.total_spent     schema.prisma:225
```

They are read into the customer view here:

```text
customers.service.ts:803-805
customers.service.ts:832-835
```

They are displayed and sorted by the web customer list, table, card, and profile.

### What actually writes them

```text
total_spent
  payments.service.ts:214-217   increment on payment/deposit
  payments.service.ts:322-327   decrement on refund
  payments.service.ts:550-559   atomic UPDATE
```

No code writes:

```text
total_visits
last_visit_at
first_visit_at
```

The only references outside the schema/migration are reads and sorts:

```text
customers.service.ts:71-72     sort allowlist
customers.service.ts:803-805   hydrate
customers.service.ts:832-835   view
```

A repository-wide search found no session mutation or other business code updating `total_visits` or `last_visit_at`.

`customers.service.spec.ts:149-153` explicitly expects a new customer to have `stats.totalVisits === 0`. That test passes, but it does not prove visits are counted after sessions; no such counting exists.

### Consequences

- `totalVisits` remains `0` for every customer regardless of completed sessions.
- `lastVisitAt` remains `null` for every customer.
- `firstVisitAt` remains `null` as well.
- Customer sorting by `lastVisitAt` is effectively sorting an empty column.
- `totalSpent` changes only when payments/refunds are recorded, not when a session is completed.
- Session creation, completion, cancellation, update, and (nonexistent) deletion do not touch visit statistics.
- Completed-session history and customer statistics have no shared source of truth.

### Duplicate and concurrent completion risk

`completeSession` reads the row, checks `status === "in_progress"`, then updates:

```text
sessions.service.ts:382-397
```

There is no row lock or conditional `UPDATE ... WHERE status = 'in_progress'`.

Concurrent requests can both observe `in_progress` and both perform:

```text
UPDATE customer_sessions SET status='completed', ...
INSERT audit_logs ...
```

If visit statistics are later updated on completion, a naive `total_visits = total_visits + 1` would double count. The current code avoids double counting only because it never increments visits at all.

### Recommended reliable approach

Use one authoritative definition of a visit: a live session with `status = 'completed'`.

Recommended sequence on completion:

1. Lock the session row or perform a conditional update:
   ```sql
   UPDATE customer_sessions
      SET status = 'completed', ...
    WHERE id = $1 AND status = 'in_progress'
   RETURNING ...
   ```
2. Only if exactly one row changed, recompute the customer statistics inside the same transaction from completed live sessions:
   ```text
   total_visits  = COUNT(*) of completed live sessions
   last_visit_at = MAX(completed session visit timestamp)
   first_visit_at = MIN(completed session visit timestamp)
   ```
3. Define `total_spent` explicitly:
   - either recompute from completed session totals, or
   - keep it as net paid and document that distinction.
   
   Do not silently change its meaning.

Recompute rather than increment/decrement. This handles:

- duplicate completion,
- historical `startedAt` correction,
- future session deletion/correction,
- retries,
- partial prior data.

If `totalVisits` is intended to count all visits including canceled/no-show, that is a different product definition and must be stated before implementation.

---

## 7. Employee Authorization Findings

### Finding 1 — CRITICAL: an employee with no live employee row can read or mutate any session by ID

`resolveEmployeeId` returns `null` for an employee-role principal with no linked `employees` row:

```text
apps/api/src/tenant/business/employee-scope.ts:16-27
```

`actingEmployee` preserves that `null`:

```text
sessions.service.ts:466-468
```

`assertEmployeeMaySee` treats `actingEmployeeId === null` as unrestricted:

```text
sessions.service.ts:452-463
```

The condition is:

```typescript
if (actingEmployeeId !== null && employeeId !== actingEmployeeId) { throw 404; }
```

For an employee whose live employee row is missing, `actingEmployeeId` is `null`, so the condition is false and access is permitted.

Affected paths:

```text
GET    /sessions/:id          sessions.service.ts:101-103
PATCH  /sessions/:id          sessions.service.ts:328-329
POST   /sessions/:id/complete sessions.service.ts:382-383
POST   /sessions/:id/cancel   sessions.service.ts:418-419
```

`listSessions` is safer because it explicitly adds `1 = 0` when the employee cannot be resolved:

```text
sessions.service.ts:160-168
```

This is a real authorization inconsistency: the list hides everything, but guessing a session UUID can expose another employee’s session, notes, customer ID, and financial fields. The same employee can potentially patch, complete, or cancel that session.

**Minimum correction:** make the predicate fail closed for `role === "employee"` when the acting employee id is `null`. Pass the role or a resolved-scope object into the check instead of using `null` as both “unrestricted principal” and “unresolved employee.” Add a regression test with an employee principal that has no `employees` row.

### Finding 2 — HIGH: an employee can create a session for an unrelated customer

`createSession` validates only that the customer is live:

```text
sessions.service.ts:257
requireLiveCustomer — sessions.service.ts:517-521
```

It does not call `linkedCustomerIds` and does not check that the customer is visible to the employee.

The customer service does enforce the linked-customer predicate:

```text
customers.service.ts:195-203
```

The photo service also enforces it:

```text
photos.service.ts:407-416
```

The session create path is the outlier.

Impact:

- An employee can create a session for any live customer UUID.
- The new session is assigned to that employee.
- That session then makes the customer appear “linked” to the employee through `linkedCustomerIds`, which queries live sessions by `employee_id`.
- The employee may then gain customer read access through the existing linked-customer policy.

This is a concrete privilege-escalation path, not just a data-integrity issue.

**Minimum correction:** enforce the same employee customer-scope predicate on create, unless the product explicitly permits employees to create first sessions for new customers. If first-visit creation is allowed, that policy needs a separate, explicit rule and tests; the current code silently permits every customer.

### Finding 3 — MEDIUM: an employee can unassign their own session

`updateSession` accepts `employeeId: null` and writes it:

```text
sessions.service.ts:307-324
```

The resolved employee check only runs when `data.employeeId !== null`:

```text
sessions.service.ts:333-345
```

Therefore an employee can set `employeeId = null` on their own session. The session then becomes invisible to all employee scopes (an employee with a live row sees `null !== resolved`), and the employee has removed their own access without manager involvement.

This is not a direct cross-employee read vulnerability, but it is a data-integrity and scoping problem. An employee should not be able to orphan a session.

**Minimum correction:** for `role === "employee"`, reject `employeeId: null` and require the value to equal the resolved employee. Managers/owners may retain unassign capability if product requires it.

### Finding 4 — MEDIUM: completed sessions remain mutable

`updateSession` applies no status restriction:

```text
sessions.service.ts:283-371
```

A completed or canceled session can still have `notes`, `nextVisitAt`, `startedAt`, and `employeeId` changed. In particular:

- changing `startedAt` after completion does not recompute `durationMin`;
- changing `employeeId` rewrites historical attribution;
- changing `startedAt` would invalidate any future `lastVisitAt` statistic if maintained separately;
- `If-Match` is optional, so this can happen without a version precondition.

This directly conflicts with reliable historical service history.

**Minimum correction:** define which fields are allowed after completion, reject `startedAt` and `employeeId` changes for terminal sessions, or implement an explicit correction operation that recomputes all dependent fields and statistics.

### Finding 5 — additional risk: employee claim is trusted without live-row validation

`resolveEmployeeId` returns `ctx.employeeId` immediately when the principal carries the claim:

```text
employee-scope.ts:20-21
```

A deactivated or deleted employee whose token still carries the claim can continue to resolve that id until token expiry. This is consistent with the token-time resolution comment, but it means session access can outlive the live employee row.

This is lower priority than Findings 1-2 and should not broaden into a separate auth project. It should be covered by a test or an explicit decision on token revocation timing.

### What is currently protected

For a normal employee with a live employee row:

- `GET /sessions/:id` checks the row’s `employee_id` and returns `404` on mismatch.
- `PATCH`, `complete`, and `cancel` use the same check.
- `GET /sessions` filters to `employee_id = resolved`.
- Cross-tenant access is denied by the tenant schema gate.
- Guessing a UUID does not leak whether another employee’s session exists; the response is `404`.

Those protections are sound except for the empty-scope bug.

### Future service-line scope

No service-line endpoint exists, so “assign services outside scope” cannot currently occur through the API. When line endpoints are added, they must enforce:

- the line’s employee is the resolved employee (for employee principals);
- the session belongs to that employee;
- the service is valid and active at the time of line creation;
- the customer/session relationship is valid.

---

## 8. Photo Integration Readiness

### Current photo surface

Controller: `apps/api/src/tenant/business/photos.controller.ts:24-105`

```text
POST   /api/v1/photos/presign    photo:write
POST   /api/v1/photos/confirm    photo:write
GET    /api/v1/photos            photo:read
GET    /api/v1/photos/:id/url    photo:read
PATCH  /api/v1/photos/:id        photo:write
DELETE /api/v1/photos/:id        photo:delete
```

The documented `GET /photos/:id` (`api-design.md:386`) is not implemented.

### Positive controls already present

- Server-generated object keys: `media-keys.ts:29-35`.
- Tenant-prefix validation: `media-keys.ts:67-73`.
- Presign validates content type, size, quota: `photos.service.ts:120-165`.
- Confirm performs `HeadObject`, verifies size and content type: `photos.service.ts:197-220`.
- Row insert and audit occur in one transaction: `photos.service.ts:222-250`.
- List and signed URL expose only `scan_status = 'clean'` rows: `photos.service.ts:268-269`, `315-324`.
- List response omits `s3Key`: `photos.service.ts:553-567`.
- Employee photo reads are scoped to their own sessions or uploads: `photos.service.ts:463-484`.
- Tenant isolation is enforced by the gated client and key prefix.

### Blocking defects for a future session-photo UI

#### 8.1 Customer/session relationship is not validated

`presignPhoto` validates the customer and session separately:

```text
photos.service.ts:151-165
requireVisibleCustomer — 394-417
requireOwnSession       — 420-443
```

It never checks that the supplied `sessionId` belongs to the supplied `customerId`. A caller can pair customer A with a session belonging to customer B.

`confirmPhoto` does not revalidate either relationship. It parses the key path and inserts:

```text
photos.service.ts:222-241
```

The DB only checks that at least one of `customer_id` or `session_id` is non-null:

```text
ck_photos_context — migration.sql:916-918
```

There is no consistency check.

**Required before UI:** in both presign and confirm, validate:

- session exists and is live;
- session.customer_id equals the requested customerId;
- for employees, the session is owned by the resolved employee and the customer is linked.

#### 8.2 Confirm does not re-check employee scope

`confirmPhoto` resolves `uploadedBy` but does not call `requireOwnSession` or `requireVisibleCustomer`:

```text
photos.service.ts:223-241
```

A presigned key remains usable after a session is reassigned, or if the employee’s scope changes. The confirm path should revalidate the same predicates.

#### 8.3 Photo kind is lost

Service-level accepted kinds:

```text
before, after, process, other
photos.service.ts:48-51
```

Database enum:

```text
before, after, detail, reference, other
schema.prisma:84-91
```

`process` is not a valid database enum value, while `detail` and `reference` are valid in the database but rejected by the service.

More importantly, `confirmPhoto` does not write `kind` at all:

```text
photos.service.ts:231-240
```

The database defaults the row to `other`. The key may contain `before-…` or `after-…`, but that kind is never persisted.

The photo integration test uses `kind: "process"` (`photos.integration.spec.ts:283-286`) but does not assert the stored kind. The lifecycle test uses `kind: "before"` but also does not assert it.

**Required before UI:** align the allowed set with the database enum, parse or persist the intended kind on confirm, and add assertions for `before` and `after`.

#### 8.4 Confirm idempotency is missing

`photos.s3_key` is unique:

```text
migration.sql:599
```

`confirmPhoto` performs a plain `photo.create` on every call:

```text
photos.service.ts:230-241
```

A retry after a successful confirm with the same key will hit a Prisma `P2002` unique violation. The gate wrapper only classifies P2021, P2022, and PostgreSQL 42501; P2002 is rethrown unchanged (`schema-gate.wrapper.ts:62-87`). The client will likely receive a generic 500 rather than an idempotent success or a controlled conflict.

**Required before UI:** make confirm idempotent by key. Look up `s3Key` first and return the existing row when it belongs to the same tenant and context, or catch the unique violation and resolve it deterministically. Add a retry/concurrent-confirm test.

#### 8.5 Internal object keys are exposed

`presignPhoto` returns `key`:

```text
photos.service.ts:174-177
```

`confirmPhoto` returns `s3Key`:

```text
photos.service.ts:252-253
```

The docs also show the key in the presign response (`api-design.md:405-415`).

The list and URL contracts do not expose the key, which is correct, but exposing the storage key on upload/confirm leaks internal bucket layout and object identity. A UI should not need a raw key.

**Recommended correction:** return an opaque upload handle/token from presign, confirm by that handle, and never return `s3Key` from confirm. If changing the contract is too large for the first iteration, at minimum remove `s3Key` from confirm and document the presign key as an internal upload identifier that must not be persisted or displayed.

#### 8.6 Processing status and metadata retrieval

- Confirm returns `scanStatus: "pending"`.
- List returns `scanStatus`, caption, dimensions, size, MIME type, and IDs.
- `GET /photos/:id/url` returns `PHOTO_NOT_READY` until clean.
- There is no `GET /photos/:id` metadata route, despite the documentation.

A future UI can poll the list by customer/session, but the contract is incomplete for a single-photo status view. Add a metadata route or explicitly document list polling.

#### 8.7 Cursor ordering

`listPhotos` uses only `created_at <` for the cursor subquery, with `ORDER BY created_at DESC, id DESC`:

```text
photos.service.ts:291-300
```

Rows sharing the same millisecond can be skipped or duplicated. Add `(created_at, id)` tuple comparison for deterministic pagination.

### Photo readiness conclusion

The underlying upload, storage isolation, scan gating, and signed retrieval design is sound. A future session-photo UI should not ship until the relationship check, confirm scope recheck, kind persistence, idempotency, and key exposure are fixed. These are separate from the session-history backend.

---

## 9. Testing and Existing Evidence

### Tests executed

Command:

```text
pnpm --filter @beauty/api exec vitest run \
  src/tenant/business/sessions.service.spec.ts \
  src/tenant/common/session-accounting.spec.ts \
  src/tenant/business/photos.service.spec.ts \
  src/tenant/business/customers.service.spec.ts
```

Result:

```text
4 test files passed
62 tests passed

sessions.service.spec.ts        18
session-accounting.spec.ts      11
customers.service.spec.ts       21
photos.service.spec.ts          12
```

### Integration attempt

Command:

```text
M14_INTEGRATION=1 pnpm exec vitest run src/tenant/business/sessions.integration.spec.ts
```

Result:

```text
FAIL — password authentication failed for user "dev"
8 tests skipped
```

This was an environment credential failure during suite setup, not an assertion failure. The integration test was not run against a working tenant database. I did not access or modify credentials or secret configuration.

The same credential blocker prevents the photo integration suite from running locally.

### Existing test coverage

Sessions:

- three sessions for one customer, ordered history — `sessions.integration.spec.ts:123-150`
- PATCH history and audit before/after — `152-170`
- complete, duration, invalid repeat transitions — `172-196`
- cancel and terminal-state refusal — `198-210`
- live/ghost employee assignment and employee own-filter — `212-254`
- audit rollback — `256-270`
- unknown customer/session and tenant isolation — `272-282`
- unit validation, ETag, no-op PATCH, employee mismatch — `sessions.service.spec.ts:136-307`

Customer stats:

- new customer starts at `totalVisits = 0` — `customers.service.spec.ts:149-153`
- no test creates a completed session and then asserts visit or spend statistics

Photos:

- full presign → PUT → confirm → processing → clean → signed GET — `photos.integration.spec.ts:150-209`
- invalid bytes, missing upload, size mismatch — `210-244`
- caption, soft delete, cursor list — `246-269`
- employee own-session scope — `271-308`
- foreign key rejection and tenant isolation — `310-318`
- unit presign/confirm validation — `photos.service.spec.ts:133-220`

### Coverage gaps

No existing tests cover:

- multiple service lines on one session;
- service name/price/duration/tax snapshots;
- server-side subtotal, discount, tax, or total calculation;
- completed-session financial immutability;
- customer visit statistics after completion;
- concurrent `complete` or `cancel`;
- employee with no live `employees` row accessing another session by ID;
- employee creating a session for an unrelated customer;
- employee unassigning `employeeId` to null;
- completed-session `startedAt` mutation;
- photo `before`/`after` kind persistence;
- photo confirm retry/idempotency;
- photo customer/session mismatch;
- confirm-time employee scope revalidation;
- photo internal key exposure.

The sessions integration spec is gated behind `M14_INTEGRATION=1` (`sessions.integration.spec.ts:33`). Its presence is useful evidence, but it does not establish local execution in this audit.

---

## 10. Exact Required Backend Changes

### A. Session data model and migration

1. Add snapshot columns to `session_services`:
   - `duration_min INTEGER`
   - `tax_rate DECIMAL(5,2)`
   - `tax_amount DECIMAL(14,0)`
   - optionally `sort_order INTEGER NOT NULL DEFAULT 0`

2. Add integrity constraints:
   - `unit_price >= 0`
   - `discount >= 0`
   - `discount <= unit_price * quantity`
   - `line_total = unit_price * quantity - discount`
   - `line_total >= 0`
   - `duration_min >= 0` for legacy compatibility, with application-level `> 0` for new lines
   - `tax_rate BETWEEN 0 AND 100`
   - `tax_amount >= 0`

3. Preserve legacy rows without inventing data. Existing sessions cannot be reconstructed into service lines. Use nullable/defaulted legacy values and mark them as unpriced or legacy in the read model.

### B. Session service and API

4. Add service-line endpoints, consistent with the documented API:
   - `POST /api/v1/sessions/:id/services`
   - `PATCH /api/v1/sessions/:id/services/:lineId`
   - `DELETE /api/v1/sessions/:id/services/:lineId`

   Alternatively, allow a `services` array on create and use dedicated endpoints only for later edits. Do not leave the documented endpoints absent.

5. On line creation, accept only:
   - `serviceId`
   - `quantity`
   - `discount`
   - `employeeId?`

   The server must derive `serviceName`, `unitPrice`, `durationMin`, `taxRate`, `taxAmount`, and `lineTotal` from the live service catalog. Do not accept client-supplied prices, tax rates, or totals.

6. Add lines to the session response, including at least:
   - line id, service id, service name
   - quantity, unit price, discount, line total
   - duration, tax rate, tax amount
   - employee id

7. Reject line writes on completed or canceled sessions. Define whether scheduled/in-progress sessions are editable; scheduled should be editable only if the status model is completed first.

8. Add an explicit start transition for `scheduled → in_progress`, or remove `scheduled` as a creatable state. The current API can create a scheduled session that can never be completed.

9. Add a terminal-state policy for `PATCH`: either reject completed-session edits, or restrict them to notes and provide a separate correction path.

### C. Financial snapshot and calculation

10. Implement server-side integer computation in the same transaction that writes the lines.

11. Write the session aggregate fields:
    - `subtotal`
    - `discount`
    - `tax`
    - `total`

12. Enforce `total = subtotal - discount + tax` through the existing `ck_cs_total` and the application calculation.

13. Use deterministic rounding. Store both the per-line tax rate and the per-line tax amount so historical tax remains exact.

14. Never use JavaScript floating-point arithmetic for money. Use integer `BigInt` or PostgreSQL `numeric` for intermediate multiplication and rounding.

15. Recalculate `payment_status` through the existing accounting helper after financial writes, without changing the payment semantics.

### D. Customer statistics consistency

16. Define one authoritative visit definition. Recommended: live, completed sessions.

17. Make completion a one-time state transition:
    - lock the session row, or
    - use `UPDATE ... WHERE status = 'in_progress' RETURNING ...`.

18. Only when the transition succeeds, recompute in the same transaction:
    - `total_visits`
    - `last_visit_at`
    - `first_visit_at`

19. Define `total_spent` explicitly:
    - completed-session value, or
    - net paid amount.

    Do not change its current net-paid meaning without a product decision and backfill plan.

20. Recompute statistics after historical corrections that affect completed-session timestamps or totals. Do not use increment-only updates that can double count.

21. Backfill `total_visits`, `last_visit_at`, and optionally `first_visit_at` from existing completed live sessions. Do not fabricate service-line or financial history.

### E. Employee authorization and scope

22. Fix `assertEmployeeMaySee` to fail closed when `role === "employee"` and the resolved employee id is `null`. The current `null` value means both “not an employee” and “empty employee scope.”

23. Enforce employee customer scope on `createSession`. Use the same linked-customer predicate as customers/photos, or explicitly define a first-visit exception with tests.

24. For employee principals, reject `employeeId: null` on `PATCH`. Require the resolved employee id. Keep manager/owner unassign capability only if product requires it.

25. Add the same employee/session/customer predicates to future service-line endpoints.

26. Add regression tests for:
    - employee principal with no live employee row;
    - employee creating a session for an unrelated customer;
    - employee attempting to patch, complete, or cancel another employee’s session;
    - employee unassigning themselves;
    - employee completing a session after a customer/session relationship change.

### F. Session history and management UI readiness

27. Expose the line, totals, customer name, employee name, and paid/balance data required by the history screen.

28. Add filters that the history screen needs, if not already present:
    - customer
    - employee
    - date range
    - status

    The current list supports only status, customer, sort, and pagination.

29. Update the API documentation to match the actual or intended contract. Do not leave documented endpoints that do not exist.

30. Correct the documented complete behavior: either implement the outbox/SMS side effect or remove that claim. Do not add outbox infrastructure solely for this audit.

31. Correct the documented `allowCredit`/`balanceDue` behavior or remove it from the contract.

### G. Photo API corrections — separate stage

32. Validate `sessionId` belongs to `customerId` in presign and confirm.

33. Revalidate employee scope and customer visibility at confirm time.

34. Persist `kind`; align `PHOTO_KINDS` with the database `PhotoKind` enum. Remove `process` or add it through a real migration; do not leave the key and row inconsistent.

35. Make confirm idempotent by `s3Key`. Return the existing row on retry; do not leak Prisma `P2002` as a 500.

36. Remove `s3Key` from confirm responses and avoid returning raw object keys to the browser. Use an opaque upload handle if the client must confirm.

37. Add `GET /photos/:id` or document list-based status retrieval. Preserve the clean-only signed URL rule.

38. Fix cursor pagination to use `(created_at, id)` tuple ordering.

39. Add tests for before/after kind persistence, retry, mismatched customer/session, confirm-time scope, and key exposure.

### H. Tests and documentation

40. Add unit and integration tests for every new invariant above.

41. Add a migration/backfill test using legacy session rows with zero totals and no lines.

42. Update `docs/architecture/api-design.md:312-375` and the session testing strategy.

---

## 11. Recommended Implementation Sequence

### Stage 0 — Authorization hotfix before UI exposure

Ship the empty-scope and create-customer-scope corrections first. These are independent of schema work and currently expose another employee’s session data and allow unauthorized customer session creation.

### Stage A — Session line model and migration

Add the duration/tax/tax-amount snapshots and database constraints. Keep legacy rows explicitly unpriced. This is required before any financial or history work.

### Stage B — Session line API and DTOs

Add line CRUD/create-array support, response lines, terminal immutability, and the start transition. This unlocks multi-service sessions.

### Stage C — Financial calculation

Implement the server-side integer calculation and write session totals atomically with the lines. This must not be a frontend calculation and must not trust client totals.

### Stage D — Customer statistics and concurrency

Make completion a one-time conditional transition and recompute visit statistics in the same transaction. Define `totalSpent` before changing it. Backfill conservatively.

### Stage E — Authorization and scope corrections

Complete the employee predicates across all endpoints, including future line endpoints. This should be merged before any customer-history UI is enabled.

### Stage F — History and management UI readiness

Expose lines, totals, customer/employee names, and the filters the history screen needs. Update the API documentation. This stage depends on A-D.

### Stage G — Photo API corrections

Treat photos separately. Do not mix photo schema/contract changes into the session-history migration. The relationship validation, kind persistence, idempotency, and key-exposure fixes can ship independently.

No queues, event buses, new infrastructure, or dependency additions are required for the session data-integrity work. Existing gated transactions, audit rows, and row-lock patterns are sufficient.

---

## 12. Risks and Migration Compatibility

1. **Legacy sessions have no service lines.**  
   Existing sessions cannot be reconstructed into multiple services or financial snapshots. They must be presented as legacy/unpriced, not silently assigned invented lines.

2. **`totalVisits` and `lastVisitAt` are currently zero/null.**  
   Backfilling from completed sessions may change customer list sorting and displayed statistics. Validate against existing data before enabling.

3. **`totalSpent` currently means net paid, not completed-session revenue.**  
   Changing its meaning would affect customer balances and reporting. Make this a separate product decision with a backfill and reconciliation plan.

4. **Tightening employee create scope may block legitimate first-visit workflows.**  
   If front-desk staff need to create sessions for new customers, use the existing custom-role mechanism rather than weakening employee scope.

5. **Adding `NOT NULL` columns to `session_services` may fail on legacy rows.**  
   Add nullable/defaulted columns first, backfill where defensible, then enforce application-level requirements. Do not silently set unknown duration or tax values.

6. **Concurrent completion requires lock ordering.**  
   Use a consistent session-first lock order, matching payments (`session → payment → customer`), to avoid deadlocks.

7. **Changing `If-Match` from optional to mandatory can break existing clients.**  
   If hardened, stage it behind a contract update and return the existing `412` precondition error.

8. **Photo enum alignment is a migration decision.**  
   `process` is accepted by the service but absent from the database enum, while `detail` and `reference` exist in the database but are rejected by the service. Choose one vocabulary and migrate deliberately.

9. **Removing internal key exposure may require a client contract change.**  
   An opaque upload handle is safer but requires coordinated API and UI work. Do not merely rename `key` to a field that still exposes the storage path.

10. **The documented session endpoints overstate current capability.**  
    Leaving the documentation unchanged will cause the UI milestone to build against routes and fields that do not exist.

---

## 13. No Files Modified

Final repository state:

```text
 M tests/architecture/postgresql-privileges/results-audit-correlation.json
 M tests/architecture/postgresql-privileges/results-enforce-correlation.json
```

```text
Staged changes: none
Branch:        feat/m1.10.1-b3a-services-ui (unchanged)
HEAD:          bf7815f3002e725d3de97c57db430afabf069c21 (unchanged)
origin/main:   09db749876048c7578c2b942fbd5576cd836301e
```

Harness evidence remained unchanged in status, numstat, and SHA-256:

```text
results-audit-correlation.json    2/2    29b8ece1...
results-enforce-correlation.json  19/19  364d6e40...
```

No source files, tests, fixtures, migrations, schemas, dependencies, Git history, or PR state were modified. No commit, push, branch switch, reset, rebase, stash, checkout, or PR creation occurred.

**Audit status: COMPLETE — READ ONLY**