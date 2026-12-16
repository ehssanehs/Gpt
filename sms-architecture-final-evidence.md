# SMS Architecture — Final Evidence Package

Generated: 2026-12-16 19:16:08 UTC
Repository: `/root/beauty-platform`
Purpose: independent evidence package for final SMS documentation review.
Scope: documentation and evidence only. No project files were modified by this mission.

## 1. Branch and HEAD

- Branch: `feat/m1.10.1-step3.7-a-sms-ui`
- HEAD: `d6a85d18ae9404306b63f313bdfee7a72c146f0b`
- Tree: `fbd9eb4de92499777eadde032f729074685089b8`
- Working tree status:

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

- Staged files (`git diff --cached --name-only`): `(none)`

## 2. `origin/main`

- Actual `origin/main`: `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`
- `origin/main` commit message: `Merge pull request #53 from ehssanehs/feat/m1.10.1-step3.7-a-sms-ui`
- Remote branch references:

```text
d6a85d18ae9404306b63f313bdfee7a72c146f0b	refs/heads/feat/m1.10.1-step3.7-a-sms-ui
4f0b5e92064bf509a728b74b24ff8952a5e53a4d	refs/heads/main
```

- The previously supplied SHA `4f0b5e92064bf509a728b74bbcb0b1182c7e4eb7` does not match the actual remote SHA above.

## 3. Ahead/Behind

`git rev-list --left-right --count HEAD...origin/main`:

```text
0	1
```

Interpretation: HEAD is 0 commits ahead and 1 commit behind `origin/main`; both trees are `fbd9eb4de92499777eadde032f729074685089b8`.

## 4. Changed files

Tracked files changed relative to `origin/main` (includes pre-existing protected harness changes):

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

New untracked SMS design document:

- `docs/architecture/sms-provider-design.md`

Changed documentation files in this SMS scope (10 tracked + 1 new):

- `docs/architecture/README.md`
- `docs/architecture/api-design.md`
- `docs/architecture/architecture-decisions.md`
- `docs/architecture/database-design.md`
- `docs/architecture/erd.md`
- `docs/architecture/prd-compliance.md`
- `docs/architecture/security-architecture.md`
- `docs/architecture/system-architecture.md`
- `docs/architecture/sms-provider-design.md`
- `docs/implementation/m1-execution-plan.md`
- `docs/implementation/runbooks/m1.6-sms-worker.md`

Protected files were excluded from the documentation diff and are listed separately in §9.

## 5. Full documentation diff vs `origin/main`

The new file `docs/architecture/sms-provider-design.md` is untracked and does not appear in `git diff`; its complete content follows in §6. The protected harness JSON files are excluded from this diff.

~~~~diff
diff --git a/docs/architecture/README.md b/docs/architecture/README.md
index a97dc53..9be526a 100644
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
+| sms-provider-design.md | 1.1 | **Proposed Architecture Design for M1.11** — documentation prepared; pending final Product Owner approval; documentation only, not implementation authorization |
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
index 1ee858b..9d12b70 100644
--- a/docs/architecture/database-design.md
+++ b/docs/architecture/database-design.md
@@ -14,7 +14,7 @@
 
 | Database | Count | Contents | Owner |
 | --- | --- | --- | --- |
-| **Central** (`bp_central`) | 1 | tenants, clusters, identity, memberships, billing, SMS providers, platform settings, backup status, support grants, platform audit | Control Plane |
+| **Central** (`bp_central`) | 1 | tenants, clusters, identity, memberships, billing, SMS providers/sender lines/credit ledger/balance snapshots/test runs, platform OTP, platform settings, backup status, support grants, platform audit | Control Plane |
 | **Tenant** (`bp_t_<shortid>`) | N | customers, custom fields, sessions, photos, services, appointments, payments, expenses, SMS, campaigns, loyalty, retention, employees, roles, audit | Tenant Plane |
 
 **Hard rules**
