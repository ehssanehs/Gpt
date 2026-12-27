# Beauty Platform — MVP Acceptance and Production Launch Readiness Assessment

**Date (UTC):** `2026-12-27T16:27:42Z`  
**Repository audited:** `ehssanehs/beauty-platform`  
**Merged main commit:** `d539f815eef52b14611e6145c09aa747aa88005d` (PR #75 merge; tree `ec719e11777bb726a9f0a8204574a5592dcc2f53`)  
**Prior assessed baseline:** `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` (PR #74 merge; tree `afdf07984a62bedfcdec813225a339479c3de454`)  
**Local audit tree:** `/root/beauty-platform-m1.14.2-integration` at `d7b5ef69dff916f55735ac488cebbe12c307d1c5` — `HEAD^{tree}` equals the merge commit tree; no checkout/switch was performed.  
**CI evidence:** GitHub Actions run `52067333726` on W0-3 commit `c714bc8e...` completed `SUCCESS`; all eight jobs succeeded (Build/Lint/Unit, M1.2, M1.3, M1.4/M1.5/M1.7 tenant integration, 289-assertion PostgreSQL harness, browser auth E2E, backup tests, and M18 platform integration). Prior run `51948729140` on `e208cfc4...` remains historical baseline evidence. Verified read-only through the GitHub API; no workflow was triggered or rerun by this reconciliation.  
**Audit mode:** read-only assessment of product source and documentation; only reporting documents were written to `ehssanehs/Gpt`. No product file, schema, migration, test, workflow, or infrastructure file was modified by the assessment or this reconciliation. Existing CI evidence is used and labeled as automated CI evidence. The five protected Group 4 paths remain unchanged (`2 M`, `3 ??`) and the primary fixture credential file was not accessed.

**Post-W0-3 reconciliation:** PR #75 `MERGED` at `2026-12-27T11:50:39Z`; merge commit `d539f815eef52b14611e6145c09aa747aa88005d`; previous W0-3 commit `c714bc8e493fef0d1248837c0130d7f303eeee6d`; main tree `ec719e11777bb726a9f0a8204574a5592dcc2f53`. W0-3 closed the CI gate by adding `backup-tests` and `m18-platform-integration` to the manual-only workflow; hosted run `52067333726` passed all eight jobs (M18 57/57 tests). No application business logic changed, so the PRD §26 criterion counts remain **10 VERIFIED / 9 PARTIALLY VERIFIED / 1 NOT VERIFIED** and production readiness is **not** established.

---

## Executive verdict

**Not yet ready for public launch.** The platform has a substantial, credible core: database-per-tenant provisioning and isolation, authentication/session security, RBAC/custom roles, customer and session modules, appointment conflict control, payments, a durable SMS outbox/worker pipeline, reporting read models and a browser-auth smoke suite. The merged CI run is green.

However, **10 of 20 PRD §26 criteria are VERIFIED, 9 are PARTIALLY VERIFIED, and 1 is NOT VERIFIED**. The blockers are concentrated in the user-visible and production-operational halves of the product: real email delivery for onboarding and recovery; real transactional SMS dispatch; incomplete custom-field, service-configuration, dashboard-metric and Super Admin surfaces; absent privacy/data-lifecycle workflows; no verified mobile usability/PWA baseline; production deployment/TLS/domain/storage/monitoring/backup operations; and no scheduled backup/restore drill or external security validation.

The correct launch posture is therefore **controlled internal/demo use on disposable data only**, not a public website with real customer data. Phase 2/3 features are excluded from the launch blockers below.

---

## Preflight and baseline evidence

- PRD: `docs/product/prd-v1.0.md` — §25 phases at lines 715–756; §26 acceptance criteria at lines 758–781.
- Architecture compliance: `docs/architecture/prd-compliance.md` (traceability, not implementation proof).
- Test mapping: `docs/architecture/testing-strategy.md` §15 (mapping names, not a substitute for current implementation).
- Execution plan: `docs/implementation/m1-execution-plan.md`.
- PR #75 merge commit/tree verified through `gh api repos/ehssanehs/beauty-platform/commits/d539f815...`; W0-3 hosted run verified through `gh api repos/ehssanehs/beauty-platform/actions/runs/52067333726`; prior baseline e208/run `51948729140` remains historical evidence.
- No live services, databases, credentials, or browser suites were touched in this assessment. Group 4 source files were read for Task A; the fixed fixture environment/credential file was not opened.

---

# Task A — Group 4 independent review

These five paths are deliberately **outside** PR #74 and remain local worktree state. They are one-shot **Stage E fixture recovery tooling**, not product features. No file was edited, staged, executed, or committed.

| File | Recommendation | Review |
|---|---|---|
| `apps/api/scripts/e2e-primary-password-reset.ts` | **DO NOT MERGE** | CLI for one authorized disposable-fixture password reset. It hardcodes fixture identities (`PRIMARY_EMAIL`, `PRIMARY_SLUG`, `PRIMARY_SHORT_ID`, cross identities; lines 28–36), a fixed recovery lock, terminal-only password entry, and a fixed dedicated target. It imports no App/ Auth/Redis/S3/media/migration/HTTP module. It is a sensitive one-shot operational tool, not a product capability; keep local/private or archive, never ship in a product release. |
| `apps/api/src/auth/fixture-recovery/control-database-target.ts` | **DO NOT MERGE** | Fail-closed target validation is thoughtful: fixed env hash/owner/permissions, procfs `O_NOFOLLOW` open, credential-free descriptor + separately held auth material, loopback/port/path checks, Docker inspect identity/health/one-binding checks, and `evaluateRecoveryCleanup`. But it hardcodes a disposable environment hash, container ID, fixture paths and expected container identity (lines 8–31), so it is intentionally non-portable and breaks when the disposable stack is recreated. It has **no committed dedicated test file** for its pure validators/cleanup helper. |
| `apps/api/src/auth/fixture-recovery/fixture-recovery.module.ts` | **DO NOT MERGE** | CLI-only dynamic Nest module (`register` accepts only a WeakSet-marked target). It composes the existing recovery/audit/mock-mail service with a Prisma client; no product controller or module imports it. It adds production source surface with no product consumer. |
| `apps/api/src/auth/password-recovery/password-recovery.service.ts` | **DO NOT MERGE with Group 4** | The optional fourth `beforeCommit` guard is small and correctly placed inside the reset transaction after the `users … FOR UPDATE` and eligibility checks and before token/password/refresh/audit writes (lines 23–32, 171–176, 238–241). It is backward compatible and the rollback behavior is sound in the fake tests. However, it exists only to serve the fixture-recovery CLI; production callers omit it. This is a test/recovery hook in production domain code with no product requirement. If a real product use case exists, it needs a separate approved change and a real PostgreSQL test. |
| `apps/api/src/auth/password-recovery/password-recovery.service.spec.ts` | **DO NOT MERGE with Group 4** | Adds guard-success, guard-mismatch rollback, guard-throw rollback and no-guard compatibility tests. They cover the optional hook only against a fake Prisma transaction; there is no committed test for `createPrimaryResetGuard`, `control-database-target.ts`, `evaluateRecoveryCleanup`, or the CLI, and no real PostgreSQL test in the repository. If the hook is rejected, these tests are dead code. |

### Group 4 findings by severity

- **HIGH — scope/necessity:** Group 4 is disposable fixture-recovery tooling with hardcoded Stage E identities, fixed environment hash/container ID, and a sensitive credential-mutation CLI. It must not enter product `main`; it is not needed for any PRD §26 feature and would create a permanent non-portable operational surface.
- **MEDIUM — verification gap:** `control-database-target.ts` and the CLI have no committed automated test suite; the only new tests exercise the service hook with an in-memory fake. The reference document describes manual/static checks and a disposable PostgreSQL validation, but that evidence is not part of this repository/CI.
- **LOW — validation strictness/operability:** env-file checks reject group/other permissions rather than requiring exact owner mode; the fixed container ID and env hash make the tool fail whenever the disposable container or env is recreated (fail-closed, but operationally brittle). The CLI also explicitly relies on operator preconditions (no concurrent API/worker/seed/migration writer); its OS lock only serializes another recovery CLI.
- **Positive:** the target guard avoids AppModule/AuthModule side effects, separates credential data from the sanitized config, avoids printing passwords/tokens/hashes, requires interactive no-echo input, uses a single reset attempt, checks post-state, and retains the lock on failed cleanup. These are good controls for a one-shot local tool, but not reasons to merge it into the product.

**Group 4 overall recommendation:** **Do not merge or push any of the five files as part of M1 or the public product.** Preserve them locally as protected operational state; archive them outside the product if long-term traceability is needed. They do not close any MVP acceptance criterion and are not a launch dependency.

---

# Task B — PRD §26 MVP acceptance criteria (all 20)

Status vocabulary: **VERIFIED / PARTIALLY VERIFIED / NOT VERIFIED / NOT IMPLEMENTED / BLOCKED**. “Automated” means an existing test/CI job covers the claim; it does not mean the assessment reran it. Prior run `51948729140` passed six jobs; current W0-3 run `52067333726` passed all eight jobs.

**Counts:** **VERIFIED 10** (2, 3, 4, 5, 7, 8, 9, 11, 13, 15); **PARTIALLY VERIFIED 9** (1, 6, 10, 12, 14, 16, 17, 18, 20); **NOT VERIFIED 1** (19); **NOT IMPLEMENTED 0**; **BLOCKED 0** at criterion level. Underlying production gaps remain even where a criterion is functionally verified.

### 1. A business can register. — PARTIALLY VERIFIED
- **Evidence:** API `apps/api/src/auth/registration/registration.controller.ts` (`POST /api/v1/auth/register`, `register/:id/resend-verification`, `POST /api/v1/auth/verify-email`, `GET /api/v1/auth/registrations/:id`); registration service and control-plane models; web `apps/web/app/register/page.tsx`, `components/auth/register-view.tsx`, `verify-email-view.tsx`, `resend-verification-action.tsx`; password-recovery UI pages exist.
- **Verification:** Automated API integration — `apps/api/src/auth/integration/m1.2.journey.integration.spec.ts` covers register, status polling, resend rotation, email verification and provisioning; CI M1.2 job. Web component tests cover registration/verification views. No browser E2E covers registration/verification.
- **Remaining/gap:** `apps/api/src/auth/mail/mail.factory.ts:33-47` implements only `mock`; `smtp`/`http` throw, and production + mock is rejected. `MockMailTransport` only stores messages in memory. A real production email transport and domain configuration are required before a real business can complete self-service registration/verification.

### 2. A Tenant can be provisioned automatically. — VERIFIED
- **Evidence:** `apps/api/src/auth/provisioning/provisioning.service.ts`; `apps/api/src/platform/tenants/tenant-admin.service.ts`; control-plane `ProvisioningJob`/`ProvisioningJobStep`/`Tenant`/`TenantDatabase` models; registration verification triggers provisioning.
- **Verification:** Automated — `m1.2.journey.integration.spec.ts` (`verify-email ... provisioning -> provisioned`, idempotent re-invocation) and M1.3 bootstrap/connection integration suites; CI jobs M1.2/M1.3 succeeded.
- **Gap:** Production trigger still depends on real email delivery (criterion 1). No P0 provisioning defect found.

### 3. Each Tenant has an independent PostgreSQL database. — VERIFIED
- **Evidence:** Database-per-tenant control-plane registry `TenantDatabase` in `packages/db-control/prisma/schema.prisma`; provisioning creates `bp_t_<shortId>` and tenant roles; tenant connection manager/module in `apps/api/src/tenant/`.
- **Verification:** Automated — M1.2 journey tenant-isolation floor (second tenant gets its own DB; cross-DB connect denied), M1.3/M1.4 integration, and the 289-assertion PostgreSQL harness; CI success.
- **Gap:** Production cluster sizing/HA is a separate operational requirement; not a functional P0.

### 4. Tenant isolation tests pass. — VERIFIED
- **Evidence:** `apps/api/src/tenant/business/isolation.integration.spec.ts` (9 cross-tenant suites); M1.3 connection/isolation suites; `tests/architecture/postgresql-privileges/` 289-assertion harness.
- **Verification:** Automated — CI run `51948729140` reports the harness job success and M1.3/M1.4 integration jobs success; W0-3 run `52067333726` also succeeded (8/8 jobs); isolation tests are part of the M1.4 gate in `apps/api/vitest.config.ts:33-50`.
- **Gap:** No P0 isolation defect observed; M1.8 platform integration is now a CI job through W0-3 (run `52067333726`); see criterion 20 for remaining production gaps.

### 5. Users can create customer profiles. — VERIFIED
- **Evidence:** `apps/api/src/tenant/business/customers.controller.ts` (`GET/POST/PATCH/DELETE /api/v1/customers`), service; `apps/web/app/(app)/customers/` pages and `components/customers/customer-form.tsx`, `customer-list.tsx`, `customer-profile.tsx`.
- **Verification:** Automated — `customers.integration.spec.ts` (CRUD, uniqueness, search, isolation) in the M1.4 CI gate; web customer component tests.
- **Gap:** Browser E2E for customer creation is absent; profile completeness (custom fields, history composition) remains partial under criterion 6.

### 6. Customer custom fields work. — PARTIALLY VERIFIED
- **Evidence:** `apps/api/src/tenant/business/custom-fields.controller.ts` (list/create/update/delete/reorder/apply-preset); `customers.controller.ts` customer-field read/write; schema `CustomFieldDefinition`/`CustomerCustomValue`; `custom-fields.integration.spec.ts` covers all seven types, CHECK enforcement, field-type lock, presets, reorder, soft delete and same-transaction custom fields.
- **Verification:** Automated API integration (`m1.4` CI gate); no web custom-field management UI, value-entry UI, or custom-value rendering in `apps/web` (no `custom-fields` client/component found).
- **Remaining:** Build owner-facing custom-field management and customer value entry/display UI; add browser/component coverage for the real workflow.

### 7. Multiple sessions can be recorded. — VERIFIED
- **Evidence:** `apps/api/src/tenant/business/sessions.controller.ts`, `sessions.service.ts`; web `apps/web/app/(app)/sessions/` pages and `components/sessions/` create/list/detail/gallery components.
- **Verification:** Automated — `sessions.integration.spec.ts` explicitly covers criterion 7 (“multiple sessions can be recorded, ordered history”) in the M1.4 CI gate; web component tests cover create/detail/list.
- **Gap:** No browser E2E for the session workflow; operational lifecycle completeness is covered by criterion 10’s related UI gaps.

### 8. Session photos can be securely uploaded. — VERIFIED
- **Evidence:** `apps/api/src/tenant/business/photos.controller.ts` (`/api/v1/photos/presign`, `/confirm`, list/url/patch/delete); `apps/api/src/tenant/media/` storage/post-processor/orphan reconciliation; `apps/web/lib/photo-upload.ts`, customer/session galleries.
- **Verification:** Automated — `photos.integration.spec.ts` covers criterion 8 full presign/upload/confirm/signed-read/EXIF lifecycle against disposable S3Mock; CI M1.4 job includes it. Web component tests cover galleries.
- **Gap:** Production S3/MinIO configuration and bucket hardening must be provisioned (hosting/storage task); no browser/device upload E2E; malware scanning is a production decision, not implemented.

### 9. Historical sessions can be reviewed. — VERIFIED
- **Evidence:** `sessions.controller.ts` list/detail; `session-list.tsx`, `session-detail.tsx`; `sessions.integration.spec.ts` explicitly covers criterion 9 (“historical review: every PATCH appends an audited before/after”).
- **Verification:** Automated integration in M1.4 CI gate plus web component tests.
- **Gap:** Browser E2E for historical review is absent; audit/history presentation is code/component-tested but not browser-tested.

### 10. Appointments can be managed. — PARTIALLY VERIFIED
- **Evidence:** `apps/api/src/tenant/business/appointments.controller.ts` (list/create/availability/calendar/detail/PATCH/confirm/cancel/no-show); `appointments.service.ts` status matrix, multi-service snapshots, buffers, working hours, conflicts; web `appointment-calendar.tsx`, create/edit/detail views; `appointment-status.ts` includes confirm/check-in/start/complete/cancel/no-show.
- **Verification:** Automated — `m15-appointments.integration.spec.ts` (36 tests: CRUD, conflicts, buffers, transitions, ETag concurrency, working hours, reschedule, audit); CI M1.4 gate. Web component tests cover calendar/create/detail.
- **Remaining/gap:** Monthly calendar view is absent (`CalendarView = "day" | "week"`); no break/holiday model, recurrence materialization, waitlist, employee-specific schedules or advanced availability; deposit handling is partial. These are §9 scope decisions/remaining A2/A3 items, not all MVP blockers; core A1 scheduling is implemented. No browser appointment E2E.

### 11. Concurrent booking conflicts are prevented. — VERIFIED
- **Evidence:** `apps/api/src/tenant/business/appointments.service.ts` conflict/active-status logic; PostgreSQL exclusion constraint in tenant migrations (service/appointments schema); `m15-appointments.integration.spec.ts` covers overlapping employee/customer, buffers, cancel/no-show release, reschedule conflict and concurrent requests.
- **Verification:** Automated integration in CI M1.4 gate.
- **Gap:** No P0 conflict bypass found; load-level contention beyond test scope is a performance/production concern.

### 12. Services can be configured. — PARTIALLY VERIFIED
- **Evidence:** `apps/api/src/tenant/business/services.controller.ts` (service CRUD, employee assignment, image, service-category CRUD); `apps/web/app/(app)/services/` pages and `service-form.tsx`/`service-detail.tsx`; `m15-appointments.integration.spec.ts` begins with service CRUD/categories/employee assignments.
- **Verification:** Automated API integration and web component tests; no browser E2E.
- **Remaining/gap:** Web UI exposes core fields, category selection, buffers and active state, but not service image upload/display, employee assignment management, or category CRUD management. Those are API-only or absent in the UI.

### 13. Basic payments can be recorded. — VERIFIED
- **Evidence:** `payments.controller.ts` (`GET/POST /api/v1/payments`, `POST /:id/refund`, `GET /summary`); `payments.service.ts` payment/deposit/refund/adjustment, methods, session balances, refund limits; `apps/web/app/(app)/payments/page.tsx` and payment components; tests `m16-payments.integration.spec.ts` and `m16-refunds.integration.spec.ts`.
- **Verification:** Automated integration in CI M1.4 gate plus web component tests.
- **Gap:** Receipts, customer-debt reporting and richer financial reporting are not complete; no browser E2E. Basic payment recording itself is verified.

### 14. SMS can be sent through a configured provider. — PARTIALLY VERIFIED
- **Evidence:** durable enqueue/outbox/relay/BullMQ/worker pipeline in `apps/api/src/tenant/sms/sms.controller.ts`, `sms.service.ts`, `apps/api/src/worker/`; `m16-sms.integration.spec.ts`; `mock-sms` provider; `melipayamak-sms.provider.ts` adapter with unit tests; `apps/api/src/worker/sms-provider.ts:62-79` explicitly returns `{ kind: "config_error", code: "REAL_DISPATCH_DISABLED" }` from `ControlledSmsDispatchProvider`.
- **Verification:** Automated mock/worker integration and adapter unit tests; CI M1.4 gate includes SMS/worker integration. **No live provider dispatch has been run**, and production real dispatch is intentionally disabled by code pending durable-unknown/reconciliation.
- **Remaining:** Provider contract/account/credentials/sender line; enable real transactional dispatch only with durable-unknown/reconciliation design; delivery-status callback/polling and credit accounting; marketing SMS remains Phase 2/hard-disabled. This is a **production launch blocker for SMS**.

### 15. SMS history is available. — VERIFIED
- **Evidence:** `sms.controller.ts` (`GET /api/v1/sms/messages`, `GET /messages/:id`, `GET /templates`); `sms-view.tsx`, `sms-detail-panel.tsx`, `sms-toolbar.tsx`, `sms-rows.tsx`; `m18-sms-read.integration.spec.ts` covers list/filter/date/pagination/detail/templates/isolation.
- **Verification:** Automated integration in M1.4 CI gate plus web component tests.
- **Gap:** History reflects mock/internal states; real provider delivery reports and credit balance are not available (UI explicitly says credits are not fetched). Criterion’s history requirement is met; production SMS accounting is not.

### 16. The dashboard displays accurate metrics. — PARTIALLY VERIFIED
- **Evidence:** `apps/api/src/tenant/reports/reports.controller.ts` (`/api/v1/reports/dashboard`, `appointments`, `customers`, `employees`, `services`, `revenue`); `reports.service.ts`; `reports.types.ts`; `apps/web/components/dashboard/dashboard-view.tsx` and `reports-workspace.tsx`; tests `reports.integration.spec.ts`, `reports.operational.integration.spec.ts`, `reports.services.integration.spec.ts` and web report component tests.
- **Verification:** Automated integration in M1.4 CI gate and web component tests; dashboard/reports are no longer absent.
- **Remaining/gap:** The dashboard shows a verified subset (today’s appointments, active sessions, payments/revenue, new customers, outstanding summary) and reports cover appointments/customers/employees/services/revenue; PRD §16 metrics such as SMS statistics and explicit retention rate are not implemented, and not every §16 metric is on the dashboard. Complete the metric contract/UI and add exact seeded browser evidence.

### 17. Super Admin can manage Tenants. — PARTIALLY VERIFIED
- **Evidence:** platform auth/tenant/cluster/health/audit/settings controllers in `apps/api/src/platform/`; `tenant-admin.controller.ts` exposes list/detail/create/provisioning status/retry; `tenant-lifecycle.service.ts` implements suspend/reactivate and is tested by `tenant-lifecycle.integration.spec.ts`; no platform route under `apps/web/app`, no `/cp/v1/tenants/:id/suspend` or reactivate controller route; no support gateway/user/subscription/billing UI.
- **Verification:** Platform unit tests and API integration specs exist; M1.8 platform integration is now a CI job through W0-3 (`m18-platform-integration`; hosted run `52067333726` passed 57/57 tests). The prior e208 baseline lacked this job.
- **Remaining:** Expose tenant suspend/reactivate routes, add separate Super Admin UI, decide minimum support-management scope (M18 CI integration completed by W0-3).

### 18. Database backup and restore are tested. — PARTIALLY VERIFIED
- **Evidence:** `scripts/backup/m19-backup.mjs`, `m19-restore.mjs`, `scripts/backup/lib/*`; 17 test files under `tests/backup/`; `docs/implementation/runbooks/m1.9-backup-restore.md` states backup/restore implemented and a disposable-target drill executed; runbook records real PostgreSQL 16 drill and permission/isolation checks.
- **Verification:** Backup unit tests exist; W0-3 added a dedicated CI job (`backup-tests`; hosted run `52067333726` passed), while the prior e208 baseline lacked this job. The recorded drill is manual documentation evidence and was not rerun in this assessment. No scheduled backup, retention/offsite policy or production restore automation exists.
- **Remaining:** Run a current staging restore drill, define retention/offsite/RPO-RTO and target restoration credentials (CI integration completed by W0-3).

### 19. Mobile usability is verified. — NOT VERIFIED
- **Evidence:** `apps/web/app/layout.tsx` (`lang="fa" dir="rtl"`), responsive CSS in `apps/web/app/globals.css` (including small-viewport rules) and mobile navigation in `app-shell.tsx` exist. `apps/web/public`, a web app manifest, icons and service worker are absent; no mobile Playwright project, Lighthouse run, accessibility audit or real-device test exists (E2E only runs auth scenarios in `e2e/tests/`).
- **Verification:** Source present only; **no mobile usability verification**. PWA is absent; advanced offline PWA is Phase 3, but the basic manifest/service-worker scope still needs a product decision.
- **Remaining:** Add representative mobile browser/device tests, fix issues found, define basic PWA scope, and run mobile Lighthouse/accessibility checks.

### 20. Critical security tests pass. — PARTIALLY VERIFIED
- **Evidence:** CI run `51948729140` all six jobs success; W0-3 run `52067333726` all eight jobs success, including unit tests (`apps/api/src/**/*.spec.ts`), auth/authorization and permission-matrix specs, rate-limit tests, M1.2/M1.3/M1.4 integration, 289-assertion privilege harness, browser auth E2E, backup tests and M18 platform integration.
- **Gaps:** No ZAP/DAST or external penetration test; no CSP/security-header middleware in `apps/api/src/main.ts` or `apps/web/next.config.ts`; support access gateway (ADR-014) is not implemented; tenant role secrets are local `0600` files, not an external secret manager; production TLS/secret handling is absent. Unit/integration security tests and W0-3 CI gates pass; full production security verification is incomplete.

---

# Task C — Production launch gap assessment

### 1. Frontend/product UX completeness — PARTIAL
Implemented: Persian/RTL UI; login/register/verify/reset; customers; appointments (day/week); services; sessions; payments; SMS; settings; reports/dashboard; mobile-responsive CSS. Gaps: `apps/web/app/(app)/expenses/page.tsx` is still `ComingSoon`; no custom-field management/value UI; no customer import/export or category/tag management UI; service image/employee/category management UI absent; appointment month view/breaks/holidays/recurrence/waitlist UI absent; no Super Admin UI; dashboard does not cover all §16 metrics (e.g. SMS stats/retention); no basic PWA manifest/service worker; no browser/device coverage beyond auth smoke.

### 2. Backend and domain functionality — PARTIAL
Implemented: control-plane/platform auth and tenant provisioning; tenant connection manager; customers/search/import APIs; custom fields; sessions/service lines/snapshots; photos/presigned S3; appointments/conflicts/buffers/status; services/categories/assignments; payments/refunds/deposits; SMS outbox/worker/history; reporting read models; backup/restore tooling. Gaps: real email transport; real SMS dispatch disabled; customer export/privacy workflows absent; platform lifecycle routes/UI incomplete; support gateway absent; subscriptions/billing absent; Phase 2/3 features intentionally absent (see exclusions).

### 3. Authentication, authorization, tenant isolation and security — PARTIAL (strong core)
Implemented: RS256 JWT + rotation/grace; HttpOnly/Secure cookie handling; deny-by-default global guard; canonical 31-permission RBAC; custom roles; platform MFA; rate limiting; server-side tenant resolution; database-per-tenant; 289-assertion harness; unit/integration/browser auth tests. Gaps: no CSP/security headers; no external secret manager/KMS; support access gateway (ADR-014) absent; no DAST/penetration test; S3 bucket public-access hardening is best-effort; local secret files; production TLS/network controls not deployed. W0-3 added M18 platform integration to CI (run `52067333726`).

### 4. Database migrations, backup and restore — PARTIAL
Implemented: control-plane migrations (`packages/db-control/prisma/migrations` 3 migrations), tenant migrations (`packages/db-tenant/prisma/migrations` 7 migrations), migration runner/sweeper/schema gate, backup/restore scripts + 17 test files + runbook with recorded disposable PG16 drill. Gaps: no scheduled/offsite backup, retention policy or production restore automation; restore is same-major-version/dedicated-target only; credentials not restored; no current staging restore drill; RPO/RTO not decided; production cluster/backup target not provisioned. W0-3 added backup tests to CI (run `52067333726`).

### 5. SMS real provider integration and consent controls — PARTIAL / PRODUCTION BLOCKER
Implemented: provider-independent contract; mock and Melipayamak adapters; durable outbox/BullMQ/worker/retry/reconciliation tests; SMS history/templates UI; customer opt-out/marketing-opt-in fields; transactional vs marketing separation; marketing hard-disabled. Gaps: `ControlledSmsDispatchProvider` permanently returns `REAL_DISPATCH_DISABLED`; no live provider credentials/sender line or real dispatch; no delivered-status callback/polling; no credit ledger or `/sms/credits` route; no webhook/ID reconciliation; provider contract/account/pricing decision open. Consent controls exist at data/worker level but are not a complete customer-facing consent management workflow (also privacy gap).

### 6. Subscription, payment and billing decisions — PRODUCT DECISION / NOT IMPLEMENTED
Payments/refunds/deposits are implemented for tenant operations. Subscription plans, billing records, plan-limit enforcement and gateway integration are not present; PRD §18 tiers and billing are not implemented. Product owner must decide whether public launch is free/controlled-pilot, manual invoicing/bank transfer, or gateway billing; Q2 (payment gateway) and pricing/tax decisions remain open. This is a commercial/production decision, not a Phase 2/3 feature.

### 7. Hosting, deployment and infrastructure — NOT READY
Only local-development Compose/Dockerfiles exist (`docker-compose.yml`, `infrastructure/docker/*.Dockerfile`), all credentials are throwaway dev values bound to localhost; ADR-007 (Docker Compose + Nginx) is still **Proposed**; hosting/data-residency decision open. `infrastructure/nginx/nginx.conf` proxies `/api/` to `http://api_upstream/` stripping the `/api` prefix, which does not match the API’s `/api/v1` routes (a deployment bug unless rewritten); no production compose/K8s, no TLS/domain, no HA/scaling, no production worker/queue/redis hardening, no deployment/rollback automation.

### 8. Domain, HTTPS, storage and email configuration — NOT READY
No domain/TLS/certificate configuration; no production S3-compatible bucket/credentials/private bucket policies (only S3Mock in dev/CI); no production email provider (see criterion 1; production mock is rejected and SMTP/HTTP adapters throw); secrets are generated local files, not an external manager; environment templates are dev-only.

### 9. Monitoring, logging, alerts and incident response — NOT IMPLEMENTED
`infrastructure/monitoring/` contains only `.gitkeep`; health endpoints (`/healthz`, platform health) exist, but no Prometheus/Grafana dashboards, alert rules, centralized logs, backup/restore alerts, error tracking, on-call/incident runbook, or SLOs. Logging is structured in some services but not centralized or retention-controlled.

### 10. Load/performance testing — NOT VERIFIED
No k6/load-test harness, no SLO thresholds, no Lighthouse/performance CI. Only a limited M1.3 capacity smoke (20 tenants) exists. Pooler sizing, per-tenant connection limits, API latency, worker throughput and database I/O under realistic load are unverified.

### 11. Privacy, retention and legal/product decisions — PARTIAL / P1 LEGAL EXPOSURE
Schema contains consent/opt-out fields and audit tables; customer deletion is soft delete; no customer data export endpoint/UI, no consent write/read management workflow, no hard deletion/anonymization job, no retention/purge job, no privacy policy/terms pages or DPA/legal decision. Open product/legal decisions include data residency (Q3), photo/medical note retention (Q5), SMS consent wording/opt-out and backup deletion implications. Holding identifiable customer data without these workflows is a launch risk.

### 12. Staging, acceptance testing, rollback and production release — NOT IMPLEMENTED / NOT VERIFIED
No staging environment or deployment manifest; no release/rollback runbook beyond developmental docs; no production migration/rollback exercise; CI is green on disposable infrastructure but there is no staging acceptance, browser acceptance beyond auth smoke, load test, restore drill, or production release checklist. `docs/release/README.md` is not a release procedure.

### Launch gap separation

**MVP launch blockers (functional/acceptance/product):**
1. Real production email transport + browser-verified registration/verification/password recovery (criterion 1).
2. Real transactional SMS provider enablement with safe reconciliation/status and production credentials (criterion 14).
3. Custom-field management/value UI (criterion 6); service image/employee/category management UI (criterion 12); complete dashboard/report metric contract (criterion 16); Super Admin UI + tenant suspend/reactivate routes (criterion 17); mobile usability/PWA verification (criterion 19); full security verification incl. headers/support access/DAST (criterion 20).
4. Privacy/data-lifecycle workflows (consent capture/read, export, deletion/anonymization, retention) before real customer data.
5. Production deployment foundations: hosting/residency decision, TLS/domain, production configuration/secrets/storage/email, correct Nginx routing, worker deployment.
6. Backup/restore automation + current restore drill; staging acceptance and rollback procedure.

**Production operational requirements (required before scaling/real operations):**
- Monitoring/alerting/logging/incident response and on-call; error tracking; backup/restore alerts.
- Load/performance/SLO testing and capacity sizing; HA/multi-cluster; connection/pooler controls at scale.
- External secret manager/KMS; key rotation; production TLS/network hardening; vulnerability management and DAST/pen test.
- Scheduled backup retention/offsite/DR, RPO/RTO and restore drills; production migration/rollback automation.
- Subscription/billing/payment-gateway decision and implementation if charging; tax/invoice/legal compliance.
- Support access gateway/hosted support workflow (ADR-014) and operational administration.

**Phase 2 features — not required for initial launch:**
Online booking/public booking, automated SMS, marketing campaigns, customer retention engine, loyalty program, advanced analytics, employee management (beyond minimum employee assignment/authorization foundation), commission management. (Marketing SMS consent/unsubscribe design remains important, but campaign automation is Phase 2.)

**Phase 3 features — not required for initial launch:**
Multi-branch, customer portal, advanced PWA/offline, AI assistant, voice-to-text, inventory, product sales, advanced analytics/warehouse. Basic mobile usability remains a §26 criterion; advanced offline PWA is excluded.

---

# Task D — Dependency-aware roadmap to public MVP launch

Priority rationale: P0 = must close before a public launch with real customer data; P1 = required production-operational readiness shortly after/alongside launch; P2 = resilience/scale improvements. Each package is deliberately vertical and evidence-based.

| ID | Priority | Work package | Depends on | Deliverable | Acceptance criteria / evidence | Execution |
|---|---|---|---|---|---|---|
| R1 | P0 | Production email transport + onboarding/recovery acceptance | Provider/domain decision | SMTP or HTTP `MailTransport` adapter, production config validation, domain sender, browser E2E for register→verify→login and forgot→reset | Real email delivered; no mock in production; registration and reset E2E pass in staging; tests + runbook | Hermes can implement adapter/config/tests after product owner selects provider/domain; provider account/domain requires owner |
| R2 | P0 | Production deployment baseline | ADR-007/hosting/data-residency decision | Production Compose/K8s manifest (as decided), TLS/domain, correct Nginx `/api` routing, env/secret configuration, API/web/worker/Redis/S3 deployment, staging, rollback runbook | Staging deploy from clean environment; HTTPS; API/web/worker healthy; deploy and rollback exercised; no dev credentials | Product owner/ops chooses hosting/domain/residency; Hermes can implement manifests/runbooks and CI deploy checks |
| R3 | P0 | Real transactional SMS dispatch + delivery/credit reconciliation | SMS provider contract/account/sender-line decision | Enable safe real dispatch with durable-unknown/reconciliation, errors/retries, delivery-status handling, credit accounting/limits | Mock and live provider tests; accepted/rejected/ambiguous behavior; no duplicate send; delivery report/credit visible or explicitly scoped | Hermes can implement code/tests; product owner must fund/provide provider account and decide pricing/sender lines |
| R4 | P0 | Privacy/data lifecycle + retention | Legal/product retention + consent decisions | Consent capture/read APIs/UI, customer export, deletion/anonymization workflow, retention job/config, audit evidence, privacy/terms content placement | Export/delete/consent/retention tests; operator workflow; data deletion policy documented; backups retention implications decided | Product owner/legal must decide policy; Hermes can implement workflows after decisions |
| R5 | P0 | Backup/restore production readiness | R2 (production/staging DB) | Scheduled backups, retention/offsite policy, backup status/metrics, current restore drill, CI integration of `tests/backup` (completed by W0-3) | Backup and restore drill passes on staging; restore includes control/tenant DBs; RPO/RTO/retention documented; tests in CI | Hermes can update scripts/tests/runbook; infra/credentials and retention policy require product/ops decision |
| R6 | P0 | CRM custom fields + customer import/export/category/tag UI | Existing custom-field/import APIs | Web custom-field manager, customer value entry/display, import/export UI, category/tag management where in scope; browser tests | Criterion 6 automated browser journey; owner can create fields/values; import preview/commit; export/download; no API-only gap | Hermes can implement independently on existing APIs; export product rules require owner confirmation |
| R7 | P0 | Service configuration UI completion | Existing service/category/employee APIs | Service image upload/display, employee assignment management, category management UI; component/browser tests | Criterion 12 browser journey; owner can configure all PRD §15 fields; permissions enforced | Hermes can implement independently |
| R8 | P0 | Dashboard/report metric completion | Existing reports read models | Complete PRD §16 metric set with exact definitions (SMS stats, retention, popular services, employee performance as applicable), dashboard/report UI, seeded exact tests | Seeded integration/browser tests match exact numbers; date ranges; permission gating; missing metrics implemented or formally scoped out | Product owner confirms metric definitions; Hermes can implement/tests |
| R9 | P0 | Super Admin minimum UI + tenant lifecycle routes | Existing platform APIs/lifecycle service | Separate admin UI shell, tenant list/detail/provision/retry/suspend/reactivate, audit/health views; M18 integration CI job (completed by W0-3) | Tenant suspend/reactivate e2e API + UI; platform audience/permission tests; M18 integration in CI | Hermes can implement after minimum scope approved; product owner decides support/billing UI scope |
| R10 | P0 | Mobile usability + basic PWA verification | Basic PWA scope decision | Playwright mobile viewport/device checks, Lighthouse/accessibility checks, manifest/icons/service-worker if basic PWA approved; fixes | Criterion 19 automated mobile checks pass; installability/offline scope documented; 360px/auth/forms/upload flows verified | Hermes can implement tests/fixes; product owner chooses basic PWA scope |
| R11 | P0 | Security hardening and validation | R2 for deployment controls; product decision on pentest | CSP/security headers, M18 CI coverage (completed by W0-3), support access gateway (ADR-014) or explicit scoped deferral, secret-manager integration plan, ZAP/DAST and focused pen test | Critical security tests + DAST/pen test report with no unresolved critical/high; headers verified; support access restricted/audited | Hermes can implement headers/tests/CI; external pentest/secret manager/acceptance requires owner |
| R12 | P1 | Monitoring, logging, alerts, incident response | R2 | Prometheus/Grafana or managed equivalent, centralized logs, alert rules for API/worker/DB/backup/auth, error tracking, on-call/incident runbook | Dashboards and alerts fire in staging; health/SLO views; incident runbook exercised | Hermes can define configs/runbooks; hosting/accounts require owner/ops |
| R13 | P1 | Load/performance and operational acceptance | R2, R12 | k6/load scenarios for auth/customer/session/appointment/payment/SMS worker, thresholds, capacity sizing; staging acceptance + rollback test | SLO thresholds met; pooler/capacity behavior documented; rollback exercised with data | Hermes can write/run tests in staging; production thresholds/capacity require owner |
| R14 | P1 | Subscription/billing decision and implementation | Product/finance decision | Decision record (free/pilot/manual invoice/gateway), plan/limit enforcement if needed, billing records/invoicing or manual process | Billing/limit tests or documented manual process; terms/refund/tax policy approved | Product owner/legal decision; Hermes can implement after decision |
| R15 | P2 | Production resilience/scale hardening | R2–R5, R12–R13 | HA/multi-cluster, external secret manager/KMS, full DR/RPO-RTO, automated deployment/CD, advanced observability, capacity scaling | Documented and exercised failover/DR; secrets rotated; automated deploy rollback; SLOs monitored | Requires product/ops decisions and infrastructure; Hermes can implement supporting automation |

**Suggested order:** R1 and R2 can run in parallel after provider/hosting decisions; R3/R4/R5 depend on those decisions; R6–R10 are independent product UI/acceptance tracks that can proceed in parallel on existing APIs; R11 follows R2 for deployment-level controls but code-level header/CI work can start now; R12–R14 follow staging; R15 is post-pilot/scale.

---

## Final answer: what exactly remains before a safe public launch?

The backend architecture and core transactional product are credible, but **the public product is not launch-ready**. Before a public website with real customers, the team must:

1. Replace the mock-only email path with a real provider and prove registration/verification/recovery end to end in a browser.
2. Close the remaining PRD §26 gaps: custom fields UI, service configuration UI, complete dashboard metrics, Super Admin UI and tenant lifecycle routes, mobile/PWA verification, and full security verification.
3. Make real transactional SMS dispatch operational with safe reconciliation, provider credentials and delivery/credit handling.
4. Implement privacy/data-lifecycle workflows and decide retention/consent policy before storing identifiable customer data.
5. Provision production infrastructure: hosting/residency decision, TLS/domain, correct routing, secrets, storage, worker deployment and staging.
6. Establish scheduled backup/restore with a current drill, then monitoring, alerting, incident response, load testing and release/rollback procedures.

Phase 2 features (online booking, marketing automation, retention/loyalty, advanced analytics, employee/commission management) and Phase 3 features (multi-branch, customer portal, advanced PWA/AI/voice/inventory/product sales) are **not** launch blockers and should remain out of the public MVP scope.

**No product-repository changes were made during this assessment.** Group 4 remains unmerged and protected; this report is published separately in `ehssanehs/Gpt`.
