# SMS Architecture — Final Consistency Evidence (M1/M2/M3)

Generated: 2026-12-16 19:42:08 UTC
Repository: `/root/beauty-platform`
Scope: documentation-only corrections and evidence. No project files were modified by this evidence generation.

## 1. Branch and HEAD

- Branch: `feat/m1.10.1-step3.7-a-sms-ui`
- HEAD: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`
- Tree: `fbd9eb4de92499777eadde032f729074685089b8`
- Staged files: `(none)`

```text
## feat/m1.10.1-step3.7-a-sms-ui...origin/feat/m1.10.1-step3.7-a-sms-ui
 M docs/architecture/README.md
 M docs/architecture/api-design.md
 M docs/architecture/architecture-decisions.md
 M docs/architecture/database-design.md
 M docs/architecture/erd.md
 M docs/architecture/prd-compliance.md
 M docs/architecture/security-architecture.md
 M docs/architecture/system-architecture.md
 M docs/implementation/m1-execution-plan.md
 M docs/implementation/runbooks/m1.6-sms-worker.md
 M tests/architecture/postgresql-privileges/results-audit-correlation.json
 M tests/architecture/postgresql-privileges/results-enforce-correlation.json
?? docs/architecture/sms-provider-design.md
?? docs/audits/
```

## 2. `origin/main`

- `origin/main`: `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`
- Commit message: `Merge pull request #53 from ehssanehs/feat/m1.10.1-step3.7-a-sms-ui`

Remote refs:

```text
d6a85d18ae9404306b63f313bdfee7a72c146f0b	refs/heads/feat/m1.10.1-step3.7-a-sms-ui
4f0b5e92064bf509a728b74b24ff8952a5e53a4d	refs/heads/main
```

## 3. Ahead/Behind

```text
0	1
```

HEAD is 0 commits ahead and 1 commit behind `origin/main`; both trees equal `fbd9eb4de92499777eadde032f729074685089b8`.

## 4. Changed files

Tracked changes vs `origin/main` (includes pre-existing protected harness changes):

```text
M	docs/architecture/README.md
M	docs/architecture/api-design.md
M	docs/architecture/architecture-decisions.md
M	docs/architecture/database-design.md
M	docs/architecture/erd.md
M	docs/architecture/prd-compliance.md
M	docs/architecture/security-architecture.md
M	docs/architecture/system-architecture.md
M	docs/implementation/m1-execution-plan.md
M	docs/implementation/runbooks/m1.6-sms-worker.md
M	tests/architecture/postgresql-privileges/results-audit-correlation.json
M	tests/architecture/postgresql-privileges/results-enforce-correlation.json
```

Diff stat:

```text
 docs/architecture/README.md                        |   2 +
 docs/architecture/api-design.md                    |  64 ++-
 docs/architecture/architecture-decisions.md        |   2 +-
 docs/architecture/database-design.md               | 453 +++++++++++++++++++--
 docs/architecture/erd.md                           | 147 ++++++-
 docs/architecture/prd-compliance.md                |  12 +-
 docs/architecture/security-architecture.md         |  36 +-
 docs/architecture/system-architecture.md           |  81 +++-
 docs/implementation/m1-execution-plan.md           |   5 +-
 docs/implementation/runbooks/m1.6-sms-worker.md    |  11 +
 .../results-audit-correlation.json                 |   4 +-
 .../results-enforce-correlation.json               |  38 +-
 12 files changed, 755 insertions(+), 100 deletions(-)
```

New untracked document: `docs/architecture/sms-provider-design.md`.

Changed documentation files in scope: 11 (10 tracked + 1 new).

## 5. Exact documentation diffs

The new document is untracked and shown separately in §6. Protected harness JSON files are excluded from this diff.

~~~~diff
diff --git a/docs/architecture/README.md b/docs/architecture/README.md
index a97dc53..5fc642d 100644
--- a/docs/architecture/README.md
+++ b/docs/architecture/README.md
@@ -16,6 +16,7 @@ Architecture package for the Beauty Business Management Platform — **v1.10.1,
 7. [infrastructure.md](infrastructure.md) — Docker, clusters, deployment
 8. [testing-strategy.md](testing-strategy.md) — how correctness is proven
 9. [architecture-decisions.md](architecture-decisions.md) — ADR register
+10. [sms-provider-design.md](sms-provider-design.md) — National SMS provider design (M1.11, proposed; pending Product Owner review)
 
 ## Document status
 
@@ -31,6 +32,7 @@ Architecture package for the Beauty Business Management Platform — **v1.10.1,
 | infrastructure.md | 1.10 | **Approved baseline for M1** |
 | testing-strategy.md | 1.10 | **Approved baseline for M1** |
 | architecture-decisions.md | 1.11 | Living |
+| sms-provider-design.md | 1.3 | **Proposed Architecture Design for M1.11** — documentation prepared; pending final Product Owner approval; documentation only, not implementation authorization |
 | remediation-report.md | 1.3 | v1.2/v1.3 record |
 | remediation-report-v1.4.md | 1.4 | v1.4 record (capacity corrected in v1.5) |
 | remediation-report-v1.5.md | 1.5 | v1.5 record |
diff --git a/docs/architecture/api-design.md b/docs/architecture/api-design.md
index a4817b1..b0eacdf 100644
--- a/docs/architecture/api-design.md
+++ b/docs/architecture/api-design.md
@@ -91,8 +91,8 @@ Mutable resources return `ETag`. `PATCH`/`PUT` accept `If-Match`; mismatch → `
 | --- | --- | --- |
 | POST | `/auth/register` | create user + tenant (self-serve signup) |
 | POST | `/auth/login` | password login |
-| POST | `/auth/login/otp/request` | send OTP SMS |
-| POST | `/auth/login/otp/verify` | verify OTP, issue tokens |
+| POST | `/auth/login/otp/request` | start Platform Auth OTP challenge via SMS (independent of tenant SMS/credit) |
+| POST | `/auth/login/otp/verify` | verify Platform Auth OTP challenge, issue tokens |
 | POST | `/auth/refresh` | rotate refresh token (cookie) |
 | POST | `/auth/logout` | revoke current family |
 | POST | `/auth/logout-all` | revoke all families |
@@ -665,18 +665,26 @@ that lacks `payment:read`.
 
 ## 10. SMS — `/api/v1/sms`
 
+The provider architecture and status mapping are specified in
+[sms-provider-design.md](sms-provider-design.md). The tenant API is limited to
+transactional SMS in v1. Platform OTP uses a separate Platform Auth path;
+marketing, bulk send, credit purchase, and delivery callbacks are not part of the
+v1 surface.
+
 | Method | Path | Permission |
 | --- | --- | --- |
 | GET | `/sms/templates` | `sms:read` |
 | POST | `/sms/templates` | `sms:manage` |
 | PATCH | `/sms/templates/:id` | `sms:manage` |
 | POST | `/sms/send` | `sms:send` |
-| POST | `/sms/bulk` | `sms:send` |
 | GET | `/sms/messages` | `sms:read` |
 | GET | `/sms/messages/:id` | `sms:read` |
 | GET | `/sms/credits` | `sms:read` |
-| POST | `/sms/credits/purchase` | `billing:manage` |
-| POST | `/sms/webhooks/:provider` | signature-verified, no auth |
+| GET | `/sms/credits/ledger` | `sms:read` |
+
+Not in v1: `POST /sms/bulk`, `POST /sms/credits/purchase`, and
+`POST /sms/webhooks/:provider`. Delivery callbacks are not assumed until the
+provider confirms callback capability; delivery is polled by the Worker.
 
 **POST /sms/send**
 
@@ -688,15 +696,25 @@ that lacks `payment:read`.
 }
 ```
 
+The server selects the sender line and purpose; the client does not choose a
+provider credential or a fallback line.
+
 **202**
 
 ```json
-{ "data": { "messageId": "sm_…", "status": "queued", "creditsReserved": 1 } }
+{ "data": { "messageId": "sm_…", "status": "queued", "creditsReserved": 1, "estimatedSegments": 1 } }
 ```
 
-**Errors:** `402 INSUFFICIENT_SMS_CREDITS`, `422 CUSTOMER_OPTED_OUT`, `429 SMS_DAILY_CAP_REACHED`.
+**Errors:** `402 INSUFFICIENT_SMS_CREDITS`, `422 CUSTOMER_OPTED_OUT`,
+`409 MARKETING_NOT_ENABLED`, `429 SMS_DAILY_CAP_REACHED`,
+`503 SMS_LINE_UNAVAILABLE` / `SMS_PROVIDER_CONFIG_ERROR`.
 
-**Webhook** — `POST /sms/webhooks/kavenegar` with `X-Signature` HMAC; updates delivery status. Always returns `200` to prevent provider retries storms; unknown ids are logged, not errored.
+**Delivery status** — v1 is poll-only. Only the provider's confirmed delivery
+code `1` maps to `delivered`; intermediate or query-error results never change
+the previous state. Provider codes `2`, `3`, `5`, `16`, `35`, `300`, and `500`
+remain UNVERIFIED for terminality and must not be mapped automatically to
+`failed`; code `100` is handled conservatively. An unknown delivery status does
+not authorize an automatic resend.
 
 ---
 
@@ -1102,8 +1120,9 @@ Points are awarded automatically on `session.completed` via the outbox consumer,
 
 **Guarantees**
 - `UNIQUE (campaign_id, customer_id)` makes duplicate execution impossible at the DB level.
-- Marketing sends are blocked when `sms_opt_out = true` or `marketing_opt_in = false`.
-- Quiet hours (21:00–09:00 tenant-local) are enforced by the worker, not the client.
+- Marketing SMS is disabled in v1 pending consent capture and opt-out completion.
+- When enabled, marketing sends require both an explicit consent record and no opt-out, and are blocked when `sms_opt_out = true` or `marketing_opt_in = false`.
+- The provider-configured send window is enforced by the Worker, not the client; the exact provider window remains to be confirmed before marketing is enabled.
 
 ---
 
@@ -1157,6 +1176,12 @@ unchanged. The `GET /expenses` reporting read remains `report:read`.
 | POST | `/cp/v1/sms-providers` | `platform_admin` |
 | PATCH | `/cp/v1/sms-providers/:id` | `platform_admin` |
 | POST | `/cp/v1/sms-providers/:id/test` | `platform_admin` |
+| GET | `/cp/v1/sms-provider-test-runs/:runId` | `platform_admin` |
+| GET | `/cp/v1/sms-sender-lines` | `platform_admin` |
+| POST | `/cp/v1/sms-sender-lines` | `platform_admin` |
+| PATCH | `/cp/v1/sms-sender-lines/:id` | `platform_admin` |
+| GET | `/cp/v1/sms-provider-balance` | `platform_admin` |
+| GET | `/cp/v1/sms-reconciliation-cases` | `platform_admin` |
 | GET | `/cp/v1/tenants/:id/storage` | `platform_admin` |
 | GET | `/cp/v1/tenants/:id/backups` | `platform_admin` |
 | POST | `/cp/v1/tenants/:id/backups` | `platform_admin` |
@@ -1166,6 +1191,25 @@ unchanged. The `GET /expenses` reporting read remains `report:read`.
 | DELETE | `/cp/v1/support-access/:id` | `platform_admin` |
 | GET | `/cp/v1/data-requests` | `platform_admin` |
 