@@ -284,21 +284,100 @@ CREATE TYPE invoice_status AS ENUM ('draft','open','paid','void','uncollectible'
 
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
 
-Indexes: `INDEX (tenant_id, created_at DESC)`, `UNIQUE (ref_type, ref_id) WHERE ref_type = 'sms_message'`.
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
+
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
+| `parent_entry_id` | `uuid` | NULL, FK → `sms_credit_ledger.id` ON DELETE RESTRICT | required for refund/reversal; original entry |
+| `created_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | |
+| `created_at` | `timestamptz` | NOT NULL | |
+
+```sql
+CREATE TYPE sms_credit_entry_type AS ENUM (
+  'grant','reserve','confirm','settle','release','refund','reversal','adjustment'
+);
+```
+
+`ref_type` and `ref_id` are **not** unique: one SMS message may have multiple
+independent ledger operations (reserve, confirm, settle, release, refund,
+reversal). Each operation has its own caller-derived `idempotency_key`; the
+unique key on `idempotency_key` is the operation identity, not the message id.
+A `confirm` entry has zero deltas, records the idempotent reservation
+confirmation, and does not create credit.
+
+Refund and reversal entries must set `parent_entry_id` to their original
+settled/reserve entry; they must not self-reference and must not exceed that
+entry's still-outstanding units after earlier refunds/reversals. The sum is
+checked in the same account-lock transaction. Additional refunds/reversals are
+allowed only as distinct valid operations with distinct keys; the same key is a
+no-op. Duplicate, self-referential, or over-amount operations must never create
+credit.
+
+Indexes: `INDEX (tenant_id, created_at DESC)`, `INDEX (ref_type, ref_id, entry_type)`, `UNIQUE (idempotency_key)`. The tenant ledger reference is a tenant-side reference only; provider statement references are stored separately on the provider/reconciliation record.
+
+The ledger is immutable and append-only. Account and ledger changes occur in one
+local transaction with `SELECT ... FOR UPDATE`; a unique constraint on
+`idempotency_key` prevents replayed operations from changing the balance again.
+Delta signs are checked in the same transaction (grant: available +; reserve:
+available − / reserved +; settle: reserved − / consumed +; release: reserved − /
+available +; refund/reversal: consumed − / available +), and the post-balances
+must remain non-negative.
 
 ---
 
@@ -392,21 +471,103 @@ Seeded keys: `default_timezone`, `default_currency`, `trial_days`, `max_upload_m
 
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
 | `is_active` | `boolean` | NOT NULL DEFAULT true | |
-| `priority` | `int` | NOT NULL DEFAULT 100 | failover order |
-| `cost_per_sms` | `int` | NOT NULL DEFAULT 1 | credits |
+| `priority` | `int` | NOT NULL DEFAULT 100 | provider ordering, not sender-line fallback |
+| `country_codes` | `text[]` | NOT NULL DEFAULT `'{}'` | empty means unconfigured |
+| `metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | non-secret provider metadata |
 | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
-**Never** store provider credentials in plaintext. `config_enc` is AES-256-GCM with a KMS-wrapped key.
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
+| `is_active` | `boolean` | NOT NULL DEFAULT true | |
+| `priority` | `int` | NOT NULL DEFAULT 100 | routing preference within purpose |
+| `allow_failover` | `boolean` | NOT NULL DEFAULT false | must be explicitly authorized |
+| `supports_otp` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_free_text` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_template_pattern` | `boolean` | NULL | UNVERIFIED until panel/practical test |
+| `supports_delivery_report` | `boolean` | NULL | UNVERIFIED until confirmed |
+| `limits` | `jsonb` | NOT NULL DEFAULT `'{}'` | rate/send-window metadata |
+| `metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
+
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
 
@@ -495,6 +656,29 @@ CREATE TYPE data_request_type   AS ENUM ('export','deletion');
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
@@ -524,7 +708,7 @@ Identical schema in every tenant database. No `tenant_id` column anywhere.
 | `booking_policy` | `jsonb` | NOT NULL DEFAULT `'{}'` | `{lead_time_hours, cancel_window_hours, deposit_required, deposit_percent, max_advance_days}` |
 | `phone_unique` | `boolean` | NOT NULL DEFAULT true | **PRD §6** |
 | `allow_credit` | `boolean` | NOT NULL DEFAULT false | |
-| `sms_sender` | `text` | NULL | |
+| `sms_sender` | `text` | NULL | legacy display/default label; not the routing authority (see `sms_sender_lines`) |
 | `retention_days` | `int` | NOT NULL DEFAULT 30 | |
 | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
@@ -1252,15 +1436,22 @@ Constraint: `UNIQUE (session_id, employee_id)`.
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
@@ -1273,23 +1464,51 @@ CREATE TYPE sms_category AS ENUM ('transactional','marketing');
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
+| `dispatch_state` | `sms_dispatch_state` | NOT NULL DEFAULT `'queued'` | internal dispatch state |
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
-| `created_at` | `timestamptz` | NOT NULL | |
+| `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 
 ```sql
-CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked');
+CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
+CREATE TYPE sms_dispatch_state AS ENUM (
+  'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
+);
 ```
 
-Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`.
+`sms_status` is the message delivery/lifecycle status; `sms_dispatch_state` is
+the per-attempt dispatch lifecycle. `ambiguous` maps to message status
+`unknown`; `config_error` means no provider call was made and the message is not
+sent (error code recorded, no normal retry). `not_dispatched` is an adapter result
+proven non-dispatched, not a configuration or validation error. Only the Worker
+may set dispatch states after the message is queued; the Delivery Poller updates
+delivery status and reconciliation may resolve `unknown` only with recorded
+evidence.
+
+Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
+`300`, and `500` remain UNVERIFIED for terminality and must not be mapped
+automatically to `failed`; a delivery-query failure must not change the previous
+`status`. `unknown` is not auto-retried or auto-resent.
+
+Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
 
 ---
 
diff --git a/docs/architecture/erd.md b/docs/architecture/erd.md
index 60f5433..9227ea7 100644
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
@@ -37,6 +39,14 @@ erDiagram
     USERS ||--o{ TENANTS : "owns"
     USERS ||--o{ SUPPORT_ACCESS_GRANTS : "admin"
 
+    SMS_PROVIDERS ||--o{ SMS_SENDER_LINES : "operates"
+    SMS_PROVIDERS ||--o{ SMS_PROVIDER_BALANCE_SNAPSHOTS : "observes"
+    SMS_PROVIDERS ||--o{ SMS_PROVIDER_TEST_RUNS : "tests"
+    USERS ||--o{ SMS_PROVIDER_TEST_RUNS : "requests"
+    SMS_PROVIDERS ||--o{ SMS_CREDIT_RESERVATIONS : "used by"
+    SMS_CREDIT_ACCOUNTS ||--o{ SMS_CREDIT_RESERVATIONS : "reserves"
+    SMS_CREDIT_ACCOUNTS ||--o{ SMS_CREDIT_LEDGER : "records"
+
     PLANS ||--o{ TENANTS : "subscribed to"
     PLANS ||--o{ SUBSCRIPTIONS : "defines"
 
@@ -183,14 +193,47 @@ erDiagram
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
+        uuid parent_entry_id FK "refund/reversal parent"
         uuid created_by FK
         timestamptz created_at
     }
@@ -200,10 +243,74 @@ erDiagram
         text code UK
         text name
         text adapter
-        bytea config_enc
+        text credentials_ref
+        bytea config_enc "nullable"
+        boolean is_active
+        int priority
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
         boolean is_active
         int priority
-        int cost_per_sms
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
@@ -730,6 +837,7 @@ erDiagram
         text body
         text_array variables
         sms_category category
+        sms_purpose purpose
         boolean is_active
     }
 
@@ -739,16 +847,29 @@ erDiagram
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
index 2947a44..907c0a8 100644
--- a/docs/architecture/system-architecture.md
+++ b/docs/architecture/system-architecture.md
@@ -351,7 +351,7 @@ POST /api/v1/auth/refresh  (cookie: rt)
 - Password: Argon2id (m=64MB, t=3, p=1). Minimum 10 chars, checked against a breached-password list.
 - Rate limit: 5 attempts / 15 min per identifier + per IP; exponential backoff; CAPTCHA after 3 failures.
 - Optional TOTP MFA for `owner`/`manager` roles.
-- OTP login via SMS is supported for staff (see §9) but **not** for platform admins.
+- OTP login via SMS is supported for staff but is an independent Platform Auth path (see §9 and [sms-provider-design.md](sms-provider-design.md)); it is **not** available to platform admins and does not use tenant SMS credit.
 
 ### 6.4 Logout & revocation
 
@@ -435,39 +435,67 @@ s3://bp-<env>-media/
 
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
+    → record dispatching durably → provider.send()
+    → accepted: settle credit; rejected: defer/release; ambiguous: unknown_hold; config_error: release/no send
+Delivery poller → provider delivery query → update only on confirmed status
+Balance poller → provider account balance snapshot
 ```
 
+The control-plane and tenant databases do not share an atomic transaction. The credit operation is a recoverable saga with idempotent reserve/confirm/settle/release/refund/reversal steps. The Worker records `dispatching` before the network call; a crash after that point is reconciled as `unknown`, not retried automatically.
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
+
+### 9.4 Delivery status
+
+Delivery is polled by a scheduled Worker task; no provider callback is assumed in v1. Only provider code `1` maps to `delivered`. Intermediate codes never become `delivered`; query errors leave the previous state unchanged. Codes `2`, `3`, `5`, `16`, `35`, `300`, and `500` remain UNVERIFIED for terminality and must not be mapped automatically to `failed`; code `100` is likewise handled conservatively. No delivery status alone authorizes an automatic resend.
 
 ---
 
@@ -478,7 +506,8 @@ Webhook → update status=delivered|failed, error code
 | Queue | Concurrency | Purpose |
 | --- | --- | --- |
 | `provisioning` | 2 | tenant DB creation, migration, rollback |
-| `sms` | 20 | outbound SMS |
+| `sms-send` | 2 (current Worker default; future target not approved) | outbound tenant SMS (job `sms.send`) |
+| `otp-send` | — (Proposed; not implemented/configured) | Platform Auth OTP dispatch (independent lifecycle) |
 | `media` | 8 | thumbnails, EXIF strip, virus scan |
 | `reports` | 4 | heavy aggregates, XLSX/PDF export |
 | `billing` | 2 | invoice generation, dunning, subscription renewal |
@@ -486,6 +515,12 @@ Webhook → update status=delivered|failed, error code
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
@@ -603,7 +638,7 @@ Resolved by PRD v1.0: multi-branch (schema-ready, UI Phase 3), login identifier
 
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
**Version:** 1.1 — includes final review corrections for ledger operations, dispatch/error semantics, credential isolation, reconciliation persistence, and documentation consistency.

Related documents: [system-architecture.md](system-architecture.md) §9, [api-design.md](api-design.md) §10/§22, [database-design.md](database-design.md) §2.10/§2.16/§2.21/§3.27/§3.28, [security-architecture.md](security-architecture.md) §10.1, [ADR-008](adr/ADR-008-outbox-bullmq.md).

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

Dispatch state and delivery/message status are separate. `sms_messages.status` is the message delivery/lifecycle status (`queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`). `sms_messages.dispatch_state` is the provider-dispatch lifecycle proposed in [database-design.md](database-design.md) §3.28:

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

A refund or reversal must reference its original settled/reserve entry via `parentEntryId`, must not reference itself, and must not exceed the outstanding amount of that entry after previously applied refunds/reversals. These totals are checked inside the same account row-lock transaction. A second refund/reversal is allowed only as a distinct valid operation with its own key; an operation repeated with the same key is a no-op. The ledger must never create credit through duplicate, self-referential, or over-amount operations.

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
- [database-design.md](database-design.md) §2.10, §2.16, §2.21, §3.27, §3.28 — credit accounts/reservations/ledger, provider account/sender lines, balance snapshots, provider test runs, Platform OTP challenges, message/template fields, and `sms_status`.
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

## 7. Line-numbered evidence

### 7.1 Credit Ledger

#### 7.1.1 Main design — Credit Ledger and Saga

Lines in `docs/architecture/sms-provider-design.md` 148–193:

~~~~text
 148 | ## 5. Credit Ledger and Recoverable Saga
 149 | 
 150 | ### 5.1 Separate credits
 151 | 
 152 | Provider account balance and tenant-owned credit are independent. The provider balance is observed through the provider account and stored as a timestamped snapshot in `sms_provider_balance_snapshots` (provider account, amount, unit, fetched time, validity time, query status, source); it is never used as a tenant balance or as authoritative tenant credit. Tenant credit is held in an append-only local ledger.
 153 | 
 154 | ### 5.2 Account and ledger
 155 | 
 156 | Each tenant account carries:
 157 | 
 158 | - `availableUnits`
 159 | - `reservedUnits`
 160 | - `consumedUnits`
 161 | - `version`
 162 | - `updatedAt`
 163 | 
 164 | All units are non-negative. Ledger entries are immutable and append-only, with an entry type (`grant`, `reserve`, `confirm`, `settle`, `release`, `refund`, `reversal`, `adjustment`), deltas, resulting balances, a unique `idempotencyKey`, the message/reservation reference, and timestamps. Account and ledger changes occur in one local transaction with a row lock; a unique constraint prevents duplicate idempotency keys.
 165 | 
 166 | The message reference is not unique in the ledger: one message may have separate Reserve, Confirm, Settle, Release, Refund, and Reversal operations. Each operation has its own caller-derived `idempotencyKey`; the unique key is the operation identity, not the message id. `Confirm` is represented as an idempotent zero-delta ledger transition (and reservation status acquisition); it does not create credit.
 167 | 
 168 | ### 5.3 Operations
 169 | 
 170 | Reserve, confirm, settle, release, refund, and reversal are idempotent. Repeating an operation with the same key must not change balances or append another ledger entry. Concurrent reserves must not drive `availableUnits` below zero. Reservation state transitions use the previous-state condition and concurrency control.
 171 | 
 172 | A refund or reversal must reference its original settled/reserve entry via `parentEntryId`, must not reference itself, and must not exceed the outstanding amount of that entry after previously applied refunds/reversals. These totals are checked inside the same account row-lock transaction. A second refund/reversal is allowed only as a distinct valid operation with its own key; an operation repeated with the same key is a no-op. The ledger must never create credit through duplicate, self-referential, or over-amount operations.
 173 | 
 174 | ### 5.4 Recoverable saga
 175 | 
 176 | The control-plane database and a tenant database do not share an atomic transaction. The flow therefore uses a recoverable saga, not a distributed transaction:
 177 | 
 178 | 1. Reserve credit in the control plane with an idempotency key.
 179 | 2. Create the tenant message/outbox record and link it to the reservation.
 180 | 3. Confirm the reservation after the message/outbox write.
 181 | 4. Worker rechecks consent, line, and reservation; performs the provider call.
 182 | 5. Settle or release according to the provider result; `unknown` becomes an `unknown_hold`.
 183 | 
 184 | Every crash point must be recoverable by replaying the idempotent step. The Worker records `dispatching` durably before the network call. A crash after that point is ambiguous and must not cause automatic retry.
 185 | 
 186 | ### 5.5 Orphan sweeper
 187 | 
 188 | A sweeper must not release a reservation solely because a TTL elapsed. Before release it must inspect the tenant message, the outbox and its state, the dispatch state, and whether the message entered `dispatching` or `ambiguous`; it must also ensure no provider call can still be in flight. If dispatch is possible, the reservation moves to `unknown_hold` rather than being released.
 189 | 
 190 | ### 5.6 Multi-segment cost
 191 | 
 192 | Reserve is based on the estimated segment count; settle uses the actual segment count. Segments, credit units, provider cost/currency, and the provider-side statement reference are stored for reconciliation. The provider statement reference is a provider statement identifier on the provider/reconciliation records (`sms_messages.provider_statement_ref` per message; `sms_provider_balance_snapshots.provider_statement_ref` for account-level statements), separate from the tenant ledger reference (`sms_credit_ledger.ref_type`/`ref_id`); it is used only to compare provider-reported consumption/cost with the tenant ledger and provider balance snapshot. Pricing and unit mapping are not inferred here; they remain Product Owner decisions.
 193 | 
~~~~

#### 7.1.2 Database design — accounts, reservations, ledger, keys and constraints

Lines in `docs/architecture/database-design.md` 287–383:

~~~~text
 287 | ### 2.10 `sms_credit_accounts`, `sms_credit_reservations`, `sms_credit_ledger`
 288 | 
 289 | Provider account credit is observed separately through the provider account and is
 290 | never the tenant balance. These three tables implement tenant-owned credit. The
 291 | unit is a Product Owner decision and has no hard-coded default in the schema.
 292 | 
 293 | #### 2.10.1 `sms_credit_accounts`
 294 | 
 295 | | Column | Type | Constraints | Notes |
 296 | | --- | --- | --- | --- |
 297 | | `tenant_id` | `uuid` | PK, FK → `tenants.id` ON DELETE CASCADE | one account per tenant |
 298 | | `unit` | `text` | NOT NULL | Product Owner decision; no implicit default |
 299 | | `available_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | |
 300 | | `reserved_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | |
 301 | | `consumed_units` | `bigint` | NOT NULL DEFAULT 0, CHECK ≥ 0 | aggregate value |
 302 | | `version` | `bigint` | NOT NULL DEFAULT 0 | optimistic/concurrency control |
 303 | | `updated_at` | `timestamptz` | NOT NULL | |
 304 | 
 305 | #### 2.10.2 `sms_credit_reservations`
 306 | 
 307 | | Column | Type | Constraints | Notes |
 308 | | --- | --- | --- | --- |
 309 | | `id` | `uuid` | PK | |
 310 | | `tenant_id` | `uuid` | NOT NULL, FK → `sms_credit_accounts.tenant_id` ON DELETE CASCADE | |
 311 | | `message_id` | `uuid` | NOT NULL | logical tenant message reference |
 312 | | `provider_account_id` | `uuid` | NULL, FK → `sms_providers.id` ON DELETE SET NULL | |
 313 | | `reserved_units` | `bigint` | NOT NULL, CHECK > 0 | estimated segments |
 314 | | `settled_units` | `bigint` | NULL, CHECK ≥ 0 | actual segments |
 315 | | `confirmed_at` | `timestamptz` | NULL | set by idempotent Confirm |
 316 | | `status` | `sms_credit_reservation_status` | NOT NULL | |
 317 | | `idempotency_key` | `text` | NOT NULL, UNIQUE | stable operation key |
 318 | | `unknown_reason` | `text` | NULL | dispatch ambiguity reason |
 319 | | `expires_at` | `timestamptz` | NULL | sweeper review threshold, not automatic release |
 320 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
 321 | 
 322 | ```sql
 323 | CREATE TYPE sms_credit_reservation_status AS ENUM (
 324 |   'reserved_pending_message','reserved','settled','released','refunded','unknown_hold'
 325 | );
 326 | ```
 327 | 
 328 | Indexes: `UNIQUE (tenant_id, message_id)`, `INDEX (status, expires_at)`.
 329 | 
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
 347 | | `parent_entry_id` | `uuid` | NULL, FK → `sms_credit_ledger.id` ON DELETE RESTRICT | required for refund/reversal; original entry |
 348 | | `created_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | |
 349 | | `created_at` | `timestamptz` | NOT NULL | |
 350 | 
 351 | ```sql
 352 | CREATE TYPE sms_credit_entry_type AS ENUM (
 353 |   'grant','reserve','confirm','settle','release','refund','reversal','adjustment'
 354 | );
 355 | ```
 356 | 
 357 | `ref_type` and `ref_id` are **not** unique: one SMS message may have multiple
 358 | independent ledger operations (reserve, confirm, settle, release, refund,
 359 | reversal). Each operation has its own caller-derived `idempotency_key`; the
 360 | unique key on `idempotency_key` is the operation identity, not the message id.
 361 | A `confirm` entry has zero deltas, records the idempotent reservation
 362 | confirmation, and does not create credit.
 363 | 
 364 | Refund and reversal entries must set `parent_entry_id` to their original
 365 | settled/reserve entry; they must not self-reference and must not exceed that
 366 | entry's still-outstanding units after earlier refunds/reversals. The sum is
 367 | checked in the same account-lock transaction. Additional refunds/reversals are
 368 | allowed only as distinct valid operations with distinct keys; the same key is a
 369 | no-op. Duplicate, self-referential, or over-amount operations must never create
 370 | credit.
 371 | 
 372 | Indexes: `INDEX (tenant_id, created_at DESC)`, `INDEX (ref_type, ref_id, entry_type)`, `UNIQUE (idempotency_key)`. The tenant ledger reference is a tenant-side reference only; provider statement references are stored separately on the provider/reconciliation record.
 373 | 
 374 | The ledger is immutable and append-only. Account and ledger changes occur in one
 375 | local transaction with `SELECT ... FOR UPDATE`; a unique constraint on
 376 | `idempotency_key` prevents replayed operations from changing the balance again.
 377 | Delta signs are checked in the same transaction (grant: available +; reserve:
 378 | available − / reserved +; settle: reserved − / consumed +; release: reserved − /
 379 | available +; refund/reversal: consumed − / available +), and the post-balances
 380 | must remain non-negative.
 381 | 
 382 | ---
 383 | 
~~~~

This includes Entry Types, `idempotency_key`, `parent_entry_id`, Refund/Reversal rules,
balance delta signs, Reserve/Confirm/Settle/Release operations, and the multiple-entry
per-message explanation. The old `UNIQUE (ref_type, ref_id) WHERE ref_type = 'sms_message'`
constraint is no longer present.

#### 7.1.3 How one SMS message has multiple valid ledger entries

The unique key is `sms_credit_ledger.idempotency_key`; `ref_type`/`ref_id` are not unique.
An example operation chain for one message is:

- `reserve` with unique key `sms:<tenant>:msg-1:reserve` — available −1 / reserved +1
- `confirm` with key `sms:<tenant>:msg-1:confirm` — zero deltas; reservation `confirmed_at`
- `settle` with key `sms:<tenant>:msg-1:settle` — reserved −actual / consumed +actual
- if needed, `release` with key `sms:<tenant>:msg-1:release` — reserved − / available +
- if needed, `refund`/`reversal` with their own keys and `parent_entry_id` pointing to the original entry

Identity is the operation key, not the message id; refund/reversal amount and parent rules
are checked in the same account row-lock transaction.

### 7.2 Provider Error Model

Lines in `docs/architecture/sms-provider-design.md` 28–85:

~~~~text
  28 | ## 2. Provider Contract and Dispatch Classes
  29 | 
  30 | The provider boundary must distinguish whether a request may have reached the provider. A transport error is not by itself proof of rejection.
  31 | 
  32 | ### 2.1 Dispatch classes
  33 | 
  34 | 1. **Definitely Not Dispatched** — the request body was not sent to the provider. This is provable only for transport failures before the request body is written: DNS failure before connection, TCP connection refused before writing, TLS handshake failure before the HTTP body, or another transport failure that proves the body was not sent. A `not_dispatched` result must carry `retryable` according to the error type and retry policy; an unknown error must not be placed in this class. Local validation inside the adapter, missing credential, or provider configuration errors detected before dispatch are `config_error`; consent, credit, or template validation performed before the adapter is a service error outside `SmsProviderResult`.
  35 | 2. **Definitive Rejection** — the provider returned a valid, attributable response envelope with a known error. The adapter reports a rejection; the Worker may fail or defer according to policy and the operational error class. `retryAfterSeconds`, when present, is only a suggested retry time and is not by itself permission to retry.
  36 | 3. **Ambiguous Dispatch** — the provider may have dispatched or processed the request, but the outcome is not certain: timeout, connection reset, HTTP 5xx after dispatch, proxy/gateway error without attributable provider evidence, or malformed response. The message becomes `unknown`; automatic retry is forbidden; the credit reservation remains held (`unknown_hold`) until reconciliation.
  37 | 
  38 | ### 2.2 Provider result
  39 | 
  40 | ```ts
  41 | type SmsProviderResult =
  42 |   | { kind: 'accepted'; providerMessageId: string }
  43 |   | { kind: 'not_dispatched'; code: string; retryable: boolean }
  44 |   | { kind: 'rejected'; code: string; retryAfterSeconds?: number }
  45 |   | { kind: 'ambiguous'; code: string }
  46 |   | { kind: 'config_error'; code: string };
  47 | ```
  48 | 
  49 | Rules:
  50 | 
  51 | - `not_dispatched` is allowed only where non-dispatch is demonstrable with reliable evidence; its `retryable` value follows the error type and retry policy.
  52 | - `rejected` is allowed only for a valid provider response attributable to the provider. `retryAfterSeconds` is a suggestion only; retry requires policy and operational classification.
  53 | - `ambiguous` is used whenever acceptance or processing is uncertain; no automatic retry is allowed and the reservation stays held until reconciliation.
  54 | - `config_error` covers credential, settings, configuration, or local validation problems detected before dispatch. It is distinct from `not_dispatched`, must not enter normal send retry, and requires a configuration fix or operational intervention.
  55 | - `retryable` is a field of `not_dispatched` and is true only for demonstrable non-dispatch under policy. A `rejected` operational error may be deferred/retried only when policy classifies it retryable and `retryAfterSeconds` (if present) is satisfied; it has no separate `retryable` field in the union.
  56 | - HTTP 4xx or 5xx alone does not prove the request was received or rejected. Proxy, gateway, timeout, reset, and malformed-response cases default to `ambiguous` unless evidence proves otherwise.
  57 | - Provider idempotency is not assumed. No exactly-once delivery claim is made.
  58 | 
  59 | ### 2.3 Internal dispatch state and message status
  60 | 
  61 | Dispatch state and delivery/message status are separate. `sms_messages.status` is the message delivery/lifecycle status (`queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`). `sms_messages.dispatch_state` is the provider-dispatch lifecycle proposed in [database-design.md](database-design.md) §3.28:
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
~~~~

System architecture alignment, lines 441–466 and 485–488:

~~~~text
 441 | 
 442 | The first provider is Melipayamak (National SMS), using the classic REST API. SOAP and the console Auth-Token API are not selected for v1. The adapter is isolated from the API process; the real provider credential belongs only to the Worker.
 443 | 
 444 | ```ts
 445 | type SmsProviderResult =
 446 |   | { kind: 'accepted'; providerMessageId: string }
 447 |   | { kind: 'not_dispatched'; code: string; retryable: boolean }
 448 |   | { kind: 'rejected'; code: string; retryAfterSeconds?: number }
 449 |   | { kind: 'ambiguous'; code: string }
 450 |   | { kind: 'config_error'; code: string };
 451 | 
 452 | interface SmsProvider {
 453 |   send(request: SmsSendRequest): Promise<SmsProviderResult>;
 454 |   getDeliveries(providerMessageIds: string[]): Promise<DeliveryResult[]>;
 455 |   getAccountBalance(): Promise<BalanceSnapshot>;
 456 | }
 457 | ```
 458 | 
 459 | Dispatch classes are separate:
 460 | 
 461 | - **Definitely Not Dispatched:** reliable evidence proves the request body was not sent (for example DNS/TCP/TLS failure before writing); `retryable` follows error type and policy, and an unknown error must not be placed in this class.
 462 | - **Definitive Rejection:** a valid, attributable provider response rejects the request; `retryAfterSeconds` is a suggestion only, not permission to retry.
 463 | - **Ambiguous Dispatch:** timeout, reset, post-dispatch 5xx, proxy/gateway error without attributable provider evidence, or malformed response. The message becomes `unknown`; automatic retry is forbidden and the reservation remains held until reconciliation.
 464 | - `config_error`: credential, configuration, local validation, or missing sender-line/config failure before dispatch; no provider call is made. It is distinct from `not_dispatched`, must not enter normal send retry, and needs a configuration/operational fix.
 465 | 
 466 | HTTP 4xx/5xx alone does not prove acceptance or rejection. Provider idempotency is not assumed and no exactly-once claim is made. Provider acceptance, network dispatch, and handset delivery remain distinct stages.
~~~~

~~~~text
 485 | ### 9.3 Rules
 486 | 
 487 | - **Idempotency:** the outbox/job identity and ledger idempotency keys prevent duplicate local processing. Provider idempotency is not assumed.
 488 | - **Retries:** limited retry is allowed only for `not_dispatched` with `retryable: true`, or a valid operational rejection explicitly classified as retryable by policy. `retryAfterSeconds` is only a suggestion; `config_error` never enters normal retry; ambiguous dispatch never retries automatically.
~~~~

The five result kinds are exactly `accepted`, `not_dispatched`, `rejected`, `ambiguous`, and
`config_error`. The `config_error` paragraph explicitly says it is distinct from
`not_dispatched`, must not enter normal send retry, and requires a configuration or
operational fix.

### 7.3 Dispatch State and Crash/Unknown Recovery

Lines in `docs/architecture/sms-provider-design.md` 59–85:

~~~~text
  59 | ### 2.3 Internal dispatch state and message status
  60 | 
  61 | Dispatch state and delivery/message status are separate. `sms_messages.status` is the message delivery/lifecycle status (`queued`, `sent`, `delivered`, `failed`, `blocked`, `unknown`). `sms_messages.dispatch_state` is the provider-dispatch lifecycle proposed in [database-design.md](database-design.md) §3.28:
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
~~~~

Database status/dispatch-state definition, lines 1459–1514:

~~~~text
1459 | ### 3.28 `sms_messages`
1460 | 
1461 | | Column | Type | Constraints | Notes |
1462 | | --- | --- | --- | --- |
1463 | | `id` | `uuid` | PK | |
1464 | | `customer_id` | `uuid` | NULL, FK → `customers.id` ON DELETE SET NULL | |
1465 | | `template_id` | `uuid` | NULL, FK → `sms_templates.id` ON DELETE SET NULL | |
1466 | | `campaign_id` | `uuid` | NULL, FK → `campaigns.id` ON DELETE SET NULL | |
1467 | | `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
1468 | | `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
1469 | | `to_phone` | `text` | NOT NULL | |
1470 | | `body` | `text` | NOT NULL | |
1471 | | `status` | `sms_status` | NOT NULL DEFAULT `'queued'` | delivery state |
1472 | | `dispatch_state` | `sms_dispatch_state` | NOT NULL DEFAULT `'queued'` | internal dispatch state |
1473 | | `sender_line_id` | `uuid` | NULL | logical control-plane sender-line reference |
1474 | | `segments` | `smallint` | NULL | actual segment count |
1475 | | `credit_units` | `bigint` | NULL | actual tenant-credit units |
1476 | | `credit_reservation_id` | `uuid` | NULL | logical reservation reference |
1477 | | `provider` | `text` | NULL | |
1478 | | `provider_message_id` | `text` | NULL | |
1479 | | `error_code` | `text` | NULL | |
1480 | | `provider_cost_amount` | `numeric(18,4)` | NULL | provider cost, if supplied |
1481 | | `provider_cost_currency` | `char(3)` | NULL | |
1482 | | `provider_statement_ref` | `text` | NULL | provider-side statement reference; not tenant ledger `ref_id` |
1483 | | `dispatch_attempted_at` | `timestamptz` | NULL | recorded before network call |
1484 | | `delivery_checked_at` | `timestamptz` | NULL | last delivery poll |
1485 | | `unknown_reason` | `text` | NULL | ambiguity/reconciliation reason |
1486 | | `sent_at` / `delivered_at` | `timestamptz` | NULL | |
1487 | | `created_by` | `uuid` | NULL | logical |
1488 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
1489 | 
1490 | ```sql
1491 | CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
1492 | CREATE TYPE sms_dispatch_state AS ENUM (
1493 |   'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
1494 | );
1495 | ```
1496 | 
1497 | `sms_status` is the message delivery/lifecycle status; `sms_dispatch_state` is
1498 | the per-attempt dispatch lifecycle. `ambiguous` maps to message status
1499 | `unknown`; `config_error` means no provider call was made and the message is not
1500 | sent (error code recorded, no normal retry). `not_dispatched` is an adapter result
1501 | proven non-dispatched, not a configuration or validation error. Only the Worker
1502 | may set dispatch states after the message is queued; the Delivery Poller updates
1503 | delivery status and reconciliation may resolve `unknown` only with recorded
1504 | evidence.
1505 | 
1506 | Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
1507 | `300`, and `500` remain UNVERIFIED for terminality and must not be mapped
1508 | automatically to `failed`; a delivery-query failure must not change the previous
1509 | `status`. `unknown` is not auto-retried or auto-resent.
1510 | 
1511 | Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
1512 | 
1513 | ---
1514 | 
~~~~

System send pipeline and delivery/security rules, lines 468–498:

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
 477 |     → record dispatching durably → provider.send()
 478 |     → accepted: settle credit; rejected: defer/release; ambiguous: unknown_hold; config_error: release/no send
 479 | Delivery poller → provider delivery query → update only on confirmed status
 480 | Balance poller → provider account balance snapshot
 481 | ```
 482 | 
 483 | The control-plane and tenant databases do not share an atomic transaction. The credit operation is a recoverable saga with idempotent reserve/confirm/settle/release/refund/reversal steps. The Worker records `dispatching` before the network call; a crash after that point is reconciled as `unknown`, not retried automatically.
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
 495 | 
 496 | ### 9.4 Delivery status
 497 | 
 498 | Delivery is polled by a scheduled Worker task; no provider callback is assumed in v1. Only provider code `1` maps to `delivered`. Intermediate codes never become `delivered`; query errors leave the previous state unchanged. Codes `2`, `3`, `5`, `16`, `35`, `300`, and `500` remain UNVERIFIED for terminality and must not be mapped automatically to `failed`; code `100` is likewise handled conservatively. No delivery status alone authorizes an automatic resend.
~~~~

### 7.4 Credential Isolation

Main design, lines 198–208:

~~~~text
 198 | ## 7. Credential and Provider Security
 199 | 
 200 | - The real provider credential exists only in the Worker's secret configuration.
 201 | - The API process, tenant databases, and normal platform queries never receive provider credentials.
 202 | - For the pilot, environment variables or deployment secret injection are sufficient. A managed secret manager/KMS integration is planned for production hardening.
 203 | - Provider configuration and sender-line changes are platform-admin actions with audit.
 204 | - Provider test operations are executed by the Worker, not by the API: the API records a pending test run and returns its identifier; the Worker performs the check and stores a redacted result. No credential appears in the request, response, log, or audit event.
 205 | - Provider balance reads return the latest stored snapshot (`sms_provider_balance_snapshots`); the API never calls the provider live for this GET.
 206 | - Outbound calls are restricted to the provider allowlist over TLS. Inbound callbacks are not enabled in v1; if added later they require signature verification, replay protection, and source allowlisting.
 207 | - Provider error bodies, message bodies, and recipient data are redacted from logs and reports.
 208 | - Platform OTP has its own attempt limits, expiry, and locked/unknown handling.
~~~~

API control-plane provider endpoints and isolation notes, lines 1173–1212:

~~~~text
1173 | | GET | `/cp/v1/settings` | `platform_admin` |
1174 | | PUT | `/cp/v1/settings/:key` | `platform_admin` |
1175 | | GET | `/cp/v1/sms-providers` | `platform_admin` |
1176 | | POST | `/cp/v1/sms-providers` | `platform_admin` |
1177 | | PATCH | `/cp/v1/sms-providers/:id` | `platform_admin` |
1178 | | POST | `/cp/v1/sms-providers/:id/test` | `platform_admin` |
1179 | | GET | `/cp/v1/sms-provider-test-runs/:runId` | `platform_admin` |
1180 | | GET | `/cp/v1/sms-sender-lines` | `platform_admin` |
1181 | | POST | `/cp/v1/sms-sender-lines` | `platform_admin` |
1182 | | PATCH | `/cp/v1/sms-sender-lines/:id` | `platform_admin` |
1183 | | GET | `/cp/v1/sms-provider-balance` | `platform_admin` |
1184 | | GET | `/cp/v1/sms-reconciliation-cases` | `platform_admin` |
1185 | | GET | `/cp/v1/tenants/:id/storage` | `platform_admin` |
1186 | | GET | `/cp/v1/tenants/:id/backups` | `platform_admin` |
1187 | | POST | `/cp/v1/tenants/:id/backups` | `platform_admin` |
1188 | | POST | `/cp/v1/backups/:id/verify` | `platform_admin` |
1189 | | GET | `/cp/v1/health` | `platform_admin` |
1190 | | POST | `/cp/v1/tenants/:id/support-access` | `platform_admin` |
1191 | | DELETE | `/cp/v1/support-access/:id` | `platform_admin` |
1192 | | GET | `/cp/v1/data-requests` | `platform_admin` |
1193 | 
1194 | Provider credentials are never returned by these endpoints. Provider
1195 | configuration and sender-line changes are platform-admin actions with audit.
1196 | 
1197 | - `POST /cp/v1/sms-providers/:id/test` records a pending
1198 |   `sms_provider_test_runs` request and returns `202` with a `runId`; the Worker,
1199 |   not the API, performs the provider test and stores a redacted result. The API
1200 |   never reads the real credential. The result is read through
1201 |   `GET /cp/v1/sms-provider-test-runs/:runId` or stored status.
1202 | - `GET /cp/v1/sms-provider-balance` returns the latest stored
1203 |   `sms_provider_balance_snapshots` row (provider account, amount, unit, fetched
1204 |   time, validity time, query status, source). It must not call the provider
1205 |   live. If no valid snapshot exists, return `404`/`503` rather than fetching a
1206 |   credential from the API process.
1207 | - Sender-line capabilities may be registered only after confirmation in the real
1208 |   provider panel and a practical test: the exact output structure of
1209 |   `GetUserNumbers`, and whether it exposes line type, OTP capability, or
1210 |   free-text capability, remains UNVERIFIED.
1211 | - Test and balance responses, logs, and audit events contain no credential.
1212 | 
~~~~

Security architecture, lines 383–431 and 490–506:

~~~~text
 383 | ## 10. Data Encryption
 384 | 
 385 | | Layer | Mechanism |
 386 | | --- | --- |
 387 | | In transit | TLS 1.2+ (1.3 preferred), HSTS with `max-age=31536000; includeSubDomains; preload` |
 388 | | At rest (DB) | volume encryption (LUKS / cloud KMS) |
 389 | | At rest (S3) | SSE-S3 / SSE-KMS |
 390 | | Backups | encrypted with age/KMS, separate key from production |
 391 | | Field-level | `national_id`, `mfa_secret` encrypted with AES-256-GCM, key from KMS, per-tenant DEK wrapped by platform KEK |
 392 | | Secrets | never in env files in production — Vault / Docker secrets / cloud secret manager; the pilot may use deployment secret injection. SMS provider credentials belong only to the Worker (see §10.1) |
 393 | | Logs | redaction filter for tokens, passwords, phone numbers, national IDs |
 394 | 
 395 | **Key hierarchy:**
 396 | 
 397 | ```
 398 | KMS root key
 399 |  └── platform KEK (per environment)
 400 |       ├── tenant DEK (per tenant, wrapped)  → field-level encryption
 401 |       └── backup KEK                        → backup encryption
 402 | ```
 403 | 
 404 | Rotation: DEK annually, KEK every 2 years, root per KMS policy.
 405 | 
 406 | ### 10.1 SMS provider and OTP credentials
 407 | 
 408 | - The real National SMS provider credential is held only by the Worker's secret
 409 |   configuration. The API process, tenant databases, and ordinary platform
 410 |   queries never receive it. Provider configuration APIs return metadata only.
 411 | - The pilot may use deployment environment/secret injection; a managed secret
 412 |   manager or KMS is planned for production hardening. Credentials are never
 413 |   stored in plaintext or included in logs, reports, or error bodies.
 414 | - Provider configuration and sender-line changes are `platform_admin` actions
 415 |   with audit logging. Sender-line capabilities are recorded only after
 416 |   confirmation in the real provider panel and a practical test; the
 417 |   `GetUserNumbers` response structure remains UNVERIFIED.
 418 | - Provider test runs are queued by the API as a stored run request and executed
 419 |   by the Worker; the API never consumes the provider credential. Test requests,
 420 |   responses, logs, and audit events contain no credential.
 421 | - Provider balance endpoints read stored snapshots only; they must not open a
 422 |   provider connection from the API process. Tenant isolation and Super Admin
 423 |   audit remain enforced for these control-plane actions.
 424 | - Outbound provider calls use TLS and a destination allowlist. Delivery callbacks
 425 |   are not enabled in v1; if enabled later they require signature verification,
 426 |   replay protection, and source allowlisting.
 427 | - Platform Auth OTP is independent of tenant SMS. OTP codes are stored only as a
 428 |   hash, have a short expiry and attempt limit, and are never logged. It uses a
 429 |   separate lifecycle and does not consume tenant credit.
 430 | 
 431 | ---
~~~~

~~~~text
 490 | Runbook requirements: containment → evidence preservation (audit + logs) → eradication → recovery → post-mortem within 5 business days.
 491 | 
 492 | ---
 493 | 
 494 | ## 14. Compliance Considerations
 495 | 
 496 | - **Iranian data protection:** customer photos and PII are personal data. The
 497 |   current schema has consent fields/records (`marketing_opt_in`, `sms_opt_out`,
 498 |   consent records) and the Worker rechecks consent before sending, but the mere
 499 |   existence of those fields/model does not mean a complete consent
 500 |   capture/update/withdraw path is implemented. Marketing SMS remains disabled
 501 |   until the approved capture, change, withdrawal, and audit path is complete and
 502 |   verified; OTP and transactional messages must not be treated as marketing
 503 |   consent. Deletion requests are honored within 30 days.
 504 | - **Data residency:** if data must remain in Iran, S3-compatible storage and DB clusters must be hosted domestically (open question Q3).
 505 | - **Right to erasure:** tenant deletion purges DB + S3 prefix; customer deletion anonymizes PII while retaining financial aggregates (legal retention).
 506 | - **Audit retention:** 2 years minimum.
~~~~

### 7.5 Provider Test Runs and Balance Snapshots

Database design, lines 523–573:

~~~~text
 523 | #### 2.16.3 `sms_provider_balance_snapshots`
 524 | 
 525 | Provider balance is an observed provider-account fact, not tenant credit.
 526 | 
 527 | | Column | Type | Constraints | Notes |
 528 | | --- | --- | --- | --- |
 529 | | `id` | `uuid` | PK | |
 530 | | `provider_account_id` | `uuid` | NOT NULL, FK → `sms_providers.id` ON DELETE CASCADE | provider account, not tenant |
 531 | | `balance_amount` | `numeric(18,4)` | NULL, CHECK ≥ 0 | null when query failed |
 532 | | `unit` | `text` | NOT NULL | provider credit unit |
 533 | | `fetched_at` | `timestamptz` | NOT NULL | when query was executed |
 534 | | `valid_until` | `timestamptz` | NULL | data freshness horizon |
 535 | | `query_status` | `sms_provider_balance_query_status` | NOT NULL | |
 536 | | `source` | `text` | NOT NULL | e.g. provider API operation, never a credential |
 537 | | `provider_statement_ref` | `text` | NULL | provider-side statement reference; not a tenant ledger reference |
 538 | | `raw_metadata` | `jsonb` | NOT NULL DEFAULT `'{}'` | redacted metadata only |
 539 | | `created_at` | `timestamptz` | NOT NULL | |
 540 | 
 541 | ```sql
 542 | CREATE TYPE sms_provider_balance_query_status AS ENUM ('ok','failed','timeout','unavailable');
 543 | ```
 544 | 
 545 | Index: `INDEX (provider_account_id, fetched_at DESC)`. A snapshot is never
 546 | authoritative tenant credit and must not be used as a tenant ledger balance.
 547 | 
 548 | #### 2.16.4 `sms_provider_test_runs`
 549 | 
 550 | API records a test request; the Worker executes it and stores a redacted result.
 551 | 
 552 | | Column | Type | Constraints | Notes |
 553 | | --- | --- | --- | --- |
 554 | | `id` | `uuid` | PK | returned as `runId` |
 555 | | `provider_account_id` | `uuid` | NOT NULL, FK → `sms_providers.id` ON DELETE CASCADE | |
 556 | | `requested_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | platform admin |
 557 | | `idempotency_key` | `text` | NOT NULL, UNIQUE | no duplicate test execution |
 558 | | `status` | `sms_provider_test_run_status` | NOT NULL | |
 559 | | `result_code` | `text` | NULL | normalized, no credential |
 560 | | `result_message_redacted` | `text` | NULL | no secret or raw auth data |
 561 | | `correlation_id` | `text` | NOT NULL, UNIQUE | log correlation |
 562 | | `requested_at` / `started_at` / `finished_at` | `timestamptz` | NOT NULL / NULL / NULL | |
 563 | | `created_at` | `timestamptz` | NOT NULL | |
 564 | 
 565 | ```sql
 566 | CREATE TYPE sms_provider_test_run_status AS ENUM ('pending','running','passed','failed','config_error');
 567 | ```
 568 | 
 569 | No credential column exists in this table. Test execution is a Worker concern;
 570 | the API only stores and reads the run status.
 571 | 
 572 | ---
 573 | 
~~~~

Main design, lines 150–152, 192, and 204–205:

~~~~text
 150 | ### 5.1 Separate credits
 151 | 
 152 | Provider account balance and tenant-owned credit are independent. The provider balance is observed through the provider account and stored as a timestamped snapshot in `sms_provider_balance_snapshots` (provider account, amount, unit, fetched time, validity time, query status, source); it is never used as a tenant balance or as authoritative tenant credit. Tenant credit is held in an append-only local ledger.
~~~~

~~~~text
 192 | Reserve is based on the estimated segment count; settle uses the actual segment count. Segments, credit units, provider cost/currency, and the provider-side statement reference are stored for reconciliation. The provider statement reference is a provider statement identifier on the provider/reconciliation records (`sms_messages.provider_statement_ref` per message; `sms_provider_balance_snapshots.provider_statement_ref` for account-level statements), separate from the tenant ledger reference (`sms_credit_ledger.ref_type`/`ref_id`); it is used only to compare provider-reported consumption/cost with the tenant ledger and provider balance snapshot. Pricing and unit mapping are not inferred here; they remain Product Owner decisions.
~~~~

~~~~text
 204 | - Provider test operations are executed by the Worker, not by the API: the API records a pending test run and returns its identifier; the Worker performs the check and stores a redacted result. No credential appears in the request, response, log, or audit event.
 205 | - Provider balance reads return the latest stored snapshot (`sms_provider_balance_snapshots`); the API never calls the provider live for this GET.
~~~~

### 7.6 Queue Name, Concurrency, and OTP Queue

System architecture queue table and current-configuration note, lines 504–523:

~~~~text
 504 | ### 10.1 Queues (BullMQ on Redis)
 505 | 
 506 | | Queue | Concurrency | Purpose |
 507 | | --- | --- | --- |
 508 | | `provisioning` | 2 | tenant DB creation, migration, rollback |
 509 | | `sms-send` | 2 (current Worker default; future target not approved) | outbound tenant SMS (job `sms.send`) |
 510 | | `otp-send` | — (Proposed; not implemented/configured) | Platform Auth OTP dispatch (independent lifecycle) |
 511 | | `media` | 8 | thumbnails, EXIF strip, virus scan |
 512 | | `reports` | 4 | heavy aggregates, XLSX/PDF export |
 513 | | `billing` | 2 | invoice generation, dunning, subscription renewal |
 514 | | `retention` | 1 | soft-delete purge, photo expiry |
 515 | | `notifications` | 10 | push, in-app |
 516 | | `maintenance` | 1 | nightly integrity checks, pool health |
 517 | 
 518 | The current Worker reads the `sms-send` queue with `SMS_WORKER_CONCURRENCY`
 519 | defaulting to 2 (job `sms.send`, five attempts in the M1.6 worker runbook). The
 520 | former `sms`/20 row was not current configuration, and 20 is not an approved
 521 | target. `otp-send` is a proposed independent queue for Platform Auth OTP; it is
 522 | not implemented or configured in this baseline.
 523 | 
~~~~

Runbook current implementation/configuration note and queue pipeline, lines 1–40:

~~~~text
   1 | # M1.6 S7 — SMS Outbox Relay + BullMQ Worker
   2 | 
   3 | > Decisions behind this pipeline (consent rules, retries, at-least-once
   4 | > delivery, read APIs) are recorded in
   5 | > [`docs/implementation/m1.6-decision-record.md`](../m1.6-decision-record.md).
   6 | > This file is the operational view only.
   7 | >
   8 | > **Current implementation:** this M1.6 runbook describes the mock-provider
   9 | > pipeline and its existing statuses (`sent`, `failed`, `blocked`, plus
  10 | > `delivered` only when a real receipt exists). The proposed M1.11 National SMS
  11 | > design adds a real provider adapter, `unknown`, sender lines, and the credit
  12 | > ledger; those are **not implemented** by this runbook.
  13 | 
  14 | Entry point: `node apps/api/dist/worker/main.js` (compose service `sms-worker`).
  15 | It is a separate process: no HTTP listener, no Nest container, no API module graph.
  16 | 
  17 | ## Pipeline
  18 | 
  19 | ```
  20 | POST /api/v1/sms/send (S6)
  21 |         │  one tenant transaction
  22 |         ▼
  23 | sms_messages (status=queued) + outbox_events (sms.send_requested) + audit
  24 |         │
  25 |         │  relay, every 2 s, ≤50 events/tenant/pass
  26 |         ▼
  27 | BullMQ queue "sms-send", job "sms.send", jobId = <outbox event id>
  28 |         │  queue.add and published_at=now() share the SAME tenant transaction
  29 |         ▼
  30 | Worker (concurrency 2, 5 attempts, exponential 1s→2s→4s→8s)
  31 |         │  tenant → advisory lock → row → status → consent → provider → persist
  32 |         ▼
  33 | sms_messages: sent | failed | blocked   (+ provider, provider_message_id, sent_at, error_code)
  34 | ```
  35 | 
  36 | **Current configuration:** queue `sms-send`, job `sms.send`, Worker concurrency
  37 | default `2` (`SMS_WORKER_CONCURRENCY`), five attempts. No higher concurrency
  38 | target is configured or approved in this baseline. Platform Auth OTP has no
  39 | implemented queue here.
  40 | 
~~~~

### 7.7 Consent Capture and Marketing Restriction

Main design, lines 112–114:

~~~~text
 112 | ### 3.3 Marketing
 113 | 
 114 | Marketing SMS remains disabled in v1 until consent capture, opt-out handling, and line eligibility are verified. When enabled later, it must require both an explicit marketing consent record and the absence of an opt-out. Tenant settings must not override this gate.
~~~~

API marketing guarantees, lines 1119–1128:

~~~~text
1119 | ```
1120 | 
1121 | **Guarantees**
1122 | - `UNIQUE (campaign_id, customer_id)` makes duplicate execution impossible at the DB level.
1123 | - Marketing SMS is disabled in v1 pending consent capture and opt-out completion.
1124 | - When enabled, marketing sends require both an explicit consent record and no opt-out, and are blocked when `sms_opt_out = true` or `marketing_opt_in = false`.
1125 | - The provider-configured send window is enforced by the Worker, not the client; the exact provider window remains to be confirmed before marketing is enabled.
1126 | 
1127 | ---
1128 | 
~~~~

Security architecture consent statement, lines 496–506:

~~~~text
 496 | - **Iranian data protection:** customer photos and PII are personal data. The
 497 |   current schema has consent fields/records (`marketing_opt_in`, `sms_opt_out`,
 498 |   consent records) and the Worker rechecks consent before sending, but the mere
 499 |   existence of those fields/model does not mean a complete consent
 500 |   capture/update/withdraw path is implemented. Marketing SMS remains disabled
 501 |   until the approved capture, change, withdrawal, and audit path is complete and
 502 |   verified; OTP and transactional messages must not be treated as marketing
 503 |   consent. Deletion requests are honored within 30 days.
 504 | - **Data residency:** if data must remain in Iran, S3-compatible storage and DB clusters must be hosted domestically (open question Q3).
 505 | - **Right to erasure:** tenant deletion purges DB + S3 prefix; customer deletion anonymizes PII while retaining financial aggregates (legal retention).
 506 | - **Audit retention:** 2 years minimum.
~~~~

### 7.8 Purpose, Category, and Terminology

Main design terminology, lines 116–123:

~~~~text
 116 | ### 3.4 Terminology: Purpose, Category, Capability, Routing Policy
 117 | 
 118 | - **Message Purpose** — the routing/authorisation class: `otp`, `transactional`, or `marketing`. Sender-line eligibility and routing policy are evaluated per purpose.
 119 | - **Message Category** — the persisted classification of a tenant message/template: `transactional` or `marketing`. Tenant messages must map to the matching purpose. OTP is a Platform Auth purpose and is not a tenant message category or tenant template category.
 120 | - **Sender Line Capability** — a line-level fact confirmed from the provider panel or a practical test (for example OTP, free text, template pattern, delivery report). Capability is not a routing decision.
 121 | - **Routing Policy** — the platform-controlled rule that selects an active sender line by purpose, country, provider account, priority, limits, and confirmed capability; it never permits automatic fallback unless explicitly authorised.
 122 | 
 123 | `category` and `purpose` are related but not interchangeable: category describes the tenant template/message; purpose describes the routing class. For tenant messages, `purpose` must be `transactional` or `marketing` and must correspond to the category; `otp` exists only in Platform Auth.
~~~~

Database template/message purpose and status definitions, lines 1431–1514:

~~~~text
1431 | ### 3.27 `sms_templates`
1432 | 
1433 | | Column | Type | Constraints |
1434 | | --- | --- | --- |
1435 | | `id` | `uuid` | PK |
1436 | | `code` | `text` | NOT NULL, UNIQUE |
1437 | | `title` | `text` | NOT NULL |
1438 | | `body` | `text` | NOT NULL |
1439 | | `variables` | `text[]` | NOT NULL DEFAULT `'{}'` | |
1440 | | `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
1441 | | `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
1442 | | `is_active` | `boolean` | NOT NULL DEFAULT true | |
1443 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
1444 | 
1445 | ```sql
1446 | CREATE TYPE sms_category AS ENUM ('transactional','marketing');
1447 | CREATE TYPE sms_purpose  AS ENUM ('otp','transactional','marketing');
1448 | ```
1449 | 
1450 | For tenant templates, `category` is the persisted template classification and
1451 | `purpose` is the routing class; tenant rows may use only `transactional` or
1452 | `marketing`. `otp` exists only in Platform Auth and must not be stored in tenant
1453 | templates or messages.
1454 | 
1455 | **Seeded codes (PRD §11):** `appointment_confirmation`, `appointment_reminder`, `appointment_cancellation`, `birthday_greeting`, `thank_you`, `rebooking_reminder`, `retention_campaign`, `marketing_campaign`.
1456 | 
1457 | ---
1458 | 
1459 | ### 3.28 `sms_messages`
1460 | 
1461 | | Column | Type | Constraints | Notes |
1462 | | --- | --- | --- | --- |
1463 | | `id` | `uuid` | PK | |
1464 | | `customer_id` | `uuid` | NULL, FK → `customers.id` ON DELETE SET NULL | |
1465 | | `template_id` | `uuid` | NULL, FK → `sms_templates.id` ON DELETE SET NULL | |
1466 | | `campaign_id` | `uuid` | NULL, FK → `campaigns.id` ON DELETE SET NULL | |
1467 | | `category` | `sms_category` | NOT NULL DEFAULT `'transactional'` | tenant message classification |
1468 | | `purpose` | `sms_purpose` | NOT NULL DEFAULT `'transactional'`, CHECK IN (`'transactional'`,`'marketing'`) | routing class; OTP is Platform Auth only |
1469 | | `to_phone` | `text` | NOT NULL | |
1470 | | `body` | `text` | NOT NULL | |
1471 | | `status` | `sms_status` | NOT NULL DEFAULT `'queued'` | delivery state |
1472 | | `dispatch_state` | `sms_dispatch_state` | NOT NULL DEFAULT `'queued'` | internal dispatch state |
1473 | | `sender_line_id` | `uuid` | NULL | logical control-plane sender-line reference |
1474 | | `segments` | `smallint` | NULL | actual segment count |
1475 | | `credit_units` | `bigint` | NULL | actual tenant-credit units |
1476 | | `credit_reservation_id` | `uuid` | NULL | logical reservation reference |
1477 | | `provider` | `text` | NULL | |
1478 | | `provider_message_id` | `text` | NULL | |
1479 | | `error_code` | `text` | NULL | |
1480 | | `provider_cost_amount` | `numeric(18,4)` | NULL | provider cost, if supplied |
1481 | | `provider_cost_currency` | `char(3)` | NULL | |
1482 | | `provider_statement_ref` | `text` | NULL | provider-side statement reference; not tenant ledger `ref_id` |
1483 | | `dispatch_attempted_at` | `timestamptz` | NULL | recorded before network call |
1484 | | `delivery_checked_at` | `timestamptz` | NULL | last delivery poll |
1485 | | `unknown_reason` | `text` | NULL | ambiguity/reconciliation reason |
1486 | | `sent_at` / `delivered_at` | `timestamptz` | NULL | |
1487 | | `created_by` | `uuid` | NULL | logical |
1488 | | `created_at` / `updated_at` | `timestamptz` | NOT NULL | |
1489 | 
1490 | ```sql
1491 | CREATE TYPE sms_status AS ENUM ('queued','sent','delivered','failed','blocked','unknown');
1492 | CREATE TYPE sms_dispatch_state AS ENUM (
1493 |   'queued','dispatching','accepted','rejected','ambiguous','not_dispatched','config_error'
1494 | );
1495 | ```
1496 | 
1497 | `sms_status` is the message delivery/lifecycle status; `sms_dispatch_state` is
1498 | the per-attempt dispatch lifecycle. `ambiguous` maps to message status
1499 | `unknown`; `config_error` means no provider call was made and the message is not
1500 | sent (error code recorded, no normal retry). `not_dispatched` is an adapter result
1501 | proven non-dispatched, not a configuration or validation error. Only the Worker
1502 | may set dispatch states after the message is queued; the Delivery Poller updates
1503 | delivery status and reconciliation may resolve `unknown` only with recorded
1504 | evidence.
1505 | 
1506 | Only provider code `1` maps to `delivered`. Codes `2`, `3`, `5`, `16`, `35`,
1507 | `300`, and `500` remain UNVERIFIED for terminality and must not be mapped
1508 | automatically to `failed`; a delivery-query failure must not change the previous
1509 | `status`. `unknown` is not auto-retried or auto-resent.
1510 | 
1511 | Indexes: `INDEX (status, created_at)`, `INDEX (customer_id, created_at DESC)`, `UNIQUE (provider_message_id) WHERE provider_message_id IS NOT NULL`, `INDEX (campaign_id)`, `INDEX (dispatch_state, dispatch_attempted_at)`.
1512 | 
1513 | ---
1514 | 
~~~~

ERD SMS template/message fields, lines 830–880:

~~~~text
 830 |         timestamptz paid_at
 831 |     }
 832 | 
 833 |     SMS_TEMPLATES {
 834 |         uuid id PK
 835 |         text code UK
 836 |         text title
 837 |         text body
 838 |         text_array variables
 839 |         sms_category category
 840 |         sms_purpose purpose
 841 |         boolean is_active
 842 |     }
 843 | 
 844 |     SMS_MESSAGES {
 845 |         uuid id PK
 846 |         uuid customer_id FK
 847 |         uuid template_id FK
 848 |         uuid campaign_id FK
 849 |         sms_category category
 850 |         sms_purpose purpose
 851 |         text to_phone
 852 |         text body
 853 |         sms_status status
 854 |         sms_dispatch_state dispatch_state
 855 |         uuid sender_line_id "logical"
 856 |         smallint segments
 857 |         bigint credit_units
 858 |         uuid credit_reservation_id "logical"
 859 |         text provider
 860 |         text provider_message_id UK
 861 |         text error_code
 862 |         numeric provider_cost_amount
 863 |         char3 provider_cost_currency
 864 |         text provider_statement_ref "provider-side; nullable"
 865 |         timestamptz dispatch_attempted_at
 866 |         timestamptz delivery_checked_at
 867 |         text unknown_reason
 868 |         timestamptz sent_at
 869 |         timestamptz delivered_at
 870 |         uuid created_by "logical"
 871 |         timestamptz created_at
 872 |         timestamptz updated_at
 873 |     }
 874 | 
 875 |     CAMPAIGNS {
 876 |         uuid id PK
 877 |         text name
 878 |         campaign_type type
 879 |         uuid template_id FK
 880 |         jsonb segment
~~~~

### 7.9 PRD References

`docs/architecture/prd-compliance.md` lines 74–80 and 95:

~~~~text
  74 | | 10 | Public booking page, no account | `api-design.md` §17, ADR-012/015 | **Partially Covered** | Phase 2 | Design complete; numeric rate limits, CAPTCHA provider and `manageToken` signing scheme unspecified (review R-05) — required before the Phase-2 module goes live, not for M1 |
  75 | | 11 | Provider-independent SMS, adapter interface | `system-architecture.md` §9, [sms-provider-design.md](sms-provider-design.md) | Covered | M1 | Melipayamak selected for v1; sender-line allocation, pricing, and practical capability verification remain open product decisions (Q1) |
  76 | | 11 | Templates, variables, delivery/failure reports, credits | `database-design.md` §3.27–3.28, §2.10 | Covered | M1 | — |
  77 | | 11 | Campaign scheduling, retry policies | `system-architecture.md` §10 | Covered | Phase 2 | Automated SMS / campaigns are Phase 2 (PRD §25) |
  78 | | 11 | 8 message types | `database-design.md` §3.27 seed | Covered | M1 | — |
  79 | | 11 | Consent, opt-out, transactional vs marketing separation | `database-design.md` §3.12, §3.14 | Covered | M1 | — |
  80 | | 12 | Retention engine, configurable rules | `database-design.md` §3.26–3.27 | Covered | Phase 2 | — |
~~~~

~~~~text
  95 | | 20 | GDPR readiness, consent records, export/deletion | `database-design.md` §3.14, §2.20 | Covered | M1 (records) / production (procedures) | — |
~~~~

### 7.10 Execution Plan

`docs/implementation/m1-execution-plan.md` lines 174–180 and 274–280:

~~~~text
 174 | - **Tests:** outbox atomicity (event row only inside business tx), consumer idempotency
 175 |   (duplicate delivery = one send), provider failure retry path, financial permission tests
 176 |   (`commission`-related endpoints do **not** exist in M1 — nothing gated by `report:read`).
 177 | - **Acceptance:** §26 criteria 13, 14, 15.
 178 | - **Deps:** M1.4 (outbox), M1.5 (sessions linked to appointments for payment context).
 179 | - **Risks:** real provider credentials — mock only in M1; National SMS / Melipayamak is selected as the initial provider, but the SMS architecture baseline is pending Product Owner approval and sender-line allocation, pricing, credit allocation, and provider capability verification remain open.
 180 | 
~~~~

~~~~text
 274 | **Assumptions:** (a) hosting/data-residency decision remains open — M1 develops against local
 275 | disposable docker-compose; ADR-007 stays Proposed until decided; (b) `permissions.ts` does not
 276 | exist yet and is generated in M1.1 from §3.1; (c) employee visibility follows the documented
 277 | linked-customer default until the Product Owner decides otherwise (one predicate + tests to
 278 | change); (d) provisioner privilege concentration is an accepted risk (F-34) — not reopened; (e)
 279 | MVP SMS/payment go through a mock provider. For SMS, National SMS / Melipayamak is selected as the initial provider; the architecture baseline is pending approval, and sender-line allocation, pricing, credit allocation, and provider capability verification remain open. Payment provider contract remains pending.
 280 | 
~~~~

## 8. SHA-256 of all changed documentation files

- `docs/architecture/README.md`: `b2bebdd3a035d782c0d43dcf905d6c3aa4d3d491ca9746dfb950beb017eb1590`
- `docs/architecture/api-design.md`: `9267c16e2047ebca4ef6c476ce6b044964801e5f6ed4808d1ab852ee0414dd74`
- `docs/architecture/architecture-decisions.md`: `44b70144178cbd9bc5d5d6aade8b34a39b349ff6cd2cbfb9f30e0d729ecbf333`
- `docs/architecture/database-design.md`: `17dff3d8d594af5e1c5f26a35d058e53b58d391bba5c07ce4ae85caac16b2b44`
- `docs/architecture/erd.md`: `e51fa91e8315358f2cdc6f54213c4d1b1d69d259039560e61f6843d74c058021`
- `docs/architecture/prd-compliance.md`: `b12239baaff72af269b3c0c256ea545396c93a60a2e4450b6839e4ba903b5587`
- `docs/architecture/security-architecture.md`: `35881bb328977e0d4df3f628e2a9819f9acc2d3642c43b90aae21dffef3e46d8`
- `docs/architecture/system-architecture.md`: `1374804df6ff5d1fc14995486ac79fc77f1c8da72852d3cbcd279c0adc705a44`
- `docs/architecture/sms-provider-design.md`: `28a7d975f3ef5fa5a7032f0c45ea5be7c862f68ca23d308116ee0ed8aab73a2b`
- `docs/implementation/m1-execution-plan.md`: `1aab443c47152f4f649ab095f8b793ea7353b9429eebad2d267437d7e9156ce1`
- `docs/implementation/runbooks/m1.6-sms-worker.md`: `d71cd5d55b79a658c88924753238247252cd980e6bb211d970d1531bd9630685`

## 9. SHA-256 of protected files

- `tests/architecture/postgresql-privileges/results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
- `tests/architecture/postgresql-privileges/results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`

Initial values required by the mission:
- `results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
- `results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`

The protected files remain pre-existing worktree modifications and were not touched or included in the documentation diff.

## 10. Scope control and no commit/push/PR/merge

- Source/config/dependency/test diff check (`apps/`, `packages/`, `migrations/`): `(empty)`
- `docs/audits/` status: `?? docs/audits/`
- Staged files: `(none)`
- HEAD remains `d6a85d18ae9404306b63f313bdfee7a72c146f0b`; no commit was created.
- Remote feature branch remains `d6a85d18ae9404306b63f313bdfee7a72c146f0b` as reported by `git ls-remote`.
- Remote `main` remains `4f0b5e92064bf509a728b74b24ff8952a5e53a4d`.
- No branch, PR, merge, rebase, reset, checkout, stage, commit, or push was performed by this evidence mission.
- `ehssanehs/Gpt` was not modified.
