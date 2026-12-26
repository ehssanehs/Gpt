# Beauty Platform — MVP Completion Execution Plan

**Plan date (UTC):** `2026-12-26T14:52:30Z`  
**Revision:** 2 — independent review corrections C-01–C-05 applied; documentation-only update.  
**Planning status:** planning-only; no implementation authorized by this document.  
**Verified product baseline:** `ehssanehs/beauty-platform` `main` = `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` (PR #74 merge; tree `afdf07984a62bedfcdec813225a339479c3de454`)  
**Baseline verification:** GitHub API read-only check; local analytical tree `/root/beauty-platform-m1.14.2-integration` at `d7b5ef69dff916f55735ac488cebbe12c307d1c5` has the same tree; worktree state remains `2 M` plus `?? apps/api/src/auth/fixture-recovery/` (the five Group 4 protected paths), with **no product edits made by this plan**.  
**Existing CI evidence:** GitHub Actions run `51948729140` on `e208cfc4…` completed `SUCCESS`, all six jobs passing (Build/Lint/Unit, M1.2, M1.3, M1.4/M1.5/M1.7 tenant integration, 289-assertion PostgreSQL harness, browser auth E2E).  
**Mandatory inputs read:** `docs/beauty-platform/MVP-acceptance-and-production-launch-readiness-assessment.md` (ehssanehs/Gpt), `docs/product/prd-v1.0.md` §25–§26, `docs/architecture/prd-compliance.md`, `docs/architecture/testing-strategy.md` §15, current main source/tests, `M1.14.2` final consolidation/integration reports and merged PR history through PR #74. Historical implementation-plan statuses were not carried forward as current status.

> **Planning boundary:** This document specifies work and acceptance gates. It does not modify product source, create branches/commits/PRs, dispatch CI, merge, or touch credentials. Group 4 fixture-recovery tooling is explicitly outside production scope and must remain untouched.

## 0. Executive decision

**Verdict: the product is not ready for public launch; this plan closes the remaining MVP gaps before launch.** The verified baseline has a strong multi-tenant backend and green existing CI, but the independent assessment records **10 VERIFIED / 9 PARTIALLY VERIFIED / 1 NOT VERIFIED** PRD §26 criteria, plus production-operational gaps (real email/SMS, privacy, hosting/TLS/storage, monitoring, backup drill, mobile/Lighthouse, security validation).

The plan uses five waves. **Nominal remaining launch-scope effort: 131.5 engineering-days** (estimation range 115–147 engineering-days, excluding calendar lead time, vendor waits, external pentest, and ChatGPT review turnaround; W1-5 grew by 2 days for the audited tenant-retirement lifecycle and W2-1 has a contingent +4–6 days if D-14 requires phone/dual-channel verification). The critical path runs through provider/hosting decisions, production infrastructure, real email/SMS enablement, and final acceptance; product UI work can run in parallel. No calendar dates are asserted because team capacity is not defined.

### Wave summary

| Wave | Purpose | Tasks | Nominal engineering-days |
|---|---|---:|---:|
| Wave 0 | Decisions, baseline quarantine, verification/CI gates | 3 | 5.5 |
| Wave 1 | Core product UI and appointment/financial surface completion | 9 | 47.0 |
| Wave 2 | Identity, real communication, privacy and security | 5 | 35.0 |
| Wave 3 | Production infrastructure, data protection and operations | 5 | 27.0 |
| Wave 4 | Final acceptance, independent review and release approval | 5 | 17.0 |
| **Total** | | **27** | **131.5** |

Priority split: **P0 117.5 days; P1 14.0 days**. P1 items are completeness/privacy-adjacent work that should be completed before public launch unless the product owner records an explicit accepted deferral; they do not silently replace any §26 criterion.

## 1. Verified baseline and scope rules

### 1.1 Current evidence classes

- **Backend implemented:** source, controller/service and schema exist and relevant automated tests exist. This does not prove browser behavior or production readiness.
- **Frontend implemented:** source/page/component exists; a component test may exist. This does not prove an authenticated browser workflow or production configuration.
- **Integration verified:** an existing automated integration or architecture-harness test exercises the behavior; existing CI run is cited where applicable. This plan does not rerun those suites.
- **Browser/E2E verified:** an existing Playwright browser test proves the user-facing workflow on the current assertion surface.
- **Production operational readiness verified:** a real staging/production environment, provider, backup, TLS/secrets/monitoring and release procedure has actually been exercised. Source presence never establishes this class.

### 1.2 Scope rules

- Phase 1 / MVP is exactly PRD §25’s Phase 1 list; Phase 2 and Phase 3 features are excluded from launch blockers.
- Group 4 (`apps/api/scripts/e2e-primary-password-reset.ts`, `apps/api/src/auth/fixture-recovery/control-database-target.ts`, `apps/api/src/auth/fixture-recovery/fixture-recovery.module.ts`, `apps/api/src/auth/password-recovery/password-recovery.service.spec.ts`, `apps/api/src/auth/password-recovery/password-recovery.service.ts`) is **not** part of production scope.
- A task may be marked complete only when its acceptance evidence is attached and independently reviewable; implementation alone is not acceptance.
- Existing successful tests are reused by commit SHA. Only changed packages, affected integration surfaces, or explicitly required release gates are rerun.
- The existing dirty integration worktree is preserved. Future implementation must use a clean branch/worktree from the verified main baseline after separate authorization; never use broad staging, reset, clean, stash, fixture recovery, credential access, or Group 4 inclusion.

## 2. Verified MVP Gap Register — all 20 PRD §26 criteria

**Status sources:** the published readiness assessment (10 VERIFIED, 9 PARTIALLY VERIFIED, 1 NOT VERIFIED) and the source paths listed there. `P0` = must close for public launch; `P1` = close before launch if in accepted scope, otherwise record an owner-approved deferral; `P2` = post-launch. Surface status uses: **BE** backend, **FE** frontend, **INT** integration, **E2E** browser, **OPS** production operations.

### 1. A business can register — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/auth/registration/registration.controller.ts`, `registration.service.ts`; `apps/web/app/register/page.tsx`, `components/auth/register-view.tsx`, `verify-email-view.tsx`; M1.2 registration/verification integration tests in `apps/api/src/auth/integration/m1.2.journey.integration.spec.ts` (CI job M1.2). **Current contract is email verification** (`email_verify` token, `verify-email`); PRD §4 permits email and/or phone registration, while `docs/architecture/testing-strategy.md` §7.1 journey 1 describes **phone verification → dashboard**. Existing browser suite covers auth login/resilience, not the full registration/verification journey.
- **Surface:** BE yes; FE yes; INT yes; E2E no for registration/verification; OPS no.
- **Actually missing:** `apps/api/src/auth/mail/mail.factory.ts` supports only mock; `smtp`/`http` throw and production + mock is rejected. `MockMailTransport` is in-memory. No browser journey proves a real user verifies the account. **Unresolved D-14:** required verification channel(s), whether email and phone are both mandatory, and password-recovery channel(s); no channel is selected by this plan and current auth contracts/tests must not be silently changed.
- **Required work:** D-14 decision, then W2-1 for the approved channel delivery path; W2-4 for recovery abuse checks; W2-2 if phone OTP is required. Real provider/config plus browser onboarding/recovery E2E for the approved channel(s); do not silently change existing auth contracts/tests.
- **Required verification:** channel-specific browser E2E (staging mailbox for email; phone/OTP delivery for phone; both if mandated), fail-closed startup without real transport, token expiry/single-use, no secrets in logs/artifacts. **Deps:** D-03, D-14, staging domain.

### 2. A Tenant can be provisioned automatically — VERIFIED — P1
- **Source/tests:** `apps/api/src/auth/provisioning/provisioning.service.ts`, `apps/api/src/platform/tenants/tenant-admin.service.ts`; M1.2 journey provisioning/retry tests (CI), M1.3 bootstrap/connection suites. 
- **Surface:** BE yes; FE not applicable for automatic provisioning; INT yes; E2E not independent; OPS not yet deployed.
- **Actually missing:** no functional gap in source verification; the public path still depends on W2-1 approved verification-channel delivery; production provisioning has not been exercised in staging/production.
- **Required work:** W3-6/production acceptance and W4-1 evidence; preserve M1.2 regression. **Verification:** clean staging registration→provision→ready and retry/idempotency. **Deps:** W2-1, W3-2.

### 3. Each Tenant has an independent PostgreSQL database — VERIFIED — P1
- **Source/tests:** control-plane `TenantDatabase` in `packages/db-control/prisma/schema.prisma`; `apps/api/src/auth/provisioning/provisioning.service.ts`; tenant connection module in `apps/api/src/tenant/`; M1.2 isolation floor, M1.3 connection integration, 289-assertion harness.
- **Surface:** BE yes; FE n/a; INT yes; E2E n/a; OPS not yet production-clustered.
- **Actually missing:** production topology/residency, pooler/connection sizing and backup target are undecided/unexercised.
- **Required work:** W3-1/W3-2/W3-6; final harness regression W4-3. **Verification:** staging distinct DB/role test plus production deployment evidence. **Deps:** D-01/D-10.

### 4. Tenant isolation tests pass — VERIFIED — P0 (release regression)
- **Source/tests:** `apps/api/src/tenant/business/isolation.integration.spec.ts` (cross-tenant matrix); M1.3 isolation suites; `tests/architecture/postgresql-privileges/` 289-assertion harness; CI run `51948729140` success.
- **Surface:** BE yes; FE n/a; INT yes; E2E not tenant-permission-specific; OPS not independently repeated on production.
- **Actually missing:** no P0 source isolation defect in current evidence; M18 platform integration was not a CI job before W0-3, and staging isolation remains to be run.
- **Required work:** W0-3 gate, W4-3 final staging/production regression. **Verification:** harness + isolation matrix + M18 at release SHA with disposable services. **Deps:** W3-2.

### 5. Users can create customer profiles — VERIFIED — P1
- **Source/tests:** `apps/api/src/tenant/business/customers.controller.ts`, `customers.service.ts`; web `apps/web/app/(app)/customers/*`, `components/customers/customer-form.tsx`, `customer-profile.tsx`; `customers.integration.spec.ts` (CI M1.4); web component tests.
- **Surface:** BE yes; FE yes; INT yes; E2E no dedicated browser customer creation; OPS no.
- **Actually missing:** browser journey and profile composition remain incomplete for custom fields/categories. **Required work:** W1-1/W1-9 and W4-1/W4-2 browser flow.
- **Verification:** browser create/edit/list/profile with isolation/permissions; existing integration stays green. **Deps:** W1-1.

### 6. Customer custom fields work — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/business/custom-fields.controller.ts`, `custom-fields.service.ts`, customer value routes in `customers.controller.ts`; schema `CustomFieldDefinition`/`CustomerCustomValue`; `custom-fields.integration.spec.ts` (seven types, validation, presets, reorder, soft-delete, transaction). 
- **Surface:** BE yes; FE **no** management/value UI; INT yes; E2E no; OPS no.
- **Actually missing:** owner-facing field manager, value entry/display, permission/error states. **Required work:** W1-1. **Verification:** API regression + component + browser field creation/value/profile read. **Deps:** existing API; none beyond W0-1.

### 7. Multiple sessions can be recorded — VERIFIED — P1
- **Source/tests:** `apps/api/src/tenant/business/sessions.controller.ts`, `sessions.service.ts`; web `apps/web/app/(app)/sessions/*`, `components/sessions/*`; `sessions.integration.spec.ts` (multiple/history tests; CI M1.4); component tests.
- **Surface:** BE yes; FE yes; INT yes; E2E no dedicated session browser test; OPS no.
- **Actually missing:** browser journey for authenticated session create/photo/view/history and production storage/photo verification. **Required work:** W4-2; W3-2 storage. **Verification:** browser session lifecycle + photo upload/retrieval. **Deps:** W3-2.

### 8. Session photos can be securely uploaded — VERIFIED — P0 (production storage)
- **Source/tests:** `apps/api/src/tenant/business/photos.controller.ts`, `apps/api/src/tenant/media/*`; `photos.integration.spec.ts` presign/upload/confirm/signed read/EXIF (CI M1.4, S3Mock); web `apps/web/lib/photo-upload.ts`, galleries.
- **Surface:** BE yes; FE yes; INT yes against S3Mock; E2E no; OPS no (no production bucket/private policy).
- **Actually missing:** production S3-compatible bucket, least-privilege/IAM, private access, lifecycle, quotas; browser/device upload evidence. **Required work:** W3-2 and W4-2; malware scanning decision. **Verification:** staging private bucket/presign tests; no public read; upload UI browser test. **Deps:** D-01/D-06.

### 9. Historical sessions can be reviewed — VERIFIED — P1
- **Source/tests:** `sessions.controller.ts` list/detail; `components/sessions/session-list.tsx`, `session-detail.tsx`; `sessions.integration.spec.ts` audit before/after; CI M1.4; component tests.
- **Surface:** BE yes; FE yes; INT yes; E2E no; OPS not independently.
- **Actually missing:** browser historical review; production data/retention view. **Required work:** W4-2; retention in W2-3. **Verification:** browser old-session review and audit display. **Deps:** W2-3 for retention.

### 10. Appointments can be managed — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/business/appointments.controller.ts`, `appointments.service.ts`; web `appointment-calendar.tsx`, create/edit/detail, `lib/appointment-status.ts`; `m15-appointments.integration.spec.ts` (36 tests; CI M1.4); component tests.
- **Surface:** BE yes; FE partial; INT yes; E2E no appointment browser suite; OPS no.
- **Actually missing:** month view (current calendar is day/week), break/holiday handling, recurrence materialization/UI (schema has `AppointmentRecurrence`), waiting list absent from schema/API/UI; employee-specific schedules/advanced availability; deposit UX partial.
- **Required work:** W1-6 with owner scope decision. **P0 scope:** month view + approved breaks/holidays behavior; **P1:** recurrence UI/materialization and waitlist only if confirmed in approved M1 scope. **Verification:** integration/conflict/timezone tests plus browser calendar workflow. **Deps:** D-12.

### 11. Concurrent booking conflicts are prevented — VERIFIED — P0 (regression)
- **Source/tests:** `appointments.service.ts` conflict/status handling; GiST exclusion migration in tenant schema; `m15-appointments.integration.spec.ts` concurrent/overlap/buffer/reschedule tests; CI M1.4.
- **Surface:** BE yes; FE n/a; INT yes; E2E not concurrency-specific; OPS not load-tested.
- **Actually missing:** no source conflict bypass; production load-level contention not verified. **Required work:** W4-3 load/regression; W1-6 must preserve DB constraint. **Verification:** concurrent integration and k6 smoke against staging. **Deps:** W1-6/W3-2.

### 12. Services can be configured — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/business/services.controller.ts`, `services.service.ts`; web `apps/web/app/(app)/services/*`, `components/services/*`; service CRUD/categories/assignments in `m15-appointments.integration.spec.ts` (CI M1.4); component tests.
- **Surface:** BE yes; FE partial; INT yes; E2E no; OPS no.
- **Actually missing:** service image upload/display, employee assignment management UI, category CRUD management UI; maybe storage dependency for image. **Required work:** W1-3. **Verification:** browser configure image/employees/category; permission/isolation tests. **Deps:** W3-2 for image storage, W1-7 mobile.

### 13. Basic payments can be recorded — VERIFIED — P1
- **Source/tests:** `apps/api/src/tenant/business/payments.controller.ts`, `payments.service.ts`; `payments.integration.spec.ts`/`m16-refunds.integration.spec.ts`; web payments page/components; CI M1.4.
- **Surface:** BE yes; FE yes; INT yes; E2E no dedicated payment browser flow; OPS no.
- **Actually missing:** receipts, customer-debt reporting, richer financial reports (PRD §14 completeness); no browser payment flow. **Required work:** W1-8 (P1), W4-2. **Verification:** payment/refund/receipt/debt browser + existing integration. **Deps:** product receipt fields.

### 14. SMS can be sent through a configured provider — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/sms/sms.controller.ts`/`sms.service.ts`; `apps/api/src/worker/*`; `m16-sms.integration.spec.ts`, `apps/api/src/worker` tests; mock provider; `melipayamak-sms.provider.ts`; `apps/api/src/worker/sms-provider.ts` deliberately returns `REAL_DISPATCH_DISABLED`.
- **Surface:** BE pipeline yes; FE history/send UI yes; INT mock/worker yes; E2E no; OPS **no live provider**.
- **Actually missing:** **Melipayamak is already the selected provider; provider selection is not reopened.** Remaining gaps: account/contract readiness, sender line(s), credentials/config, credit/pricing limits, dispatch limits/cost controls, delivery-status callbacks/reconciliation; enable safe real dispatch and durable-unknown reconciliation; no live send verified. **Required work:** W2-2; W2-3 consent controls. **Verification:** Melipayamak sandbox/live test number send, retries/idempotency/reconciliation, delivery status/credit, marketing-disabled/consent checks. **Deps:** D-04.

### 15. SMS history is available — VERIFIED — P1
- **Source/tests:** `sms.controller.ts` list/detail/templates; `sms-view.tsx` and SMS components; `m18-sms-read.integration.spec.ts` (CI M1.4); component tests.
- **Surface:** BE yes; FE yes; INT yes; E2E no; OPS mock-only statuses/credits absent.
- **Actually missing:** real provider delivery status and credit balance; browser history/status smoke. **Required work:** W2-2 and W4-2. **Verification:** provider statuses reflected/history browser. **Deps:** W2-2.

### 16. The dashboard displays accurate metrics — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/reports/reports.controller.ts`, `reports.service.ts`, `reports.types.ts`; dashboard/reports components (`dashboard-view.tsx`, `reports-workspace.tsx`, panels); `reports.integration.spec.ts`, `reports.operational.integration.spec.ts`, `reports.services.integration.spec.ts` (CI M1.4); web tests.
- **Surface:** BE yes; FE yes for current subset; INT yes; E2E no exact seeded browser evidence; OPS not.
- **Actually missing:** complete PRD §16 metric contract: SMS statistics, explicit retention metric, and other defined metrics not on dashboard; exact definition/denominator/date-range behavior. **Required work:** W1-4; W2-2 data. **Verification:** seeded exact API + browser assertions, permission financial redaction, timezone/Jalali boundaries. **Deps:** D-11 metric definitions.

### 17. Super Admin can manage Tenants — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/platform/` controllers/auth/audit/health/settings/clusters/tenant admin; `tenant-lifecycle.service.ts` has suspend/reactivate; `tenant-admin.controller.ts` has list/detail/create/provisioning/retry only; `tenant-lifecycle.integration.spec.ts` exists but M18 integration is not in CI before W0-3; `docs/architecture/testing-strategy.md` §15 row 17 expects `cp/tenants.spec.ts` covering **create, suspend, reactivate, delete**.
- **Surface:** BE partial; FE **none** (no `/cp` UI); INT platform specs exist but not independently current CI; E2E none; OPS no.
- **Actually missing:** create/provisioning UI, suspend/reactivate HTTP routes, **delete/lifecycle-retirement** flow, separate Super Admin UI, minimum tenant/user/audit views, CI M18 gate, support-access gateway decision. Deletion must be a controlled, audited lifecycle process (confirmation, authorization, audit evidence, retention policy, tenant-isolation safeguards), not unrestricted physical delete. **Required work:** W0-3, W1-5, W2-3 retention policy, W2-5. **Verification:** API + browser + M18 CI; testing-strategy row 17 `cp/tenants.spec.ts` create/suspend/reactivate/delete plus safe lifecycle-retirement tests. **Deps:** D-09, D-15.

### 18. Database backup and restore are tested — PARTIALLY VERIFIED — P0
- **Source/tests:** `scripts/backup/m19-backup.mjs`, `m19-restore.mjs`, `scripts/backup/lib/*`; 17 files `tests/backup/*.test.mjs`; `docs/implementation/runbooks/m1.9-backup-restore.md` records a prior disposable PG16 drill.
- **Surface:** BE/tooling yes; FE n/a; INT unit tests not in CI; E2E n/a; OPS **no current scheduled backup/current drill**.
- **Actually missing:** CI integration of backup tests, scheduled backup/retention/offsite, current staging restore drill, RPO/RTO and restoration credentials. **Required work:** W0-3, W3-3. **Verification:** current staging drill evidence + CI + retention/restore report. **Deps:** D-06/D-10, W3-2.

### 19. Mobile usability is verified — NOT VERIFIED — P0
- **Source/tests:** `apps/web/app/layout.tsx`, `globals.css` responsive rules, `app-shell.tsx` mobile navigation; no manifest/service worker/public icons; Playwright only auth tests, no mobile project, no Lighthouse evidence.
- **Surface:** BE n/a; FE partial responsive source; INT n/a; E2E no; OPS no.
- **Actually missing:** 360px browser verification, Lighthouse mobile ≥90, accessibility checks, and an explicit separation of (1) responsive mobile web usability, (2) basic PWA only if confirmed as MVP with installability/offline shell, and (3) advanced PWA remain Phase 3. `docs/architecture/testing-strategy.md` §7.1 journey 12 expects PWA install prompt/offline shell and Chromium+WebKit; PRD header identifies “Responsive Web / PWA”, while §25 Phase 3 lists Advanced PWA. **Required work:** W1-7 + W4-2 after D-08. **Verification:** mobile Playwright at 360px + Lighthouse/accessibility report; install/offline-shell E2E only if D-08 selects basic PWA. **Deps:** D-08.

### 20. Critical security tests pass — PARTIALLY VERIFIED — P0
- **Source/tests:** CI run `51948729140` six jobs success; `apps/api/src/**/*.spec.ts`; auth/authorization/rate-limit/roles tests; M1.2/M1.3/M1.4 integration; 289-assertion harness; `e2e/tests/auth*.spec.ts` browser auth.
- **Surface:** BE tests yes; FE auth tests partial; INT yes for current CI; E2E auth only; OPS no.
- **Actually missing:** no CSP/security headers; no M18 CI gate; no support-access gateway (ADR-014); no ZAP/DAST/penetration test; no external secret manager/KMS; production TLS/secrets not exercised. **Required work:** W0-3, W2-5, W3-2, W4-3. **Verification:** headers on staging, support default-deny/audit tests, DAST baseline/pen test report, final security/isolation regression. **Deps:** D-09, W3.


---

## 3. Execution waves and sequencing

| Wave | Goal | Exit condition |
|---|---|---|
| **Wave 0 — Decisions, baseline, gates** | Protect the baseline, close owner decisions, make verification gates real | W0-1/W0-2 accepted; W0-3 CI gate planned/implemented; no unresolved decision blocks the next wave’s P0 path |
| **Wave 1 — Core product UI** | Finish the owner-facing product and critical customer/session/appointment workflows | Custom fields, services, dashboard metrics, Super Admin, appointment scope, mobile baseline, and agreed P1 CRM/financial surfaces accepted |
| **Wave 2 — Identity, communication, privacy, security** | Make real onboarding, recovery, SMS and data lifecycle safe | Approved D-14 channel and Melipayamak SMS verified, consent/dual-export/deletion/retention procedures accepted, security/support controls accepted |
| **Wave 3 — Production infrastructure** | Make the service deployable and operable with real data | Staging/production environments, TLS/domain/secrets/DB/S3, backup drill, monitoring and rollback accepted |
| **Wave 4 — Final acceptance and release** | Prove all 20 criteria and obtain independent release approval | 20/20 evidence matrix, mobile/Lighthouse, security/isolation/performance, production smoke, ChatGPT approval |

### 3.1 Proposed sequence changes and rationale

1. **Start W0 decisions before Wave 1**: email, SMS, privacy, hosting/residency, PWA scope and support-access decisions are needed by Waves 2–3. Starting the decision packet in Wave 0 prevents UI work from creating incompatible assumptions and avoids assuming provider/channel decisions; Melipayamak remains the selected SMS provider.
2. **Move mobile/PWA implementation into Wave 1, keep final Lighthouse acceptance in Wave 4**: criterion 19 is not verified now; doing only a Wave 4 test would turn acceptance into a late bug-fix phase. The final gate remains Wave 4.
3. **Treat expenses/receipts and customer categories/tags as P1 Wave 1 completeness, not new §26 blockers**: they are PRD §14/§6 areas but not the current §26 partial criteria; if the product owner chooses a smaller launch, record an explicit accepted deferral rather than calling them complete.
4. **Run W2-5 security/support-access in parallel with Wave 1 where possible**: headers and support-access architecture do not depend on UI completion; deployment-level validation waits for Wave 3 staging.
5. **Wave 3 can start as soon as D-01/D-02/D-10 are decided**, overlapping Wave 1/2 work; do not wait for all UI tasks. Verification-channel/email/SMS/privacy work must not wait for full production deployment, but live verification uses staging.
6. **Wave 4 is a gate, not a repair wave**: only release-blocking fixes found by final acceptance are allowed, each with targeted tests and independent review.
7. **No Phase 2/3 work is inserted into a wave**: online booking, campaigns, retention engine, loyalty, commissions, multi-branch, customer portal, advanced PWA/AI/voice/inventory/product sales remain outside this plan.

## 4. Task-level breakdown

Each task is independently reviewable. Estimates are engineering-days and are not calendar commitments. “Files” are expected touch points; exact paths may be adjusted during implementation review without changing scope.

### Wave 0

#### W0-1 — Baseline quarantine, worktree protection and decision log (P0, 0.5 day)
- **Objective:** Freeze the verified main baseline and preserve all existing protected state before any implementation.
- **Scope:** Record current main commit/tree and the five Group 4 paths; create future clean workspace only after separate authorization; preserve dirty/untracked files and fixture tooling; no product edits/credential access.
- **Files/modules:** No product source changes; evidence in reporting repo; future branch from main, not the dirty integration worktree.
- **Prerequisites:** ChatGPT acceptance of this plan; explicit implementation authorization.
- **Approach:** Capture SHA-256/status/tree/remote SHA; keep `/root/beauty-platform-m1.14.2-integration` untouched (`2 M`, `1 ??` directory containing the other three Group 4 files); document Group 4 excluded; create clean worktree/branch only in a later authorized task.
- **Tests required:** None; read-only `git status --short`, tree/SHA/file-hash checks; verify no source diff.
- **Acceptance criteria:** Baseline snapshot recorded; five protected paths preserved; no product diff; Group 4 explicitly excluded.
- **Evidence required:** Snapshot/file-hash manifest, status output, explicit protection statement.
- **Risk/rollback:** Accidental staging/clean/stash or using dirty tree as base; no destructive commands; restore only from local state if authorized; never rotate fixture credentials.

#### W0-2 — Product-owner decision packet and architecture/security decision closure (P0, 2 days)
- **Objective:** Resolve or explicitly stage decisions that block email/SMS, privacy, hosting, billing and security; record accepted ADR outcomes.
- **Scope:** Decision packet D-01–D-16; update architecture/decision documentation only; do not implement providers or infrastructure.
- **Files/modules:** `docs/architecture/architecture-decisions.md`, `docs/architecture/system-architecture.md`, `docs/security/*`, ADR-007/ADR-014 and decision records in reporting repo.
- **Prerequisites:** Product-owner/ChatGPT availability; architecture/compliance register.
- **Approach:** Present options, defaults, cost/lead time and reversibility; separate decisions unblocking W1 (PWA/support-access/tenant-retirement scope) from W2 (verification channel/email/SMS/privacy/export) and W3 (hosting/residency/TLS/secrets); do not block independent UI work on owner decisions; Melipayamak is fixed and is not reopened; record owner/status/expiry.
- **Tests required:** Documentation consistency check; no contradictory open-question statuses; ADR links resolve.
- **Acceptance criteria:** Every decision needed by a wave has an owner and a decision/status or explicit deferral; unresolved decisions block only their dependent task.
- **Evidence required:** Decision table with owner/status/rationale; updated ADR index.
- **Risk/rollback:** Decision latency delays W2/W3; proceed with provider-independent interfaces/parallel W1 work; never silently choose a provider.

#### W0-3 — Verification baseline and CI gate closure (P0, 3 days)
- **Objective:** Make verification gates used by this plan real and repeatable without duplicating expensive suites.
- **Scope:** Add CI path/job for existing backup tests; add `M18_INTEGRATION=1` platform integration gate with disposable services; document changed-path selection; keep all six existing jobs intact.
- **Files/modules:** `.github/workflows/ci.yml`, `apps/api/vitest.config.ts`, `package.json` scripts, `tests/backup/*` wiring, `docs/architecture/testing-strategy.md` evidence map.
- **Prerequisites:** Current main CI green; existing backup tests/platform integration specs.
- **Approach:** Explicit job steps, disposable PostgreSQL/Redis/pattern, no external secrets, failure semantics explicit, no product logic changes; preserve existing job names/PR/main triggers.
- **Tests required:** Workflow syntax/lint; local `node --test tests/backup/*.test.mjs`; targeted M18 integration where environment allows; verify existing test selection unchanged.
- **Acceptance criteria:** Backup tests and M18 integration discoverable/executable from CI or explicit documented job; no unrelated source change.
- **Evidence required:** Workflow diff, command output/CI job evidence, test-selection map.
- **Risk/rollback:** New jobs may expose pre-existing failures/cost; keep gate non-blocking only with owner approval; never weaken existing checks.

### Wave 1

#### W1-1 — Customer custom fields management and value UI (P0, 4 days)
- **Objective:** Expose existing custom-field backend through a complete owner/manager UI and customer value entry/display.
- **Scope:** Settings CRUD/list/reorder/apply-preset; all seven field types; customer create/edit/profile value entry/display; permission/error/empty states.
- **Files/modules:** `apps/web/lib/api/custom-fields.ts` (new), `apps/web/components/settings/custom-fields-*` (new), `apps/web/app/(app)/settings/page.tsx`, `components/customers/customer-form.tsx`, `customer-edit-view.tsx`, `customer-profile.tsx`, `customer-list.tsx`, relevant tests.
- **Prerequisites:** W0-1; existing custom-fields API and M1.4 integration tests.
- **Approach:** Typed client/form schema; reuse UI controls; permission guards; commit values through customer create/update transaction path; map API validation errors to field-level messages.
- **Tests required:** Web component tests for each type/validation/reorder/preset/permission/empty/error; existing API integration; browser journey create field→enter value→read profile.
- **Acceptance criteria:** Criterion 6 owner-facing workflow works end to end; browser evidence; no API-only field type; unauthorized mutation denied.
- **Evidence required:** Component/browser test logs, evidence report, exact paths/commands.
- **Risk/rollback:** EAV validation/stale values; hide configuration UI as rollback; no destructive data migration.

#### W1-2 — Customer import and CRM export data operations (shared export engine) (P1, 6 days)
- **Objective:** Make CSV import usable from web and deliver the **CRM operational export** through a shared export engine; keep it policy-distinct from the privacy/data-subject export in W2-3.
- **Scope:** Import upload/preview/commit UI; CRM export for authorized owner/manager business use (operations/migration/reporting) with approved columns, filters/limits and audit; a shared `CustomerExportService` with pluggable policy/authorization layers; W1-2 supplies the CRM policy/route; W2-3 supplies the privacy policy/route. No privacy-request identity workflow here, no arbitrary SQL/raw file access, no photos/internal audit unless D-16 explicitly approves.
- **Files/modules:** `apps/api/src/tenant/business/customers-import.controller.ts` wiring; new `apps/api/src/tenant/business/customers-export.service.ts` (shared bounded engine), `crm-customer-export.policy.ts`/controller; `apps/web/lib/api/customers.ts`; new import/export components; customer page integration; permissions/audit tests.
- **Prerequisites:** W0-2 D-16 export-policy decision; existing `customer:import` and customer read permissions/import service; W1-1 for custom values context; agree shared service interface with W2-3 before implementation.
- **Approach:** Reuse durable import preview/commit; shared streaming/bounded CSV engine with explicit columns/filter/date limits, Persian-safe UTF-8, row caps and audit (actor, purpose, columns, row count, tenant); W1-2 CRM policy checks CRM permission and CRM purpose; W2-3 privacy controller uses the same engine with separate identity/purpose/authorization policy; no duplicate exporter; no raw object keys/secrets; enforce tenant/role isolation.
- **Tests required:** Shared engine unit tests; API CRM export permission/isolation/columns/limits/CSV escaping/formula-injection; web preview/commit/export states; browser import→preview→commit/CRM export download; W2-3 tests prove privacy route cannot use CRM authorization and `support/no-export` remains enforced.
- **Acceptance criteria:** Import usable in UI; CRM export authorized/audited/tenant-scoped/documented and distinct from privacy export; shared engine used by both policies with no duplicate implementation; D-16 recorded.
- **Evidence required:** Browser/API tests, shared-engine interface/policy reference, audit evidence.
- **Risk/rollback:** PII leakage/formula injection/policy confusion; export feature flag/permission, policy-layer tests, import remains preview until commit; no destructive delete on import.
#### W1-3 — Service management UI completion (P0, 4 days)
- **Objective:** Complete owner-facing service configuration required by PRD §15/criterion 12.
- **Scope:** Image upload/display, employee assignment, category CRUD/selection, active/buffer/duration/price controls; preserve service APIs/permissions.
- **Files/modules:** `apps/web/lib/api/services.ts`, `components/services/service-form.tsx`, `service-detail.tsx`, `service-edit-view.tsx`, `service-new-view.tsx`, `service-list.tsx`, new image/assignment/category components; `services.controller.ts` only for confirmed gap.
- **Prerequisites:** W0-1; existing services API/M1.5/M1.7 tests; storage decision for images.
- **Approach:** Existing image/object-storage contract; employee assignment active-state rules; category manager under service/settings permission; quota/upload errors; accessible RTL labels.
- **Tests required:** Component tests image/error/assignment/category/permission; existing API integration; browser create/edit/assign staff; isolation regression for new routes.
- **Acceptance criteria:** Criterion 12 UI complete; image/employees/category browser-verified; no orphan storage from failed upload.
- **Evidence required:** Browser tests, component tests, upload cleanup evidence.
- **Risk/rollback:** Asset permission/leak/reach; feature-flag controls, cleanup object on failure; no destructive delete of used images.

#### W1-4 — Dashboard and report metric completion (P0, 5 days)
- **Objective:** Complete and verify PRD §16/§26 criterion 16 metric set against seeded data.
- **Scope:** Confirm metric definitions; add missing Phase-1 metrics (including SMS statistics and explicit retention/returning definitions); date/calendar/timezone/range consistency; no Phase-2 analytics warehouse.
- **Files/modules:** `apps/api/src/tenant/reports/reports.service.ts`, `reports.types.ts`, `reports.shared.ts`, `reports.controller.ts`; `apps/web/components/dashboard/dashboard-view.tsx`, `components/reports/*`, `apps/web/app/(app)/reports/page.tsx`; report tests.
- **Prerequisites:** W0-2 metric definitions; existing report read models; does not require live SMS delivery for historical DB metrics.
- **Approach:** Write exact metric contract first (definition/denominator/status/range/calendar); implement only Phase-1 metrics; preserve `financialsIncluded`; deterministic fixture seeds and exact assertions.
- **Tests required:** Existing report integration extended with exact values; component tests; browser dashboard/report range; financial redaction permission; timezone/Jalali boundaries.
- **Acceptance criteria:** Criterion 16 metrics defined/implemented/exact; dashboard and reports agree; any deferred metric recorded.
- **Evidence required:** Seeded exact test output, browser screenshot/log, metric contract approved.
- **Risk/rollback:** Metric ambiguity yields wrong numbers; owner-approved definitions and fixed seed as rollback reference; do not publish until review accepts.

#### W1-5 — Super Admin tenant lifecycle UI and routes (create, suspend, reactivate, retire/delete) (P0, 8 days)
- **Objective:** Provide a separate audited platform administration interface covering **create, suspend, reactivate, and delete/lifecycle retirement** (criterion 17), aligned with `docs/architecture/testing-strategy.md` §15 row 17.
- **Scope:** Platform admin UI shell + tenant list/detail/provisioning/retry; create/provisioning path; suspend; reactivate; **delete as a controlled, audited lifecycle-retirement process** (explicit confirmation, platform authorization/MFA, request reason, audit evidence, retention/grace rules, tenant-isolation safeguards) — not an unrestricted physical delete; audit views; no tenant-content access beyond approved support gateway scope.
- **Files/modules:** New `apps/web/app/(cp)/...` route group/platform components/client; `apps/api/src/platform/tenants/tenant-lifecycle.controller.ts` or routes in `tenant-admin.controller.ts`; `tenant-lifecycle.service.ts`; control-plane retirement/state fields/migration only if required; platform tests/guards (align with `cp/tenants.spec.ts` expectation).
- **Prerequisites:** W0-3 M18 CI gate; existing platform auth/MFA/tenant services; D-09 minimum support scope; D-15 tenant-retirement/retention policy; W2-3 retention interface.
- **Approach:** Separate platform cookie/audience/guard from tenant auth; use existing audit/mutation patterns; require explicit confirmation/reason for create/suspend/reactivate/retire; retirement must disable access first, preserve data per retention policy, record audit evidence, and prevent cross-tenant/data-loss effects; physical purge only via separate retention job after policy/grace; support access default-deny and separated from tenant management.
- **Tests required:** Platform integration create/provisioning, suspend, reactivate, delete/retire, idempotency, audit, permission/MFA denial, cross-audience rejection; verify suspended tenant returns 404 and retirement preserves data per policy; UI component/browser journeys; tenant-isolation safeguards; testing-strategy §15 row 17 `cp/tenants.spec.ts` create/suspend/reactivate/delete coverage; no unrestricted physical-delete path.
- **Acceptance criteria:** Criterion 17 verified through API + admin UI across all four lifecycle actions; retirement audited and retention-safe; no cross-audience cookie acceptance; M18 integration passes; owner approves D-15.
- **Evidence required:** API/browser test evidence, audit/retirement records, retention-policy sign-off, M18 CI job result.
- **Risk/rollback:** Platform/tenant auth confusion or destructive deletion; explicit confirmation/authorization, grace period, reactivate before purge, backup/retention; disposable tenant first; no hard delete bypass.
#### W1-6 — Appointment calendar and scheduling completeness (P0, 8 days)
- **Objective:** Close approved M1 appointment scope gaps so criterion 10 is verified beyond core A1.
- **Scope:** Month view; approved breaks/holidays behavior; recurrence UI/materialization using existing `AppointmentRecurrence`; waiting list only if product owner confirms M1 scope; no Phase-2 public booking.
- **Files/modules:** `apps/api/src/tenant/business/appointments.service.ts`, `appointments.controller.ts`; tenant migration/schema only for confirmed gap; `components/appointments/appointment-calendar.tsx`, month control, `lib/appointment-range.ts`; appointment tests/browser E2E.
- **Prerequisites:** D-12 scope decision; existing A1 conflict/transition tests; schema review (recurrence exists; waiting list absent).
- **Approach:** Preserve GiST occupancy constraints; add month range without changing conflict semantics; explicit breaks/holidays availability; recurrence expansion transactional/conflict-checked; waiting list only after approved model; keep seven statuses/ETag.
- **Tests required:** Integration for month/range/timezone/breaks/holidays/recurrence conflict/waitlist if approved; component tests; browser create/reschedule/status/history across views.
- **Acceptance criteria:** Criterion 10 scoped surface browser-verified; month view and approved gaps pass; deferred recurrence/waitlist explicitly owner-approved.
- **Evidence required:** Browser/integration logs, scope decision, migration/rollback note.
- **Risk/rollback:** Double-booking from new recurrence; DB exclusion constraint, transactional expansion, feature flag and staged rollout.

#### W1-7 — Responsive mobile web baseline and conditional basic PWA groundwork (P0, 4 days)
- **Objective:** Implement only the approved mobile/PWA scope and make criterion 19 verifiable without silently expanding MVP.
- **Scope:** Explicitly separate: **(1) responsive mobile web usability** at 360px (mandatory; Lighthouse mobile ≥90); **(2) basic PWA requirements only if D-08 confirms them as MVP** — installability and offline shell per `docs/architecture/testing-strategy.md` §7.1 journey 12; **(3) advanced PWA capabilities remain Phase 3** unless the product owner explicitly changes the PRD. If D-08 selects responsive-only, do not add manifest/service worker/offline requirements; record the owner-approved scope/PRD gap. Fix 360px issues across auth/customer/session/appointment/service/payment/SMS flows.
- **Files/modules:** `apps/web/app/layout.tsx`, `globals.css`, `components/layout/app-shell.tsx`, `navigation.ts`; manifest/icons/service-worker/offline shell only if D-08 selects basic PWA; `e2e/playwright.config.ts` mobile projects/tests.
- **Prerequisites:** D-08 PWA scope decision; existing browser auth harness; W4-2 final verification.
- **Approach:** Reproduce/fix 360px overflow/touch/forms; define Lighthouse target; if basic PWA approved, add installable manifest/icons and a static offline shell with no authenticated data caching, test install/offline shell and logout/reload; do not implement advanced offline sync; avoid changing brand/navigation semantics.
- **Tests required:** Playwright mobile flows/auth/register/customers/appointment/sessions/payment/SMS; layout/component tests; Lighthouse mobile/accessibility smoke; PWA install prompt/offline shell on Chromium+WebKit **only if D-08 selects basic PWA**.
- **Acceptance criteria:** No horizontal overflow at 360px on named flows; Lighthouse mobile ≥90 or approved documented exception; D-08 decision recorded; basic PWA tests pass if in scope; advanced PWA explicitly excluded.
- **Evidence required:** Mobile test/Lighthouse results, screenshots, D-08 decision record, PWA test results if applicable.
- **Risk/rollback:** PWA caching stale auth/data; static-only offline shell and logout/reload test; if basic PWA unapproved ship responsive-only; advanced PWA is out of scope.
#### W1-8 — Expenses, payment receipts and customer debt views (P1, 5 days)
- **Objective:** Complete basic financial-record UI beyond payment capture, incl. currently placeholder expenses and receipt/debt views.
- **Scope:** Expenses page/API wiring, receipt/print/download view, customer outstanding/debt view; no double-entry accounting/commissions/tax engine/Phase-2 reports.
- **Files/modules:** `apps/api/src/tenant/business/expenses.controller.ts`/service, `payments.controller.ts`/service, new receipt endpoint/component if absent; `apps/web/app/(app)/expenses/page.tsx`, `components/payments/*`, customer payment history; tests.
- **Prerequisites:** Existing expenses/payments API; owner receipt/fields confirmation; W1-4 report definitions.
- **Approach:** Existing records/permission matrix; pagination/filter/date range/audit; print-safe receipt with no other customer data; debt derived from authoritative totals.
- **Tests required:** API expense CRUD/permissions/isolation, receipt fields/debt totals; component/browser payment→receipt/debt flows; no internal IDs in print view.
- **Acceptance criteria:** Expenses no longer ComingSoon; receipts/debts accurate for seeded data; permissions enforced.
- **Evidence required:** Browser/API tests, receipt sample (synthetic), debt calculation evidence.
- **Risk/rollback:** Incorrect financial totals; reuse accounting tests, feature flag new views; schema change only with migration review.

#### W1-9 — Customer categories and tags (P1, 3 days)
- **Objective:** Close PRD §6 customer categorization foundation existing in schema but not management surface.
- **Scope:** Category CRUD/assignment and tag CRUD/assignment/filter if owner confirms tag scope; tenant isolation/permission tests; no Phase-2 campaigns.
- **Files/modules:** `CustomerCategory`/`CustomerTag` tenant schema; new API controllers/services; `customers.service.ts`; `apps/web/components/customers/*`, `lib/api/customers.ts`; tests.
- **Prerequisites:** W0-2 scope confirmation; existing schema/customer service fields.
- **Approach:** Thin CRUD/assignment using existing permissions; category delete SetNull behavior; tag assignment transactional/audited; UI in customer form/filter.
- **Tests required:** API CRUD/assignment/delete/isolation/permissions; component/browser filter; migration only if schema insufficient.
- **Acceptance criteria:** Owner creates/assigns categories/tags and filters customers; existing data unaffected; tests/browser evidence.
- **Evidence required:** API/browser tests, migration/rollback note if any.
- **Risk/rollback:** Filter performance/schema compatibility; keep indexes/soft-delete consistent; UI disable rollback, no destructive migration.


### Wave 2

#### W2-1 — Registration, verification and password-recovery channel implementation (D-14) and browser acceptance (P0, 5 days base; +4–6 days contingent on D-14)
- **Objective:** Implement the product-owner-approved registration/identity-verification/password-recovery channel(s) with real delivery and prove onboarding end to end.
- **Scope:** **D-14 unresolved:** (`email-only`, `phone-only`, or `both`; whether both are mandatory; recovery channel(s)). Current implementation contract is email verification (`email_verify`/`verify-email`); PRD §4 permits email and/or phone registration; `testing-strategy.md` §7.1 journey 1 currently says **verify phone**. Do not silently change existing auth contracts or tests. Email-only: real email transport + register→verify→login/forgot→reset browser flows. Phone-only: Melipayamak phone OTP/verification + recovery channel(s) per D-14; existing email verification contract/test changes require explicit owner approval. Both: implement both paths and mandatory/optional rules. No marketing email/SMS.
- **Files/modules:** `apps/api/src/auth/mail/mail.factory.ts`, `mail.transport.ts`, new SMTP/HTTP transport, config validation; `registration.controller.ts`/service, `password-recovery.controller.ts`/service, `mail.templates.ts`; new phone-verification endpoints/schema/UI only if D-14 requires (coordinate with W2-2 Melipayamak); web `register-view.tsx`/`verify-email-view.tsx`/new phone-verify view; new `e2e/tests/registration-recovery.spec.ts`; docs/runbook.
- **Prerequisites:** D-14 decision before implementation acceptance; D-03 provider/domain for email path; D-04/W2-2 for phone OTP path; W0-1; existing auth E2E harness; staging domain/provider accounts.
- **Approach:** Record D-14 consequences first; implement only selected channel; keep mock for tests and fail closed in production; bounded retries/sanitized logs; SPF/DKIM/sender for email; OTP expiry/single-use/rate-limit for phone via already-selected Melipayamak; recovery channel(s) exactly as decided; update test expectations only through approved change, and reconcile the testing-strategy phone/email inconsistency in the evidence report.
- **Tests required:** D-14-selected unit/integration/browser paths: email mailbox delivery and/or phone OTP delivery; token/OTP expiry/single-use/rate-limit; registration→verification→login; forgot→recovery→login; production config failure; existing auth regression; no password/token in logs/artifacts.
- **Acceptance criteria:** Criterion 1 browser-verified for the approved channel(s); recovery works on the approved channel(s); existing auth contracts/tests preserved unless owner approved change; production fails closed on missing/mocked transport; D-14 recorded.
- **Evidence required:** D-14 decision record, browser test output, staging delivery evidence (redacted), config/runbook, inconsistency reconciliation note.
- **Risk/rollback:** Unresolved channel ambiguity/contract breakage; stop until D-14; provider deliverability/OTP abuse; monitor/manual resend; never silently change email/phone behavior or fall back to mock in production.
#### W2-2 — Melipayamak transactional SMS production integration and delivery/credit reconciliation (P0, 9 days)
- **Objective:** Enable real transactional SMS through the already-selected **Melipayamak** provider safely, preserving idempotency/reconciliation and transactional-vs-marketing separation. **Do not reopen provider selection.**
- **Scope:** Melipayamak account/contract readiness; sender line(s); credentials/config; credit/pricing limits; dispatch limits/cost controls; enable real dispatch behind a controlled gate with durable-unknown/retry/reconciliation; delivery-status callbacks/polling; SMS history statuses; **marketing SMS remains disabled unless separately approved with valid consent**; no campaigns/automation.
- **Files/modules:** `apps/api/src/tenant/sms/sms-provider.ts`, `melipayamak-sms.provider.ts`, `sms-dispatch-resolution.service.ts`; `apps/api/src/worker/sms-provider.ts`, `outbox-relay.ts`, `sms-processor.ts`, `sms-dispatch-recovery.ts`, `sms-dispatch-attempt-ledger.ts`; `sms.controller.ts`/service; web `components/sms/*`; worker/SMS tests; migration only for approved ledger/status fields.
- **Prerequisites:** D-04 (account/contract, sender lines, credit/pricing, dispatch/cost, delivery reconciliation — provider fixed); existing mock/worker tests; W2-3 consent controls may run in parallel; W2-1 may use Melipayamak for phone OTP only if D-14 requires.
- **Approach:** Retain Melipayamak adapter/client; replace permanent `REAL_DISPATCH_DISABLED` with explicit environment/config gate; preserve durable outbox/per-message locks; reconcile unknown states rather than blind resend; webhook signature/time validation and idempotent status update; persist credit debit/reconciliation; transactional messages only; marketing hard-disabled and consent-checked if ever approved later.
- **Tests required:** Melipayamak sandbox/live test-number contract; duplicate/ambiguous/timeout/recovery; webhook replay/forged signature; credit/limit/cost control; history/UI; tenant isolation/permission regression; marketing-disabled and consent enforcement; staging smoke.
- **Acceptance criteria:** Criterion 14 live send via Melipayamak passes; no duplicate sends under timeout/retry; delivery status reflected; credit/limits documented; marketing-disabled test passes; no provider-selection work.
- **Evidence required:** Melipayamak sandbox/account evidence (redacted), retry/idempotency logs, delivery/credit report, migration/runbook.
- **Risk/rollback:** Double-send/provider outage/cost limits; dispatch caps, allowlist/test numbers, kill switch, reconciliation; mock only outside production with explicit config; no provider switch.
#### W2-3 — Consent, opt-out and privacy data-lifecycle procedures (P0, 10 days)
- **Objective:** Provide auditable consent/opt-out handling and privacy data-subject export/deletion/retention workflows before real customer data, using the W1-2 shared export engine with a separate privacy policy/authorization layer.
- **Scope:** Consent capture/read/history for transactional vs marketing; **privacy data-subject/legal export** (separate from CRM export in W1-2) using `CustomerExportService` with privacy policy: identity/request verification, legal basis/purpose, approved data classes, audit, retention; customer deletion/anonymization request workflow; retention/purge job/config for approved data classes; privacy policy/terms placement; no Phase-2 marketing retention engine. W2-3 must not create a second export implementation or reuse CRM authorization.
- **Files/modules:** `apps/api/src/tenant/business/customers.service.ts`/controller; shared `customers-export.service.ts` from W1-2; new `privacy-export.controller.ts`/policy and consent/privacy controllers/services; tenant migrations for consent audit/retention metadata only if needed; SMS consent checks in `sms.service.ts`/worker; web customer/settings/privacy-request components; backup policy notes; tests.
- **Prerequisites:** D-06 legal/retention/consent decisions; D-16 CRM-vs-privacy export policy; existing consent fields/schema; W2-1/W2-2 interfaces; W1-2 shared export service interface; backup deletion policy.
- **Approach:** Append-only consent events; transactional sends check opt-out; marketing hard-disabled unless separately approved with valid consent; privacy export invokes shared engine with separate identity verification, purpose, authorization, data classes, audit and retention; W1-2 CRM export cannot invoke privacy policy/authorization; deletion distinguishes soft-delete/archive/anonymization and preserves financial/audit retention as legally decided; retention job idempotent with dry-run; document backup-copy limitations; support path cannot trigger export (`support/no-export.spec.ts`).
- **Tests required:** Consent/opt-out enforcement/audit; privacy export identity/request authorization/purpose/data classes/isolation/retention/audit; verify W1-2 CRM route and W2-3 privacy route are policy-distinct and share one engine; support no-export; deletion/anonymization transaction/audit; retention dry-run/idempotency; browser consent/privacy request workflow; legal policy consistency.
- **Acceptance criteria:** Consent history/opt-out enforced; privacy export/deletion/retention procedures tested/documented via shared engine; no duplicate export implementation; different authorization/purpose/data scope/audit/retention from CRM export; no customer data loss outside approved workflow; privacy/terms placed; owner approval recorded.
- **Evidence required:** Policy decision records (D-06/D-16), API/browser tests, shared-engine evidence, dry-run/retention logs, legal/owner sign-off.
- **Risk/rollback:** Irreversible deletion/legal non-compliance/policy bypass; dry-run, confirmation, grace period, backup policy, audit; separate authorization tests; no deletion without approved policy.
#### W2-4 — Password-recovery abuse controls and security verification (P0, 3 days)
- **Objective:** Verify recovery cannot be abused or leak identifiers and close edge cases around tokens/rate limits/session invalidation.
- **Scope:** Rate-limit abstraction/keys; enumeration-safe responses; reset token expiry/single-use; refresh revocation/rotation; audit; security tests. Group 4 fixture hook is excluded.
- **Files/modules:** `apps/api/src/auth/password-recovery/*` (excluding Group 4 untracked hook), registration, `auth/rate-limit.ts`, `rate-limiting/*`, auth integration/unit tests and browser recovery specs.
- **Prerequisites:** W2-1 approved D-14 channel path (plus W2-2 if phone recovery is selected); W0-1; existing auth E2E; no Group 4 merge.
- **Approach:** Existing rate-limit storage/keys; generic responses/constant-time where practical; token reuse/expiry tests; verify session/refresh revocation per contract; keep test fixture aid out of production.
- **Tests required:** Integration repeated requests/rate limits/token reuse/expired token/tenant isolation; browser enumeration/reset; existing auth security tests; no credential/hash in logs.
- **Acceptance criteria:** Recovery security tests pass; abuse limits evidenced; no Group 4 tooling in release; threat model accepted.
- **Evidence required:** Test output, rate-limit config, review note.
- **Risk/rollback:** Legitimate-user lockout or timing enumeration; monitor lockout metrics/configurable limits/support procedure; no silent bypass.

#### W2-5 — Security hardening, support-access gateway and DAST readiness (P0, 8 days)
- **Objective:** Close production security controls absent despite green unit/integration tests.
- **Scope:** CSP/security headers for web/API; support-access default-deny/audited/read-only gateway minimum approved scope (ADR-014); secret/config validation; ZAP/DAST baseline plan; platform rate-limit/CSRF review; no support raw SQL/credential access.
- **Files/modules:** `apps/api/src/main.ts` and new API security middleware; `apps/web/next.config.ts`; new `apps/api/src/platform/support/*` module/controllers/migrations if approved; platform auth; security tests and `docs/security/*`; CI security workflow if approved.
- **Prerequisites:** D-09 support-access scope; W2-1/W2-2 auth surfaces; W3 deployment for header verification; W0-3 CI.
- **Approach:** Security headers with tested CSP/connect/proxy compatibility; expiring/audited/read-only support grants via DB role/templates only; default deny/MFA/platform guard; plan ZAP baseline authenticated scans; no production data in tests.
- **Tests required:** Header/CSP tests; support no-grant/expiry/read-only/audit/rate-limit/row-cap/tenant-notice tests from testing strategy; platform/tenant isolation; ZAP baseline on staging; existing security suites; no secret in config/log.
- **Acceptance criteria:** Critical security criteria plus baseline DAST; support access denied by default/audited; headers verified on staging; findings triaged with owner.
- **Evidence required:** Staging header scan, DAST report, support-access test/audit evidence, secret scan.
- **Risk/rollback:** CSP breaks UI/support cross-tenant risk; report-only first, staging testing, feature gate, DB role enforcement, deny-by-default rollback.

### Wave 3

#### W3-1 — Hosting architecture, provider decisions and production baseline (P0, 6 days)
- **Objective:** Turn local-development Compose into a documented, deployable production architecture after owner decisions.
- **Scope:** Finalize hosting/residency; production topology for API/web/worker/PostgreSQL/PgBouncer/Redis/S3; production Compose/K8s/manifests as decided; resource sizing/network; no application feature changes.
- **Files/modules:** `infrastructure/`, `docker-compose.yml`, `infrastructure/docker/*.Dockerfile`, `infrastructure/nginx/nginx.conf`, new production env templates/manifests, `docs/implementation/runbooks/*`; decision records.
- **Prerequisites:** D-01 hosting/residency, D-02 domain, D-10 SLA/RPO/RTO; W0-2; image/build security review.
- **Approach:** One approved deployment target; fix Nginx `/api/` prefix mismatch; pin images/limits; separate API/web/worker/Redis/DB roles; no dev credentials; document residency/scaling.
- **Tests required:** Static config/lint/compose validation; image build from clean checkout; architecture/security review; no production data.
- **Acceptance criteria:** Production topology/config approved; clean deployment possible; routing/TLS/secrets/storage decisions recorded; no dev-only values in production manifests.
- **Evidence required:** Config diff, build log, architecture/security review.
- **Risk/rollback:** Provider lock-in/cost/broken build context; ADR decision and preserve local dev compose; rollback to prior manifest.

#### W3-2 — Staging/production environments, domain, TLS, secrets, database and object storage (P0, 9 days)
- **Objective:** Provision/configure real staging/production environments with secure domain/TLS/secrets/DB/private object storage.
- **Scope:** DNS/domain/TLS; Nginx/API/web/worker; PostgreSQL/PgBouncer/per-tenant roles; Redis; S3-compatible private buckets/lifecycle; environment validation; secret-manager integration; staging first then production.
- **Files/modules:** `infrastructure/nginx/nginx.conf`, production manifests/env, deployment scripts, `packages/db-control`/`db-tenant` migration config, S3 policy/IAM, `apps/api/src/main.ts`/config validation, runbooks.
- **Prerequisites:** W3-1; D-01/D-02; D-06 storage lifecycle; W0-3 CI; W2-5 headers.
- **Approach:** Parameterized deployments; separate staging/prod projects; enforce TLS/secure cookies/origin; secrets in secret manager; least-privilege DB/object grants; verify migrations from clean/seed snapshot.
- **Tests required:** Staging deploy smoke; TLS/cookie/header; DB/tenant provisioning/isolation; S3 presign/private read/deny public; secret scan; restart/redeploy persistence; DNS/routes.
- **Acceptance criteria:** Staging operational; production config reviewed; no hardcoded secrets; domain/TLS/DB/S3/worker verified; runbook ready.
- **Evidence required:** Staging readiness report, config diff, tests, secret scan, domain/TLS evidence.
- **Risk/rollback:** Public storage/cookie domain misconfiguration; staging parity, immutable rollback, break-glass; no launch until review.

#### W3-3 — Production backup/restore automation and current drill (P0, 4 days)
- **Objective:** Make criterion 18 current and production-safe: scheduled backup, restore verification and recorded current drill.
- **Scope:** CI integration for backup tests; scheduled backup job + retention/offsite decision; staging restore drill; restore to dedicated target; evidence manifest; no production overwrite.
- **Files/modules:** `scripts/backup/*`, `tests/backup/*`, scheduler/deployment job, `.github/workflows/ci.yml` if gate, `docs/implementation/runbooks/m1.9-backup-restore.md`, new drill report.
- **Prerequisites:** W3-1/W3-2 DB/credentials; D-06/D-10 retention; W0-3 baseline.
- **Approach:** Existing encrypted backup tool; schedule via platform scheduler/job; separate credentials; verify checksums/manifest; restore disposable staging; document RPO/RTO/ownership; retain reports with expiry.
- **Tests required:** `node --test tests/backup/*.test.mjs` in CI; scheduled backup dry-run; restore control + sample tenant; manifest/hash; access checks; failure alert.
- **Acceptance criteria:** Current staging drill recorded; automated schedule exists; backup tests in CI; limitations/retention documented; owner approves.
- **Evidence required:** Current drill log/report, schedule config, CI run, manifest hashes.
- **Risk/rollback:** Backup credential/overwrite; dedicated target, guards, least privilege, encryption; no destructive production command.

#### W3-4 — Monitoring, logging, alerting and incident response (P0, 5 days)
- **Objective:** Make production failures visible/actionable before public users depend on service.
- **Scope:** Health/SLO metrics, centralized structured logs, dashboards, alerts for API/web/worker/DB/Redis/queue/backup/auth abuse, error tracking, on-call/incident runbook; not enterprise observability.
- **Files/modules:** New `infrastructure/monitoring/*` (Prometheus/Grafana or managed equivalent), API metrics/health in `apps/api/src/health/*`/worker, log config, alert/runbook docs; deployment integration.
- **Prerequisites:** W3-1/W3-2; D-10 SLA/on-call owner; W3-3 backup signals.
- **Approach:** Minimal SLO/event taxonomy; instrument latency/errors/auth failures/worker/outbox/SMS/backup; redact PII/secrets; alert on user impact/security thresholds; validate delivery in staging.
- **Tests required:** Metric/log redaction; staging induced failure alerts; dashboard query checks; runbook tabletop; health checks.
- **Acceptance criteria:** SLOs/dashboards/alerts active in staging; delivery tested; logs searchable/redacted; incident/on-call runbook approved.
- **Evidence required:** Staging dashboard/alert evidence, log redaction test, runbook approval.
- **Risk/rollback:** Alert fatigue/PII logs; tune/redact at source; keep baseline health checks; rollback dashboard config.

#### W3-5 — Deployment, migration and rollback procedures (P0, 3 days)
- **Objective:** Prove release operations can deploy/migrate/roll back safely without guesswork.
- **Scope:** Versioned deployment for API/web/worker, tenant migration gate/runner, pre-deploy backup, rollback/forward-fix criteria, smoke checks/release checklist; no unauthorized branch/PR actions.
- **Files/modules:** Production deploy scripts/manifests, migration/check scripts, `docs/implementation/runbooks/*`, release checklist, staging evidence logs.
- **Prerequisites:** W3-1/W3-2; W3-3 backup; W3-4 health; W0-3 CI.
- **Approach:** Exact commands/approvals; deploy staging from clean SHA; migrations with backups/schema gate; test image/config rollback and forward-fix for schema; owner/approver/stop conditions.
- **Tests required:** Staging deploy/rollback dry-run; migration from previous snapshot; post-deploy smoke; failed migration stop; no Group 4/fixture operations.
- **Acceptance criteria:** Runbook executed in staging; rollback boundaries explicit; no untested irreversible migration path; review accepts.
- **Evidence required:** Staging execution log, rollback smoke output, signed runbook.
- **Risk/rollback:** Unsafe schema rollback; expand/contract + backups; never claim rollback for incompatible migration without forward-fix.

### Wave 4

#### W4-1 — Final PRD §26 acceptance matrix and end-to-end business workflow (P0, 5 days)
- **Objective:** Produce fresh, traceable acceptance evidence for all 20 PRD §26 criteria and complete business journey.
- **Scope:** Rerun only changed/required suites; assemble exact evidence with SHA/command/result; add missing browser journeys; seeded flow registration→provisioning→customers/custom fields→sessions/photos→appointment→payment→SMS history→reports→Super Admin; no feature expansion.
- **Files/modules:** New acceptance report in reporting repo; new `e2e/tests/*` business-journey specs; `docs/architecture/testing-strategy.md` evidence map; test-only fixtures only if authorized.
- **Prerequisites:** W1–W3 P0 accepted; W0-3 gates; W3 staging; W2 approved D-14 channel and Melipayamak SMS evidence.
- **Approach:** Map each criterion to implementation/test/evidence class; run matrix on clean commit; reuse SHA-keyed CI results; verify operational rows (backup/mobile/security) with current artifacts; fail closed on missing evidence.
- **Tests required:** Full CI on final SHA; unit/integration; browser business flow/auth; 289 harness; current backup drill; mobile/Lighthouse; security/DAST; production smoke.
- **Acceptance criteria:** 20/20 each have implementation/test/evidence; no PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED except owner-approved deferral; independent review signed; no Group 4.
- **Evidence required:** Acceptance matrix, command/result log, hashes, review verdict.
- **Risk/rollback:** Late acceptance surprise; freeze scope/triage only P0; launch decision rollback, not source; immutable evidence.

#### W4-2 — Mobile 360px, Lighthouse and critical browser workflow verification (P0, 4 days)
- **Objective:** Prove criterion 19 and critical user workflows at mobile dimensions before public traffic under the approved D-08 scope.
- **Scope:** Playwright 360px auth/registration/customers/custom fields/services/appointments/sessions/photos/payments/SMS/dashboard; Lighthouse mobile ≥90 with documented exceptions; accessibility smoke; **if D-08 selects basic PWA**, add install prompt/offline-shell test per `testing-strategy.md` §7.1 journey 12; **if D-08 selects responsive-only**, record that scope and do not require PWA tests; advanced PWA is Phase 3/excluded.
- **Files/modules:** `e2e/playwright.config.ts`, new `e2e/tests/mobile-*.spec.ts`, Lighthouse config/script, `apps/web` fixes found, evidence report.
- **Prerequisites:** D-08 decision; W1-7, W1-1..W1-6/W1-8/W1-9 applicable; W2-1 approved D-14 channel flows/W2-2 full flows; W4-1 staging; W0-3.
- **Approach:** Seeded staging; mobile viewport/device emulation (Chromium + WebKit for PWA scope); no secrets/artifacts per redaction policy; critical flows; fix blocking UX within scope; conditionally test install/offline shell only when approved.
- **Tests required:** Playwright mobile flows; Lighthouse mobile; accessibility smoke; overflow assertions; authenticated logout/reload; artifact redaction scan; PWA install/offline-shell only if D-08 basic PWA.
- **Acceptance criteria:** Criterion 19 verified; 360px workflows pass; Lighthouse mobile ≥90 or approved documented exceptions; D-08 scope and PWA acceptance decision recorded; no critical mobile blocker; advanced PWA excluded.
- **Evidence required:** Mobile test/Lighthouse report, screenshots, redaction scan, D-08 decision/PWA results if applicable.
- **Risk/rollback:** Headless differences/flaky auth; deterministic seeds, safe retries only, explicit skips; no suppressing real failures; PWA cache/auth risk covered by W1-7.
#### W4-3 — Security, tenant-isolation and performance final regression (P0, 5 days)
- **Objective:** Re-verify non-negotiable security/isolation and basic performance/reliability on release candidate.
- **Scope:** 289-assertion privilege harness, isolation matrix, auth/cross-tab/rate-limit/recovery/SMS webhook, M18 platform integration, DAST/ZAP baseline, k6 smoke auth/customer/appointment/payment/worker, restore/health checks; not enterprise load program.
- **Files/modules:** `tests/architecture/postgresql-privileges/*`, `apps/api/src/tenant/business/isolation.integration.spec.ts`, auth/e2e specs, `apps/api/src/platform/**/*.integration.spec.ts`, new `scripts/perf/*`/k6 config, CI/evidence docs.
- **Prerequisites:** W4-1; W3-2 staging; W2-5 security; W0-3 CI; W3-4 monitoring.
- **Approach:** Run at final SHA; destructive tests disposable; validate no cross-tenant read/write/support default deny; smoke latency/errors against agreed thresholds; report residual risks honestly.
- **Tests required:** Harness/isolation/M18/auth/cross-tab/recovery/SMS/DAST/k6 smoke/backup spot check; thresholds; no live data/secrets.
- **Acceptance criteria:** No unresolved critical/high security/isolation finding; harness + M18 green; performance smoke meets owner-approved baseline; report includes residual risks.
- **Evidence required:** Full command output, harness/M18/DAST/k6 reports, residual-risk register.
- **Risk/rollback:** Security test destabilizes staging; disposable cluster, rate-limit budgets, snapshot/restore, stop on critical finding; no skips to mask.

#### W4-4 — Production smoke tests and release GO/NO-GO approval (P0, 2 days)
- **Objective:** Execute final production smoke and formal release approval with objective go/no-go checklist.
- **Scope:** Production checklist against §6 release definition; smoke registration/login/tenant/auth/customer/appointment/payment/SMS history/health; backup/monitoring/alerts/rollback owner readiness; no feature changes.
- **Files/modules:** Release checklist/report in reporting repo; production runbook; smoke script if needed; owner/ChatGPT approval record.
- **Prerequisites:** W4-1–W4-3 accepted; W3 production approved; W2 real providers verified; D decisions recorded.
- **Approach:** Dedicated smoke tenant/allowlisted addresses; verify secrets/TLS/headers/DB/worker/backup alerts; execute rollback readiness check; stop on any NO-GO; record owner decision.
- **Tests required:** Production smoke script/checklist; health/readiness; approved synthetic or read-only smoke; alert/backup status; no destructive production operations.
- **Acceptance criteria:** Signed GO checklist every §26 row accounted; no open P0; no unresolved critical security; operational owners confirm; independent approval.
- **Evidence required:** Signed checklist, smoke logs, operational confirmations.
- **Risk/rollback:** Smoke creates real data/cost; controlled tenant/addresses and cleanup approval; NO-GO is safe.

#### W4-5 — Independent review closeout and milestone transition (P0, 1 day)
- **Objective:** Close MVP milestone with independent review and accepted transition package, not self-declared completion.
- **Scope:** Assemble implementation/test/acceptance evidence, unresolved risks, owner decisions, post-launch backlog; submit to ChatGPT independent architecture/quality review; no source changes after review except authorized fixes.
- **Files/modules:** Final acceptance report, evidence manifest/SHA-256, release checklist, residual-risk/rollback register in reporting repo.
- **Prerequisites:** W4-1–W4-4; implementation PRs merged through authorized gates.
- **Approach:** Freeze release SHA; independent reviewer verifies source/evidence; Hermes fixes only reported findings in separately authorized scope; rerun targeted tests; publish accepted status.
- **Tests required:** Review verification commands/evidence; targeted regression for findings; report hash/byte identity; no unnecessary full rerun if SHA unchanged.
- **Acceptance criteria:** ChatGPT independent review accepts release candidate; product owner receives scope/financial/legal decision record; milestone closed with residual-risk register.
- **Evidence required:** Signed review verdict, frozen SHA/manifest, merge/release record.
- **Risk/rollback:** Late findings; preserve SHA and triage; defer non-blocking explicitly; no unreviewed changes merged.


---

## 5. Product Owner Decisions

These are real product/business/legal decisions. Technical tasks that do not depend on a choice proceed in parallel; provider-interface work can use a fake/sandbox until the choice is recorded. No provider/legal default is invented by Hermes.

| ID | Decision | Why it is needed | When / blocking scope | Recommended handling |
|---|---|---|---|---|
| D-01 | Hosting provider and data residency (Iran vs external; cluster/backup location) | Determines architecture, latency, legal posture, cost, database/object storage placement | Before W3-1/W3-2; blocks production deployment, not Wave 1 UI | Product owner + legal/ops; record ADR-007 outcome; Hermes can prepare provider-neutral manifests |
| D-02 | Public domain, brand name, subdomains, TLS/DNS ownership | Required for email sender, cookies/CORS, public URLs, certificates | Before W3-2/W2-1 staging | Product owner supplies domain/DNS/TLS account; Hermes configures |
| D-03 | Transactional email provider, sender domain/address, SPF/DKIM/DMARC and verification/reset wording | Registration/verification/password recovery cannot be production-safe with mock mail | Before W2-1; blocks criterion 1/20 | Product owner chooses provider/domain; Hermes implements adapter and browser tests |
| D-04 | **Melipayamak is the already-selected provider (selection is not reopened).** Remaining owner decisions: account/contract readiness, sender line(s), credit and pricing limits, dispatch limits and cost controls, delivery-status callbacks/reconciliation | Live transactional SMS cannot be enabled without account/sender readiness and cost/status controls; marketing remains disabled unless separately approved with valid consent | Before W2-2; blocks criterion 14 production | Product owner supplies Melipayamak account/sender/limits; Hermes implements gated dispatch/reconciliation; no alternative-provider evaluation |
| D-05 | Public launch commercial model: free/pilot/manual invoice/gateway billing; plan tiers and initial limits (including Q8 free-tier limits) | Determines billing/subscription scope and plan-limit enforcement; avoid implementing a gateway prematurely | Before paid launch / W4 release; can defer if launch is explicitly free/controlled pilot | Product owner/finance; manual process acceptable if explicitly decided |
| D-06 | Privacy/legal policy: consent wording/opt-out, retention durations for photos/medical/customer data (Q5), deletion policy, privacy/terms/DPA and backup-copy handling | Real customer data cannot be launched without approved retention/deletion/consent procedures; export policy is separately split by D-16 | Before W2-3 and W4 release; blocks real-data launch | Product owner + legal; Hermes implements after written policy |
| D-07 | Payment gateway and tax/invoice treatment (Q2/Q10) | Affects online deposits/billing and invoice correctness | Before Phase-2 online booking or paid billing; not required if MVP uses recorded payments/manual billing | Product owner/finance; record deferral explicitly |
| D-08 | **Unresolved PWA scope boundary:** (1) responsive mobile web usability only; (2) basic PWA installability + offline shell, only if confirmed as MVP; (3) advanced PWA remains Phase 3 unless the PRD is explicitly changed | Reconciles PRD header “Responsive Web / PWA”, §25 Phase 3 Advanced PWA, `testing-strategy.md` §7.1 journey 12 (install prompt/offline shell), criterion 19 and W1-7/W4-2 acceptance | Before W1-7; basic PWA is not assumed; advanced PWA excluded | Product owner explicitly chooses 1, 2 or 3; Hermes implements/tests only the selected scope and records the decision |
| D-09 | Support-access gateway minimum scope and rollout (ADR-014) | Super Admin/support access must be default-deny/audited; scope affects security release | Before W2-5/W4 release; can be staged read-only after pre-launch | Product owner/security; if deferred, no support raw data access before launch |
| D-10 | Production SLA, RPO/RTO, on-call/alert ownership and incident escalation | Governs backup retention, monitoring thresholds, rollback and operational acceptance | Before W3-1/W3-4; needed for release | Product owner/ops; Hermes prepares runbooks/configs |
| D-11 | Exact PRD §16 dashboard/report metric definitions (SMS stats, retention/returning, date/calendar denominators) | Prevents accurate-looking but wrong reports and scope ambiguity in W1-4 | Before W1-4 acceptance | Product owner/ChatGPT approves metric contract; Hermes implements exact tests |
| D-12 | Appointment M1 scope for month view, breaks/holidays, recurrence and waiting list | Determines whether W1-6 finishes full PRD §9 or records an approved subset | Before W1-6 scope freeze; core A1 already exists | Product owner confirms mandatory MVP set; Hermes implements approved set only |
| D-13 | Receipt/expense fields and permitted financial outputs | Determines W1-8 receipt/debt presentation and print content | Before W1-8 acceptance | Product owner/finance; Hermes implements after field list |
| D-14 | Registration, identity-verification and password-recovery channel(s): email-only, phone-only, or both; whether email and phone verification are both mandatory; recovery channel(s) | PRD §4 allows email and/or phone; current code/tests use email verification; testing-strategy §7.1 expects phone verification; choice changes APIs, schema/UI/tests and W2-1/W2-2/W2-4 scope | Before W2-1 acceptance; blocks criterion 1/recovery implementation; no channel selected here | Product owner decides; current auth contracts/tests remain unchanged until approved; Hermes implements only the decided channel(s) |
| D-15 | Tenant deletion/lifecycle-retirement policy: retirement states, confirmation/authorization, grace/retention, backup/object-storage handling, purge ownership | Required for W1-5 delete/lifecycle retirement; deletion must be controlled/audited, not unrestricted physical delete | Before W1-5 acceptance; blocks criterion 17 retirement evidence | Product owner/legal decides retention and retirement policy; Hermes implements audited lifecycle and retention-safe purge |
| D-16 | CRM operational export vs privacy data-subject export policy: authorized roles, request identity verification, purpose, data classes (photos/notes/audit/custom fields), audit, retention | Prevents W1-2 and W2-3 becoming duplicate/contradictory export implementations | Before W1-2 and W2-3 export acceptance | Product owner/legal defines separate policies; Hermes uses one shared export engine with separate policy/authorization layers |

**Decisions not to block technical work:** W1-1/W1-3/W1-4 and most W1-5 UI/API work can begin on existing contracts; W1-5 delete/retirement must wait for D-15; W2-1 can build channel-independent config-failure tests and preserve the current email contract, but must not select/change the verification channel or existing auth tests before D-14; W2-2 can build gate/reconciliation tests for the fixed Melipayamak provider; W2-3 export work waits for D-16 policy separation; W3-1 can prepare manifests after D-01/D-02/D-10; W4 test automation can be written against staging contracts. **Do not** start real provider activation, production infrastructure, unrestricted customer deletion, or public marketing before their decisions are recorded.

### 5.1 D-14 — Registration/verification/recovery channel consequences (unresolved)

**Do not select a channel on the owner’s behalf.** Current implementation is email verification (`registration.service.ts`: `email_verify`, `verify-email`, `email_verified_at`); PRD §4 says “Email and/or phone-based registration”; `testing-strategy.md` §7.1 journey 1 says “Sign up → verify phone → land on dashboard.” The inconsistency is recorded, not silently resolved.

| D-14 choice | Implementation consequences (if selected) | Acceptance-test consequences |
|---|---|---|
| Email-only | Implement real email transport/config (D-03), keep email verification contract, browser verification/recovery via email; no phone OTP; reconcile testing-strategy journey 1 text to email with owner approval | Email registration→verification→login; forgot→email reset→login; real mailbox in staging; email token expiry/single-use; no phone-verification acceptance |
| Phone-only | Implement phone OTP through Melipayamak (D-04/W2-2), new phone-verification endpoints/UI/state; decide whether existing email-verification contract is retained, replaced or gated; password recovery via phone/OTP per decision; D-03 may still be needed for non-verification email | Phone registration→OTP→login; recovery OTP→login; provider delivery/rate-limit/OTP tests; existing email-verification tests must not be deleted/changed without explicit owner-approved migration; W2-1 estimate +4–6 days |
| Both (mandatory or one primary + optional) | Implement email and phone verification and recovery rules exactly as decided; combined schema/UI/tests; coordinate W2-2; both providers live in staging | Separate and combined mandatory/optional browser journeys; both channels verified; recovery channel(s) tested; W2-1 estimate +4–6 days (plus W2-2 shared work) |

**Password-recovery channel:** D-14 must explicitly specify email, phone, or both. Phone-only or both adds W2-2 dependency/verification; no recovery channel is assumed. If D-14 changes current contracts, the implementation report must list changed tests and obtain product-owner approval; existing email-verification tests stay unchanged until then.

### 5.2 D-08 — MVP PWA boundary (unresolved)

1. **Responsive mobile web usability (mandatory for criterion 19):** 360px layout, touch/forms, RTL, Lighthouse mobile ≥90; no manifest/service worker requirement.
2. **Basic PWA (only if D-08 confirms as MVP):** installability, manifest/icons, offline shell and install prompt per `testing-strategy.md` §7.1 journey 12; Chromium + WebKit for PWA; then W1-7/W4-2 include these tests.
3. **Advanced PWA (Phase 3):** offline data sync, background sync, push, advanced caching — excluded unless the product owner explicitly changes PRD §25; do not add to MVP acceptance.

If D-08 selects responsive-only, record the explicit owner decision and the PRD/testing-strategy/PWA gap; do not call basic PWA complete or silently add install/offline tests. If D-08 selects basic PWA, add the install prompt/offline-shell E2E to criterion 19 evidence; advanced PWA remains out of scope. No PWA scope decision is made by this plan.

### 5.3 D-16 — CRM export vs privacy export separation

| Dimension | W1-2 CRM operational export | W2-3 privacy data-subject/legal export |
|---|---|---|
| Purpose | Business operations, migration, authorized reporting | Privacy/legal data-subject request or approved legal process |
| Requester/authorization | Authenticated owner/manager with CRM export permission/policy; tenant-scoped | Privacy-request workflow with requester identity verification and legal-basis approval; no CRM-role shortcut |
| Audit | Actor, tenant, columns, filters, row count, purpose/CRM | Request ID, identity-verification outcome, legal basis, data classes, actor/approver, retention/disposition |
| Data scope | Approved CRM columns only; photos/audit/internal fields only if D-16 approves | Approved data-subject classes (including constrained notes/custom fields/photos metadata only if D-16 approves) |
| Retention | Ephemeral/short-lived generated file with expiry; audit metadata per policy | Retention/disposition aligned to privacy policy and deletion workflow; no indefinite copy |
| Implementation | Calls shared `CustomerExportService` with CRM policy/controller | Calls same shared service with separate privacy policy/controller; must not reuse CRM authorization |

**Owner/legal decision D-16 is required** for exact data classes, whether photos/notes/audit are included, identity-verification method, output retention and audit retention. One engine, two policies/routes; no duplicate exporter; support path remains unable to trigger export (`support/no-export.spec.ts`).

## 6. Release Definition — objective GO/NO-GO

### 6.1 Release rule

A release candidate is **GO** only when all of the following are true on one frozen commit SHA in `main`:

1. **All 20 PRD §26 criteria** have a fresh evidence row with a status of **VERIFIED**, exact source/test references, verification mode, and no unresolved PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED item. A backend module, endpoint, schema, or test filename alone never satisfies a criterion.
2. Every user-facing criterion has browser/E2E evidence where the workflow is critical, plus API/integration evidence where applicable. Operational criteria 18/19/20 have current artifacts dated within the release window (backup drill max 90 days old; mobile/Lighthouse and security results from the release candidate/staging).
3. All P0 tasks are accepted and all P1 tasks are either accepted or explicitly deferred by the product owner with a recorded launch-impact decision; no P0 defect is open.
4. The final CI run at the release SHA passes all required jobs: existing Build/Lint/Unit, M1.2, M1.3, M1.4/tenant integration, 289-assertion harness, browser auth E2E, plus the approved backup/M18/security gates. No open critical/high security finding; DAST/penetration findings triaged.
5. Production operational evidence exists: staging/production deployment with TLS/domain, secrets manager, DB/PgBouncer/Redis/private object storage, worker and migrations; current backup/restore drill; monitoring/alerts/on-call; deployment/rollback runbook actually exercised.
6. Privacy/legal decisions and workflows are approved: consent/opt-out, export/deletion/retention, privacy/terms, retention durations and backup-copy policy; real customer data is not admitted before this gate.
7. The approved D-14 verification/password-recovery channel(s) and Melipayamak transactional SMS have been verified with real delivery outside test-only mocks; production fails closed on missing provider configuration; marketing remains disabled unless separately approved with valid consent.
8. Group 4 fixture-recovery tooling is absent from the release, the primary fixture credential was not accessed/modified, and no protected worktree file is staged/committed.
9. ChatGPT independent architecture/quality review and the product owner’s release approval are recorded; the final acceptance report and SHA-256 manifest are published.

### 6.2 NO-GO conditions (any one blocks launch)

- Any criterion remains PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED; any criterion is supported only by source existence or a module/endpoint.
- Email is mock-only or production configuration can silently fall back to mock; SMS live dispatch is disabled or unverified; consent/marketing separation is unproven.
- Tenant isolation, the 289-assertion harness, auth security, or the M18 platform gate fails or is not run on the release candidate.
- No current staging/production environment, TLS/domain, secret management, private object storage, backup drill, monitoring/alerts, or tested rollback.
- Mobile 360px flows fail or Lighthouse mobile <90 without an owner-approved documented exception; any critical security/high finding is open.
- Privacy/retention/legal policy is missing or customer deletion/export is untested; Group 4 or a protected fixture operation enters the release.
- Release smoke fails, production alerting/on-call is absent, or independent review does not approve.

## 7. Progress and governance

### 7.1 Milestone boundaries

| Milestone | Entry gate | Exit gate / approval |
|---|---|---|
| **M0 / Wave 0** | This plan accepted | Baseline/quarantine report, decision record, CI gate plan; ChatGPT review of decisions/architecture |
| **M1 / Wave 1** | W0 P0 complete; clean baseline | P0 product UI tasks accepted with browser evidence; P1 scope/deferrals recorded; source-review/quality review |
| **M2 / Wave 2** | W1 P0 complete (or approved parallel interfaces) | Approved D-14 verification/recovery channel and Melipayamak SMS staging proof, privacy workflows, security/support gate; independent security/quality review |
| **M3 / Wave 3** | W0 decisions for hosting/domain/SLA; W2 interfaces | Staging/production readiness report incl. current backup drill, monitoring, rollback; ops/security review |
| **M4 / Wave 4** | W1–W3 P0 accepted | 20/20 acceptance matrix, production smoke, signed GO/NO-GO and independent release approval |

### 7.2 Required Hermes reports

At minimum, Hermes publishes **one implementation/evidence report per wave** (not one report per tiny task) to the reporting repository:

- `MVP-wave0-decisions-and-baseline-report.md`
- `MVP-wave1-product-acceptance-report.md`
- `MVP-wave2-communications-privacy-security-report.md`
- `MVP-wave3-production-readiness-report.md`
- `MVP-wave4-final-acceptance-report.md`

Each report must contain: task IDs delivered, exact commit SHA/tree, changed paths, tests run with commands/exit codes, evidence class for each claim, known limitations/residual risks, open decisions/blockers, SHA-256 companion manifest and verified local/GitHub/raw identity. Reports state what was **not** rerun and why. A large source-review package is used only when the reviewer requests exact source; ordinary wave reports should link to reviewed commits instead of duplicating every file.

### 7.3 Independent review checkpoints

- **W0**: ChatGPT reviews plan/decision matrix; product owner approves decisions; no implementation proceeds on unresolved scope.
- **W1**: ChatGPT reviews UI/API acceptance against PRD §25/§26; browser evidence must be from reviewed SHA, not a screenshot claim.
- **W2**: security/architecture review of email/SMS/privacy/support-access threat model; provider/config validation; consent/deletion policy.
- **W3**: infrastructure/security/operations review of manifests, TLS/secrets/DB/S3, backup/restore, monitoring and rollback; no production launch by self-approval.
- **W4**: final independent architecture/quality review and release GO/NO-GO; any finding uses an authorized fix cycle on the same review branch/PR and targeted retest, never a new unreviewed PR.

### 7.4 Conditions for proceeding

Proceed to the next wave only when: (a) previous wave’s P0 exit gate is accepted; (b) all prerequisites for the next wave are satisfied or explicitly waived by product owner; (c) no unresolved critical/high security or data-loss issue; (d) evidence is attached for completed claims; (e) working tree/clean SHA is recorded; (f) no Group 4 or protected file contamination. If a condition fails, stop that dependent task, record blocker/owner, and continue only independent work.

### 7.5 Avoiding unnecessary repeated tests

- Key evidence to commit SHA and command; reuse existing CI run/result for unchanged code.
- Run targeted unit/component tests for a changed web/API area; run integration only when its contract/dependency changed or the gate requires it; reserve full matrix, full browser, DAST and performance smoke for Wave 4/release candidate.
- Do not rerun expensive successful suites merely for a reporting format change. If SHA changed after a run, state the run is stale and rerun only affected suites.
- Never manually retrigger CI to seek a different result; report failures and fix code/config. No test result may be fabricated or copied from an old SHA.
- Reuse the already-green baseline CI `51948729140` for unchanged M1.2/M1.3/M1.4/harness/auth evidence until a relevant path changes; final release still requires a current run at final SHA.

### 7.6 Preserving worktree, protected files and credentials

- Preserve `/root/beauty-platform-m1.14.2-integration` as-is (current `2 M` and `?? apps/api/src/auth/fixture-recovery/`; five protected paths). Do not stage, reset, clean, stash, checkout away, delete, or use it as the base for new implementation.
- Only after separate authorization, create a clean implementation worktree/branch from verified main. Use explicit `git add -- <paths>`; never `git add .`/`-A`/wildcards. Exclude Group 4 from every commit and release.
- Do not read/print/copy/rotate/reset/recover/modify the primary fixture credential or access its credential file. Do not run fixture recovery/password-rotation operations. A report that a credential was needed must stop and ask, not guess.
- Preserve unrelated dirty files in both product and reporting repositories; report publication uses a detached `origin/main` worktree and explicit report paths only.

## 8. Final estimates and launch scope

### 8.1 Effort summary

| Wave | P0 tasks / days | P1 tasks / days | Total days |
|---|---:|---:|---:|
| Wave 0 | W0-1 0.5 + W0-2 2 + W0-3 3 = 5.5 | 0 | 5.5 |
| Wave 1 | W1-1 4 + W1-3 4 + W1-4 5 + W1-5 8 + W1-6 8 + W1-7 4 = 33 | W1-2 6 + W1-8 5 + W1-9 3 = 14 | 47.0 |
| Wave 2 | 5 + 9 + 10 + 3 + 8 = 35 | 0 | 35.0 |
| Wave 3 | 6 + 9 + 4 + 5 + 3 = 27 | 0 | 27.0 |
| Wave 4 | 5 + 4 + 5 + 2 + 1 = 17 | 0 | 17.0 |
| **Total** | **117.5** | **14.0** | **131.5** |

**Total remaining engineering effort:** **131.5 nominal engineering-days**, planning range **115–147** (P0 = 117.5; P1 = 14.0). The W1-5 increase (+2 days) is for create/suspend/reactivate/delete lifecycle and retirement safeguards. W2-1 base is 5 days for the existing email contract; **D-14 phone-only or both-channel verification adds a contingent +4–6 days** (not included in 131.5) and may reuse W2-2. This excludes external vendor lead time, domain/DNS propagation, pentest scheduling, ChatGPT review turnaround and calendar time; no dates are claimed.

### 8.2 Critical path

The controlling path is roughly:

**W0-2 decisions → W3-1 production baseline → W3-2 environments/domain/TLS/secrets/DB/S3 → W3-3 backup drill and W3-4 monitoring → W4-1 acceptance / W4-3 final security-isolation-performance → W4-4 production smoke/GO → W4-5 independent closeout.**

Real-provider paths (**W2-1 approved D-14 channel → W2-4 recovery security** and **W2-2 Melipayamak SMS + W2-3 consent/privacy**) are also launch-critical when staging/provider accounts are ready; their interface/design work can start before W3. UI tasks W1-1–W1-7 are a broad parallel track. Approximate sequential critical-path effort is **35–45 engineering-days** before provider/review waiting; that is an effort-ordering statement, not a delivery date.

### 8.3 Main schedule risks

1. **Product-owner decisions** (D-14 verification/recovery channel, D-08 PWA scope, D-15 tenant retirement, D-16 export policy, hosting/residency, domain, Melipayamak account/sender limits, privacy/retention, SLA): long lead times block W2/W3; mitigation: W0-2 decision packet, channel/provider-independent work in Wave 1.
2. **External dependencies**: domain/DNS/TLS, Melipayamak account/sender-line readiness, email provider/domain for the approved D-14 channel, payment/billing decision, independent pentest/DAST availability; no Hermes action can shorten vendor lead time.
3. **Late privacy/legal policy**: prevents real customer data and can force rework of deletion/retention/backups; front-load D-06.
4. **Production infrastructure surprises**: Nginx prefix mismatch, secret storage, S3 privacy, PgBouncer/tenant orchestration; mitigate with staging-first deployment and rollback drills.
5. **Acceptance surprises from mobile/security/performance**: keep W1-7 and W2-5 earlier than Wave 4; freeze scope and fix only P0 after final candidate.
6. **Team capacity/test flakiness**: effort range and dependency rental; parallelize independent UI and provider-independent work; never compress by skipping evidence.

### 8.4 Tasks that can run in parallel

- **Parallel A:** W1-1 custom fields, W1-3 services, W1-4 reports, W1-5 Super Admin, W1-6 appointments, W1-7 mobile/PWA — independent on existing APIs/interfaces; sequence only shared navigation/UI review and staging dependencies.
- **Parallel B:** after W0-2/D-14 decisions/interfaces, W2-1 approved channel, W2-2 Melipayamak SMS, W2-3 consent/privacy design, W2-4 recovery security, W2-5 security/support-access (W2-5 deployment header verification waits for W3). W2-2 and W2-3 may proceed while D-14 is pending, but W2-1 must not select a channel.
- **Parallel C:** after W3-1, W3-2 environment provisioning can proceed while W3-3 backup tooling/tests and W3-4 monitoring design are prepared; final drill/alerts wait for environment readiness.
- **Parallel D:** W3-1 production baseline can start as soon as D-01/D-02/D-10 are recorded, overlapping Wave 1/2; do not wait for every UI task.
- **Parallel E:** W4-1 acceptance-matrix automation, W4-2 mobile/Lighthouse, and W4-3 security/performance run against the same frozen candidate; W4-4 and W4-5 are serial approval gates.

### 8.5 Minimum viable public launch scope

**In scope:** Wave 0 P0 decisions/baseline; all Wave 1 P0 tasks; all Wave 2 P0 tasks; all Wave 3 P0 tasks; all Wave 4 P0 gates; D-14, D-15 and D-16 owner/legal decisions before their dependent acceptance gates. P1 items (W1-2 CRM import/export, W1-8 expenses/receipts/debt, W1-9 categories/tags) should be completed before launch if capacity permits; if deferred, the product owner must record an explicit accepted deferral and confirm it does not leave a §26 criterion or legal obligation unmet. Basic PWA is in scope only if D-08 selects it; advanced PWA is Phase 3 and excluded. No Phase 2/3 feature is required for initial public launch.

**Minimum launch evidence:** 20/20 VERIFIED criteria, real approved D-14 verification/recovery channel and Melipayamak SMS staging evidence, current backup drill, staging/production smoke, mobile Lighthouse ≥90/360px, security/DAST/isolation gates, D-06/D-15/D-16 privacy/consent/deletion/retention/export approvals, support-access default-deny, staging/production rollback exercise, ChatGPT release approval. **Do not launch with any criterion unaccounted or any P0 blocker open.**

### 8.6 Optional post-launch improvements (not launch blockers)

- High availability/multi-cluster and automated failover; formal RPO/RTO exercises beyond the initial backup drill.
- Advanced observability/APM/log analytics, cost dashboards, capacity auto-scaling and performance tuning.
- External secret manager/KMS rotation, advanced WAF/DDoS, ongoing penetration test program.
- Automated CD/deployment orchestration and deeper infrastructure-as-code.
- Basic-to-advanced PWA enhancements only after Phase 3 decision; support workflow automation.
- Phase 2/3 features (online booking, marketing automation, retention/loyalty, advanced analytics, employee/commission management, multi-branch, customer portal, AI/voice, inventory/product sales). They remain outside this plan and must not be used to delay or expand MVP launch scope.

---


## 9. Revision 2 — independent review corrections applied

This revision is documentation-only. It preserves the 20/20 PRD §26 gate, the 129.5→131.5 estimate explanation below, the MVP-vs-Phase-2/3 boundary, and Group 4 exclusion. The concise companion completion report (with commit/file hashes) is published separately in `docs/beauty-platform/MVP-completion-execution-plan-revision-2-report.md`.

- **C-01 — SMS provider decision preserved.** `D-04`, criterion 14, W2-2 and release item 7 now state **Melipayamak is the selected provider and selection is not reopened**. Remaining owner decisions are account/contract readiness, sender line(s), credit/pricing limits, dispatch limits/cost controls, and delivery-status callbacks/reconciliation. Transactional vs marketing separation is preserved; marketing remains disabled unless separately approved with valid consent.
- **C-02 — Registration/identity-verification ambiguity recorded.** Criterion 1, W2-1, W2-4, D-03/D-04 references and section 5.1 explicitly capture: current implementation uses email verification; PRD §4 allows email and/or phone; testing-strategy §7.1 journey 1 describes phone verification; no channel is selected by this plan. D-14 is a required owner decision (verification channel(s), whether both are mandatory, password-recovery channel(s)); the option-consequence table identifies implementation and acceptance-test effects, including the contingent +4–6 days for phone/dual-channel and the rule not to silently change existing auth contracts/tests.
- **C-03 — Super Admin tenant lifecycle completed.** Criterion 17, W1-5, section 5/Table D-15 and the effort table now include **Create, Suspend, Reactivate, and Delete/lifecycle retirement**. Deletion is a controlled, audited lifecycle process with confirmation, authorization/MFA, audit evidence, retention/grace policy and tenant-isolation safeguards — not an unrestricted physical delete. Testing-strategy §15 row 17 (`cp/tenants.spec.ts` create/suspend/reactivate/delete) is explicitly reflected; W1-5 grows from 6 to 8 days.
- **C-04 — MVP PWA boundaries separated.** Criterion 19, W1-7, W4-2, D-08 and section 5.2 separately define: (1) responsive mobile web usability; (2) basic PWA installability/offline shell only if D-08 confirms it as MVP; (3) advanced PWA remains Phase 3 unless the PRD is changed. The PRD header, §25 Phase 3, testing-strategy §7.1 journey 12 and criterion 19 are reconciled; the unresolved D-08 decision and its acceptance-test effect are explicit. No PWA scope is selected here.
- **C-05 — Customer export responsibilities separated.** W1-2 and W2-3 now use one shared `CustomerExportService` with separate CRM and privacy policy/authorization layers; D-16 and section 5.3 distinguish requester, purpose, authorization/identity verification, audit, data scope/retention and routes. W1-2 remains the CRM operational export; W2-3 remains the privacy data-subject/legal export; support cannot trigger export; no duplicate implementation is authorized.
- **Remaining owner decisions:** D-08 (PWA boundary), D-14 (verification/recovery channel), D-15 (tenant retirement/retention), D-16 (CRM vs privacy export policy), plus the existing D-01–D-07 and D-09–D-13 decisions remain visible and unresolved where not decided. D-04 is not a provider-selection decision; Melipayamak is fixed.
- **Dependency, estimate and sequencing effects:** W1-5 now depends on D-15 and is 8 days (Wave 1 total 45→47; P0 115.5→117.5; total 129.5→131.5; range 115–147). W2-1 depends on D-14 and remains 5 days for the email-contract base, with a contingent +4–6 days if phone/dual-channel is selected (not in the base total). W1-2/W2-3 share an engine and depend on D-16; W1-7/W4-2 depend on D-08; W0-2 decision packet now covers D-01–D-16. Wave sequencing is unchanged; no acceptance criterion was removed or weakened, and the 20/20 gate is preserved.
- **Boundaries:** No product source/test/infrastructure/CI changes; no branch/commit/PR/tag; no CI trigger; no Group 4 or protected-worktree changes; no fixture-credential access. Manifest/hashes for this revision are recorded in the companion manifest and completion report.

**Planning-only confirmation:** This plan introduces no product source changes, branches, commits, PRs, CI runs, merges, fixture operations or credential access. The product baseline remains `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5`; Group 4 remains protected and excluded. The plan and its manifest are published only in `ehssanehs/Gpt`.