+Provider credentials are never returned by these endpoints. Provider
+configuration and sender-line changes are platform-admin actions with audit.
+
+- `POST /cp/v1/sms-providers/:id/test` records a pending
+  `sms_provider_test_runs` request and returns `202` with a `runId`; the Worker,
+  not the API, performs the provider test and stores a redacted result. The API
+  never reads the real credential. The result is read through
+  `GET /cp/v1/sms-provider-test-runs/:runId` or stored status.
+- `GET /cp/v1/sms-provider-balance` returns the latest stored
+  `sms_provider_balance_snapshots` row (provider account, amount, unit, fetched
+  time, validity time, query status, source). It must not call the provider
+  live. If no valid snapshot exists, return `404`/`503` rather than fetching a
+  credential from the API process.
+- Sender-line capabilities may be registered only after confirmation in the real
+  provider panel and a practical test: the exact output structure of
+  `GetUserNumbers`, and whether it exposes line type, OTP capability, or
+  free-text capability, remains UNVERIFIED.
+- Test and balance responses, logs, and audit events contain no credential.
+
 **POST /cp/v1/tenants/:id/support-access**
 
 ```json
diff --git a/docs/architecture/architecture-decisions.md b/docs/architecture/architecture-decisions.md
index c83a459..8d330cf 100644
--- a/docs/architecture/architecture-decisions.md
+++ b/docs/architecture/architecture-decisions.md
@@ -79,7 +79,7 @@ flowchart TD
 | Topic | Why it is open | Blocked by |
 | --- | --- | --- |
 | Payment gateway integration | Provider not selected | Commercial |
-| SMS provider | Commercial contract pending | Commercial |
+| SMS provider | Melipayamak selected for v1; commercial terms and sender-line allocation pending | Commercial |
 | Hosting / data residency | Iran vs foreign cloud | Legal |
 | Loyalty point expiry | PRD does not specify | Product |
 | Commission calculation base | PRD lists three types, not the base | Product |
diff --git a/docs/architecture/database-design.md b/docs/architecture/database-design.md
index 1ee858b..a235360 100644
--- a/docs/architecture/database-design.md
+++ b/docs/architecture/database-design.md
@@ -14,7 +14,7 @@
 
 | Database | Count | Contents | Owner |
 | --- | --- | --- | --- |
-| **Central** (`bp_central`) | 1 | tenants, clusters, identity, memberships, billing, SMS providers, platform settings, backup status, support grants, platform audit | Control Plane |
+| **Central** (`bp_central`) | 1 | tenants, clusters, identity, memberships, billing, SMS providers/sender lines/credit ledger/balance snapshots/test runs, platform OTP, platform settings, backup status, support grants, platform audit | Control Plane |
 | **Tenant** (`bp_t_<shortid>`) | N | customers, custom fields, sessions, photos, services, appointments, payments, expenses, SMS, campaigns, loyalty, retention, employees, roles, audit | Tenant Plane |
 
 **Hard rules**
@@ -284,21 +284,190 @@ CREATE TYPE invoice_status AS ENUM ('draft','open','paid','void','uncollectible'
 
 ---
 
-### 2.10 `sms_credit_ledger`
+### 2.10 `sms_credit_accounts`, `sms_credit_reservations`, `sms_credit_ledger`
 
-| Column | Type | Constraints |
-| --- | --- | --- |
-| `id` | `uuid` | PK |
-| `tenant_id` | `uuid` | NOT NULL, FK → `tenants.id` ON DELETE CASCADE |
-| `delta` | `int` | NOT NULL |
-| `balance_after` | `int` | NOT NULL |
-| `reason` | `text` | NOT NULL |
-| `ref_type` | `text` | NULL |
-| `ref_id` | `uuid` | NULL |
-| `created_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL |
-| `created_at` | `timestamptz` | NOT NULL |
+Provider account credit is observed separately through the provider account and is
+never the tenant balance. These three tables implement tenant-owned credit. The
+unit is a Product Owner decision and has no hard-coded default in the schema.
+
+#### 2.10.1 `sms_credit_accounts`
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `tenant_id` | `uuid` | PK, FK → `tenants.id` ON DELETE CASCADE | one account per tenant |
+| `unit` | `text` | NOT NULL | Product Owner decision; no implicit default |
+| `available_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | |
+| `reserved_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | |
+| `consumed_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | aggregate value |
+| `version` | `bigint` | NOT NULL DEFAULT 0 | optimistic/concurrency control |
+| `updated_at` | `timestamptz` | NOT NULL | |
+
+#### 2.10.2 `sms_credit_reservations`
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | |
+| `tenant_id` | `uuid` | NOT NULL, FK → `sms_credit_accounts.tenant_id` ON DELETE CASCADE | |
+| `message_id` | `uuid` | NOT NULL | logical tenant message reference |
+| `provider_account_id` | `uuid` | NULL, FK → `sms_providers.id` ON DELETE SET NULL | |
+| `reserved_units` | `bigint` | NOT NULL, CHECK > 0 | estimated segments |
+| `settled_units` | `bigint` | NULL, CHECK ≥ 0 | actual segments |
+| `confirmed_at` | `timestamptz` | NULL | set by idempotent Confirm |
+| `status` | `sms_credit_reservation_status` | NOT NULL | |
+| `idempotency_key` | `text` | NOT NULL, UNIQUE | stable operation key |
+| `unknown_reason` | `text` | NULL | dispatch ambiguity reason |
+| `expires_at` | `timestamptz` | NULL | sweeper review threshold, not automatic release |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
+
+```sql
+CREATE TYPE sms_credit_reservation_status AS ENUM (
+  'reserved_pending_message','reserved','settled','released','refunded','unknown_hold'
+);
+```
+
+Indexes: `UNIQUE (tenant_id, message_id)`, `INDEX (status, expires_at)`.
 
-Indexes: `INDEX (tenant_id, created_at DESC)`, `UNIQUE (ref_type, ref_id) WHERE ref_type = 'sms_message'`.
+#### 2.10.3 `sms_credit_ledger`
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | |
+| `tenant_id` | `uuid` | NOT NULL, FK → `sms_credit_accounts.tenant_id` ON DELETE CASCADE | |
+| `entry_type` | `sms_credit_entry_type` | NOT NULL | |
+| `delta_available_units` | `bigint` | NOT NULL DEFAULT 0 | |
+| `delta_reserved_units` | `bigint` | NOT NULL DEFAULT 0 | |
+| `delta_consumed_units` | `bigint` | NOT NULL DEFAULT 0 | |
+| `available_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
+| `reserved_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
+| `consumed_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
+| `idempotency_key` | `text` | NOT NULL, UNIQUE | replay-safe operation key |
+| `reason` | `text` | NOT NULL | |
+| `ref_type` | `text` | NULL | tenant-side reference, e.g. `sms_message` |
+| `ref_id` | `uuid` | NULL | tenant-side reference id |
+| `parent_entry_id` | `uuid` | NULL, composite FK `(tenant_id, parent_entry_id) → sms_credit_ledger(tenant_id, id)` ON DELETE RESTRICT | permitted parent per operation; same tenant required |
+| `created_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | |
+| `created_at` | `timestamptz` | NOT NULL | |
+
+```sql
+CREATE TYPE sms_credit_entry_type AS ENUM (
+  'grant','reserve','confirm','settle','release','refund','reversal','adjustment'
+);
+```
+
+**Proposed delta-shape CHECK (SQL, documentation-only)**
+
+```sql
+ALTER TABLE sms_credit_ledger
+  ADD CONSTRAINT sms_credit_ledger_delta_shape CHECK (
+    (entry_type = 'grant'
+      AND delta_available_units > 0
+      AND delta_reserved_units = 0 AND delta_consumed_units = 0)
+    OR (entry_type = 'reserve'
+      AND delta_available_units < 0
+      AND delta_reserved_units = -delta_available_units
+      AND delta_consumed_units = 0)
+    OR (entry_type = 'confirm'
+      AND delta_available_units = 0
+      AND delta_reserved_units = 0 AND delta_consumed_units = 0)
+    OR (entry_type = 'settle'
+      AND delta_reserved_units < 0
+      AND delta_consumed_units = -delta_reserved_units
+      AND delta_available_units = 0)
+    OR (entry_type = 'release'
+      AND delta_reserved_units < 0
+      AND delta_available_units = -delta_reserved_units
+      AND delta_consumed_units = 0)
+    OR (entry_type = 'refund'
+      AND delta_consumed_units < 0
+      AND delta_available_units = -delta_consumed_units
+      AND delta_reserved_units = 0)
+    OR (entry_type = 'reversal'
+      AND delta_reserved_units < 0
+      AND delta_available_units = -delta_reserved_units
+      AND delta_consumed_units = 0)
+    OR (entry_type = 'adjustment'
+      AND (
+        (delta_available_units <> 0 AND delta_reserved_units = 0 AND delta_consumed_units = 0)
+        OR (delta_reserved_units <> 0 AND delta_available_units = 0 AND delta_consumed_units = 0)
+        OR (delta_consumed_units <> 0 AND delta_available_units = 0 AND delta_reserved_units = 0)
+      ))
+  );
+```
+
+This CHECK is database-enforced: `confirm` must have zero deltas; `refund` only
+moves `consumed` and `available`; `release`/`reversal` only move `reserved` and
+`available`; `settle` moves `reserved` to `consumed`; `reserve` moves `available`
+to `reserved`; `grant` increases available; `adjustment` changes exactly one
+bucket with an explicit reason. `sms_credit_ledger` retains the existing
+post-balance `CHECK (>= 0)` constraints for all three buckets.
+
+**Enforcement boundary**
+
+- **Database-enforced:** entry-type enum and delta-shape CHECK, post-balance
+  non-negativity, unique `idempotency_key`, unique `(tenant_id, id)`, composite
+  same-tenant parent FK, and self-parent CHECK.
+- **Transaction/application-enforced under the account row lock:** permitted
+  parent entry type, cumulative child-amount checks against outstanding
+  reserve/settle units, already-reversed/already-refunded rejection, and linkage
+  to the correct message/reservation. These read parent/child ledger rows inside
+  the same local transaction and lock the account row before inserting.
+
+`ref_type` and `ref_id` are **not** unique: one SMS message may have multiple
+independent ledger operations (reserve, confirm, settle, release, refund,
+reversal). Each operation has its own caller-derived `idempotency_key`; the
+unique key on `idempotency_key` is the operation identity, not the message id.
+A `confirm` entry has zero deltas, records the idempotent reservation
+confirmation, and does not create credit.
+
+**Table constraints**
+
+- `UNIQUE (tenant_id, id)` — required as the target of the composite parent FK.
+- `FOREIGN KEY (tenant_id, parent_entry_id) REFERENCES sms_credit_ledger(tenant_id, id) ON DELETE RESTRICT` — a parent row must belong to the same tenant. Because PostgreSQL composite FKs use `MATCH SIMPLE`, a NULL `parent_entry_id` is allowed for operations that have no parent.
+- `CHECK (parent_entry_id IS NULL OR parent_entry_id <> id)` — no self-reference.
+- `UNIQUE (idempotency_key)` — duplicate operation replay is a no-op and cannot append another entry.
+
+**Operation semantics and allowed parents**
+
+| Entry type | Parent required / permitted | Accounting effect |
+| --- | --- | --- |
+| `grant` | none | `available += amount` |
+| `reserve` | none | `available -= amount`; `reserved += amount` |
+| `confirm` | `reserve` (same tenant) | zero delta; records idempotent confirmation |
+| `settle` | `reserve` (same tenant) | `reserved -= amount`; `consumed += amount` |
+| `release` | `reserve` (unsettled, same tenant) | `reserved -= amount`; `available += amount` |
+| `reversal` | `reserve` (unsettled, same tenant) | `reserved -= amount`; `available += amount` |
+| `refund` | `settle` (settled consumption, same tenant) | `consumed -= amount`; `available += amount` |
+| `adjustment` | none | explicit administrative amount and reason |
+
+For a `reserve` parent, the sum of child `settle`, `release`, and `reversal`
+units must not exceed the reserve units not already settled, released, or
+reversed. For a `settle` parent, the sum of child `refund` units must not exceed
+the settled units not already refunded. A parent already fully reversed cannot
+be reversed again; `release`, `reversal`, and `refund` entries may not themselves
+be used as parents. Additional partial refunds/reversals are allowed only as
+distinct valid operations with distinct keys; the same key is a no-op. An
+incorrect bucket change (for example, a refund that touches `reserved`) is
+rejected by the delta-sign checks.
+
+All validation and balance updates occur in one local transaction under the
+same `sms_credit_accounts` row lock (`SELECT ... FOR UPDATE`). The ledger is
+immutable and append-only; corrections are new reversal/refund entries, never
+mutations of prior entries.
+
+**Conceptual validation cases (documentation-only; no migration)**
+
+1. Insert a ledger entry for tenant A with `parent_entry_id` from tenant B → the composite FK `(tenant_id, parent_entry_id)` fails.
+2. Insert a row whose `parent_entry_id = id` → the self-reference CHECK fails.
+3. Repeat an operation with the same `idempotency_key` → UNIQUE no-op; no second entry.
+4. Refund more than the parent `settle` outstanding amount → transaction rejects the operation.
+5. Release/reverse more than the parent `reserve` outstanding amount → transaction rejects the operation.
+6. Use a `release`/`reversal`/`refund` as a parent → rejected; already reversed amounts cannot be reversed again.
+7. Apply a refund to `reserved` or a release/reversal to `consumed` → delta-sign/bucket validation rejects it.
+
+Indexes: `INDEX (tenant_id, created_at DESC)`, `INDEX (ref_type, ref_id, entry_type)`, `UNIQUE (idempotency_key)`. The tenant ledger reference is a tenant-side reference only; provider statement references are stored separately on the provider/reconciliation record.
+
+The unique key on `idempotency_key` prevents replayed operations from changing
+the balance again; all post-balances must remain non-negative.
 
 ---
 
@@ -392,21 +561,103 @@ Seeded keys: `default_timezone`, `default_currency`, `trial_days`, `max_upload_m
 
 ---
 
-### 2.16 `sms_providers` *(PRD §3, §11, §17)*
+### 2.16 `sms_providers`, `sms_sender_lines`, balance snapshots, and test runs *(PRD §3, §11, §17)*
+
+#### 2.16.1 `sms_providers`
 
 | Column | Type | Constraints | Notes |
 | --- | --- | --- | --- |
 | `id` | `uuid` | PK | |
-| `code` | `text` | NOT NULL, UNIQUE | `kavenegar`, `smsir`, `ghasedak` |
+| `code` | `text` | NOT NULL, UNIQUE | `melipayamak` in v1; future providers allowed |
 | `name` | `text` | NOT NULL | |
 | `adapter` | `text` | NOT NULL | class name in the adapter registry |
-| `config_enc` | `bytea` | NOT NULL | encrypted JSON (api key, sender line) |
+| `credentials_ref` | `text` | NULL | Worker secret name/reference; Pilot may use injected env |
+| `config_enc` | `bytea` | NULL | reserved for production envelope-encrypted configuration |
+| `is_active` | `boolean` | NOT NULL DEFAULT true | |
+| `priority` | `int` | NOT NULL DEFAULT 100 | provider ordering, not sender-line fallback |
+| `country_codes` | `text[]` | NOT NULL DEFAULT `'{}'` | empty means unconfigured |
+| `metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | non-secret provider metadata |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
+
+**Never** store provider credentials in plaintext. For the pilot the credential is
+supplied to the Worker through deployment secret injection; if persisted in the
+control plane later, it uses `config_enc` with AES-256-GCM and a KMS-wrapped key.
+The API process and tenant databases never receive the credential. Provider
+account credit is tracked separately from tenant credit.
+
+#### 2.16.2 `sms_sender_lines`
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | |
+| `provider_account_id` | `uuid` | NOT NULL, FK → `sms_providers.id` ON DELETE CASCADE | |
+| `line_number` | `text` | NOT NULL | |
+| `line_type` | `text` | NULL | only after provider confirmation |
+| `allowed_purposes` | `text[]` | NOT NULL DEFAULT `'{}'` | `otp`, `transactional`, `marketing` |
 | `is_active` | `boolean` | NOT NULL DEFAULT true | |
-| `priority` | `int` | NOT NULL DEFAULT 100 | failover order |
-| `cost_per_sms` | `int` | NOT NULL DEFAULT 1 | credits |
+| `priority` | `int` | NOT NULL DEFAULT 100 | routing preference within purpose |
+| `allow_failover` | `boolean` | NOT NULL DEFAULT false | must be explicitly authorized |
+| `supports_otp` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_free_text` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_template_pattern` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_delivery_report` | `boolean` | NULL | UNVERIFIED until confirmed |
+| `limits` | `jsonb` | NOT NULL DEFAULT `'{}'` | rate/send-window metadata |
+| `metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | |
 | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
-**Never** store provider credentials in plaintext. `config_enc` is AES-256-GCM with a KMS-wrapped key.
+`UNIQUE (provider_account_id, line_number)`. Line capabilities are populated from
+the real provider panel and a practical test, not inferred: the exact response
+structure of `GetUserNumbers`, including whether it exposes line type, OTP
+capability, or free-text capability, is **UNVERIFIED**.
+
+#### 2.16.3 `sms_provider_balance_snapshots`
+
+Provider balance is an observed provider-account fact, not tenant credit.
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | |
+| `provider_account_id` | `uuid` | NOT NULL, FK → `sms_providers.id` ON DELETE CASCADE | provider account, not tenant |
+| `balance_amount` | `numeric(18,4)` | NULL, CHECK ≥ 0 | null when query failed |
+| `unit` | `text` | NOT NULL | provider credit unit |
+| `fetched_at` | `timestamptz` | NOT NULL | when query was executed |
+| `valid_until` | `timestamptz` | NULL | data freshness horizon |
+| `query_status` | `sms_provider_balance_query_status` | NOT NULL | |
+| `source` | `text` | NOT NULL | e.g. provider API operation, never a credential |
+| `provider_statement_ref` | `text` | NULL | provider-side statement reference; not a tenant ledger reference |
+| `raw_metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | redacted metadata only |
+| `created_at` | `timestamptz` | NOT NULL | |
+
+```sql
+CREATE TYPE sms_provider_balance_query_status AS ENUM ('ok','failed','timeout','unavailable');
+```
+
+Index: `INDEX (provider_account_id, fetched_at DESC)`. A snapshot is never
+authoritative tenant credit and must not be used as a tenant ledger balance.
+
+#### 2.16.4 `sms_provider_test_runs`
+
+API records a test request; the Worker executes it and stores a redacted result.
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | returned as `runId` |
+| `provider_account_id` | `uuid` | NOT NULL, FK → `sms_providers.id` ON DELETE CASCADE | |
+| `requested_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | platform admin |
+| `idempotency_key` | `text` | NOT NULL, UNIQUE | no duplicate test execution |
+| `status` | `sms_provider_test_run_status` | NOT NULL | |
+| `result_code` | `text` | NULL | normalized, no credential |
+| `result_message_redacted` | `text` | NULL | no secret or raw auth data |
+| `correlation_id` | `text` | NOT NULL, UNIQUE | log correlation |
+| `requested_at` / `started_at` / `finished_at` | `timestamptz` | NOT NULL / NULL / NULL | |
+| `created_at` | `timestamptz` | NOT NULL | |
+
+```sql
+CREATE TYPE sms_provider_test_run_status AS ENUM ('pending','running','passed','failed','config_error');
+```
+
+No credential column exists in this table. Test execution is a Worker concern;
+the API only stores and reads the run status.
 
 ---
 
@@ -495,6 +746,29 @@ CREATE TYPE data_request_type   AS ENUM ('export','deletion');
 CREATE TYPE data_request_status AS ENUM ('pending','processing','ready','completed','failed');
 ```
 
+### 2.21 `platform_otp_challenges`
+
+Platform Auth OTP is independent of tenant SMS, tenant credit, and tenant
+templates. The code is stored only as a hash; no OTP body or code is logged.
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | |
+| `subject_type` | `text` | NOT NULL | e.g. `staff_user` |
+| `subject_id` | `uuid` | NOT NULL | logical user reference |
+| `destination_phone_hash` | `text` | NOT NULL | no plaintext in logs |
+| `code_hash` | `text` | NOT NULL | one-way hash of the OTP |
+| `attempts` | `int` | NOT NULL DEFAULT 0 | |
+| `max_attempts` | `int` | NOT NULL | |
+| `expires_at` | `timestamptz` | NOT NULL | |
+| `consumed_at` | `timestamptz` | NULL | |
+| `locked_at` | `timestamptz` | NULL | |
+| `request_ip_hash` | `text` | NULL | |
+| `provider_message_ref` | `text` | NULL | provider reference, no provider secret |
+| `created_at` | `timestamptz` | NOT NULL | |
+
+Indexes: `INDEX (subject_type, subject_id, expires_at)`, `INDEX (consumed_at)`.
+
 ---
 
 ## 3. Tenant Database
@@ -524,7 +798,7 @@ Identical schema in every tenant database. No `tenant_id` column anywhere.
 | `booking_policy` | `jsonb` | NOT NULL DEFAULT `'{}'` | `{lead_time_hours, cancel_window_hours, deposit_required, deposit_percent, max_advance_days}` |
 | `phone_unique` | `boolean` | NOT NULL DEFAULT true | **PRD §6** |
 | `allow_credit` | `boolean` | NOT NULL DEFAULT false | |
-| `sms_sender` | `text` | NULL | |
+| `sms_sender` | `text` | NULL | legacy display/default label; not the routing authority (see `sms_sender_lines`) |
 | `retention_days` | `int` | NOT NULL DEFAULT 30 | |
 | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
@@ -1252,15 +1526,22 @@ Constraint: `UNIQUE (session_id, employee_id)`.
 | `code` | `text` | NOT NULL, UNIQUE |
 | `title` | `text` | NOT NULL |
 | `body` | `text` | NOT NULL |
-| `variables` | `text[]` | NOT NULL DEFAULT `'{}'` |
-| `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` |
-| `is_active` | `boolean` | NOT NULL DEFAULT true |
-| `created_at` / `updated_at` | `timestamptz` | NOT NULL |
+| `variables` | `text[]` | NOT NULL DEFAULT `'{}'` | |
+| `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
+| `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
+| `is_active` | `boolean` | NOT NULL DEFAULT true | |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
 ```sql
 CREATE TYPE sms_category AS ENUM ('transactional','marketing');
+CREATE TYPE sms_purpose  AS ENUM ('otp','transactional','marketing');
 ```
 
+For tenant templates, `category` is the persisted template classification and
+`purpose` is the routing class; tenant rows may use only `transactional` or
+`marketing`. `otp` exists only in Platform Auth and must not be stored in tenant
+templates or messages.
+
 **Seeded codes (PRD §11):** `appointment_confirmation`, `appointment_reminder`, `appointment_cancellation`, `birthday_greeting`, `thank_you`, `rebooking_reminder`, `retention_campaign`, `marketing_campaign`.
 
 ---
@@ -1273,23 +1554,135 @@ CREATE TYPE sms_category AS ENUM ('transactional','marketing');
 | `customer_id` | `uuid` | NULL, FK → `customers.id` ON DELETE SET NULL | |
 | `template_id` | `uuid` | NULL, FK → `sms_templates.id` ON DELETE SET NULL | |
 | `campaign_id` | `uuid` | NULL, FK → `campaigns.id` ON DELETE SET NULL | |
-| `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | |
+| `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
+| `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
 | `to_phone` | `text` | NOT NULL | |
 | `body` | `text` | NOT NULL | |
-| `status` | `sms_status` | NOT NULL DEFAULT `'queued'` | |
+| `status` | `sms_status` | NOT NULL DEFAULT `'queued'` | delivery state |
+| `dispatch_state` | `sms_dispatch_state` | NOT NULL DEFAULT `'queued'` | current aggregate/latest dispatch state; attempt history in `sms_dispatch_attempts` |
+| `sender_line_id` | `uuid` | NULL | logical control-plane sender-line reference |
+| `segments` | `smallint` | NULL | actual segment count |
+| `credit_units` | `bigint` | NULL | actual tenant-credit units |
+| `credit_reservation_id` | `uuid` | NULL | logical reservation reference |
 | `provider` | `text` | NULL | |
 | `provider_message_id` | `text` | NULL | |
 | `error_code` | `text` | NULL | |
-| `cost` | `int` | NULL | |
+| `provider_cost_amount` | `numeric(18,4)` | NULL | provider cost, if supplied |
+| `provider_cost_currency` | `char(3)` | NULL | |
+| `provider_statement_ref` | `text` | NULL | provider-side statement reference; not tenant ledger `ref_id` |
+| `dispatch_attempted_at` | `timestamptz` | NULL | recorded before network call |
+| `delivery_checked_at` | `timestamptz` | NULL | last delivery poll |
+| `unknown_reason` | `text` | NULL | ambiguity/reconciliation reason |
 | `sent_at` / `delivered_at` | `timestamptz` | NULL | |
 | `created_by` | `uuid` | NULL | logical |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
+| `deleted_at` | `timestamptz` | NULL | soft deletion; physical deletion disabled for messages with attempts/financial references in Pilot |
+
+```sql
+CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
+CREATE TYPE sms_dispatch_state AS ENUM (
+  'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
+);
+```
+
+`sms_status` is the message delivery/lifecycle status. `sms_dispatch_state` on
+`sms_messages` is the current aggregate/latest dispatch state; per-attempt
+history is retained in `sms_dispatch_attempts` (§3.28.1). `ambiguous` maps to
+message status `unknown`; `config_error` means no provider call was made
+and the message is not sent (error code recorded, no normal retry).
+`not_dispatched` is an adapter result proven non-dispatched, not a configuration
+or validation error. Only the Worker may set dispatch states after the message is
+queued; the Delivery Poller updates delivery status and reconciliation may
+resolve `unknown` only with recorded evidence.
+
+Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
+`300`, and `500` remain UNVERIFIED for terminality and must not be mapped
+automatically to `failed`; a delivery-query failure must not change the previous
+`status`. `unknown` is not auto-retried or auto-resent.
+
+Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
+
+#### 3.28.1 `sms_dispatch_attempts`
+
+Per-attempt history for dispatch. One row is created for each Worker attempt; a
+later attempt does not reuse or overwrite an earlier attempt row. The current
+attempt row is finalized with its result and timestamps.
+
+| Column | Type | Constraints | Notes |
+| --- | --- | --- | --- |
+| `id` | `uuid` | PK | attempt id |
+| `message_id` | `uuid` | NOT NULL, FK → `sms_messages.id` ON DELETE RESTRICT | tenant-scoped message reference (tenant is implicit in the tenant database) |
+| `attempt_number` | `int` | NOT NULL, CHECK ≥ 1 | monotonic per message |
+| `dispatch_state` | `sms_dispatch_state` | NOT NULL | attempt lifecycle |
+| `started_at` | `timestamptz` | NOT NULL | set before the network call |
+| `completed_at` | `timestamptz` | NULL | set when the attempt result is recorded |
+| `provider_message_id` | `text` | NULL | when the provider returned one |
+| `result_code` | `text` | NULL | normalized provider/result/error code |
+| `correlation_id` | `text` | NOT NULL, UNIQUE | log/reconciliation correlation |
 | `created_at` | `timestamptz` | NOT NULL | |
 
+`UNIQUE (message_id, attempt_number)`, `INDEX (message_id, started_at DESC)`,
+`INDEX (dispatch_state)`. The Worker inserts the `dispatching` row durably before
+the network call and records the final state/result on that same attempt row.
+`ambiguous` remains `unknown` on the message and never creates an automatic next
+attempt; recovery/reconciliation retains the attempt row at `ambiguous` and the
+reservation at `unknown_hold`. The message's `dispatch_state` mirrors the
+latest attempt; `sms_messages.dispatch_attempted_at` is the latest attempt marker.
+No attempt row is deleted by the application.
+
+**Retention and deletion policy (Pilot):** `sms_messages` uses soft deletion via
+`deleted_at`; the normal application path does not issue a physical DELETE for a
+message that has dispatch attempts or credit reservation/ledger references. The
+`message_id` FK on `sms_dispatch_attempts` is `ON DELETE RESTRICT`, so deleting a
+message row would fail while attempt history exists. For the Pilot, an approved
+future retention process may redact/anonymize PII or soft-delete messages, but
+must preserve the message row, attempt history, and financial references; physical
+purge of these rows is deferred until an explicit retained-data/purge decision and
+review. The cross-database credit ledger and reservation references are logical,
+not tenant-database FKs, and are not removed by message soft deletion.
+
+**One active attempt per message — atomic claim**
+
+A partial unique index is appropriate for the active attempt:
+
 ```sql
-CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked');
+CREATE UNIQUE INDEX sms_dispatch_attempts_one_active
+  ON sms_dispatch_attempts(message_id)
+  WHERE completed_at IS NULL;
 ```
 
-Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`.
+The Worker performs message claiming and attempt creation in one tenant-database
+transaction, before any provider call:
+
+1. `SELECT ... FROM sms_messages WHERE id = $message FOR UPDATE` (and/or the
+   message-scoped advisory lock used by the Worker) — serializes concurrent
+   executions for the same message.
+2. Check preconditions: `status = 'queued'` and `deleted_at IS NULL`; `dispatch_state` is `queued`, or a
+   policy-retryable completed `not_dispatched`, or an operational deferred
+   `rejected`; there is no row in `sms_dispatch_attempts` with
+   `message_id = $message AND completed_at IS NULL`. `dispatching`, `ambiguous`,
+   `accepted`, `config_error`, `delivered`, `failed`, `blocked`, and `unknown` are
+   not claimable. A message/attempt in `ambiguous`/`unknown` is never redispatched
+   automatically.
+3. Allocate `attempt_number = COALESCE(MAX(attempt_number), 0) + 1` for this
+   `message_id` under the same lock, insert the new row with
+   `dispatch_state = 'dispatching'`, `started_at = now()`, `completed_at = NULL`,
+   and the correlation id, then set the message's `dispatch_state` to
+   `dispatching` and `dispatch_attempted_at = now()`.
+4. Commit the local transaction before calling the provider. The unique
+   `(message_id, attempt_number)` and the partial unique active index reject a
+   concurrent duplicate attempt; the second Worker sees the locked/active row and
+   exits without a provider call.
+
+The deterministic BullMQ `jobId`/outbox identity remains the first duplicate-job
+guard; the message row lock plus the two unique indexes are the authoritative
+database guards when the same job is delivered more than once. If a Worker crashes
+after the durable `dispatching` attempt row is committed, the attempt remains
+incomplete (`completed_at IS NULL`); recovery must not create another attempt. It
+records the attempt as `ambiguous` and the message as `unknown`, with the
+reservation kept in `unknown_hold` until reconciliation. If a crash occurs before
+the claim/insert transaction commits, no attempt was dispatched and normal retry
+policy may apply. The no-auto-retry rule for ambiguous dispatch is unchanged.
 
 ---
 
diff --git a/docs/architecture/erd.md b/docs/architecture/erd.md
index 60f5433..da3e09b 100644
--- a/docs/architecture/erd.md
+++ b/docs/architecture/erd.md
@@ -23,6 +23,8 @@ erDiagram
     TENANTS ||--o{ MEMBERSHIPS : "has"
     TENANTS ||--o{ SUBSCRIPTIONS : "billed by"
     TENANTS ||--o{ INVOICES : "receives"
+    TENANTS ||--|| SMS_CREDIT_ACCOUNTS : "owns"
+    TENANTS ||--o{ SMS_CREDIT_RESERVATIONS : "reserves"
     TENANTS ||--o{ SMS_CREDIT_LEDGER : "consumes"
     TENANTS ||--o{ PROVISIONING_JOBS : "tracks"
     TENANTS ||--o{ AUDIT_LOGS : "scopes"
@@ -37,6 +39,15 @@ erDiagram
     USERS ||--o{ TENANTS : "owns"
     USERS ||--o{ SUPPORT_ACCESS_GRANTS : "admin"
 
+    SMS_PROVIDERS ||--o{ SMS_SENDER_LINES : "operates"
+    SMS_PROVIDERS ||--o{ SMS_PROVIDER_BALANCE_SNAPSHOTS : "observes"
+    SMS_PROVIDERS ||--o{ SMS_PROVIDER_TEST_RUNS : "tests"
+    USERS ||--o{ SMS_PROVIDER_TEST_RUNS : "requests"
+    SMS_PROVIDERS ||--o{ SMS_CREDIT_RESERVATIONS : "used by"
+    SMS_CREDIT_ACCOUNTS ||--o{ SMS_CREDIT_RESERVATIONS : "reserves"
+    SMS_CREDIT_ACCOUNTS ||--o{ SMS_CREDIT_LEDGER : "records"
+    SMS_CREDIT_LEDGER ||--o{ SMS_CREDIT_LEDGER : "same-tenant parent (tenant_id,parent_entry_id)"
+
     PLANS ||--o{ TENANTS : "subscribed to"
     PLANS ||--o{ SUBSCRIPTIONS : "defines"
 
@@ -183,14 +194,47 @@ erDiagram
         text pdf_key
     }
 
+    SMS_CREDIT_ACCOUNTS {
+        uuid tenant_id PK
+        text unit
+        bigint available_units
+        bigint reserved_units
+        bigint consumed_units
+        bigint version
+        timestamptz updated_at
+    }
+
+    SMS_CREDIT_RESERVATIONS {
+        uuid id PK
+        uuid tenant_id FK
+        uuid message_id "logical"
+        uuid provider_account_id FK
+        bigint reserved_units
+        bigint settled_units
+        timestamptz confirmed_at
+        text status
+        text idempotency_key UK
+        text unknown_reason
+        timestamptz expires_at
+        timestamptz created_at
+        timestamptz updated_at
+    }
+
     SMS_CREDIT_LEDGER {
         uuid id PK
         uuid tenant_id FK
-        int delta
-        int balance_after
+        text entry_type
+        bigint delta_available_units
+        bigint delta_reserved_units
+        bigint delta_consumed_units
+        bigint available_after
+        bigint reserved_after
+        bigint consumed_after
+        text idempotency_key UK
         text reason
         text ref_type
         uuid ref_id
+        uuid parent_entry_id FK "composite FK (tenant_id,parent_entry_id)"
         uuid created_by FK
         timestamptz created_at
     }
@@ -200,10 +244,74 @@ erDiagram
         text code UK
         text name
         text adapter
-        bytea config_enc
+        text credentials_ref
+        bytea config_enc "nullable"
         boolean is_active
         int priority
-        int cost_per_sms
+        text_array country_codes
+        jsonb metadata
+    }
+
+    SMS_SENDER_LINES {
+        uuid id PK
+        uuid provider_account_id FK
+        text line_number
+        text line_type
+        text_array allowed_purposes
+        boolean is_active
+        int priority
+        boolean allow_failover
+        boolean supports_otp "UNVERIFIED nullable"
+        boolean supports_free_text "UNVERIFIED nullable"
+        boolean supports_template_pattern "UNVERIFIED nullable"
+        boolean supports_delivery_report "UNVERIFIED nullable"
+        jsonb limits
+        jsonb metadata
+    }
+
+    SMS_PROVIDER_BALANCE_SNAPSHOTS {
+        uuid id PK
+        uuid provider_account_id FK
+        numeric balance_amount "nullable"
+        text unit
+        timestamptz fetched_at
+        timestamptz valid_until "nullable"
+        text query_status
+        text source
+        text provider_statement_ref "nullable"
+        jsonb raw_metadata
+        timestamptz created_at
+    }
+
+    SMS_PROVIDER_TEST_RUNS {
+        uuid id PK
+        uuid provider_account_id FK
+        uuid requested_by FK "nullable"
+        text idempotency_key UK
+        text status
+        text result_code "nullable"
+        text result_message_redacted "nullable"
+        text correlation_id UK
+        timestamptz requested_at
+        timestamptz started_at "nullable"
+        timestamptz finished_at "nullable"
+        timestamptz created_at
+    }
+
+    PLATFORM_OTP_CHALLENGES {
+        uuid id PK
+        text subject_type
+        uuid subject_id "logical"
+        text destination_phone_hash
+        text code_hash
+        int attempts
+        int max_attempts
+        timestamptz expires_at
+        timestamptz consumed_at
+        timestamptz locked_at
+        text request_ip_hash
+        text provider_message_ref
+        timestamptz created_at
     }
 
     PROVISIONING_JOBS {
@@ -365,6 +473,7 @@ erDiagram
     SERVICES ||--o{ SESSION_SERVICES : "sold as"
 
     SMS_TEMPLATES ||--o{ SMS_MESSAGES : "renders"
+    SMS_MESSAGES ||--o{ SMS_DISPATCH_ATTEMPTS : "records (DELETE RESTRICT)"
     CAMPAIGNS ||--o{ CAMPAIGN_RECIPIENTS : "targets"
     CAMPAIGNS ||--o{ SMS_MESSAGES : "sends"
     RETENTION_RULES ||--o{ RETENTION_RULE_RUNS : "executes"
@@ -730,6 +839,7 @@ erDiagram
         text body
         text_array variables
         sms_category category
+        sms_purpose purpose
         boolean is_active
     }
 
@@ -739,16 +849,43 @@ erDiagram
         uuid template_id FK
         uuid campaign_id FK
         sms_category category
+        sms_purpose purpose
         text to_phone
         text body
         sms_status status
+        sms_dispatch_state dispatch_state
+        uuid sender_line_id "logical"
+        smallint segments
+        bigint credit_units
+        uuid credit_reservation_id "logical"
         text provider
         text provider_message_id UK
         text error_code
-        int cost
+        numeric provider_cost_amount
+        char3 provider_cost_currency
+        text provider_statement_ref "provider-side; nullable"
+        timestamptz dispatch_attempted_at
+        timestamptz delivery_checked_at
+        text unknown_reason
         timestamptz sent_at
         timestamptz delivered_at
         uuid created_by "logical"
+        timestamptz created_at
+        timestamptz updated_at
+        timestamptz deleted_at "soft delete; nullable"
+    }
+
+    SMS_DISPATCH_ATTEMPTS {
+        uuid id PK
+        uuid message_id FK
+        int attempt_number "UK with message_id"
+        sms_dispatch_state dispatch_state
+        timestamptz started_at
+        timestamptz completed_at "nullable; one active per message when NULL"
+        text provider_message_id "nullable"
+        text result_code "nullable"
+        text correlation_id UK
+        timestamptz created_at
     }
 
     CAMPAIGNS {
diff --git a/docs/architecture/prd-compliance.md b/docs/architecture/prd-compliance.md
index cf53123..527c035 100644
--- a/docs/architecture/prd-compliance.md
+++ b/docs/architecture/prd-compliance.md
@@ -72,11 +72,11 @@ Statuses: **Covered** / **Partially Covered** / **Not Covered** / **Not Applicab
 | 9 | Recurring appointments, waiting list, deposits | `database-design.md` §3.22–3.23 | Covered | M1 (calendar, waiting list); recurrence materialization spec during M1 (R-13) | Deposits in M1 = recorded payments only (§26 criterion 13); online capture is Phase 2 with the gateway (Q2) |
 | 9 | Conflict detection, concurrency-safe | GiST exclusion, `database-design.md` §3.20 | Covered | M1 | — |
 | 10 | Public booking page, no account | `api-design.md` §17, ADR-012/015 | **Partially Covered** | Phase 2 | Design complete; numeric rate limits, CAPTCHA provider and `manageToken` signing scheme unspecified (review R-05) — required before the Phase-2 module goes live, not for M1 |
-| 11 | Provider-independent SMS, adapter interface | `system-architecture.md` §9, `database-design.md` §2.15 | Covered | M1 | provider contract is a **product decision** (Q1) needed before production SMS go-live |
-| 11 | Templates, variables, delivery/failure reports, credits | `database-design.md` §3.24–3.25 | Covered | M1 | — |
+| 11 | Provider-independent SMS, adapter interface | `system-architecture.md` §9, [sms-provider-design.md](sms-provider-design.md) | Covered | M1 | Melipayamak selected for v1; sender-line allocation, pricing, and practical capability verification remain open product decisions (Q1) |
+| 11 | Templates, variables, delivery/failure reports, credits | `database-design.md` §3.27–3.28, §2.10 | Covered | M1 | — |
 | 11 | Campaign scheduling, retry policies | `system-architecture.md` §10 | Covered | Phase 2 | Automated SMS / campaigns are Phase 2 (PRD §25) |
-| 11 | 8 message types | `database-design.md` §3.24 seed | Covered | M1 | — |
-| 11 | Consent, opt-out, transactional vs marketing separation | `database-design.md` §3.11, §3.25 | Covered | M1 | — |
+| 11 | 8 message types | `database-design.md` §3.27 seed | Covered | M1 | — |
+| 11 | Consent, opt-out, transactional vs marketing separation | `database-design.md` §3.12, §3.14 | Covered | M1 | — |
 | 12 | Retention engine, configurable rules | `database-design.md` §3.26–3.27 | Covered | Phase 2 | — |
 | 12 | Execution history, error logs, no duplicate execution | `database-design.md` §3.27, `system-architecture.md` §10.2 | Covered | Phase 2 | — |
 | 13 | Loyalty: points, rewards, birthday, referral, history | `database-design.md` §3.28–3.31 | Covered | Phase 2 | point expiry policy is a **product decision** (Q7) |
@@ -92,7 +92,7 @@ Statuses: **Covered** / **Partially Covered** / **Not Covered** / **Not Applicab
 | 18 | SMS and storage billed separately | `database-design.md` §2.10, §2.17 | Covered | Production | credit ledger designed |
 | 19 | S3-compatible, tenant-scoped, private, quotas, deletion | ADR-006, `security-architecture.md` §5 | Covered | M1 | — |
 | 20 | Full security list | `security-architecture.md` §1–15 | Covered | M1 (implementation) / production (operational) | proportionate staging per `final-architecture-review.md` §9 |
-| 20 | GDPR readiness, consent records, export/deletion | `database-design.md` §3.11, §2.19 | Covered | M1 (records) / production (procedures) | — |
+| 20 | GDPR readiness, consent records, export/deletion | `database-design.md` §3.14, §2.20 | Covered | M1 (records) / production (procedures) | — |
 | 21 | Persian/RTL/Jalali, future EN/LTR, multi-TZ/currency | ADR-009, `system-architecture.md` §2.4–2.5 | Covered | M1 | — |
 | 22 | Mobile-first, PWA, dark mode, design system, accessibility | `system-architecture.md` §2.6 | Covered | M1 | Advanced PWA is Phase 3 (PRD §25) |
 | 23 | Future features: architecture-ready, not implemented | `system-architecture.md` §16 | Covered | Not Applicable (implementation) | AI/voice/inventory/product sales are Phase 3; no speculative tables (deviation D5) |
@@ -113,7 +113,7 @@ D1 branches schema day 1, UI Phase 3 · D2 `multi_branch` entitlement flag exist
 | # | Question | Impact | Owner | Phase needed |
 | --- | --- | --- | --- | --- |
 | ~~Q4~~ | ~~Multi-branch in Phase 1 or Phase 3?~~ | **Resolved:** PRD §25 places Multi-Branch in **Phase 3**; §5 "future multi-branch" + §18 tier flag are consistent with schema-ready-now/UI-Phase-3 | — | — |
-| Q1 | SMS provider contract + sender lines | adapter config, cost model | Product | before production SMS go-live |
+| Q1 | SMS provider contract + sender lines | adapter config, cost model | Product | Melipayamak selected for v1; final sender-line allocation, commercial terms, and practical capability verification remain open before production SMS go-live |
 | Q2 | Payment gateway (billing + online deposits) | billing/deposit flow | Product | before Phase-2 online booking deposits; before production billing |
 | Q3 | Data residency (Iran?) | cluster + S3 location | Legal | before production |
 | Q5 | Retention duration for photos/medical notes | purge job config | Legal | before production (retention engine is Phase 2) |
diff --git a/docs/architecture/security-architecture.md b/docs/architecture/security-architecture.md
index 5d7dd58..09c2d42 100644
--- a/docs/architecture/security-architecture.md
+++ b/docs/architecture/security-architecture.md
@@ -389,7 +389,7 @@ Redis token bucket, keyed by `(scope, identity)`.
 | At rest (S3) | SSE-S3 / SSE-KMS |
 | Backups | encrypted with age/KMS, separate key from production |
 | Field-level | `national_id`, `mfa_secret` encrypted with AES-256-GCM, key from KMS, per-tenant DEK wrapped by platform KEK |
-| Secrets | never in env files in production — Vault / Docker secrets / cloud secret manager |
+| Secrets | never in env files in production — Vault / Docker secrets / cloud secret manager; the pilot may use deployment secret injection. SMS provider credentials belong only to the Worker (see §10.1) |
 | Logs | redaction filter for tokens, passwords, phone numbers, national IDs |
 
 **Key hierarchy:**
@@ -403,6 +403,31 @@ KMS root key
 
 Rotation: DEK annually, KEK every 2 years, root per KMS policy.
 
+### 10.1 SMS provider and OTP credentials
+
+- The real National SMS provider credential is held only by the Worker's secret
+  configuration. The API process, tenant databases, and ordinary platform
+  queries never receive it. Provider configuration APIs return metadata only.
+- The pilot may use deployment environment/secret injection; a managed secret
+  manager or KMS is planned for production hardening. Credentials are never
+  stored in plaintext or included in logs, reports, or error bodies.
+- Provider configuration and sender-line changes are `platform_admin` actions
+  with audit logging. Sender-line capabilities are recorded only after
+  confirmation in the real provider panel and a practical test; the
+  `GetUserNumbers` response structure remains UNVERIFIED.
+- Provider test runs are queued by the API as a stored run request and executed
+  by the Worker; the API never consumes the provider credential. Test requests,
+  responses, logs, and audit events contain no credential.
+- Provider balance endpoints read stored snapshots only; they must not open a
+  provider connection from the API process. Tenant isolation and Super Admin
+  audit remain enforced for these control-plane actions.
+- Outbound provider calls use TLS and a destination allowlist. Delivery callbacks
+  are not enabled in v1; if enabled later they require signature verification,
+  replay protection, and source allowlisting.
+- Platform Auth OTP is independent of tenant SMS. OTP codes are stored only as a
+  hash, have a short expiry and attempt limit, and are never logged. It uses a
+  separate lifecycle and does not consume tenant credit.
+
 ---
 
 ## 11. Application Security Controls
@@ -468,7 +493,14 @@ Runbook requirements: containment → evidence preservation (audit + logs) → e
 
 ## 14. Compliance Considerations
 
-- **Iranian data protection:** customer photos and PII are personal data; consent is captured at intake (`marketing_opt_in`), and deletion requests are honored within 30 days.
+- **Iranian data protection:** customer photos and PII are personal data. The
+  current schema has consent fields/records (`marketing_opt_in`, `sms_opt_out`,
+  consent records) and the Worker rechecks consent before sending, but the mere
+  existence of those fields/model does not mean a complete consent
+  capture/update/withdraw path is implemented. Marketing SMS remains disabled
+  until the approved capture, change, withdrawal, and audit path is complete and
+  verified; OTP and transactional messages must not be treated as marketing
+  consent. Deletion requests are honored within 30 days.
 - **Data residency:** if data must remain in Iran, S3-compatible storage and DB clusters must be hosted domestically (open question Q3).
 - **Right to erasure:** tenant deletion purges DB + S3 prefix; customer deletion anonymizes PII while retaining financial aggregates (legal retention).
 - **Audit retention:** 2 years minimum.
diff --git a/docs/architecture/system-architecture.md b/docs/architecture/system-architecture.md
index 2947a44..b9119de 100644
--- a/docs/architecture/system-architecture.md
+++ b/docs/architecture/system-architecture.md
@@ -351,7 +351,7 @@ POST /api/v1/auth/refresh  (cookie: rt)
 - Password: Argon2id (m=64MB, t=3, p=1). Minimum 10 chars, checked against a breached-password list.
 - Rate limit: 5 attempts / 15 min per identifier + per IP; exponential backoff; CAPTCHA after 3 failures.
 - Optional TOTP MFA for `owner`/`manager` roles.
-- OTP login via SMS is supported for staff (see §9) but **not** for platform admins.
+- OTP login via SMS is supported for staff but is an independent Platform Auth path (see §9 and [sms-provider-design.md](sms-provider-design.md)); it is **not** available to platform admins and does not use tenant SMS credit.
 
 ### 6.4 Logout & revocation
 
@@ -435,39 +435,69 @@ s3://bp-<env>-media/
 
 ## 9. SMS Gateway
 
-### 9.1 Provider abstraction
+The detailed provider design, decision record, and open Product Owner items are in [sms-provider-design.md](sms-provider-design.md). The provider-specific decisions in this section are proposed for M1.11 and remain subject to Product Owner approval; they do not authorize implementation.
+
+### 9.1 Provider abstraction and scope
+
+The first provider is Melipayamak (National SMS), using the classic REST API. SOAP and the console Auth-Token API are not selected for v1. The adapter is isolated from the API process; the real provider credential belongs only to the Worker.
 
 ```ts
+type SmsProviderResult =
+  | { kind: 'accepted'; providerMessageId: string }
+  | { kind: 'not_dispatched'; code: string; retryable: boolean }
+  | { kind: 'rejected'; code: string; retryAfterSeconds?: number }
+  | { kind: 'ambiguous'; code: string }
+  | { kind: 'config_error'; code: string };
+
 interface SmsProvider {
-  send(msg: OutboundSms): Promise<{ providerId: string; cost: number }>;
-  fetchStatus(providerId: string): Promise<SmsStatus>;
-  verifyWebhook(headers, rawBody): boolean;
+  send(request: SmsSendRequest): Promise<SmsProviderResult>;
+  getDeliveries(providerMessageIds: string[]): Promise<DeliveryResult[]>;
+  getAccountBalance(): Promise<BalanceSnapshot>;
 }
 ```
 
-Adapters: Kavenegar, SMS.ir, Ghasedak (Iranian providers). Provider selection and sender lines are commercial decisions (open question Q1).
+Dispatch classes are separate:
+
+- **Definitely Not Dispatched:** reliable evidence proves the request body was not sent (for example DNS/TCP/TLS failure before writing); `retryable` follows error type and policy, and an unknown error must not be placed in this class.
+- **Definitive Rejection:** a valid, attributable provider response rejects the request; `retryAfterSeconds` is a suggestion only, not permission to retry.
+- **Ambiguous Dispatch:** timeout, reset, post-dispatch 5xx, proxy/gateway error without attributable provider evidence, or malformed response. The message becomes `unknown`; automatic retry is forbidden and the reservation remains held until reconciliation.
+- `config_error`: credential, configuration, local validation, or missing sender-line/config failure before dispatch; no provider call is made. It is distinct from `not_dispatched`, must not enter normal send retry, and needs a configuration/operational fix.
+
+HTTP 4xx/5xx alone does not prove acceptance or rejection. Provider idempotency is not assumed and no exactly-once claim is made. Provider acceptance, network dispatch, and handset delivery remain distinct stages.
 
 ### 9.2 Send pipeline
 
 ```
-API → validate template + recipient → check credit balance (central ledger)
-    → insert sms_messages (status=queued) in tenant DB
-    → enqueue BullMQ job (jobId = sms_message_id → idempotent)
-Worker → rate-limit per provider (token bucket)
-       → provider.send()
-       → update status=sent, provider_id, cost
-       → debit credit ledger (central DB, atomic)
-Webhook → update status=delivered|failed, error code
+API → validate template/recipient/purpose → route sender line
+    → reserve tenant credit (control plane, idempotent)
+    → create sms_message + outbox event in tenant DB
+    → confirm reservation
+Outbox relay → BullMQ sms-send queue → Worker
+    → recheck consent, line, reservation
+    → insert sms_dispatch_attempts row (dispatching) durably → provider.send()
+    → accepted: settle credit; rejected: defer/release; ambiguous: unknown_hold; config_error: release/no send
+Delivery poller → provider delivery query → update only on confirmed status
+Balance poller → provider account balance snapshot
 ```
 
+The control-plane and tenant databases do not share an atomic transaction. The credit operation is a recoverable saga with idempotent reserve/confirm/settle/release/refund/reversal steps. The Worker inserts the `dispatching` row in `sms_dispatch_attempts` before the network call and records the result on that attempt; the message's `dispatch_state` is the latest aggregate. A crash after that point is reconciled as `unknown`, not retried automatically; prior attempts remain in the attempts table.
+
 ### 9.3 Rules
 
-- **Idempotency:** `jobId = sms_message_id`; a retried job never double-sends.
-- **Retries:** 3 attempts with exponential backoff for transient errors (5xx, timeout); permanent errors (invalid number, blacklist) fail immediately.
-- **Opt-out:** `customers.sms_opt_out` is checked before every send; transactional vs marketing templates are separated.
-- **Quiet hours:** marketing SMS is blocked 21:00–09:00 tenant-local time.
-- **Cost control:** per-tenant daily cap; exceeding it pauses the queue and notifies the owner.
-- **PII:** message bodies are stored (needed for support) but phone numbers are masked in logs.
+- **Idempotency:** the outbox/job identity and ledger idempotency keys prevent duplicate local processing. Provider idempotency is not assumed.
+- **Retries:** limited retry is allowed only for `not_dispatched` with `retryable: true`, or a valid operational rejection explicitly classified as retryable by policy. `retryAfterSeconds` is only a suggestion; `config_error` never enters normal retry; ambiguous dispatch never retries automatically.
+- **Consent:** `customers.sms_opt_out` is checked before every send. Marketing also requires consent capture and opt-out handling; marketing SMS remains disabled in v1.
+- **Sender lines:** a central registry owns line number, purpose, status, priority, and limits. No automatic fallback to another line is allowed unless that line is explicitly authorized for the message class. `business_settings.sms_sender` is not the routing authority.
+- **OTP:** OTP is an independent Platform Auth path with its own authorization, queue, and lifecycle. It does not use tenant credit or tenant SMS settings.
+- **Quiet hours and limits:** provider-configured send windows and per-line limits are enforced in the Worker. Confirm the exact provider window before enabling marketing.
+- **Cost control:** per-tenant credit and limits are enforced before dispatch. Provider account balance is observed separately and is not a tenant balance.
+- **PII:** message bodies are stored where required for support, but recipient numbers and provider error bodies are masked or redacted in logs and reports.
+- **Dispatch concurrency/history:** the Worker claims a message row and inserts one `sms_dispatch_attempts` row under a partial unique active-attempt index; duplicate BullMQ deliveries exit without a provider call. An ambiguous attempt never creates an automatic next attempt.
+- **Retention:** `sms_messages` uses `deleted_at` soft deletion; messages with dispatch attempts or financial references are not physically deleted in the Pilot, and `sms_dispatch_attempts` is `ON DELETE RESTRICT`; attempt history remains with the message row.
+
+### 9.4 Delivery status
+
+Delivery is polled by a scheduled Worker task; no provider callback is assumed in v1. Only provider code `1` maps to `delivered`. Intermediate codes never become `delivered`; query errors leave the previous state unchanged. Codes `2`, `3`, `5`, `16`, `35`, `300`, and `500` remain UNVERIFIED for terminality and must not be mapped automatically to `failed`; code `100` is likewise handled conservatively. No delivery status alone authorizes an automatic resend.
 
 ---
 
@@ -478,7 +508,8 @@ Webhook → update status=delivered|failed, error code
 | Queue | Concurrency | Purpose |
 | --- | --- | --- |
 | `provisioning` | 2 | tenant DB creation, migration, rollback |
-| `sms` | 20 | outbound SMS |
+| `sms-send` | 2 (current Worker default; future target not approved) | outbound tenant SMS (job `sms.send`) |
+| `otp-send` | — (Proposed; not implemented/configured) | Platform Auth OTP dispatch (independent lifecycle) |
 | `media` | 8 | thumbnails, EXIF strip, virus scan |
 | `reports` | 4 | heavy aggregates, XLSX/PDF export |
 | `billing` | 2 | invoice generation, dunning, subscription renewal |
@@ -486,6 +517,12 @@ Webhook → update status=delivered|failed, error code
 | `notifications` | 10 | push, in-app |
 | `maintenance` | 1 | nightly integrity checks, pool health |
 
+The current Worker reads the `sms-send` queue with `SMS_WORKER_CONCURRENCY`
+defaulting to 2 (job `sms.send`, five attempts in the M1.6 worker runbook). The
+former `sms`/20 row was not current configuration, and 20 is not an approved
+target. `otp-send` is a proposed independent queue for Platform Auth OTP; it is
+not implemented or configured in this baseline.
+
 ### 10.2 Guarantees
 
 - **At-least-once** delivery; every handler must be idempotent (unique `jobId` or an `idempotency_keys` row).
@@ -603,7 +640,7 @@ Resolved by PRD v1.0: multi-branch (schema-ready, UI Phase 3), login identifier
 
 Still open — all commercial or legal, none blocking architecture:
 
-1. SMS provider contract (Kavenegar / SMS.ir / Ghasedak) and sender lines.
+1. Sender-line allocation and commercial terms for the selected National SMS provider (Melipayamak); see [sms-provider-design.md](sms-provider-design.md) §10–§11.
 2. Payment gateway for subscription billing and online deposits.
 3. Data residency: must all data stay in Iran? (Affects cluster and S3 location.)
 4. Retention duration for photos and medical notes.
diff --git a/docs/implementation/m1-execution-plan.md b/docs/implementation/m1-execution-plan.md
index 9365b8d..3356a49 100644
--- a/docs/implementation/m1-execution-plan.md
+++ b/docs/implementation/m1-execution-plan.md
@@ -176,7 +176,7 @@ tests. None starts before this plan is independently accepted.
   (`commission`-related endpoints do **not** exist in M1 — nothing gated by `report:read`).
 - **Acceptance:** §26 criteria 13, 14, 15.
 - **Deps:** M1.4 (outbox), M1.5 (sessions linked to appointments for payment context).
-- **Risks:** real provider credentials — mock only until provider contract decision (flagged).
+- **Risks:** real provider credentials — mock only in M1; National SMS / Melipayamak is selected as the initial provider, but the SMS architecture baseline is pending Product Owner approval and sender-line allocation, pricing, credit allocation, and provider capability verification remain open.
 
 ### M1.7 — RBAC completion: custom roles, permission administration, coverage audit
 - **Scope:** custom-role CRUD in the tenant DB (`roles.permissions text[]` — no join table, per the
@@ -276,8 +276,7 @@ disposable docker-compose; ADR-007 stays Proposed until decided; (b) `permission
 exist yet and is generated in M1.1 from §3.1; (c) employee visibility follows the documented
 linked-customer default until the Product Owner decides otherwise (one predicate + tests to
 change); (d) provisioner privilege concentration is an accepted risk (F-34) — not reopened; (e)
-MVP SMS/payment go through a mock provider until provider contracts are decided (flagged open
-decisions, not blockers).
+MVP SMS/payment go through a mock provider. For SMS, National SMS / Melipayamak is selected as the initial provider; the architecture baseline is pending approval, and sender-line allocation, pricing, credit allocation, and provider capability verification remain open. Payment provider contract remains pending.
 
 **Risks:** toolchain drift (M1.0 locks CI first); import format ambiguity (CSV mapping
 documented in M1.4); DST/calendar edge cases (pinned + tested M1.5); metric definition drift
diff --git a/docs/implementation/runbooks/m1.6-sms-worker.md b/docs/implementation/runbooks/m1.6-sms-worker.md
index 136e14a..2c6dcd3 100644
--- a/docs/implementation/runbooks/m1.6-sms-worker.md
+++ b/docs/implementation/runbooks/m1.6-sms-worker.md
@@ -4,6 +4,12 @@
 > delivery, read APIs) are recorded in
 > [`docs/implementation/m1.6-decision-record.md`](../m1.6-decision-record.md).
 > This file is the operational view only.
+>
+> **Current implementation:** this M1.6 runbook describes the mock-provider
+> pipeline and its existing statuses (`sent`, `failed`, `blocked`, plus
+> `delivered` only when a real receipt exists). The proposed M1.11 National SMS
+> design adds a real provider adapter, `unknown`, sender lines, and the credit
+> ledger; those are **not implemented** by this runbook.
 
 Entry point: `node apps/api/dist/worker/main.js` (compose service `sms-worker`).
 It is a separate process: no HTTP listener, no Nest container, no API module graph.
@@ -27,6 +33,11 @@ Worker (concurrency 2, 5 attempts, exponential 1s→2s→4s→8s)
 sms_messages: sent | failed | blocked   (+ provider, provider_message_id, sent_at, error_code)
 ```
 
+**Current configuration:** queue `sms-send`, job `sms.send`, Worker concurrency
+default `2` (`SMS_WORKER_CONCURRENCY`), five attempts. No higher concurrency
+target is configured or approved in this baseline. Platform Auth OTP has no
+implemented queue here.
+
 ## Job contract
 
 ```json

~~~~

## 6. Full new document: `docs/architecture/sms-provider-design.md`

~~~~markdown
# SMS Provider Architecture — National SMS (M1.11)

**Status:** Proposed Architecture Design — documentation prepared; pending final Product Owner approval. This is not an implementation authorization.  
**Scope:** National SMS provider integration, sender-line routing, delivery status, credit ledger, OTP separation, and credential handling.  
**Version:** 1.3 — atomic dispatch attempt claiming, explicit ledger delta constraints, and dispatch-attempt retention policy.

Related documents: [system-architecture.md](system-architecture.md) §9, [api-design.md](api-design.md) §10/§22, [database-design.md](database-design.md) §2.10/§2.16/§2.21/§3.27/§3.28/§3.28.1, [security-architecture.md](security-architecture.md) §10.1, [ADR-008](adr/ADR-008-outbox-bullmq.md).

## 1. Confirmed Product Decisions

The following decisions were confirmed by the Product Owner and are the basis of this design:

- Primary market: Iran. Future expansion is international and provider-agnostic.
- First SMS provider: **Melipayamak (National SMS)**.
- One provider panel account; multiple sender lines belonging to that panel.
- Provider account credit and tenant credit are separate concepts.
- Provider adapter is isolated from the API process; the real credential belongs only to the Worker.
- The existing Outbox and BullMQ mechanism is reused; no new transport is introduced.
- Routing is central and platform-controlled.
- Automatic fallback to another sender line is disabled.
- OTP uses an independent Platform Auth path, not tenant SMS.
- Marketing SMS is disabled until consent capture and opt-out management are complete.
- Delivery status is obtained by polling. No delivery callback is assumed for v1.
- An ambiguous dispatch is `unknown`; automatic retry is forbidden.
- Tenant credit uses a separate, idempotent ledger; provider account balance is an independent snapshot.
- Pricing, currency conversion, tax, refund policy, and the credit unit remain open Product Owner decisions.

## 2. Provider Contract and Dispatch Classes

The provider boundary must distinguish whether a request may have reached the provider. A transport error is not by itself proof of rejection.

### 2.1 Dispatch classes

1. **Definitely Not Dispatched** — the request body was not sent to the provider. This is provable only for transport failures before the request body is written: DNS failure before connection, TCP connection refused before writing, TLS handshake failure before the HTTP body, or another transport failure that proves the body was not sent. A `not_dispatched` result must carry `retryable` according to the error type and retry policy; an unknown error must not be placed in this class. Local validation inside the adapter, missing credential, or provider configuration errors detected before dispatch are `config_error`; consent, credit, or template validation performed before the adapter is a service error outside `SmsProviderResult`.
2. **Definitive Rejection** — the provider returned a valid, attributable response envelope with a known error. The adapter reports a rejection; the Worker may fail or defer according to policy and the operational error class. `retryAfterSeconds`, when present, is only a suggested retry time and is not by itself permission to retry.
3. **Ambiguous Dispatch** — the provider may have dispatched or processed the request, but the outcome is not certain: timeout, connection reset, HTTP 5xx after dispatch, proxy/gateway error without attributable provider evidence, or malformed response. The message becomes `unknown`; automatic retry is forbidden; the credit reservation remains held (`unknown_hold`) until reconciliation.

### 2.2 Provider result

```ts
type SmsProviderResult =
  | { kind: 'accepted'; providerMessageId: string }
  | { kind: 'not_dispatched'; code: string; retryable: boolean }
  | { kind: 'rejected'; code: string; retryAfterSeconds?: number }
  | { kind: 'ambiguous'; code: string }
  | { kind: 'config_error'; code: string };
```

Rules:

- `not_dispatched` is allowed only where non-dispatch is demonstrable with reliable evidence; its `retryable` value follows the error type and retry policy.
- `rejected` is allowed only for a valid provider response attributable to the provider. `retryAfterSeconds` is a suggestion only; retry requires policy and operational classification.
- `ambiguous` is used whenever acceptance or processing is uncertain; no automatic retry is allowed and the reservation stays held until reconciliation.
- `config_error` covers credential, settings, configuration, or local validation problems detected before dispatch. It is distinct from `not_dispatched`, must not enter normal send retry, and requires a configuration fix or operational intervention.
- `retryable` is a field of `not_dispatched` and is true only for demonstrable non-dispatch under policy. A `rejected` operational error may be deferred/retried only when policy classifies it retryable and `retryAfterSeconds` (if present) is satisfied; it has no separate `retryable` field in the union.
- HTTP 4xx or 5xx alone does not prove the request was received or rejected. Proxy, gateway, timeout, reset, and malformed-response cases default to `ambiguous` unless evidence proves otherwise.
- Provider idempotency is not assumed. No exactly-once delivery claim is made.

### 2.3 Internal dispatch state and message status

Dispatch state and delivery/message status are separate. `sms_messages.status` is the message delivery/lifecycle status (`queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`). `sms_messages.dispatch_state` is the current aggregate/latest provider-dispatch state; per-attempt history is retained in `sms_dispatch_attempts` (see [database-design.md](database-design.md) §3.28.1):

- `queued` — accepted for work; no dispatch attempt has started.
- `dispatching` — the Worker has durably recorded that a network call is about to start; this marker is written **before** the provider call.
- `not_dispatched` — the adapter proves the request body was not sent; this is not a configuration or validation error.
- `accepted` — the provider returned accepted with a provider message id.
- `rejected` — the provider returned a valid attributable rejection.
- `ambiguous` — dispatch or processing may have happened; the message remains uncertain.
- `config_error` — credential, configuration, sender-line, or local-validation failure before dispatch; no provider call is made.

The state transition model is:

| Trigger / actor | From | To (`dispatch_state`) | Message `status` | Credit / recovery |
| --- | --- | --- | --- | --- |
| API creates message + outbox (API/Outbox) | — | `queued` | `queued` | reservation created |
| Worker claims job and records marker (Worker) | `queued` | `dispatching` | `queued` | durable before network call |
| Provider accepted (Worker) | `dispatching` | `accepted` | `sent` | settle |
| Provider definitive rejection (Worker) | `dispatching` | `rejected` | `failed` or `queued` if policy defers | release or retain reservation per policy |
| Proven non-dispatch (Worker) | `dispatching` | `not_dispatched` | `queued` if retry policy permits, otherwise `failed` | retain for allowed retry, otherwise release |
| Ambiguous result (Worker) | `dispatching` | `ambiguous` | `unknown` | `unknown_hold`; no automatic retry |
| Pre-dispatch configuration failure (Worker) | `queued` (before `dispatching` marker) | `config_error` | `failed` with error code | release; no normal retry |
| Delivery confirmation (Delivery Poller) | `accepted` | `accepted` (unchanged) | `delivered` only for provider code `1` | settle/keep as policy |
| Evidence-based unknown resolution (Reconciler/Admin) | `ambiguous` | `accepted` / `rejected` / `not_dispatched` with reason | `sent` / `delivered` / `failed` as evidence permits | settle or release per evidence |

Only the Worker may move a message into `dispatching`, `accepted`, `rejected`, `ambiguous`, `not_dispatched`, or `config_error`. The API only creates `queued` work. The Delivery Poller may change delivery `status`; reconciliation may resolve `unknown` only with recorded evidence. Crash after the `dispatching` marker is treated as `ambiguous`/`unknown`, never automatically retried; crash before the marker may resume under the normal retry policy only where the adapter proves non-dispatch.

Each Worker attempt inserts an `sms_dispatch_attempts` row with `attempt_number`, `dispatching`, `started_at`, and correlation id; its final state/result is recorded on that same attempt row. Prior attempts are never reused or overwritten by a later attempt. The message's `dispatch_state` mirrors the latest aggregate state; `sms_dispatch_attempts` preserves the prior attempt history. An `ambiguous` attempt never creates an automatic next attempt and keeps the reservation in `unknown_hold`.

**Atomic claim and concurrency:** the Worker locks the message row (`SELECT ... FOR UPDATE` and/or the existing message-scoped advisory lock) and checks `status='queued'`, `deleted_at IS NULL`, and a retry-eligible dispatch state before creating an attempt. It allocates `attempt_number = MAX(attempt_number)+1` for that message under the lock and inserts the `dispatching` row. A partial unique index on `sms_dispatch_attempts(message_id) WHERE completed_at IS NULL` permits at most one active attempt per message; the unique `(message_id, attempt_number)` preserves sequence integrity. Duplicate BullMQ deliveries are rejected at this claim and exit without a provider call. If a crash occurs after the `dispatching` row is committed, no new attempt is created: the attempt becomes `ambiguous`/the message `unknown`, reservation `unknown_hold`, until reconciliation.

**Retention:** `sms_messages` uses `deleted_at` soft deletion. For Pilot, messages with dispatch attempts or credit/financial references are not physically deleted; the `sms_dispatch_attempts.message_id` FK is `ON DELETE RESTRICT` and attempt history is retained. A future approved retention process may redact PII or soft-delete, but physical purge is deferred to an explicit retention decision.

## 3. Sender Lines and Routing

### 3.1 Sender-line registry

Each sender line is recorded in the control plane with:

- internal id and provider account reference;
- phone number and line type;
- allowed purposes (OTP, transactional, marketing);
- active/inactive status;
- priority;
- per-line limits and send window, when known;
- free-text/template capability flags — only after confirmation;
- country/route eligibility, where applicable.

Sender-line metadata is confirmed through the real provider panel and a practical test. The exact response structure of `GetUserNumbers`, and whether it exposes line type, OTP capability, or free-text capability, is **UNVERIFIED**. Until the real API response is checked in an active account, no output structure or line capability may be assumed.

### 3.2 Routing rules

- Routing is central and deterministic by purpose, country, provider account, and line status.
- OTP, transactional, and marketing remain separate routing groups.
- No automatic fallback to another sender line is allowed unless the replacement line is explicitly authorized for that message class.
- A marketing line or marketing purpose never receives OTP or transactional traffic.
- A line unavailable for a purpose produces a definite local/config error before any provider call.

### 3.3 Marketing

Marketing SMS remains disabled in v1 until consent capture, opt-out handling, and line eligibility are verified. When enabled later, it must require both an explicit marketing consent record and the absence of an opt-out. Tenant settings must not override this gate.

### 3.4 Terminology: Purpose, Category, Capability, Routing Policy

- **Message Purpose** — the routing/authorisation class: `otp`, `transactional`, or `marketing`. Sender-line eligibility and routing policy are evaluated per purpose.
- **Message Category** — the persisted classification of a tenant message/template: `transactional` or `marketing`. Tenant messages must map to the matching purpose. OTP is a Platform Auth purpose and is not a tenant message category or tenant template category.
- **Sender Line Capability** — a line-level fact confirmed from the provider panel or a practical test (for example OTP, free text, template pattern, delivery report). Capability is not a routing decision.
- **Routing Policy** — the platform-controlled rule that selects an active sender line by purpose, country, provider account, priority, limits, and confirmed capability; it never permits automatic fallback unless explicitly authorised.

`category` and `purpose` are related but not interchangeable: category describes the tenant template/message; purpose describes the routing class. For tenant messages, `purpose` must be `transactional` or `marketing` and must correspond to the category; `otp` exists only in Platform Auth.

## 4. Delivery Status

Delivery is authoritative only when the provider confirms it. Provider acceptance, dispatch to the mobile network, and handset delivery are distinct stages.

### 4.1 Status mapping

| Class | Meaning | Internal handling |
| --- | --- | --- |
| Confirmed Delivered | Provider confirms handset delivery | Only provider code `1` maps to `delivered` |
| Confirmed Provider/Telecom Failure | Valid provider/telecom terminal failure | Map to `failed` only where terminality is verified |
| Intermediate/Pending | Accepted or still in progress | Keep non-terminal / `sent`; never `delivered` |
| Unknown/Unverified | Code or response not yet proven terminal | Keep non-terminal / `unknown`; mark `UNVERIFIED` |
| Query Error | Delivery query failed | Do not change the previous message state |

The known provider codes `2`, `3`, `5`, `16`, `35`, `300`, and `500` remain **UNVERIFIED** for terminality until an authoritative provider source or a practical account test proves their meaning. They must not be mapped automatically to `failed` and must not authorize an automatic resend. The exact meaning of code `100` and the need for supplementary queries remain UNVERIFIED as well.

### 4.2 Polling and reconciliation

- Delivery is polled by a scheduled Worker task; no provider callback is assumed in v1.
- A query failure leaves the previous delivery state untouched and records an operational error.
- Unknown delivery outcomes require reconciliation and, where necessary, manual resolution. No delivery status alone authorizes an automatic resend.
- `unknown` credit holds are not released automatically.

## 5. Credit Ledger and Recoverable Saga

### 5.1 Separate credits

Provider account balance and tenant-owned credit are independent. The provider balance is observed through the provider account and stored as a timestamped snapshot in `sms_provider_balance_snapshots` (provider account, amount, unit, fetched time, validity time, query status, source); it is never used as a tenant balance or as authoritative tenant credit. Tenant credit is held in an append-only local ledger.

### 5.2 Account and ledger

Each tenant account carries:

- `availableUnits`
- `reservedUnits`
- `consumedUnits`
- `version`
- `updatedAt`

All units are non-negative. Ledger entries are immutable and append-only, with an entry type (`grant`, `reserve`, `confirm`, `settle`, `release`, `refund`, `reversal`, `adjustment`), deltas, resulting balances, a unique `idempotencyKey`, the message/reservation reference, and timestamps. Account and ledger changes occur in one local transaction with a row lock; a unique constraint prevents duplicate idempotency keys.

The message reference is not unique in the ledger: one message may have separate Reserve, Confirm, Settle, Release, Refund, and Reversal operations. Each operation has its own caller-derived `idempotencyKey`; the unique key is the operation identity, not the message id. `Confirm` is represented as an idempotent zero-delta ledger transition (and reservation status acquisition); it does not create credit.

### 5.3 Operations

Reserve, confirm, settle, release, refund, and reversal are idempotent. Repeating an operation with the same key must not change balances or append another ledger entry. Concurrent reserves must not drive `availableUnits` below zero. Reservation state transitions use the previous-state condition and concurrency control.

Release/reversal, refund, and settle operations use distinct accounting buckets and permitted parent entries:

| Operation | Permitted parent (same tenant) | Accounting effect |
| --- | --- | --- |
| `reserve` | none | `availableUnits -= amount`; `reservedUnits += amount` |
| `confirm` | `reserve` | zero delta; sets reservation confirmation |
| `settle` | `reserve` | `reservedUnits -= amount`; `consumedUnits += amount` |
| `release` | `reserve` (unsettled) | `reservedUnits -= amount`; `availableUnits += amount` |
| `reversal` | `reserve` (unsettled) | `reservedUnits -= amount`; `availableUnits += amount` |
| `refund` | `settle` (settled consumption) | `consumedUnits -= amount`; `availableUnits += amount` |
| `grant` / `adjustment` | none | explicit administrative amount and reason |

A parent must be in the same tenant, must not be the entry itself, and must have the permitted type. For a `reserve` parent, the sum of child `settle`, `release`, and `reversal` units must not exceed the reserved units not already settled/released/reversed; a parent already fully reversed cannot be reversed again. For a `settle` parent, the sum of child `refund` units must not exceed the settled units not already refunded. An entry of type `release`, `reversal`, or `refund` may not itself be used as a parent. Additional partial refund/reversal operations are allowed only as distinct valid operations with their own keys; replaying an existing key is a no-op. Cross-tenant, self-referential, wrong-bucket, over-amount, or already-reversed operations must be rejected. All validation and balance updates occur under the same account row lock and local database transaction; the ledger must never create credit through duplicate or invalid operations.

The delta-shape constraint is database-enforced (see [database-design.md](database-design.md) §2.10.3): `confirm` is zero-delta, `refund` only changes `consumed`/`available`, `release` and `reversal` only change `reserved`/`available`, `settle` moves `reserved` to `consumed`, and `reserve` moves `available` to `reserved`. Parent-type and cumulative-outstanding checks are transaction/application-enforced inside the same account-row lock.

### 5.4 Recoverable saga

The control-plane database and a tenant database do not share an atomic transaction. The flow therefore uses a recoverable saga, not a distributed transaction:

1. Reserve credit in the control plane with an idempotency key.
2. Create the tenant message/outbox record and link it to the reservation.
3. Confirm the reservation after the message/outbox write.
4. Worker rechecks consent, line, and reservation; performs the provider call.
5. Settle or release according to the provider result; `unknown` becomes an `unknown_hold`.

Every crash point must be recoverable by replaying the idempotent step. The Worker records `dispatching` durably before the network call. A crash after that point is ambiguous and must not cause automatic retry.

### 5.5 Orphan sweeper

A sweeper must not release a reservation solely because a TTL elapsed. Before release it must inspect the tenant message, the outbox and its state, the dispatch state, and whether the message entered `dispatching` or `ambiguous`; it must also ensure no provider call can still be in flight. If dispatch is possible, the reservation moves to `unknown_hold` rather than being released.

### 5.6 Multi-segment cost

Reserve is based on the estimated segment count; settle uses the actual segment count. Segments, credit units, provider cost/currency, and the provider-side statement reference are stored for reconciliation. The provider statement reference is a provider statement identifier on the provider/reconciliation records (`sms_messages.provider_statement_ref` per message; `sms_provider_balance_snapshots.provider_statement_ref` for account-level statements), separate from the tenant ledger reference (`sms_credit_ledger.ref_type`/`ref_id`); it is used only to compare provider-reported consumption/cost with the tenant ledger and provider balance snapshot. Pricing and unit mapping are not inferred here; they remain Product Owner decisions.

## 6. OTP Separation

OTP is a Platform Auth concern, not a tenant SMS feature. Its authorisation, rate limits, queue, templates, challenge lifetime, and audit are independent. It may use the shared provider adapter but must not depend on tenant credit, tenant SMS settings, or tenant-supplied templates. OTP codes and secrets are never logged.

## 7. Credential and Provider Security

- The real provider credential exists only in the Worker's secret configuration.
- The API process, tenant databases, and normal platform queries never receive provider credentials.
- For the pilot, environment variables or deployment secret injection are sufficient. A managed secret manager/KMS integration is planned for production hardening.
- Provider configuration and sender-line changes are platform-admin actions with audit.
- Provider test operations are executed by the Worker, not by the API: the API records a pending test run and returns its identifier; the Worker performs the check and stores a redacted result. No credential appears in the request, response, log, or audit event.
- Provider balance reads return the latest stored snapshot (`sms_provider_balance_snapshots`); the API never calls the provider live for this GET.
- Outbound calls are restricted to the provider allowlist over TLS. Inbound callbacks are not enabled in v1; if added later they require signature verification, replay protection, and source allowlisting.
- Provider error bodies, message bodies, and recipient data are redacted from logs and reports.
- Platform OTP has its own attempt limits, expiry, and locked/unknown handling.

## 8. API and Data Deltas

The detailed declarations are maintained in:

- [api-design.md](api-design.md) §10 and §22 — tenant SMS, Platform OTP, and platform SMS administration endpoints.
- [database-design.md](database-design.md) §2.10, §2.16, §2.21, §3.27, §3.28, §3.28.1 — credit accounts/reservations/ledger, provider account/sender lines, balance snapshots, provider test runs, Platform OTP challenges, message/template fields, dispatch-attempt history, and `sms_status`.
- [security-architecture.md](security-architecture.md) §10.1 — provider/OTP credential controls.

The tenant SMS API is limited to transactional sending in v1. Automatic marketing sends, bulk send, credit purchase, and delivery callbacks are not part of the v1 API surface. Delivery is polled by the Worker.

## 9. Implementation Order (Not Started)

The implementation sequence is fixed for review; no PR is started by this document:

1. Separate the provider from the API and Worker processes.
2. Define the provider contract and error model.
3. Implement the real Melipayamak adapter.
4. Add contract tests and provider error tests.
5. Add multi-sender-line registry and routing.
6. Design and implement the credit ledger.
7. Connect the ledger to API and Worker with a recoverable saga.
8. Implement timeout, retry, and `unknown` handling.
9. Implement delivery polling and provider balance snapshots.
10. Add template-pattern binding and line configuration.
11. Add runbook and real-provider canary before pilot.

Each PR has a narrow scope, explicit acceptance criteria, independent tests, and documented dependencies on earlier PRs. No PR starts without Product Owner approval.

## 10. Unverified Provider Capabilities

The following remain `UNVERIFIED` and must not be relied on until verified from official provider documentation or a real account test:

- Exact `GetUserNumbers` response structure and whether it exposes line type, OTP capability, or free-text capability.
- Provider rate limits, per-line limits, and send-window enforcement.
- Delivery callback availability and semantics.
- Provider idempotency and duplicate-send behavior.
- Provider behavior after timeout, connection reset, proxy errors, HTTP 4xx/5xx after dispatch, and malformed responses.
- Terminality of delivery codes `2`, `3`, `5`, `16`, `35`, `300`, and `500`; the exact meaning and treatment of code `100`; and any supplementary delivery query.
- Free-text versus template/pattern capability for each line, and template-pattern binding.
- Account credit unit, pricing, tax, VAT, refunds, and statement reconciliation.
- Access from the pilot datacenter, IP allowlist requirements, and the effect of IP-restriction errors.
- OTP-specific line eligibility and provider restrictions on OTP/transactional/marketing traffic.

## 11. Document Verification

The following was observed locally and remotely. The known report-upload commit in
`ehssanehs/Gpt` (`main`, `2b6a1e2ccff2134bfd1f3a02c811a324fb0b2353`) is not evidence
for the local state of this repository; `ehssanehs/Gpt` is not a destination for
product changes.

- Repository: `ehssanehs/beauty-platform`
- Local branch: `feat/m1.10.1-step3.7-a-sms-ui`
- Local HEAD: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`
- Local working tree at review: pre-existing modified protected harness files and untracked `docs/audits/`; the SMS documentation changes are uncommitted.
- Remote branch `main` (GitHub, inspected): `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`
- Remote branch `feat/m1.10.1-step3.7-a-sms-ui`: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`
- Remote commit message on `main`: `Merge pull request #53 from ehssanehs/feat/m1.10.1-step3.7-a-sms-ui`
- Remote file state: this new document is not yet pushed. No commit, push, branch, or PR was created for this documentation change.
~~~~

## 7. M1 — Atomic dispatch-attempt creation

### 7.1 Database design evidence

`docs/architecture/database-design.md`, lines 1549–1688:

~~~~text
1549 | ### 3.28 `sms_messages`
1550 | 
1551 | | Column | Type | Constraints | Notes |
1552 | | --- | --- | --- | --- |
1553 | | `id` | `uuid` | PK | |
1554 | | `customer_id` | `uuid` | NULL, FK → `customers.id` ON DELETE SET NULL | |
1555 | | `template_id` | `uuid` | NULL, FK → `sms_templates.id` ON DELETE SET NULL | |
1556 | | `campaign_id` | `uuid` | NULL, FK → `campaigns.id` ON DELETE SET NULL | |
1557 | | `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
1558 | | `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
1559 | | `to_phone` | `text` | NOT NULL | |
1560 | | `body` | `text` | NOT NULL | |
1561 | | `status` | `sms_status` | NOT NULL DEFAULT `'queued'` | delivery state |
1562 | | `dispatch_state` | `sms_dispatch_state` | NOT NULL DEFAULT `'queued'` | current aggregate/latest dispatch state; attempt history in `sms_dispatch_attempts` |
1563 | | `sender_line_id` | `uuid` | NULL | logical control-plane sender-line reference |
1564 | | `segments` | `smallint` | NULL | actual segment count |
1565 | | `credit_units` | `bigint` | NULL | actual tenant-credit units |
1566 | | `credit_reservation_id` | `uuid` | NULL | logical reservation reference |
1567 | | `provider` | `text` | NULL | |
1568 | | `provider_message_id` | `text` | NULL | |
1569 | | `error_code` | `text` | NULL | |
1570 | | `provider_cost_amount` | `numeric(18,4)` | NULL | provider cost, if supplied |
1571 | | `provider_cost_currency` | `char(3)` | NULL | |
1572 | | `provider_statement_ref` | `text` | NULL | provider-side statement reference; not tenant ledger `ref_id` |
1573 | | `dispatch_attempted_at` | `timestamptz` | NULL | recorded before network call |
1574 | | `delivery_checked_at` | `timestamptz` | NULL | last delivery poll |
1575 | | `unknown_reason` | `text` | NULL | ambiguity/reconciliation reason |
1576 | | `sent_at` / `delivered_at` | `timestamptz` | NULL | |
1577 | | `created_by` | `uuid` | NULL | logical |
1578 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
1579 | | `deleted_at` | `timestamptz` | NULL | soft deletion; physical deletion disabled for messages with attempts/financial references in Pilot |
1580 | 
1581 | ```sql
1582 | CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
1583 | CREATE TYPE sms_dispatch_state AS ENUM (
1584 |   'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
1585 | );
1586 | ```
1587 | 
1588 | `sms_status` is the message delivery/lifecycle status. `sms_dispatch_state` on
1589 | `sms_messages` is the current aggregate/latest dispatch state; per-attempt
1590 | history is retained in `sms_dispatch_attempts` (§3.28.1). `ambiguous` maps to
1591 | message status `unknown`; `config_error` means no provider call was made
1592 | and the message is not sent (error code recorded, no normal retry).
1593 | `not_dispatched` is an adapter result proven non-dispatched, not a configuration
1594 | or validation error. Only the Worker may set dispatch states after the message is
1595 | queued; the Delivery Poller updates delivery status and reconciliation may
1596 | resolve `unknown` only with recorded evidence.
1597 | 
1598 | Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
1599 | `300`, and `500` remain UNVERIFIED for terminality and must not be mapped
1600 | automatically to `failed`; a delivery-query failure must not change the previous
1601 | `status`. `unknown` is not auto-retried or auto-resent.
1602 | 
1603 | Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
1604 | 
1605 | #### 3.28.1 `sms_dispatch_attempts`
1606 | 
1607 | Per-attempt history for dispatch. One row is created for each Worker attempt; a
1608 | later attempt does not reuse or overwrite an earlier attempt row. The current
1609 | attempt row is finalized with its result and timestamps.
1610 | 
1611 | | Column | Type | Constraints | Notes |
1612 | | --- | --- | --- | --- |
1613 | | `id` | `uuid` | PK | attempt id |
1614 | | `message_id` | `uuid` | NOT NULL, FK → `sms_messages.id` ON DELETE RESTRICT | tenant-scoped message reference (tenant is implicit in the tenant database) |
1615 | | `attempt_number` | `int` | NOT NULL, CHECK ≥ 1 | monotonic per message |
1616 | | `dispatch_state` | `sms_dispatch_state` | NOT NULL | attempt lifecycle |
1617 | | `started_at` | `timestamptz` | NOT NULL | set before the network call |
1618 | | `completed_at` | `timestamptz` | NULL | set when the attempt result is recorded |
1619 | | `provider_message_id` | `text` | NULL | when the provider returned one |
1620 | | `result_code` | `text` | NULL | normalized provider/result/error code |
1621 | | `correlation_id` | `text` | NOT NULL, UNIQUE | log/reconciliation correlation |
1622 | | `created_at` | `timestamptz` | NOT NULL | |
1623 | 
1624 | `UNIQUE (message_id, attempt_number)`, `INDEX (message_id, started_at DESC)`,
1625 | `INDEX (dispatch_state)`. The Worker inserts the `dispatching` row durably before
1626 | the network call and records the final state/result on that same attempt row.
1627 | `ambiguous` remains `unknown` on the message and never creates an automatic next
1628 | attempt; recovery/reconciliation retains the attempt row at `ambiguous` and the
1629 | reservation at `unknown_hold`. The message's `dispatch_state` mirrors the
1630 | latest attempt; `sms_messages.dispatch_attempted_at` is the latest attempt marker.
1631 | No attempt row is deleted by the application.
1632 | 
1633 | **Retention and deletion policy (Pilot):** `sms_messages` uses soft deletion via
1634 | `deleted_at`; the normal application path does not issue a physical DELETE for a
1635 | message that has dispatch attempts or credit reservation/ledger references. The
1636 | `message_id` FK on `sms_dispatch_attempts` is `ON DELETE RESTRICT`, so deleting a
1637 | message row would fail while attempt history exists. For the Pilot, an approved
1638 | future retention process may redact/anonymize PII or soft-delete messages, but
1639 | must preserve the message row, attempt history, and financial references; physical
1640 | purge of these rows is deferred until an explicit retained-data/purge decision and
1641 | review. The cross-database credit ledger and reservation references are logical,
1642 | not tenant-database FKs, and are not removed by message soft deletion.
1643 | 
1644 | **One active attempt per message — atomic claim**
1645 | 
1646 | A partial unique index is appropriate for the active attempt:
1647 | 
1648 | ```sql
1649 | CREATE UNIQUE INDEX sms_dispatch_attempts_one_active
1650 |   ON sms_dispatch_attempts(message_id)
1651 |   WHERE completed_at IS NULL;
1652 | ```
1653 | 
1654 | The Worker performs message claiming and attempt creation in one tenant-database
1655 | transaction, before any provider call:
1656 | 
1657 | 1. `SELECT ... FROM sms_messages WHERE id = $message FOR UPDATE` (and/or the
1658 |    message-scoped advisory lock used by the Worker) — serializes concurrent
1659 |    executions for the same message.
1660 | 2. Check preconditions: `status = 'queued'` and `deleted_at IS NULL`; `dispatch_state` is `queued`, or a
1661 |    policy-retryable completed `not_dispatched`, or an operational deferred
1662 |    `rejected`; there is no row in `sms_dispatch_attempts` with
1663 |    `message_id = $message AND completed_at IS NULL`. `dispatching`, `ambiguous`,
1664 |    `accepted`, `config_error`, `delivered`, `failed`, `blocked`, and `unknown` are
1665 |    not claimable. A message/attempt in `ambiguous`/`unknown` is never redispatched
1666 |    automatically.
1667 | 3. Allocate `attempt_number = COALESCE(MAX(attempt_number), 0) + 1` for this
1668 |    `message_id` under the same lock, insert the new row with
1669 |    `dispatch_state = 'dispatching'`, `started_at = now()`, `completed_at = NULL`,
1670 |    and the correlation id, then set the message's `dispatch_state` to
1671 |    `dispatching` and `dispatch_attempted_at = now()`.
1672 | 4. Commit the local transaction before calling the provider. The unique
1673 |    `(message_id, attempt_number)` and the partial unique active index reject a
1674 |    concurrent duplicate attempt; the second Worker sees the locked/active row and
1675 |    exits without a provider call.
1676 | 
1677 | The deterministic BullMQ `jobId`/outbox identity remains the first duplicate-job
1678 | guard; the message row lock plus the two unique indexes are the authoritative
1679 | database guards when the same job is delivered more than once. If a Worker crashes
1680 | after the durable `dispatching` attempt row is committed, the attempt remains
1681 | incomplete (`completed_at IS NULL`); recovery must not create another attempt. It
1682 | records the attempt as `ambiguous` and the message as `unknown`, with the
1683 | reservation kept in `unknown_hold` until reconciliation. If a crash occurs before
1684 | the claim/insert transaction commits, no attempt was dispatched and normal retry
1685 | policy may apply. The no-auto-retry rule for ambiguous dispatch is unchanged.
1686 | 
1687 | ---
1688 | 
~~~~

This documents message-row claiming with `SELECT ... FOR UPDATE` (and/or the existing message-scoped advisory lock), preconditions (`status='queued'`, `deleted_at IS NULL`, retry-eligible dispatch state, no active attempt), atomic `MAX(attempt_number)+1` allocation under the same lock, the partial unique index `WHERE completed_at IS NULL`, duplicate BullMQ job handling, and crash behavior after the durable `dispatching` marker. The ambiguous → `unknown` → `unknown_hold` no-auto-retry rule is unchanged.

### 7.2 Main design evidence

`docs/architecture/sms-provider-design.md`, lines 59–91:

~~~~text
  59 | ### 2.3 Internal dispatch state and message status
  60 | 
  61 | Dispatch state and delivery/message status are separate. `sms_messages.status` is the message delivery/lifecycle status (`queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`). `sms_messages.dispatch_state` is the current aggregate/latest provider-dispatch state; per-attempt history is retained in `sms_dispatch_attempts` (see [database-design.md](database-design.md) §3.28.1):
  62 | 
  63 | - `queued` — accepted for work; no dispatch attempt has started.
  64 | - `dispatching` — the Worker has durably recorded that a network call is about to start; this marker is written **before** the provider call.
  65 | - `not_dispatched` — the adapter proves the request body was not sent; this is not a configuration or validation error.
  66 | - `accepted` — the provider returned accepted with a provider message id.
  67 | - `rejected` — the provider returned a valid attributable rejection.
  68 | - `ambiguous` — dispatch or processing may have happened; the message remains uncertain.
  69 | - `config_error` — credential, configuration, sender-line, or local-validation failure before dispatch; no provider call is made.
  70 | 
  71 | The state transition model is:
  72 | 
  73 | | Trigger / actor | From | To (`dispatch_state`) | Message `status` | Credit / recovery |
  74 | | --- | --- | --- | --- | --- |
  75 | | API creates message + outbox (API/Outbox) | — | `queued` | `queued` | reservation created |
  76 | | Worker claims job and records marker (Worker) | `queued` | `dispatching` | `queued` | durable before network call |
  77 | | Provider accepted (Worker) | `dispatching` | `accepted` | `sent` | settle |
  78 | | Provider definitive rejection (Worker) | `dispatching` | `rejected` | `failed` or `queued` if policy defers | release or retain reservation per policy |
  79 | | Proven non-dispatch (Worker) | `dispatching` | `not_dispatched` | `queued` if retry policy permits, otherwise `failed` | retain for allowed retry, otherwise release |
  80 | | Ambiguous result (Worker) | `dispatching` | `ambiguous` | `unknown` | `unknown_hold`; no automatic retry |
  81 | | Pre-dispatch configuration failure (Worker) | `queued` (before `dispatching` marker) | `config_error` | `failed` with error code | release; no normal retry |
  82 | | Delivery confirmation (Delivery Poller) | `accepted` | `accepted` (unchanged) | `delivered` only for provider code `1` | settle/keep as policy |
  83 | | Evidence-based unknown resolution (Reconciler/Admin) | `ambiguous` | `accepted` / `rejected` / `not_dispatched` with reason | `sent` / `delivered` / `failed` as evidence permits | settle or release per evidence |
  84 | 
  85 | Only the Worker may move a message into `dispatching`, `accepted`, `rejected`, `ambiguous`, `not_dispatched`, or `config_error`. The API only creates `queued` work. The Delivery Poller may change delivery `status`; reconciliation may resolve `unknown` only with recorded evidence. Crash after the `dispatching` marker is treated as `ambiguous`/`unknown`, never automatically retried; crash before the marker may resume under the normal retry policy only where the adapter proves non-dispatch.
  86 | 
  87 | Each Worker attempt inserts an `sms_dispatch_attempts` row with `attempt_number`, `dispatching`, `started_at`, and correlation id; its final state/result is recorded on that same attempt row. Prior attempts are never reused or overwritten by a later attempt. The message's `dispatch_state` mirrors the latest aggregate state; `sms_dispatch_attempts` preserves the prior attempt history. An `ambiguous` attempt never creates an automatic next attempt and keeps the reservation in `unknown_hold`.
  88 | 
  89 | **Atomic claim and concurrency:** the Worker locks the message row (`SELECT ... FOR UPDATE` and/or the existing message-scoped advisory lock) and checks `status='queued'`, `deleted_at IS NULL`, and a retry-eligible dispatch state before creating an attempt. It allocates `attempt_number = MAX(attempt_number)+1` for that message under the lock and inserts the `dispatching` row. A partial unique index on `sms_dispatch_attempts(message_id) WHERE completed_at IS NULL` permits at most one active attempt per message; the unique `(message_id, attempt_number)` preserves sequence integrity. Duplicate BullMQ deliveries are rejected at this claim and exit without a provider call. If a crash occurs after the `dispatching` row is committed, no new attempt is created: the attempt becomes `ambiguous`/the message `unknown`, reservation `unknown_hold`, until reconciliation.
  90 | 
  91 | **Retention:** `sms_messages` uses `deleted_at` soft deletion. For Pilot, messages with dispatch attempts or credit/financial references are not physically deleted; the `sms_dispatch_attempts.message_id` FK is `ON DELETE RESTRICT` and attempt history is retained. A future approved retention process may redact PII or soft-delete, but physical purge is deferred to an explicit retention decision.
~~~~

### 7.3 ERD and system evidence

`docs/architecture/erd.md`, lines 473–477 and 874–895:

~~~~text
 473 |     SERVICES ||--o{ SESSION_SERVICES : "sold as"
 474 | 
 475 |     SMS_TEMPLATES ||--o{ SMS_MESSAGES : "renders"
 476 |     SMS_MESSAGES ||--o{ SMS_DISPATCH_ATTEMPTS : "records (DELETE RESTRICT)"
 477 |     CAMPAIGNS ||--o{ CAMPAIGN_RECIPIENTS : "targets"
~~~~

~~~~text
 874 |         timestamptz updated_at
 875 |         timestamptz deleted_at "soft delete; nullable"
 876 |     }
 877 | 
 878 |     SMS_DISPATCH_ATTEMPTS {
 879 |         uuid id PK
 880 |         uuid message_id FK
 881 |         int attempt_number "UK with message_id"
 882 |         sms_dispatch_state dispatch_state
 883 |         timestamptz started_at
 884 |         timestamptz completed_at "nullable; one active per message when NULL"
 885 |         text provider_message_id "nullable"
 886 |         text result_code "nullable"
 887 |         text correlation_id UK
 888 |         timestamptz created_at
 889 |     }
 890 | 
 891 |     CAMPAIGNS {
 892 |         uuid id PK
 893 |         text name
 894 |         campaign_type type
 895 |         uuid template_id FK
~~~~

`docs/architecture/system-architecture.md`, lines 468–500:

~~~~text
 468 | ### 9.2 Send pipeline
 469 | 
 470 | ```
 471 | API → validate template/recipient/purpose → route sender line
 472 |     → reserve tenant credit (control plane, idempotent)
 473 |     → create sms_message + outbox event in tenant DB
 474 |     → confirm reservation
 475 | Outbox relay → BullMQ sms-send queue → Worker
 476 |     → recheck consent, line, reservation
 477 |     → insert sms_dispatch_attempts row (dispatching) durably → provider.send()
 478 |     → accepted: settle credit; rejected: defer/release; ambiguous: unknown_hold; config_error: release/no send
 479 | Delivery poller → provider delivery query → update only on confirmed status
 480 | Balance poller → provider account balance snapshot
 481 | ```
 482 | 
 483 | The control-plane and tenant databases do not share an atomic transaction. The credit operation is a recoverable saga with idempotent reserve/confirm/settle/release/refund/reversal steps. The Worker inserts the `dispatching` row in `sms_dispatch_attempts` before the network call and records the result on that attempt; the message's `dispatch_state` is the latest aggregate. A crash after that point is reconciled as `unknown`, not retried automatically; prior attempts remain in the attempts table.
 484 | 
 485 | ### 9.3 Rules
 486 | 
 487 | - **Idempotency:** the outbox/job identity and ledger idempotency keys prevent duplicate local processing. Provider idempotency is not assumed.
 488 | - **Retries:** limited retry is allowed only for `not_dispatched` with `retryable: true`, or a valid operational rejection explicitly classified as retryable by policy. `retryAfterSeconds` is only a suggestion; `config_error` never enters normal retry; ambiguous dispatch never retries automatically.
 489 | - **Consent:** `customers.sms_opt_out` is checked before every send. Marketing also requires consent capture and opt-out handling; marketing SMS remains disabled in v1.
 490 | - **Sender lines:** a central registry owns line number, purpose, status, priority, and limits. No automatic fallback to another line is allowed unless that line is explicitly authorized for the message class. `business_settings.sms_sender` is not the routing authority.
 491 | - **OTP:** OTP is an independent Platform Auth path with its own authorization, queue, and lifecycle. It does not use tenant credit or tenant SMS settings.
 492 | - **Quiet hours and limits:** provider-configured send windows and per-line limits are enforced in the Worker. Confirm the exact provider window before enabling marketing.
 493 | - **Cost control:** per-tenant credit and limits are enforced before dispatch. Provider account balance is observed separately and is not a tenant balance.
 494 | - **PII:** message bodies are stored where required for support, but recipient numbers and provider error bodies are masked or redacted in logs and reports.
 495 | - **Dispatch concurrency/history:** the Worker claims a message row and inserts one `sms_dispatch_attempts` row under a partial unique active-attempt index; duplicate BullMQ deliveries exit without a provider call. An ambiguous attempt never creates an automatic next attempt.
 496 | - **Retention:** `sms_messages` uses `deleted_at` soft deletion; messages with dispatch attempts or financial references are not physically deleted in the Pilot, and `sms_dispatch_attempts` is `ON DELETE RESTRICT`; attempt history remains with the message row.
 497 | 
 498 | ### 9.4 Delivery status
 499 | 
 500 | Delivery is polled by a scheduled Worker task; no provider callback is assumed in v1. Only provider code `1` maps to `delivered`. Intermediate codes never become `delivered`; query errors leave the previous state unchanged. Codes `2`, `3`, `5`, `16`, `35`, `300`, and `500` remain UNVERIFIED for terminality and must not be mapped automatically to `failed`; code `100` is likewise handled conservatively. No delivery status alone authorizes an automatic resend.
~~~~

## 8. M2 — Explicit ledger delta constraints

### 8.1 Database design and SQL CHECK

`docs/architecture/database-design.md`, lines 330–472:

~~~~text
 330 | #### 2.10.3 `sms_credit_ledger`
 331 | 
 332 | | Column | Type | Constraints | Notes |
 333 | | --- | --- | --- | --- |
 334 | | `id` | `uuid` | PK | |
 335 | | `tenant_id` | `uuid` | NOT NULL, FK → `sms_credit_accounts.tenant_id` ON DELETE CASCADE | |
 336 | | `entry_type` | `sms_credit_entry_type` | NOT NULL | |
 337 | | `delta_available_units` | `bigint` | NOT NULL DEFAULT 0 | |
 338 | | `delta_reserved_units` | `bigint` | NOT NULL DEFAULT 0 | |
 339 | | `delta_consumed_units` | `bigint` | NOT NULL DEFAULT 0 | |
 340 | | `available_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
 341 | | `reserved_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
 342 | | `consumed_after` | `bigint` | NOT NULL, CHECK ≥ 0 | |
 343 | | `idempotency_key` | `text` | NOT NULL, UNIQUE | replay-safe operation key |
 344 | | `reason` | `text` | NOT NULL | |
 345 | | `ref_type` | `text` | NULL | tenant-side reference, e.g. `sms_message` |
 346 | | `ref_id` | `uuid` | NULL | tenant-side reference id |
 347 | | `parent_entry_id` | `uuid` | NULL, composite FK `(tenant_id, parent_entry_id) → sms_credit_ledger(tenant_id, id)` ON DELETE RESTRICT | permitted parent per operation; same tenant required |
 348 | | `created_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | |
 349 | | `created_at` | `timestamptz` | NOT NULL | |
 350 | 
 351 | ```sql
 352 | CREATE TYPE sms_credit_entry_type AS ENUM (
 353 |   'grant','reserve','confirm','settle','release','refund','reversal','adjustment'
 354 | );
 355 | ```
 356 | 
 357 | **Proposed delta-shape CHECK (SQL, documentation-only)**
 358 | 
 359 | ```sql
 360 | ALTER TABLE sms_credit_ledger
 361 |   ADD CONSTRAINT sms_credit_ledger_delta_shape CHECK (
 362 |     (entry_type = 'grant'
 363 |       AND delta_available_units > 0
 364 |       AND delta_reserved_units = 0 AND delta_consumed_units = 0)
 365 |     OR (entry_type = 'reserve'
 366 |       AND delta_available_units < 0
 367 |       AND delta_reserved_units = -delta_available_units
 368 |       AND delta_consumed_units = 0)
 369 |     OR (entry_type = 'confirm'
 370 |       AND delta_available_units = 0
 371 |       AND delta_reserved_units = 0 AND delta_consumed_units = 0)
 372 |     OR (entry_type = 'settle'
 373 |       AND delta_reserved_units < 0
 374 |       AND delta_consumed_units = -delta_reserved_units
 375 |       AND delta_available_units = 0)
 376 |     OR (entry_type = 'release'
 377 |       AND delta_reserved_units < 0
 378 |       AND delta_available_units = -delta_reserved_units
 379 |       AND delta_consumed_units = 0)
 380 |     OR (entry_type = 'refund'
 381 |       AND delta_consumed_units < 0
 382 |       AND delta_available_units = -delta_consumed_units
 383 |       AND delta_reserved_units = 0)
 384 |     OR (entry_type = 'reversal'
 385 |       AND delta_reserved_units < 0
 386 |       AND delta_available_units = -delta_reserved_units
 387 |       AND delta_consumed_units = 0)
 388 |     OR (entry_type = 'adjustment'
 389 |       AND (
 390 |         (delta_available_units <> 0 AND delta_reserved_units = 0 AND delta_consumed_units = 0)
 391 |         OR (delta_reserved_units <> 0 AND delta_available_units = 0 AND delta_consumed_units = 0)
 392 |         OR (delta_consumed_units <> 0 AND delta_available_units = 0 AND delta_reserved_units = 0)
 393 |       ))
 394 |   );
 395 | ```
 396 | 
 397 | This CHECK is database-enforced: `confirm` must have zero deltas; `refund` only
 398 | moves `consumed` and `available`; `release`/`reversal` only move `reserved` and
 399 | `available`; `settle` moves `reserved` to `consumed`; `reserve` moves `available`
 400 | to `reserved`; `grant` increases available; `adjustment` changes exactly one
 401 | bucket with an explicit reason. `sms_credit_ledger` retains the existing
 402 | post-balance `CHECK (>= 0)` constraints for all three buckets.
 403 | 
 404 | **Enforcement boundary**
 405 | 
 406 | - **Database-enforced:** entry-type enum and delta-shape CHECK, post-balance
 407 |   non-negativity, unique `idempotency_key`, unique `(tenant_id, id)`, composite
 408 |   same-tenant parent FK, and self-parent CHECK.
 409 | - **Transaction/application-enforced under the account row lock:** permitted
 410 |   parent entry type, cumulative child-amount checks against outstanding
 411 |   reserve/settle units, already-reversed/already-refunded rejection, and linkage
 412 |   to the correct message/reservation. These read parent/child ledger rows inside
 413 |   the same local transaction and lock the account row before inserting.
 414 | 
 415 | `ref_type` and `ref_id` are **not** unique: one SMS message may have multiple
 416 | independent ledger operations (reserve, confirm, settle, release, refund,
 417 | reversal). Each operation has its own caller-derived `idempotency_key`; the
 418 | unique key on `idempotency_key` is the operation identity, not the message id.
 419 | A `confirm` entry has zero deltas, records the idempotent reservation
 420 | confirmation, and does not create credit.
 421 | 
 422 | **Table constraints**
 423 | 
 424 | - `UNIQUE (tenant_id, id)` — required as the target of the composite parent FK.
 425 | - `FOREIGN KEY (tenant_id, parent_entry_id) REFERENCES sms_credit_ledger(tenant_id, id) ON DELETE RESTRICT` — a parent row must belong to the same tenant. Because PostgreSQL composite FKs use `MATCH SIMPLE`, a NULL `parent_entry_id` is allowed for operations that have no parent.
 426 | - `CHECK (parent_entry_id IS NULL OR parent_entry_id <> id)` — no self-reference.
 427 | - `UNIQUE (idempotency_key)` — duplicate operation replay is a no-op and cannot append another entry.
 428 | 
 429 | **Operation semantics and allowed parents**
 430 | 
 431 | | Entry type | Parent required / permitted | Accounting effect |
 432 | | --- | --- | --- |
 433 | | `grant` | none | `available += amount` |
 434 | | `reserve` | none | `available -= amount`; `reserved += amount` |
 435 | | `confirm` | `reserve` (same tenant) | zero delta; records idempotent confirmation |
 436 | | `settle` | `reserve` (same tenant) | `reserved -= amount`; `consumed += amount` |
 437 | | `release` | `reserve` (unsettled, same tenant) | `reserved -= amount`; `available += amount` |
 438 | | `reversal` | `reserve` (unsettled, same tenant) | `reserved -= amount`; `available += amount` |
 439 | | `refund` | `settle` (settled consumption, same tenant) | `consumed -= amount`; `available += amount` |
 440 | | `adjustment` | none | explicit administrative amount and reason |
 441 | 
 442 | For a `reserve` parent, the sum of child `settle`, `release`, and `reversal`
 443 | units must not exceed the reserve units not already settled, released, or
 444 | reversed. For a `settle` parent, the sum of child `refund` units must not exceed
 445 | the settled units not already refunded. A parent already fully reversed cannot
 446 | be reversed again; `release`, `reversal`, and `refund` entries may not themselves
 447 | be used as parents. Additional partial refunds/reversals are allowed only as
 448 | distinct valid operations with distinct keys; the same key is a no-op. An
 449 | incorrect bucket change (for example, a refund that touches `reserved`) is
 450 | rejected by the delta-sign checks.
 451 | 
 452 | All validation and balance updates occur in one local transaction under the
 453 | same `sms_credit_accounts` row lock (`SELECT ... FOR UPDATE`). The ledger is
 454 | immutable and append-only; corrections are new reversal/refund entries, never
 455 | mutations of prior entries.
 456 | 
 457 | **Conceptual validation cases (documentation-only; no migration)**
 458 | 
 459 | 1. Insert a ledger entry for tenant A with `parent_entry_id` from tenant B → the composite FK `(tenant_id, parent_entry_id)` fails.
 460 | 2. Insert a row whose `parent_entry_id = id` → the self-reference CHECK fails.
 461 | 3. Repeat an operation with the same `idempotency_key` → UNIQUE no-op; no second entry.
 462 | 4. Refund more than the parent `settle` outstanding amount → transaction rejects the operation.
 463 | 5. Release/reverse more than the parent `reserve` outstanding amount → transaction rejects the operation.
 464 | 6. Use a `release`/`reversal`/`refund` as a parent → rejected; already reversed amounts cannot be reversed again.
 465 | 7. Apply a refund to `reserved` or a release/reversal to `consumed` → delta-sign/bucket validation rejects it.
 466 | 
 467 | Indexes: `INDEX (tenant_id, created_at DESC)`, `INDEX (ref_type, ref_id, entry_type)`, `UNIQUE (idempotency_key)`. The tenant ledger reference is a tenant-side reference only; provider statement references are stored separately on the provider/reconciliation record.
 468 | 
 469 | The unique key on `idempotency_key` prevents replayed operations from changing
 470 | the balance again; all post-balances must remain non-negative.
 471 | 
 472 | ---
~~~~

The proposed `sms_credit_ledger_delta_shape` CHECK explicitly defines the valid
delta vectors for grant, reserve, confirm, settle, release, refund, reversal, and
adjustment. Confirm is zero-delta; refund touches only consumed/available;
release and reversal touch only reserved/available. The same section separates
database-enforced invariants from transaction/application-enforced parent-type
and cumulative-outstanding checks under the same account row lock.

### 8.2 Main design evidence

`docs/architecture/sms-provider-design.md`, lines 174–193:

~~~~text
 174 | ### 5.3 Operations
 175 | 
 176 | Reserve, confirm, settle, release, refund, and reversal are idempotent. Repeating an operation with the same key must not change balances or append another ledger entry. Concurrent reserves must not drive `availableUnits` below zero. Reservation state transitions use the previous-state condition and concurrency control.
 177 | 
 178 | Release/reversal, refund, and settle operations use distinct accounting buckets and permitted parent entries:
 179 | 
 180 | | Operation | Permitted parent (same tenant) | Accounting effect |
 181 | | --- | --- | --- |
 182 | | `reserve` | none | `availableUnits -= amount`; `reservedUnits += amount` |
 183 | | `confirm` | `reserve` | zero delta; sets reservation confirmation |
 184 | | `settle` | `reserve` | `reservedUnits -= amount`; `consumedUnits += amount` |
 185 | | `release` | `reserve` (unsettled) | `reservedUnits -= amount`; `availableUnits += amount` |
 186 | | `reversal` | `reserve` (unsettled) | `reservedUnits -= amount`; `availableUnits += amount` |
 187 | | `refund` | `settle` (settled consumption) | `consumedUnits -= amount`; `availableUnits += amount` |
 188 | | `grant` / `adjustment` | none | explicit administrative amount and reason |
 189 | 
 190 | A parent must be in the same tenant, must not be the entry itself, and must have the permitted type. For a `reserve` parent, the sum of child `settle`, `release`, and `reversal` units must not exceed the reserved units not already settled/released/reversed; a parent already fully reversed cannot be reversed again. For a `settle` parent, the sum of child `refund` units must not exceed the settled units not already refunded. An entry of type `release`, `reversal`, or `refund` may not itself be used as a parent. Additional partial refund/reversal operations are allowed only as distinct valid operations with their own keys; replaying an existing key is a no-op. Cross-tenant, self-referential, wrong-bucket, over-amount, or already-reversed operations must be rejected. All validation and balance updates occur under the same account row lock and local database transaction; the ledger must never create credit through duplicate or invalid operations.
 191 | 
 192 | The delta-shape constraint is database-enforced (see [database-design.md](database-design.md) §2.10.3): `confirm` is zero-delta, `refund` only changes `consumed`/`available`, `release` and `reversal` only change `reserved`/`available`, `settle` moves `reserved` to `consumed`, and `reserve` moves `available` to `reserved`. Parent-type and cumulative-outstanding checks are transaction/application-enforced inside the same account-row lock.
 193 | 
~~~~

## 9. M3 — Attempt-history retention and deletion

`docs/architecture/database-design.md`, lines 1565–1645:

~~~~text
1565 | | `credit_units` | `bigint` | NULL | actual tenant-credit units |
1566 | | `credit_reservation_id` | `uuid` | NULL | logical reservation reference |
1567 | | `provider` | `text` | NULL | |
1568 | | `provider_message_id` | `text` | NULL | |
1569 | | `error_code` | `text` | NULL | |
1570 | | `provider_cost_amount` | `numeric(18,4)` | NULL | provider cost, if supplied |
1571 | | `provider_cost_currency` | `char(3)` | NULL | |
1572 | | `provider_statement_ref` | `text` | NULL | provider-side statement reference; not tenant ledger `ref_id` |
1573 | | `dispatch_attempted_at` | `timestamptz` | NULL | recorded before network call |
1574 | | `delivery_checked_at` | `timestamptz` | NULL | last delivery poll |
1575 | | `unknown_reason` | `text` | NULL | ambiguity/reconciliation reason |
1576 | | `sent_at` / `delivered_at` | `timestamptz` | NULL | |
1577 | | `created_by` | `uuid` | NULL | logical |
1578 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
1579 | | `deleted_at` | `timestamptz` | NULL | soft deletion; physical deletion disabled for messages with attempts/financial references in Pilot |
1580 | 
1581 | ```sql
1582 | CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
1583 | CREATE TYPE sms_dispatch_state AS ENUM (
1584 |   'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
1585 | );
1586 | ```
1587 | 
1588 | `sms_status` is the message delivery/lifecycle status. `sms_dispatch_state` on
1589 | `sms_messages` is the current aggregate/latest dispatch state; per-attempt
1590 | history is retained in `sms_dispatch_attempts` (§3.28.1). `ambiguous` maps to
1591 | message status `unknown`; `config_error` means no provider call was made
1592 | and the message is not sent (error code recorded, no normal retry).
1593 | `not_dispatched` is an adapter result proven non-dispatched, not a configuration
1594 | or validation error. Only the Worker may set dispatch states after the message is
1595 | queued; the Delivery Poller updates delivery status and reconciliation may
1596 | resolve `unknown` only with recorded evidence.
1597 | 
1598 | Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
1599 | `300`, and `500` remain UNVERIFIED for terminality and must not be mapped
1600 | automatically to `failed`; a delivery-query failure must not change the previous
1601 | `status`. `unknown` is not auto-retried or auto-resent.
1602 | 
1603 | Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
1604 | 
1605 | #### 3.28.1 `sms_dispatch_attempts`
1606 | 
1607 | Per-attempt history for dispatch. One row is created for each Worker attempt; a
1608 | later attempt does not reuse or overwrite an earlier attempt row. The current
1609 | attempt row is finalized with its result and timestamps.
1610 | 
1611 | | Column | Type | Constraints | Notes |
1612 | | --- | --- | --- | --- |
1613 | | `id` | `uuid` | PK | attempt id |
1614 | | `message_id` | `uuid` | NOT NULL, FK → `sms_messages.id` ON DELETE RESTRICT | tenant-scoped message reference (tenant is implicit in the tenant database) |
1615 | | `attempt_number` | `int` | NOT NULL, CHECK ≥ 1 | monotonic per message |
1616 | | `dispatch_state` | `sms_dispatch_state` | NOT NULL | attempt lifecycle |
1617 | | `started_at` | `timestamptz` | NOT NULL | set before the network call |
1618 | | `completed_at` | `timestamptz` | NULL | set when the attempt result is recorded |
1619 | | `provider_message_id` | `text` | NULL | when the provider returned one |
1620 | | `result_code` | `text` | NULL | normalized provider/result/error code |
1621 | | `correlation_id` | `text` | NOT NULL, UNIQUE | log/reconciliation correlation |
1622 | | `created_at` | `timestamptz` | NOT NULL | |
1623 | 
1624 | `UNIQUE (message_id, attempt_number)`, `INDEX (message_id, started_at DESC)`,
1625 | `INDEX (dispatch_state)`. The Worker inserts the `dispatching` row durably before
1626 | the network call and records the final state/result on that same attempt row.
1627 | `ambiguous` remains `unknown` on the message and never creates an automatic next
1628 | attempt; recovery/reconciliation retains the attempt row at `ambiguous` and the
1629 | reservation at `unknown_hold`. The message's `dispatch_state` mirrors the
1630 | latest attempt; `sms_messages.dispatch_attempted_at` is the latest attempt marker.
1631 | No attempt row is deleted by the application.
1632 | 
1633 | **Retention and deletion policy (Pilot):** `sms_messages` uses soft deletion via
1634 | `deleted_at`; the normal application path does not issue a physical DELETE for a
1635 | message that has dispatch attempts or credit reservation/ledger references. The
1636 | `message_id` FK on `sms_dispatch_attempts` is `ON DELETE RESTRICT`, so deleting a
1637 | message row would fail while attempt history exists. For the Pilot, an approved
1638 | future retention process may redact/anonymize PII or soft-delete messages, but
1639 | must preserve the message row, attempt history, and financial references; physical
1640 | purge of these rows is deferred until an explicit retained-data/purge decision and
1641 | review. The cross-database credit ledger and reservation references are logical,
1642 | not tenant-database FKs, and are not removed by message soft deletion.
1643 | 
1644 | **One active attempt per message — atomic claim**
1645 | 
~~~~

`docs/architecture/erd.md`, lines 473–477 and 873–889:

~~~~text
 473 |     SERVICES ||--o{ SESSION_SERVICES : "sold as"
 474 | 
 475 |     SMS_TEMPLATES ||--o{ SMS_MESSAGES : "renders"
 476 |     SMS_MESSAGES ||--o{ SMS_DISPATCH_ATTEMPTS : "records (DELETE RESTRICT)"
 477 |     CAMPAIGNS ||--o{ CAMPAIGN_RECIPIENTS : "targets"
~~~~

~~~~text
 873 |         timestamptz created_at
 874 |         timestamptz updated_at
 875 |         timestamptz deleted_at "soft delete; nullable"
 876 |     }
 877 | 
 878 |     SMS_DISPATCH_ATTEMPTS {
 879 |         uuid id PK
 880 |         uuid message_id FK
 881 |         int attempt_number "UK with message_id"
 882 |         sms_dispatch_state dispatch_state
 883 |         timestamptz started_at
 884 |         timestamptz completed_at "nullable; one active per message when NULL"
 885 |         text provider_message_id "nullable"
 886 |         text result_code "nullable"
 887 |         text correlation_id UK
 888 |         timestamptz created_at
 889 |     }
~~~~

`docs/architecture/sms-provider-design.md`, lines 86–91, and
`docs/architecture/system-architecture.md`, lines 492–496:

~~~~text
  86 | 
  87 | Each Worker attempt inserts an `sms_dispatch_attempts` row with `attempt_number`, `dispatching`, `started_at`, and correlation id; its final state/result is recorded on that same attempt row. Prior attempts are never reused or overwritten by a later attempt. The message's `dispatch_state` mirrors the latest aggregate state; `sms_dispatch_attempts` preserves the prior attempt history. An `ambiguous` attempt never creates an automatic next attempt and keeps the reservation in `unknown_hold`.
  88 | 
  89 | **Atomic claim and concurrency:** the Worker locks the message row (`SELECT ... FOR UPDATE` and/or the existing message-scoped advisory lock) and checks `status='queued'`, `deleted_at IS NULL`, and a retry-eligible dispatch state before creating an attempt. It allocates `attempt_number = MAX(attempt_number)+1` for that message under the lock and inserts the `dispatching` row. A partial unique index on `sms_dispatch_attempts(message_id) WHERE completed_at IS NULL` permits at most one active attempt per message; the unique `(message_id, attempt_number)` preserves sequence integrity. Duplicate BullMQ deliveries are rejected at this claim and exit without a provider call. If a crash occurs after the `dispatching` row is committed, no new attempt is created: the attempt becomes `ambiguous`/the message `unknown`, reservation `unknown_hold`, until reconciliation.
  90 | 
  91 | **Retention:** `sms_messages` uses `deleted_at` soft deletion. For Pilot, messages with dispatch attempts or credit/financial references are not physically deleted; the `sms_dispatch_attempts.message_id` FK is `ON DELETE RESTRICT` and attempt history is retained. A future approved retention process may redact PII or soft-delete, but physical purge is deferred to an explicit retention decision.
~~~~

~~~~text
 492 | - **Quiet hours and limits:** provider-configured send windows and per-line limits are enforced in the Worker. Confirm the exact provider window before enabling marketing.
 493 | - **Cost control:** per-tenant credit and limits are enforced before dispatch. Provider account balance is observed separately and is not a tenant balance.
 494 | - **PII:** message bodies are stored where required for support, but recipient numbers and provider error bodies are masked or redacted in logs and reports.
 495 | - **Dispatch concurrency/history:** the Worker claims a message row and inserts one `sms_dispatch_attempts` row under a partial unique active-attempt index; duplicate BullMQ deliveries exit without a provider call. An ambiguous attempt never creates an automatic next attempt.
 496 | - **Retention:** `sms_messages` uses `deleted_at` soft deletion; messages with dispatch attempts or financial references are not physically deleted in the Pilot, and `sms_dispatch_attempts` is `ON DELETE RESTRICT`; attempt history remains with the message row.
~~~~

The `sms_dispatch_attempts.message_id` FK is `ON DELETE RESTRICT` (not CASCADE).
`sms_messages.deleted_at` provides soft deletion. The Pilot policy preserves the
message row, attempt history, and financial references; physical purge is deferred
to an explicitly approved retention decision. The ERD relationship is labeled
`records (DELETE RESTRICT)`.

## 10. Consistency check

- Database design: `sms_messages` soft deletion, `sms_dispatch_attempts` RESTRICT FK, atomic claim/partial unique index, and ledger delta-shape CHECK are explicit.
- ERD: `SMS_MESSAGES` includes `deleted_at`; `SMS_DISPATCH_ATTEMPTS` relationship is labeled `records (DELETE RESTRICT)`; dispatch-state and attempt fields are present.
- SMS provider design: dispatch claim/concurrency, attempt history, no-auto-retry, retention policy, and ledger semantics are aligned with database design.
- System architecture: pipeline/claim behavior, ambiguous/no-auto-retry, and SMS retention policy are aligned.
- No definition conflicts were found between these four documents after the corrections.

## 11. SHA-256 of all changed documentation files

- `docs/architecture/README.md`: `0ba74c7806c2936590724d7143b5d10e63f11658987961a98d58537a90cfc7a4`
- `docs/architecture/api-design.md`: `9267c16e2047ebca4ef6c476ce6b044964801e5f6ed4808d1ab852ee0414dd74`
- `docs/architecture/architecture-decisions.md`: `44b70144178cbd9bc5d5d6aade8b34a39b349ff6cd2cbfb9f30e0d729ecbf333`
- `docs/architecture/database-design.md`: `6d3443874ce1f4f9cb86675eaca3da2c88a82422d05e18f2d36fe24d7f9a032f`
- `docs/architecture/erd.md`: `c99049df0ce0e9288784f3b75ea9ae02afc1be911120953502791092bc0221d0`
- `docs/architecture/prd-compliance.md`: `b12239baaff72af269b3c0c256ea545396c93a60a2e4450b6839e4ba903b5587`
- `docs/architecture/security-architecture.md`: `35881bb328977e0d4df3f628e2a9819f9acc2d3642c43b90aae21dffef3e46d8`
- `docs/architecture/system-architecture.md`: `173ec476ff5465929ca2be769eb9cff090d8b0806edde30c1cf0bdeb3bde6d7e`
- `docs/architecture/sms-provider-design.md`: `362ae5b8243d2277d54016a8439203d90ea4fcc99f7f77a9a6f2b7b24ed40276`
- `docs/implementation/m1-execution-plan.md`: `1aab443c47152f4f649ab095f8b793ea7353b9429eebad2d267437d7e9156ce1`
- `docs/implementation/runbooks/m1.6-sms-worker.md`: `d71cd5d55b79a658c88924753238247252cd980e6bb211d970d1531bd9630685`

## 12. SHA-256 of protected files

- `tests/architecture/postgresql-privileges/results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
- `tests/architecture/postgresql-privileges/results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`

Required initial values:
- `results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
- `results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`

Both protected hashes match the initial values exactly.

## 13. Scope and no commit/push/PR/merge

- Source/config/dependency/test diff check (`apps/`, `packages/`, `migrations/`): `(empty)`
- `docs/audits/` status: `?? docs/audits/`
- Staged files: `(none)`
- HEAD remains `d6a85d18ae9404306b63f313bdfee7a72c146f0b`; no commit was created.
- Remote feature branch: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`.
- Remote `main`: `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`.
- No branch switch, checkout, reset, rebase, stash, clean, stage, commit, push, PR, or merge occurred.
- `ehssanehs/Gpt` was not modified.
