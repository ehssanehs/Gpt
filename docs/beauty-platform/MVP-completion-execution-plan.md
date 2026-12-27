# Beauty Platform — MVP Completion Execution Plan

**Plan date (UTC):** `2026-12-27T16:26:47Z`  
**Revision:** 5 — Wave 0 closure and Wave 1 entry-gate reconciliation (W0-3 merged/evidenced; Wave 0 closed; formal Wave 1 entry still requires separate implementation authorization); documentation-only; revisions 1–4 remain in history.  
**Planning status:** planning-only; all 16 decisions are approved, but **no implementation is authorized by this document**.  
**Verified product baseline:** `ehssanehs/beauty-platform` `main` = `d539f815eef52b14611e6145c09aa747aa88005d` (PR #75 merge; tree `ec719e11777bb726a9f0a8204574a5592dcc2f53`)  
**Baseline verification:** GitHub API read-only check confirmed PR #75 `MERGED` at `2026-12-27T11:50:39Z`, merge commit `d539f815eef52b14611e6145c09aa747aa88005d`, parents `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` and `c714bc8e493fef0d1248837c0130d7f303eeee6d`, main tree `ec719e11777bb726a9f0a8204574a5592dcc2f53`; worktree protection state was preserved and **no product edits were made by this plan**.  
**Current CI evidence:** GitHub Actions run `52067333726` on W0-3 commit `c714bc8e493fef0d1248837c0130d7f303eeee6d` completed `SUCCESS`, all eight jobs passing (six pre-existing jobs plus `backup-tests` and `m18-platform-integration`); the merge on `main` is `d539f815eef52b14611e6145c09aa747aa88005d`. Prior run `51948729140` on `e208cfc4…` remains historical baseline evidence.  
**Mandatory inputs read:** `docs/beauty-platform/MVP-acceptance-and-production-launch-readiness-assessment.md` (ehssanehs/Gpt), `docs/product/prd-v1.0.md` §25–§26, `docs/architecture/prd-compliance.md`, `docs/architecture/testing-strategy.md` §15, current main source/tests, `M1.14.2` final consolidation/integration reports, merged PR history through PR #75, and W0-3 verification/remediation/remediated-CI evidence reports. Historical implementation-plan statuses were not carried forward as current status.

> **Planning boundary:** This document specifies work and acceptance gates. It does not modify product source, create branches/commits/PRs, dispatch CI, merge, or touch credentials. Group 4 fixture-recovery tooling is explicitly outside production scope and must remain untouched.

## 0. Executive decision

**Verdict: Wave 0 preparation/closure is complete — W0-1 baseline preparation and W0-2 Product Owner decisions are accepted/approved, and W0-3 verification-gate work is merged and hosted-verified — but the product is not ready for public launch; this plan closes the remaining MVP gaps before launch.** All 16 Wave 0 Product Owner decisions (D-01–D-16) are **APPROVED** and recorded in `MVP-wave-0-product-owner-decision-packet.md` and `MVP-wave-0-decision-summary.md`. Approval is not implementation authorization. The verified baseline has a strong multi-tenant backend and green existing CI, but the independent assessment records **10 VERIFIED / 9 PARTIALLY VERIFIED / 1 NOT VERIFIED** PRD §26 criteria, plus production-operational gaps (real email/SMS, privacy, hosting/TLS/storage, monitoring, backup drill, mobile/Lighthouse, security validation). Decisions do not change those current implementation statuses.

The plan uses five waves. **[Baseline estimate] 131.5 engineering-days** (range 115–147) excludes the approved scope increment from D-12 waiting list (estimated **+3–4 days**) and D-08 basic-PWA increment beyond responsive web (estimated **+1–2 days**), producing an **[Assumption] post-decision planning range of 135.5–137.5 engineering-days pending re-estimation**. D-14 is email-only (no phone/OTP contingent); D-05/D-07 remain a controlled free pilot with no gateway. The W0-3 CI gate is now closed; the remaining critical path runs through hosting/domain/provider operational readiness, production infrastructure, real email/SMS enablement and final acceptance; product UI work can run in parallel. No calendar dates are asserted because team capacity is not defined and these are planning assumptions.

### Wave summary

| Wave | Purpose | Tasks | Nominal engineering-days |
|---|---|---:|---:|
| Wave 0 | Decisions, baseline quarantine, verification/CI gates | 3 | 5.5 |
| Wave 1 | Core product UI and appointment/financial surface completion | 9 | 47.0 |
| Wave 2 | Identity, real communication, privacy and security | 5 | 35.0 |
| Wave 3 | Production infrastructure, data protection and operations | 5 | 27.0 |
| Wave 4 | Final acceptance, independent review and release approval | 5 | 17.0 |
| **Total (baseline)** | | **27** | **131.5** |
| Approved D-12 + D-08 scope impact | Waiting list + basic-PWA increment | already in W1 | **+4–6** (assumption) |
| **Post-decision planning total** | | | **135.5–137.5** (assumption pending re-estimate) |

Baseline priority split: **P0 122.5 days; P1 9.0 days** — W1-8 (D-13 financial records/receipts/reports/export) is mandatory **P0** under F-01; W1-2 and W1-9 remain P1. Approved D-12/D-08 increments are P0-scope and are reflected in the post-decision planning range. P1 items are completeness/privacy-adjacent work that should be completed before public launch unless the product owner records an explicit accepted deferral; they do not silently replace any §26 criterion.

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

**Status sources:** the published readiness assessment (10 VERIFIED, 9 PARTIALLY VERIFIED, 1 NOT VERIFIED) and the source paths listed there. **Wave 0 decisions are approved, but these statuses are current implementation status and do not improve because a decision is approved.** `P0` = must close for public launch; `P1` = close before launch if in accepted scope, otherwise record an owner-approved deferral; `P2` = post-launch. Surface status uses: **BE** backend, **FE** frontend, **INT** integration, **E2E** browser, **OPS** production operations.

### 1. A business can register — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/auth/registration/registration.controller.ts`, `registration.service.ts`; `apps/web/app/register/page.tsx`, `components/auth/register-view.tsx`, `verify-email-view.tsx`; M1.2 registration/verification integration tests in `apps/api/src/auth/integration/m1.2.journey.integration.spec.ts` (CI job M1.2). **Current contract is email verification** (`email_verify` token, `verify-email`); PRD §4 permits email and/or phone registration, while `docs/architecture/testing-strategy.md` §7.1 journey 1 describes **phone verification → dashboard**. Existing browser suite covers auth login/resilience, not the full registration/verification journey.
- **Surface:** BE yes; FE yes; INT yes; E2E no for registration/verification; OPS no.
- **Actually missing:** `apps/api/src/auth/mail/mail.factory.ts` supports only mock; `smtp`/`http` throw and production + mock is rejected. `MockMailTransport` is in-memory. No browser journey proves a real user verifies the account. **Approved D-14:** email-only verification and password recovery; phone optional contact only; no phone OTP; preserve existing email auth contracts/tests. **Unresolved:** D-03 provider/account/sender domain and recovery/template configuration.
- **Required work:** W2-1 real email-only delivery using the approved D-03 provider-independent adapter; W2-4 recovery abuse checks; no W2-2 phone OTP for MVP. Real provider/config plus browser onboarding/recovery E2E for email; preserve existing email auth contracts/tests and keep phone as optional contact data.
- **Required verification:** email browser E2E with staging mailbox, fail-closed startup without real transport, token expiry/single-use, no secrets in logs/artifacts. **Deps:** D-03, D-14 approved, staging domain/account.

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
- **Actually missing:** no P0 source isolation defect in current evidence; M18 platform integration is now CI-evidenced by W0-3 (run `52067333726`), and staging isolation remains to be run.
- **Required work:** W4-3 final staging/production regression (W0-3 M18 gate closed: run `52067333726`). **Verification:** harness + isolation matrix + M18 at release SHA with disposable services. **Deps:** W3-2.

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
- **Required work:** W1-6 under **approved D-12 Option A:** full PRD §9 appointment scope includes month view, breaks/holidays, recurrence and **waiting list** (registration against service/time window, salon management, conversion to real appointment, duplicate/conflict prevention, concurrency tests); deposits remain recorded payments; no public booking. **Verification:** integration/conflict/timezone/concurrency tests, waitlist conversion tests, and browser calendar workflow. **Deps:** D-12 approved; D-07 recorded payments; D-06 waiting-list retention/consent.

### 11. Concurrent booking conflicts are prevented — VERIFIED — P0 (regression)
- **Source/tests:** `appointments.service.ts` conflict/status handling; GiST exclusion migration in tenant schema; `m15-appointments.integration.spec.ts` concurrent/overlap/buffer/reschedule tests; CI M1.4.
- **Surface:** BE yes; FE n/a; INT yes; E2E not concurrency-specific; OPS not load-tested.
- **Actually missing:** no source conflict bypass; production load-level contention not verified. **Required work:** W4-3 load/regression; W1-6 must preserve DB constraint. **Verification:** concurrent integration and k6 smoke against staging. **Deps:** W1-6/W3-2.

### 12. Services can be configured — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/tenant/business/services.controller.ts`, `services.service.ts`; web `apps/web/app/(app)/services/*`, `components/services/*`; service CRUD/categories/assignments in `m15-appointments.integration.spec.ts` (CI M1.4); component tests.
- **Surface:** BE yes; FE partial; INT yes; E2E no; OPS no.
- **Actually missing:** service image upload/display, employee assignment management UI, category CRUD management UI; maybe storage dependency for image. **Required work:** W1-3. **Verification:** browser configure image/employees/category; permission/isolation tests. **Deps:** W3-2 for image storage, W1-7 mobile.

### 13. Basic payments can be recorded — VERIFIED — P0 (D-13 mandatory MVP scope)
- **Source/tests:** `apps/api/src/tenant/business/payments.controller.ts`, `payments.service.ts`; `payments.integration.spec.ts`/`m16-refunds.integration.spec.ts`; web payments page/components; CI M1.4.
- **Surface:** BE yes; FE yes; INT yes; E2E no dedicated payment browser flow; OPS no.
- **Actually missing:** approved **D-13 Option A** operational financial surface is not complete: income/expense records with amount/date/category/description, optional receipt/invoice image attachment, basic income/expense/operational-profit reports and simple accounting-review export; no browser payment/receipt/report flow. Customer-debt management views are **not authorized by D-13** and are outside approved MVP scope. **Required work:** W1-8 (**mandatory P0**, 5 days), W4-2. **Verification:** payment/refund/manual-record, operational expense/receipt-image, income/expense/profit report and accounting-export browser/API + existing integration; no tax-invoice claim. **Deps:** approved D-13; D-07 manual payments; D-11 report definitions.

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
- **Actually missing:** approved **D-11 Option A** MVP dashboard set (today’s appointments/statuses, completed/cancelled/no-show, recorded revenue for selected period, new customers, returning customers, popular services, operational employee performance) is not fully evidenced; returning-customer metric must not be called cohort retention; PRD §16 SMS statistics is not in the approved Option A list and remains a metric-scope clarification; exact definitions/denominators/date ranges need implementation. **Required work:** W1-4; W2-2 only for any later SMS-statistics scope if approved. **Verification:** seeded exact API + browser assertions, permission financial redaction, timezone/Jalali boundaries. **Deps:** D-11 approved; open formula details.

### 17. Super Admin can manage Tenants — PARTIALLY VERIFIED — P0
- **Source/tests:** `apps/api/src/platform/` controllers/auth/audit/health/settings/clusters/tenant admin; `tenant-lifecycle.service.ts` has suspend/reactivate; `tenant-admin.controller.ts` has list/detail/create/provisioning/retry only; `tenant-lifecycle.integration.spec.ts` exists and M18 integration is in CI via W0-3 (run `52067333726`); `docs/architecture/testing-strategy.md` §15 row 17 expects `cp/tenants.spec.ts` covering **create, suspend, reactivate, delete**.
- **Surface:** BE partial; FE **none** (no `/cp` UI); INT platform specs exist but not independently current CI; E2E none; OPS no.
- **Actually missing:** create/provisioning UI, suspend/reactivate HTTP routes, **staged life cycle/retirement flow**, separate Super Admin UI, minimum tenant/user/audit views, minimum support gateway (CI M18 gate closed by W0-3). **Approved D-15 Option B** requires suspend without deletion, export/recovery grace, then delete/anonymize only under approved legal retention, audited actions and backup-cycle expiry; exact grace/financial retention/final schedule remains unresolved and **no destructive purge is authorized**. **Approved D-09 Option B** requires minimum ADR-014 gateway default-deny/read-only/no export. **Required work:** W1-5, W2-3 retention policy, W2-5. **Verification:** API + browser + M18 CI; testing-strategy row 17 `cp/tenants.spec.ts` create/suspend/reactivate/delete plus safe lifecycle-retirement tests. **Deps:** D-09/D-15 approved; D-06 legal policy.

### 18. Database backup and restore are tested — PARTIALLY VERIFIED — P0
- **Source/tests:** `scripts/backup/m19-backup.mjs`, `m19-restore.mjs`, `scripts/backup/lib/*`; 17 files `tests/backup/*.test.mjs`; `docs/implementation/runbooks/m1.9-backup-restore.md` records a prior disposable PG16 drill.
- **Surface:** BE/tooling yes; FE n/a; INT unit tests not in CI; E2E n/a; OPS **no current scheduled backup/current drill**.
- **Actually missing:** scheduled backup/retention/offsite, current staging restore drill, measured RPO/RTO and restoration credentials (CI integration of backup tests is closed by W0-3). **Approved D-10 Option A:** RPO ≤5 minutes and RTO <1 hour are **target objectives, not guarantees or SLA**; a real restore drill with measured data loss/recovery time, backup health monitoring/failure alerts and named incident owner are required before Go-Live; remediate or obtain explicit target revision if hosting cannot meet them. **Required work:** W3-3. **Verification:** current staging drill evidence + CI + retention/restore report. **Deps:** D-06/D-10 approved, W3-2.

### 19. Mobile usability is verified — NOT VERIFIED — P0
- **Source/tests:** `apps/web/app/layout.tsx`, `globals.css` responsive rules, `app-shell.tsx` mobile navigation; no manifest/service worker/public icons; Playwright only auth tests, no mobile project, no Lighthouse evidence.
- **Surface:** BE n/a; FE partial responsive source; INT n/a; E2E no; OPS no.
- **Actually missing:** 360px browser verification, Lighthouse mobile ≥90, accessibility checks, and implementation of **approved D-08 Option B**: responsive web plus basic installable PWA, static/read-only offline shell, installability, no offline writes/background sync/push, no authenticated tenant data cached by the service worker; advanced PWA remains Phase 3. `docs/architecture/testing-strategy.md` §7.1 journey 12 expects PWA install prompt/offline shell; PRD header identifies “Responsive Web / PWA”, while §25 Phase 3 lists Advanced PWA. **Required work:** W1-7 + W4-2 under approved D-08. **Verification:** mobile Playwright at 360px + Lighthouse/accessibility report; install/offline-shell E2E including logout/reload and no authenticated-data cache. **Deps:** D-08 approved; D-02 brand assets.

### 20. Critical security tests pass — PARTIALLY VERIFIED — P0
- **Source/tests:** CI run `51948729140` six jobs success; `apps/api/src/**/*.spec.ts`; auth/authorization/rate-limit/roles tests; M1.2/M1.3/M1.4 integration; 289-assertion harness; `e2e/tests/auth*.spec.ts` browser auth.
- **Surface:** BE tests yes; FE auth tests partial; INT yes for current CI; E2E auth only; OPS no.
- **Actually missing:** no CSP/security headers; no support-access gateway (ADR-014); no ZAP/DAST/penetration test; no external secret manager/KMS; production TLS/secrets not exercised (M18 CI gate closed by W0-3). **Approved D-09 Option B** requires the minimum ADR-014 gateway (default-deny, request/grant/approval, masked bounded read-only, time-limited, audited; no export/mutations/impersonation/direct DB). **Required work:** W2-5, W3-2, W4-3. **Verification:** headers on staging, support default-deny/audit tests, DAST baseline/pen test report, final security/isolation regression. **Deps:** D-09 approved, W3.


---

## 3. Execution waves and sequencing

| Wave | Goal | Exit condition |
|---|---|---|
| **Wave 0 — Decisions, baseline, gates** | Protect the baseline, close owner decisions, make verification gates real | All D-01–D-16 decisions **approved**; W0-1/W0-2 accepted; W0-3 backup/M18 CI gate evidenced (PR #75; run `52067333726`); remaining operational/legal details do not block the next wave’s approved P0 path |
| **Wave 1 — Core product UI** | Finish the owner-facing product and critical customer/session/appointment workflows under approved decisions | Custom fields, services, dashboard metrics, Super Admin, appointment scope including waiting list, responsive/basic PWA, **mandatory D-13 financial records/receipts/reports/export (W1-8 P0)**, and agreed P1 CRM/customer-category surfaces accepted with evidence |
| **Wave 2 — Identity, communication, privacy, security** | Make real onboarding, recovery, SMS and data lifecycle safe | Approved email-only D-14 verification/recovery and Melipayamak transactional SMS verified, consent/dual-export/deletion/retention procedures accepted, minimum support gateway/security controls accepted |
| **Wave 3 — Production infrastructure** | Make the service deployable and operable with real data | Staging/production environments, TLS/domain/secrets/DB/S3, qualified hosting, measured backup restore drill, monitoring and rollback accepted |
| **Wave 4 — Final acceptance and release** | Prove all 20 criteria and obtain independent release approval | 20/20 evidence matrix including waiting list/basic PWA scope, mobile/Lighthouse, security/isolation/performance, production smoke, ChatGPT approval |

### 3.1 Sequence rules after decision approval

1. **All 16 decisions are approved, but implementation is separately authorized.** Decision closure removes decision-selection blockers; W0-3 is now closed, but legal/operational details, vendor readiness and evidence gates remain. Limited independent work requires separate explicit Product Owner authorization and is **not formal M1/Wave 1 entry**; formal M1 entry/acceptance still requires separate explicit implementation authorization and a clean baseline.
2. **Start independent Wave 1 UI work after authorization while legal/provider/hosting details mature:** W1-1, W1-3, W1-4, W1-6, W1-7 and W1-8 can proceed on approved decisions; W1-2/W1-5 must keep final export/retirement behavior behind approved policy/specification boundaries.
3. **Move mobile/PWA implementation into Wave 1 and final Lighthouse acceptance in Wave 4:** approved D-08 is responsive + basic installable PWA/static read-only offline shell; advanced PWA remains Phase 3.
4. **Treat D-13 financial records/receipts/reports/export as mandatory P0 Wave 1 scope (W1-8), while customer categories/tags remain P1 (W1-9):** approved D-13 requires operational income/expense records, amount/date/category/description, optional receipt/invoice image, basic income/expense/operational-profit reports and simple accounting-review export; no claim of legal tax invoices; customer-debt management is not authorized by D-13 and is outside approved MVP scope.
5. **Run W2-5 security/support-access in parallel with Wave 1 where possible:** approved D-09 minimum gateway and D-10 objectives still require staging/deployment evidence in Wave 3.
6. **Wave 3 can start after W0-3 closure and approved D-01/D-02/D-10 qualification/operational evidence:** operational hosting, domain/DNS/TLS, provider accounts and legals are still unresolved implementation prerequisites.
7. **Wave 4 is a gate, not a repair wave:** 20/20 acceptance with criterion 10 including waiting list and criterion 19 including basic PWA; only release-blocking fixes found by final acceptance are allowed, with targeted tests and independent review.
8. **No Phase 2/3 work is inserted into a wave:** online booking, campaigns, retention engine, loyalty, commissions, multi-branch, customer portal, advanced PWA/AI/voice/inventory/product sales remain outside this plan.

## 4. Task-level breakdown

Each task is independently reviewable. Estimates are engineering-days and are not calendar commitments. “Files” are expected touch points; exact paths may be adjusted during implementation review without changing scope.

### Wave 0

#### W0-1 — Baseline quarantine, worktree protection and decision log (P0, 0.5 day)
- **Status:** Complete/accepted as baseline preparation evidence (plan §7.1); protected worktree state preserved; no source diff.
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
- **Status:** Complete — all D-01–D-16 Product Owner decisions are APPROVED and recorded; operational/legal details remain unresolved where stated.
- **Objective:** Close Product Owner decisions that block email/SMS, privacy, hosting, billing and security and record accepted ADR outcomes. **All D-01–D-16 are now APPROVED; this task’s decision-closure part is complete.**
- **Scope:** Decision packet D-01–D-16; update architecture/decision documentation only; do not implement providers or infrastructure. Remaining architecture records (for example ADR-007 outcome pending hosting qualification) and operational/legal details are tracked separately.
- **Files/modules:** `docs/architecture/architecture-decisions.md`, `docs/architecture/system-architecture.md`, `docs/security/*`, ADR-007/ADR-014 and decision records in reporting repo.
- **Prerequisites:** Product-owner/ChatGPT availability; architecture/compliance register.
- **Approach:** Present options, defaults, cost/lead time and reversibility; separate decisions unblocking W1 (PWA/support-access/tenant-retirement scope) from W2 (verification channel/email/SMS/privacy/export) and W3 (hosting/residency/TLS/secrets); do not block independent UI work on owner decisions; Melipayamak is fixed and is not reopened; record owner/status/expiry.
- **Tests required:** Documentation consistency check; no contradictory open-question statuses; ADR links resolve.
- **Acceptance criteria:** Every D-01–D-16 decision is approved and recorded; every remaining operational/legal detail has an owner; no unresolved decision-selection question blocks W1. W0-3 CI gate is closed by PR #75/run `52067333726`.
- **Evidence required:** Decision table with owner/status/rationale; updated ADR index.
- **Risk/rollback:** Decision latency delays W2/W3; proceed with provider-independent interfaces/parallel W1 work; never silently choose a provider.

#### W0-3 — Verification baseline and CI gate closure (P0, 3 days)
- **Status:** Complete — merged in PR #75 at `d539f815eef52b14611e6145c09aa747aa88005d`; remediated hosted CI run `52067333726` on `c714bc8e...` completed SUCCESS with all eight jobs passing; W0-3 is no longer an open gate.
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
- **Prerequisites:** **D-16 approved Option A** (shared `CustomerExportService`, separate CRM/privacy policies); detailed CRM columns/data classes/legal retention still require specification/legal review; existing `customer:import`/permissions; W1-1 for custom values context; agree shared service interface with W2-3 before implementation.
- **Approach:** Reuse durable import preview/commit; shared streaming/bounded CSV engine with explicit columns/filter/date limits, Persian-safe UTF-8, row caps and audit (actor, purpose, columns, row count, tenant); W1-2 CRM policy checks CRM permission and CRM purpose; W2-3 privacy controller uses the same engine with separate identity/purpose/authorization policy; no duplicate exporter; no raw object keys/secrets; enforce tenant/role isolation.
- **Tests required:** Shared engine unit tests; API CRM export permission/isolation/columns/limits/CSV escaping/formula-injection; web preview/commit/export states; browser import→preview→commit/CRM export download; W2-3 tests prove privacy route cannot use CRM authorization and `support/no-export` remains enforced.
- **Acceptance criteria:** Import usable in UI; CRM export authorized/audited/tenant-scoped/documented and distinct from privacy export; shared engine used by both policies with no duplicate implementation; D-16 approved and detailed policy/data-class specification approved before final columns/export release.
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
- **Scope:** Implement approved **D-11 Option A** MVP dashboard: today’s appointments/statuses, completed/cancelled/no-show, recorded revenue for selected period, new customers, returning customers, popular services, operational employee performance; exact definitions/date windows/timezone; returning-customer label ≠ cohort retention. PRD §16 SMS statistics is not in the approved list and requires scope clarification before inclusion; no Phase-2 analytics/cohort retention.
- **Files/modules:** `apps/api/src/tenant/reports/reports.service.ts`, `reports.types.ts`, `reports.shared.ts`, `reports.controller.ts`; `apps/web/components/dashboard/dashboard-view.tsx`, `components/reports/*`, `apps/web/app/(app)/reports/page.tsx`; report tests.
- **Prerequisites:** **D-11 approved Option A**; exact formula/window details still to be specified/approved; existing report read models; any SMS statistics inclusion requires separate scope confirmation and W2-2 data; no live SMS delivery required for existing historical metrics.
- **Approach:** Write exact metric contract first (definition/denominator/status/range/calendar); implement only Phase-1 metrics; preserve `financialsIncluded`; deterministic fixture seeds and exact assertions.
- **Tests required:** Existing report integration extended with exact values; component tests; browser dashboard/report range; financial redaction permission; timezone/Jalali boundaries.
- **Acceptance criteria:** Criterion 16 metrics defined/implemented/exact; dashboard and reports agree; any deferred metric recorded.
- **Evidence required:** Seeded exact test output, browser screenshot/log, metric contract approved.
- **Risk/rollback:** Metric ambiguity yields wrong numbers; owner-approved definitions and fixed seed as rollback reference; do not publish until review accepts.

#### W1-5 — Super Admin tenant lifecycle UI and routes (create, suspend, reactivate, retire/delete) (P0, 8 days)
- **Objective:** Provide a separate audited platform administration interface covering **create, suspend, reactivate, and staged lifecycle retirement** (criterion 17) under **approved D-15 Option B**, aligned with `docs/architecture/testing-strategy.md` §15 row 17; no destructive purge.
- **Scope:** Platform admin UI shell + tenant list/detail/provisioning/retry; create/provisioning; suspend without deleting data; reactivate; **staged lifecycle retirement** (confirmation, platform authorization/MFA, reason, audit, export/recovery grace, post-grace delete/anonymize only under approved legal retention, tenant-isolation safeguards) — no destructive purge; audit views; no tenant-content access beyond approved D-09 support gateway. Exact grace/financial-retention/final-deletion schedule remain unresolved legal details.
- **Files/modules:** New `apps/web/app/(cp)/...` route group/platform components/client; `apps/api/src/platform/tenants/tenant-lifecycle.controller.ts` or routes in `tenant-admin.controller.ts`; `tenant-lifecycle.service.ts`; control-plane retirement/state fields/migration only if required; platform tests/guards (align with `cp/tenants.spec.ts` expectation).
- **Prerequisites:** W0-3 M18 CI gate closed (run `52067333726`); existing platform auth/MFA/tenant services; **D-09 approved Option B** minimum support scope; **D-15 approved Option B** staged lifecycle; D-06/D-15 legal retention/grace schedule (unresolved); W2-3 retention interface and legal sign-off before final retirement/purge.
- **Approach:** Separate platform cookie/audience/guard from tenant auth; use existing audit/mutation patterns; require explicit confirmation/reason for create/suspend/reactivate/retire; retirement must disable access first, preserve data per retention policy, record audit evidence, and prevent cross-tenant/data-loss effects; physical purge only via separate retention job after policy/grace; support access default-deny and separated from tenant management.
- **Tests required:** Platform integration create/provisioning, suspend, reactivate, delete/retire, idempotency, audit, permission/MFA denial, cross-audience rejection; verify suspended tenant returns 404 and retirement preserves data per policy; UI component/browser journeys; tenant-isolation safeguards; testing-strategy §15 row 17 `cp/tenants.spec.ts` create/suspend/reactivate/delete coverage; no unrestricted physical-delete path.
- **Acceptance criteria:** Criterion 17 verified through API + admin UI across all four lifecycle actions; retirement audited and retention-safe; no cross-audience cookie acceptance; M18 integration passes; owner approves D-15.
- **Evidence required:** API/browser test evidence, audit/retirement records, retention-policy sign-off, M18 CI job result.
- **Risk/rollback:** Platform/tenant auth confusion or destructive deletion; explicit confirmation/authorization, grace period, reactivate before purge, backup/retention; disposable tenant first; no hard delete bypass.
#### W1-6 — Appointment calendar and scheduling completeness including waiting list (P0, 11–12 days; baseline 8 + 3–4 approved-waitlist estimate)
- **Objective:** Close approved M1 appointment scope gaps so criterion 10 is verified beyond core A1.
- **Scope:** Month view; approved breaks/holidays behavior; recurrence UI/materialization using existing `AppointmentRecurrence`; **approved D-12 waiting list in MVP** (customer registration against a service/time window, salon-side management, conversion to a real appointment, duplicate/conflict prevention, concurrency tests); no Phase-2 public booking.
- **Files/modules:** `apps/api/src/tenant/business/appointments.service.ts`, `appointments.controller.ts`; tenant migration/schema only for confirmed gap; `components/appointments/appointment-calendar.tsx`, month control, `lib/appointment-range.ts`; appointment tests/browser E2E.
- **Prerequisites:** **D-12 approved Option A** (waiting list in MVP); existing A1 conflict/transition tests; schema review (recurrence exists; waiting list absent); D-06 waiting-list consent/retention; D-07 recorded deposits only.
- **Approach:** Preserve GiST occupancy constraints; add month range without changing conflict semantics; explicit breaks/holidays availability; recurrence expansion transactional/conflict-checked; implement D-12 waiting-list model/API/UI (service/time-window registration, salon management, conversion, duplicate/conflict prevention, notifications under approved channels), concurrency tests; keep seven statuses/ETag.
- **Tests required:** Integration for month/range/timezone/breaks/holidays/recurrence conflict and **waiting-list** registration/conversion/duplicate/conflict/concurrency; component tests; browser create/reschedule/status/history across views plus waitlist management/conversion.
- **Acceptance criteria:** Criterion 10 browser-verified against PRD §9 inclusive of month view, breaks/holidays, recurrence and **waiting list**; duplicate/conflict/concurrency tests pass; criterion 10 cannot be marked complete without waiting-list evidence.
- **Evidence required:** Browser/integration logs, scope decision, migration/rollback note.
- **Risk/rollback:** Double-booking from new recurrence; DB exclusion constraint, transactional expansion, feature flag and staged rollout.

#### W1-7 — Responsive mobile web and basic PWA implementation (P0, 5–6 days; baseline 4 + 1–2 approved-PWA estimate)
- **Objective:** Implement only the approved mobile/PWA scope and make criterion 19 verifiable without silently expanding MVP.
- **Scope:** **Approved D-08 Option B:** (1) responsive mobile web usability at 360px (Lighthouse mobile ≥90) and (2) basic installable PWA with a **static/read-only offline shell** per testing-strategy §7.1 journey 12; no offline data writes/background sync/push; service worker must **not cache authenticated tenant data**; advanced PWA remains Phase 3. Fix 360px issues across named flows; test logout/reload and no-auth-cache behavior.
- **Files/modules:** `apps/web/app/layout.tsx`, `globals.css`, `components/layout/app-shell.tsx`, `navigation.ts`; web manifest/icons/service-worker/static offline shell (approved basic PWA); `e2e/playwright.config.ts` mobile projects/tests; brand/icons depend on D-02.
- **Prerequisites:** **D-08 approved Option B**; existing browser auth harness; D-02 brand/icon assets for PWA manifest; W4-2 final verification.
- **Approach:** Reproduce/fix 360px overflow/touch/forms; define Lighthouse target; implement installable manifest/icons and static read-only offline shell; test install/offline shell/logout/reload and verify authenticated tenant data is not cached; do not implement advanced offline sync/writes/background sync/push; avoid changing brand/navigation semantics.
- **Tests required:** Playwright mobile flows/auth/register/customers/appointment/sessions/payment/SMS; layout/component tests; Lighthouse mobile/accessibility smoke; PWA install prompt/offline shell on Chromium+WebKit (required approved scope); logout/reload/no-authenticated-cache checks.
- **Acceptance criteria:** No horizontal overflow at 360px on named flows; Lighthouse mobile ≥90 or approved documented exception; approved basic PWA install/offline-shell/no-auth-cache tests pass; advanced PWA explicitly excluded.
- **Evidence required:** Mobile test/Lighthouse results, screenshots, D-08 decision record, PWA test results if applicable.
- **Risk/rollback:** PWA caching stale auth/data; static-only offline shell and logout/reload test; if basic PWA unapproved ship responsive-only; advanced PWA is out of scope.
#### W1-8 — Mandatory D-13 operational financial records, receipts, reports and accounting-review export (P0, 5 days)

- **Objective:** Deliver all approved D-13 Option A financial capabilities as mandatory MVP scope; operational records only, not legally compliant tax/fiscal invoicing and not customer-debt management.
- **Scope:** Operational **income and expense records**; fields **amount, date, category, description**; **optional receipt/invoice image attachment**; **basic income, expense and operational-profit reports**; **simple accounting-review export**; expense page/API wiring and receipt attachment view; receipt/print/download operational view; permissions/audit. **Explicitly excluded:** customer-debt management views/features (not authorized by D-13), formal tax invoice/fiscal numbering, tax engine, double-entry accounting, commissions, online gateway (D-07), and Phase-2 reports.
- **Files/modules:** `apps/api/src/tenant/business/expenses.controller.ts`/`expenses.service.ts`, `payments.controller.ts`/`payments.service.ts`, new/updated operational report and simple export endpoints; `apps/web/app/(app)/expenses/page.tsx`, `components/payments/*`, report/export components; tests.
- **Prerequisites:** Existing expenses/payments APIs; **D-13 approved Option A**; D-07 approved manual payments; W1-4 report definitions; D-06 attachment/retention policy; existing permission matrix.
- **Approach:** Expose/wire existing expense fields and receiptKey with private attachment access; implement operational income/expense capture, basic income/expense/operational-profit reports and bounded simple export for accounting review; label receipts/exports operational; preserve permissions/tenant isolation/audit; no debt views and no tax/fiscal claims.
- **Tests required:** API expense/income CRUD, amount/date/category/description validation, optional image upload/access, basic report totals, simple export content/permissions/isolation, permissions/audit; component/browser expense→receipt attachment→income/expense/profit report→accounting export; no tax-invoice claim; explicitly prove no debt-management surface is required or added.
- **Acceptance criteria:** W1-8 is accepted as **mandatory P0 MVP scope**; every D-13 Option A capability is present and browser/API verified; operational-only labeling is explicit; no legally compliant tax invoice/official fiscal claim; no customer-debt-management views/features; permissions and tenant isolation pass.
- **Evidence required:** Browser/API test logs, synthetic receipt/attachment sample, report totals/export sample, permission/isolation evidence; no real customer financial data.
- **Risk/rollback:** Incorrect financial totals/attachment exposure/accounting false claims; reuse accounting tests, private attachment access, feature flags for new views, no destructive schema change; keep operational distinction visible.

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

#### W2-1 — Email-only registration, verification and password-recovery implementation (D-14 approved) and browser acceptance (P0, 5 days)
- **Objective:** Implement the product-owner-approved registration/identity-verification/password-recovery channel(s) with real delivery and prove onboarding end to end.
- **Scope:** **D-14 approved Option A:** email-only registration verification and password recovery; phone optional contact data only; no phone OTP/phone verification in MVP; preserve existing email authentication contracts (`email_verify`/`verify-email`) and tests; real email transport through D-03 provider-independent adapter for register→verify→login and forgot→reset browser flows; staging mailbox/recovery security; no marketing email/SMS. Testing-strategy §7.1 phone-verification text is reconciled to approved email-only behavior through a documentation change, not silent test mutation.
- **Files/modules:** `apps/api/src/auth/mail/mail.factory.ts`, `mail.transport.ts`, new SMTP/HTTP transport, config validation; `registration.controller.ts`/service, `password-recovery.controller.ts`/service, `mail.templates.ts`; no phone-verification endpoints/schema/UI (D-14 email-only; phone optional contact only); web `register-view.tsx`/`verify-email-view.tsx`/new phone-verify view; new `e2e/tests/registration-recovery.spec.ts`; docs/runbook.
- **Prerequisites:** **D-14 approved Option A**; **D-03 approved Option B** provider-independent adapter with actual provider/account/sender domain still unresolved; W0-1; existing email auth E2E harness; staging domain/mailbox/provider account.
- **Approach:** Record D-14 consequences first; implement only selected channel; keep mock for tests and fail closed in production; bounded retries/sanitized logs; SPF/DKIM/sender for email; OTP expiry/single-use/rate-limit for phone via already-selected Melipayamak; recovery channel(s) exactly as decided; update test expectations only through approved change, and reconcile the testing-strategy phone/email inconsistency in the evidence report.
- **Tests required:** D-14-selected unit/integration/browser paths: email mailbox delivery and/or phone OTP delivery; token/OTP expiry/single-use/rate-limit; registration→verification→login; forgot→recovery→login; production config failure; existing auth regression; no password/token in logs/artifacts.
- **Acceptance criteria:** Criterion 1 browser-verified for the approved channel(s); recovery works on the approved channel(s); existing auth contracts/tests preserved unless owner approved change; production fails closed on missing/mocked transport; D-14 recorded.
- **Evidence required:** D-14 decision record, browser test output, staging delivery evidence (redacted), config/runbook, inconsistency reconciliation note.
- **Risk/rollback:** Unresolved channel ambiguity/contract breakage; stop until D-14; provider deliverability/OTP abuse; monitor/manual resend; never silently change email/phone behavior or fall back to mock in production.
#### W2-2 — Melipayamak transactional SMS production integration and delivery/credit reconciliation (P0, 9 days)
- **Objective:** Enable real transactional SMS through the already-selected **Melipayamak** provider safely, preserving idempotency/reconciliation and transactional-vs-marketing separation. **Do not reopen provider selection.**
- **Scope:** Melipayamak account/contract readiness; transactional sender line(s); credentials/config; credit/pricing limits; dispatch/cost controls; enable real dispatch behind a controlled gate with durable-unknown/retry/reconciliation; delivery-status callbacks/polling where supported; SMS history statuses; **marketing SMS remains disabled unless separately approved with valid consent**; no campaigns/automation; **no live activation/credit purchase in this task authorization**.
- **Files/modules:** `apps/api/src/tenant/sms/sms-provider.ts`, `melipayamak-sms.provider.ts`, `sms-dispatch-resolution.service.ts`; `apps/api/src/worker/sms-provider.ts`, `outbox-relay.ts`, `sms-processor.ts`, `sms-dispatch-recovery.ts`, `sms-dispatch-attempt-ledger.ts`; `sms.controller.ts`/service; web `components/sms/*`; worker/SMS tests; migration only for approved ledger/status fields.
- **Prerequisites:** **D-04 approved Option A** (Melipayamak fixed; existing account if feasible; transactional sender line; controlled volume/cost limits; delivery reconciliation where supported; uncontrolled-retry protection); account/contract/sender/credit remain unresolved; existing mock/worker tests; W2-3 consent controls may run in parallel; **no phone OTP** (D-14 email-only).
- **Approach:** Retain Melipayamak adapter/client; replace permanent `REAL_DISPATCH_DISABLED` with explicit environment/config gate; preserve durable outbox/per-message locks; reconcile unknown states rather than blind resend; webhook signature/time validation and idempotent status update; persist credit debit/reconciliation; transactional messages only; marketing hard-disabled and consent-checked if ever approved later.
- **Tests required:** Melipayamak sandbox/live test-number contract; duplicate/ambiguous/timeout/recovery; webhook replay/forged signature; credit/limit/cost control; history/UI; tenant isolation/permission regression; marketing-disabled and consent enforcement; staging smoke.
- **Acceptance criteria:** Criterion 14 live send via Melipayamak passes; no duplicate sends under timeout/retry; delivery status reflected; credit/limits documented; marketing-disabled test passes; no provider-selection work.
- **Evidence required:** Melipayamak sandbox/account evidence (redacted), retry/idempotency logs, delivery/credit report, migration/runbook.
- **Risk/rollback:** Double-send/provider outage/cost limits; dispatch caps, allowlist/test numbers, kill switch, reconciliation; mock only outside production with explicit config; no provider switch.
#### W2-3 — Consent, opt-out and privacy data-lifecycle procedures (P0, 10 days)
- **Objective:** Provide auditable consent/opt-out handling and privacy data-subject export/deletion/retention workflows before real customer data, using the W1-2 shared export engine with a separate privacy policy/authorization layer.
- **Scope:** Consent capture/read/history for transactional vs marketing; **privacy data-subject/legal export** (separate from CRM export in W1-2) using `CustomerExportService` with privacy policy: identity/request verification, legal basis/purpose, approved data classes, audit, retention; customer deletion/anonymization request workflow; retention/purge job/config for approved data classes; privacy policy/terms placement; no Phase-2 marketing retention engine. W2-3 must not create a second export implementation or reuse CRM authorization.
- **Files/modules:** `apps/api/src/tenant/business/customers.service.ts`/controller; shared `customers-export.service.ts` from W1-2; new `privacy-export.controller.ts`/policy and consent/privacy controllers/services; tenant migrations for consent audit/retention metadata only if needed; SMS consent checks in `sms.service.ts`/worker; web customer/settings/privacy-request components; backup policy notes; tests.
- **Prerequisites:** **D-06 approved Option B** and **D-16 approved Option A**; exact legal retention periods/consent wording/data classes/identity verification still require legal specification; existing consent fields/schema; W2-1 email/W2-2 SMS interfaces; W1-2 shared export service interface; backup deletion policy; no destructive automated deletion until legal approval/validation.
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
- **Prerequisites:** **D-09 approved Option B** minimum ADR-014 gateway; W2-1 email-only/W2-2 Melipayamak auth surfaces; W3 deployment for header verification; W0-3 closed (run `52067333726`).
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
- **Prerequisites:** **D-01 approved Option A** (Iran preferred conditionally, foreign acceptable if criteria cannot be met; vendor/region/legal/residency/ADR-007 qualification still required), **D-02 approved Option C** (brand first; domain/DNS/TLS checks and ownership still required), **D-10 approved Option A** objectives; W0-2; W0-3; image/build security review.
- **Approach:** One approved deployment target; fix Nginx `/api/` prefix mismatch; pin images/limits; separate API/web/worker/Redis/DB roles; no dev credentials; document residency/scaling.
- **Tests required:** Static config/lint/compose validation; image build from clean checkout; architecture/security review; no production data.
- **Acceptance criteria:** Production topology/config approved; clean deployment possible; routing/TLS/secrets/storage decisions recorded; no dev-only values in production manifests.
- **Evidence required:** Config diff, build log, architecture/security review.
- **Risk/rollback:** Provider lock-in/cost/broken build context; ADR decision and preserve local dev compose; rollback to prior manifest.

#### W3-2 — Staging/production environments, domain, TLS, secrets, database and object storage (P0, 9 days)
- **Objective:** Provision/configure real staging/production environments with secure domain/TLS/secrets/DB/private object storage.
- **Scope:** DNS/domain/TLS; Nginx/API/web/worker; PostgreSQL/PgBouncer/per-tenant roles; Redis; S3-compatible private buckets/lifecycle; environment validation; secret-manager integration; staging first then production.
- **Files/modules:** `infrastructure/nginx/nginx.conf`, production manifests/env, deployment scripts, `packages/db-control`/`db-tenant` migration config, S3 policy/IAM, `apps/api/src/main.ts`/config validation, runbooks.
- **Prerequisites:** W3-1; D-01/D-02 approved (actual vendor/domain/account prerequisites still open); D-06 storage lifecycle/legal retention; W0-3 closed (run `52067333726`); W2-5 headers.
- **Approach:** Parameterized deployments; separate staging/prod projects; enforce TLS/secure cookies/origin; secrets in secret manager; least-privilege DB/object grants; verify migrations from clean/seed snapshot.
- **Tests required:** Staging deploy smoke; TLS/cookie/header; DB/tenant provisioning/isolation; S3 presign/private read/deny public; secret scan; restart/redeploy persistence; DNS/routes.
- **Acceptance criteria:** Staging operational; production config reviewed; no hardcoded secrets; domain/TLS/DB/S3/worker verified; runbook ready.
- **Evidence required:** Staging readiness report, config diff, tests, secret scan, domain/TLS evidence.
- **Risk/rollback:** Public storage/cookie domain misconfiguration; staging parity, immutable rollback, break-glass; no launch until review.

#### W3-3 — Production backup/restore automation and current drill (P0, 4 days)
- **Objective:** Make criterion 18 current and production-safe: scheduled backup, restore verification and recorded current drill.
- **Scope:** CI integration for backup tests; scheduled backup job + retention/offsite decision; staging restore drill; restore to dedicated target; evidence manifest; no production overwrite.
- **Files/modules:** `scripts/backup/*`, `tests/backup/*`, scheduler/deployment job, `.github/workflows/ci.yml` if gate, `docs/implementation/runbooks/m1.9-backup-restore.md`, new drill report.
- **Prerequisites:** W3-1/W3-2 DB/credentials; **D-10 approved Option A** target RPO ≤5 min/RTO <1 h (not SLA/guarantee) plus backup retention/offsite and named incident owner to confirm; D-06 retention; W0-3 closed (run `52067333726`).
- **Approach:** Existing encrypted backup tool; schedule via platform scheduler/job; separate credentials; verify checksums/manifest; restore disposable staging; document RPO/RTO/ownership; retain reports with expiry.
- **Tests required:** `node --test tests/backup/*.test.mjs` in CI; scheduled backup dry-run; restore control + sample tenant; manifest/hash; access checks; failure alert.
- **Acceptance criteria:** Current staging drill recorded; automated schedule exists; backup tests in CI; limitations/retention documented; owner approves.
- **Evidence required:** Current drill log/report, schedule config, CI run, manifest hashes.
- **Risk/rollback:** Backup credential/overwrite; dedicated target, guards, least privilege, encryption; no destructive production command.

#### W3-4 — Monitoring, logging, alerting and incident response (P0, 5 days)
- **Objective:** Make production failures visible/actionable before public users depend on service.
- **Scope:** Health/SLO metrics, centralized structured logs, dashboards, alerts for API/web/worker/DB/Redis/queue/backup/auth abuse, error tracking, on-call/incident runbook; not enterprise observability.
- **Files/modules:** New `infrastructure/monitoring/*` (Prometheus/Grafana or managed equivalent), API metrics/health in `apps/api/src/health/*`/worker, log config, alert/runbook docs; deployment integration.
- **Prerequisites:** W3-1/W3-2; D-10 approved objectives plus named incident owner/alert ownership to confirm; W3-3 backup signals; no contractual SLA claim.
- **Approach:** Minimal SLO/event taxonomy; instrument latency/errors/auth failures/worker/outbox/SMS/backup; redact PII/secrets; alert on user impact/security thresholds; validate delivery in staging.
- **Tests required:** Metric/log redaction; staging induced failure alerts; dashboard query checks; runbook tabletop; health checks.
- **Acceptance criteria:** SLOs/dashboards/alerts active in staging; delivery tested; logs searchable/redacted; incident/on-call runbook approved.
- **Evidence required:** Staging dashboard/alert evidence, log redaction test, runbook approval.
- **Risk/rollback:** Alert fatigue/PII logs; tune/redact at source; keep baseline health checks; rollback dashboard config.

#### W3-5 — Deployment, migration and rollback procedures (P0, 3 days)
- **Objective:** Prove release operations can deploy/migrate/roll back safely without guesswork.
- **Scope:** Versioned deployment for API/web/worker, tenant migration gate/runner, pre-deploy backup, rollback/forward-fix criteria, smoke checks/release checklist; no unauthorized branch/PR actions.
- **Files/modules:** Production deploy scripts/manifests, migration/check scripts, `docs/implementation/runbooks/*`, release checklist, staging evidence logs.
- **Prerequisites:** W3-1/W3-2; W3-3 backup; W3-4 health; W0-3 closed (run `52067333726`).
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
- **Prerequisites:** W1–W3 P0 accepted; W0-3 closed; W3 staging; W2 approved D-14 email-only and Melipayamak transactional SMS evidence; D-12 waitlist/W1-6 and D-08 basic-PWA/W1-7 evidence.
- **Approach:** Map each criterion to implementation/test/evidence class; run matrix on clean commit; reuse SHA-keyed CI results; verify operational rows (backup/mobile/security) with current artifacts; fail closed on missing evidence.
- **Tests required:** Full CI on final SHA; unit/integration; browser business flow/auth; 289 harness; current backup drill; mobile/Lighthouse; security/DAST; production smoke.
- **Acceptance criteria:** 20/20 each have implementation/test/evidence; no PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED except owner-approved deferral; independent review signed; no Group 4.
- **Evidence required:** Acceptance matrix, command/result log, hashes, review verdict.
- **Risk/rollback:** Late acceptance surprise; freeze scope/triage only P0; launch decision rollback, not source; immutable evidence.

#### W4-2 — Mobile 360px, Lighthouse and critical browser workflow verification (P0, 4 days)
- **Objective:** Prove criterion 19 and critical user workflows at mobile dimensions before public traffic under the approved D-08 scope.
- **Scope:** Playwright 360px auth/registration/customers/custom fields/services/appointments/sessions/photos/payments/SMS/dashboard; Lighthouse mobile ≥90 with documented exceptions; accessibility smoke; **approved D-08 basic PWA:** install prompt/static offline-shell test per `testing-strategy.md` §7.1 journey 12, logout/reload and no authenticated tenant-data cache; advanced PWA Phase 3/excluded.
- **Files/modules:** `e2e/playwright.config.ts`, new `e2e/tests/mobile-*.spec.ts`, Lighthouse config/script, `apps/web` fixes found, evidence report.
- **Prerequisites:** D-08 approved Option B; W1-7, W1-1..W1-6/W1-8/W1-9 applicable; W2-1 email-only D-14 flows/W2-2 Melipayamak flows; W4-1 staging; W0-3 closed.
- **Approach:** Seeded staging; mobile viewport/device emulation (Chromium + WebKit for approved basic-PWA scope); no secrets/artifacts per redaction policy; critical flows; fix blocking UX within scope; test install/static offline shell/no-auth-cache for approved D-08.
- **Tests required:** Playwright mobile flows; Lighthouse mobile; accessibility smoke; overflow assertions; authenticated logout/reload; artifact redaction scan; basic-PWA install/static offline-shell/no-authenticated-cache tests (approved D-08).
- **Acceptance criteria:** Criterion 19 verified; 360px workflows pass; Lighthouse mobile ≥90 or approved documented exceptions; approved D-08 basic-PWA tests pass; no critical mobile blocker; advanced PWA excluded.
- **Evidence required:** Mobile test/Lighthouse report, screenshots, redaction scan, D-08 approved-basic-PWA results.
- **Risk/rollback:** Headless differences/flaky auth; deterministic seeds, safe retries only, explicit skips; no suppressing real failures; PWA cache/auth risk covered by W1-7.
#### W4-3 — Security, tenant-isolation and performance final regression (P0, 5 days)
- **Objective:** Re-verify non-negotiable security/isolation and basic performance/reliability on release candidate.
- **Scope:** 289-assertion privilege harness, isolation matrix, auth/cross-tab/rate-limit/recovery/SMS webhook, M18 platform integration, DAST/ZAP baseline, k6 smoke auth/customer/appointment/payment/worker, restore/health checks; not enterprise load program.
- **Files/modules:** `tests/architecture/postgresql-privileges/*`, `apps/api/src/tenant/business/isolation.integration.spec.ts`, auth/e2e specs, `apps/api/src/platform/**/*.integration.spec.ts`, new `scripts/perf/*`/k6 config, CI/evidence docs.
- **Prerequisites:** W4-1; W3-2 staging; W2-5 security; W0-3 closed; W3-4 monitoring.
- **Approach:** Run at final SHA; destructive tests disposable; validate no cross-tenant read/write/support default deny; smoke latency/errors against agreed thresholds; report residual risks honestly.
- **Tests required:** Harness/isolation/M18/auth/cross-tab/recovery/SMS/DAST/k6 smoke/backup spot check; thresholds; no live data/secrets.
- **Acceptance criteria:** No unresolved critical/high security/isolation finding; harness + M18 green; performance smoke meets owner-approved baseline; report includes residual risks.
- **Evidence required:** Full command output, harness/M18/DAST/k6 reports, residual-risk register.
- **Risk/rollback:** Security test destabilizes staging; disposable cluster, rate-limit budgets, snapshot/restore, stop on critical finding; no skips to mask.

#### W4-4 — Production smoke tests and release GO/NO-GO approval (P0, 2 days)
- **Objective:** Execute final production smoke and formal release approval with objective go/no-go checklist.
- **Scope:** Production checklist against §6 release definition; smoke registration/login/tenant/auth/customer/appointment/payment/SMS history/health; backup/monitoring/alerts/rollback owner readiness; no feature changes.
- **Files/modules:** Release checklist/report in reporting repo; production runbook; smoke script if needed; owner/ChatGPT approval record.
- **Prerequisites:** W4-1–W4-3 accepted; W3 production approved; W2 real email/SMS providers verified; all D-01–D-16 decisions approved.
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

## 5. Product Owner Decisions — APPROVED

**All sixteen Wave 0 decisions (D-01–D-16) are APPROVED by the Product Owner.** The authoritative decision text, implementation constraints, unresolved operational details, legal/compliance dependencies and explicit non-authorizations are in `MVP-wave-0-product-owner-decision-packet.md`; the concise record is in `MVP-wave-0-decision-summary.md`. They are not recommendations or pending options. **Approval does not authorize implementation, provider activation, deployment or launch.**

| ID | Approved status | Remaining implementation detail to resolve (not an approval) |
|---|---|---|
| D-01 Hosting and data residency | **Option A — APPROVED** | Actual vendor and region; legal/data-residency qualification; PostgreSQL/object-storage capability evidence; backup/restore capability; network reliability; security posture; cost and scalability; vendor-risk assessment; exit/migration plan; ADR-007 outcome; which data classes and backups must remain in Iran. |
| D-02 Brand and domain | **Option C — APPROVED** | Brand identity/name and visual assets; final canonical domain; registrar and DNS account owner; TLS ownership; domain availability, market and legal/trademark checks; whether API is same-origin path routing; staging hostname; brand launch approval. |
| D-03 Email delivery | **Option B — APPROVED** | Transactional provider and account; sender domain/address; DNS authentication; cost/quotas; data-processing terms; delivery/webhook handling; staging mailbox; exact templates and recovery security settings; provider residency. |
| D-04 SMS | **Option A — APPROVED** | Account/contract readiness; sender line(s); credit/pricing; dispatch/cost caps; delivery-status callbacks or polling support; retry and unknown-state reconciliation details; test-number/allowed-recipient process; operational owner; credential provisioning (not performed). |
| D-05 Commercial model | **Option A — APPROVED** | Pilot tenant limit and resource quotas; invitation/administrator-approval workflow and approver; pilot duration/terms/support; exit/graduation criteria; how pilot limits are measured and enforced; legal terms for pilot participants. |
| D-06 Privacy, consent and retention | **Option B — APPROVED** | Exact retention period per data class; consent wording and opt-out UX; legal-hold rules; deletion/anonymization schedule; backup-copy handling; privacy policy/terms; dry-run review and validation; owner/DPO approval. |
| D-07 Payment gateway | **Option A — APPROVED** | Exact payment-method/settlement-status enumerations and UI; payment receipt presentation (customer-debt management is not authorized by D-13 and is outside approved MVP scope); reconciliation/refund process; tax/receipt treatment and legal numbering; export/report treatment. |
| D-08 PWA | **Option B — APPROVED** | Exact offline shell page/content and UX; brand assets/icons (dependent on D-02); supported install browsers; service-worker update/cache-version policy; Lighthouse/mobile measurement environment; security review of static shell. |
| D-09 Support access | **Option B — APPROVED** | Grant requester/approver roles and workflow; exact masked fields/view bounds; maximum session duration; network/access path; ticket/reason requirements; audit retention; rollout scope and support training. |
| D-10 Backup and disaster recovery | **Option A — APPROVED** | Backup cadence/retention/offsite; PITR/restore tooling; monitoring stack and alert thresholds; named incident owner/on-call; measurement method; drill environment/date; hosting capability evidence; target revision if required; budget. |
| D-11 Dashboard metrics | **Option A — APPROVED** | Exact formulas/windows for 'returning', 'new', revenue (gross/net/refunds), cancellation/no-show, popular services and employee performance; date-range behavior; whether SMS statistics from PRD §16 are in MVP (not listed in approved Option A) and any remaining metric detail. |
| D-12 Appointment waiting list | **Option A — APPROVED** | Waiting-list states/priority fields, expiry/cleanup and notification behavior; exact service/time-window UX; duplicate/conflict policy details and conversion edge cases; employee/availability integration; retention/consent integration; implementation estimate and test fixtures. |
| D-13 Financial records and receipts | **Option A — APPROVED** | Expense categories/field enumerations and report/export format; attachment storage/retention; receipt layout and numbering; accounting-review requirements; tax/legal receipt treatment. |
| D-14 Registration and identity verification | **Option A — APPROVED** | Email provider/account/sender domain (D-03); templates/wording; token expiry/single-use/rate-limit details; staging mailbox; test/documentation reconciliation; production email configuration and support process. |
| D-15 Tenant lifecycle and deletion | **Option B — APPROVED** | Exact grace-period duration; financial-record retention; final deletion/anonymization schedule; legal-hold handling; purge job validation; backup-expiry alignment; reactivation rules; notification/evidence requirements; legal review. |
| D-16 CRM export and privacy export | **Option A — APPROVED** | Exact data classes/columns; whether photos/notes/audit/custom fields are included; identity-verification method; legal basis/request workflow; export format and retention; audit-retention period; detailed specification and legal review. |

### 5.1 Approved implementation constraints by area

- **Identity/email (D-03/D-14):** email-only registration verification and password recovery through a provider-independent transactional-email adapter; phone optional contact only; no phone OTP; preserve existing email auth contracts/tests; provider/account/sender domain/cost unresolved; fail closed without real transport.
- **SMS (D-04):** Melipayamak remains final; use existing account if feasible; transactional sender line; controlled volume/cost limits; delivery reconciliation where supported; protection against uncontrolled retries; marketing disabled until explicit consent; no live activation/credit purchase.
- **Privacy/lifecycle/exports (D-06/D-15/D-16):** structured data-class retention, auditable consent, opt-out, dry-run deletion/anonymization, legal hold; staged tenant suspend → grace/export/recovery → delete/anonymize per approved legal retention; shared `CustomerExportService` with separate CRM/privacy policies; no destructive purge; exact legal periods/data classes unresolved.
- **Product UI (D-08/D-11/D-12/D-13):** basic installable PWA/static read-only offline shell, no authenticated tenant caching/offline writes/sync/push; approved 7-item dashboard wording (returning rate not cohort retention); waiting list in MVP per PRD §9; operational income/expense records, optional receipt/invoice image, basic reports/simple export, no claim of legal tax invoices.
- **Commercial/payments (D-05/D-07):** controlled free pilot by invitation/administrator approval, limited tenants/resources; no paid subscription/online subscription payment/gateway; manual staff-recorded payments amount/method/settlement; no customer funds custody.
- **Platform/support/operations (D-01/D-02/D-09/D-10):** Iran preferred conditionally with foreign fallback if criteria fail; brand first then domain/DNS checks, no purchase/DNS; minimum ADR-014 default-deny read-only time-limited/audited support gateway, no export/mutation/impersonation/direct tenant DB; RPO ≤5 min/RTO <1 h as objectives only, with measured restore drill, monitoring/alerts and named incident owner.

### 5.2 Explicitly not approved by decision closure

No implementation; no pilot/public launch; no public registration; no provider/account/sender-domain purchase or activation; no live email/SMS/credit purchase; no phone OTP; no payment gateway; no marketing SMS; no destructive deletion/purge; no hosting purchase/deployment/migration; no brand/domain/DNS/TLS action; no legal policy assumption. Each remains blocked until separate authorization and, where applicable, qualifying evidence/legal approval.

### 5.3 Effect on Wave 1 and acceptance

- **W1-6** now includes waiting list (D-12 Option A) in addition to day/week/month, breaks/holidays, recurrence and conflict protection; **criterion 10 cannot be marked complete without waitlist evidence**.
- **W1-7** now includes basic PWA installability/static offline shell (D-08 Option B), with no authenticated tenant cache/offline writes; **criterion 19 evidence includes these tests**.
- **W1-5** can implement audited create/suspend/reactivate and retirement-stage UI/API after authorization, but final destructive purge/grace/retention depends on D-15 legal policy and is not authorized.
- **W1-8** is **mandatory P0** under approved D-13 Option A: operational income/expense records, amount/date/category/description, optional receipt/invoice image, basic income/expense/operational-profit reports and simple accounting-review export; customer-debt management is outside D-13/MVP and is not authorized; no legal tax-invoice claim.
- **W1-2/W2-3** use the shared export engine, but final CRM columns and privacy data classes/identity/legal basis depend on D-16 detailed specification and legal review.
- No approved decision removes or weakens any PRD §26 criterion; D-12/D-08 add scope and the estimate impact is recorded in sections 0 and 8.

## 6. Release Definition — objective GO/NO-GO

### 6.1 Release rule

A release candidate is **GO** only when all of the following are true on one frozen commit SHA in `main`:

1. **All 20 PRD §26 criteria** have a fresh evidence row with a status of **VERIFIED**, exact source/test references, verification mode, and no unresolved PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED item. A backend module, endpoint, schema, or test filename alone never satisfies a criterion. **Criterion 10 must include the approved D-12 waiting-list scope; criterion 19 must include the approved D-08 basic-PWA scope.**
2. Every user-facing criterion has browser/E2E evidence where the workflow is critical, plus API/integration evidence where applicable. Operational criteria 18/19/20 have current artifacts dated within the release window (backup drill max 90 days old; mobile/Lighthouse and security results from the release candidate/staging).
3. All P0 tasks are accepted and all P1 tasks are either accepted or explicitly deferred by the product owner with a recorded launch-impact decision; no P0 defect is open. **W1-8 is mandatory P0 under D-13 and may not be deferred or treated as capacity-dependent.**
4. The final CI run at the release SHA passes all required jobs: existing Build/Lint/Unit, M1.2, M1.3, M1.4/tenant integration, 289-assertion harness, browser auth E2E, plus the approved backup/M18/security gates. No open critical/high security finding; DAST/penetration findings triaged.
5. Production operational evidence exists: staging/production deployment with TLS/domain, secrets manager, DB/PgBouncer/Redis/private object storage, worker and migrations; current backup/restore drill; monitoring/alerts/on-call; deployment/rollback runbook actually exercised.
6. Privacy/legal decisions and workflows are approved: **D-06/D-15/D-16 approved at policy level, but exact consent/retention/deletion/export data classes and legal terms must be resolved and legally approved**; consent/opt-out, export/deletion/retention, privacy/terms, retention durations and backup-copy policy; real customer data is not admitted before this gate.
7. **D-14 approved Option A email-only** verification/password-recovery has been verified with real email delivery outside test-only mocks; **D-04 approved Option A Melipayamak transactional SMS** has been verified with real delivery outside mocks under account/sender/limit controls; production fails closed on missing provider configuration; phone OTP is absent; marketing remains disabled unless separately approved with valid consent.
8. Group 4 fixture-recovery tooling is absent from the release, the primary fixture credential was not accessed/modified, and no protected worktree file is staged/committed.
9. ChatGPT independent architecture/quality review and the product owner’s release approval are recorded; all D-01–D-16 decisions are approved; W0-3 CI gate evidence is current (run `52067333726`); the final acceptance report and SHA-256 manifest are published.

### 6.2 NO-GO conditions (any one blocks launch)

- Any criterion remains PARTIAL/NOT VERIFIED/NOT IMPLEMENTED/BLOCKED; any criterion is supported only by source existence or a module/endpoint.
- Email is mock-only or production configuration can silently fall back to mock; SMS live dispatch is disabled or unverified; consent/marketing separation is unproven.
- Tenant isolation, the 289-assertion harness, auth security, or the M18 platform gate fails or is not run on the release candidate.
- No current staging/production environment, TLS/domain, secret management, private object storage, backup drill, monitoring/alerts, or tested rollback.
- Mobile 360px flows fail or Lighthouse mobile <90 without an owner-approved documented exception; any critical security/high finding is open.
- Privacy/retention/legal policy or exact D-15/D-16 retention/data-class rules are missing, or customer deletion/export is untested; D-14 phone OTP/phone verification is added without approval; waiting list (D-12) or basic PWA (D-08) is missing from criterion 10/19 evidence; Group 4 or a protected fixture operation enters the release.
- Release smoke fails, production alerting/on-call is absent, or independent review does not approve.

## 7. Progress and governance

### 7.1 Milestone boundaries

| Milestone | Entry gate | Exit gate / approval |
|---|---|---|
| **M0 / Wave 0** | This plan accepted | Baseline/quarantine report, **all 16 decisions approved**, CI gate evidence (W0-3 evidenced: PR #75; run `52067333726`), ChatGPT review of decisions/architecture |
| **M1 / Wave 1** | W0-1/W0-2 accepted; W0-3 evidenced (PR #75; run `52067333726`); separate implementation authorization; clean baseline | P0 product UI tasks accepted with browser evidence (including D-12 waiting list and D-08 basic PWA); P1 scope/deferrals recorded; source-review/quality review |
| **M2 / Wave 2** | W1 P0 complete (or approved parallel interfaces) | Approved D-14 email-only verification/recovery and Melipayamak transactional SMS staging proof, privacy workflows under D-06/D-15/D-16, minimum D-09 support/security gate; independent security/quality review |
| **M3 / Wave 3** | Approved D-01/D-02/D-10 plus qualified vendor/domain/operational evidence; W2 interfaces | Staging/production readiness report incl. measured backup drill against D-10 objectives, monitoring, rollback; ops/security review |
| **M4 / Wave 4** | W1–W3 P0 accepted | 20/20 acceptance matrix (criterion 10 waitlist; criterion 19 basic PWA), production smoke, signed GO/NO-GO and independent release approval |

**Entry-gate clarification (F-02):** The W0-3 condition is now evidenced by PR #75 (merge `d539f815...`) and hosted run `52067333726` (all eight jobs successful); W0-3 no longer blocks Wave 1 entry. Formal **M1/Wave 1 entry and milestone acceptance still require separate explicit implementation authorization and a clean baseline**. Independently scoped work may begin only after separate, explicit Product Owner authorization where prerequisites and safety constraints are satisfied; such limited authorization **does not constitute formal M1/Wave 1 entry or milestone acceptance**, and implies no implementation authorization by this plan. This distinction is repeated in the readiness report and decision summary.


### 7.2 Required Hermes reports

At minimum, Hermes publishes **one implementation/evidence report per wave** (not one report per tiny task) to the reporting repository:

- `MVP-wave0-decisions-and-baseline-report.md`
- `MVP-wave1-product-acceptance-report.md`
- `MVP-wave2-communications-privacy-security-report.md`
- `MVP-wave3-production-readiness-report.md`
- `MVP-wave4-final-acceptance-report.md`

Each report must contain: task IDs delivered, exact commit SHA/tree, changed paths, tests run with commands/exit codes, evidence class for each claim, known limitations/residual risks, open decisions/blockers, SHA-256 companion manifest and verified local/GitHub/raw identity. Reports state what was **not** rerun and why. A large source-review package is used only when the reviewer requests exact source; ordinary wave reports should link to reviewed commits instead of duplicating every file.

### 7.3 Independent review checkpoints

- **W0**: ChatGPT reviews plan/decision matrix; all 16 Product Owner decisions are approved; W0-3 CI gate is evidenced by PR #75/run `52067333726`; no implementation proceeds without separate authorization.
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
| Wave 1 | W1-1 4 + W1-3 4 + W1-4 5 + W1-5 8 + W1-6 11–12 + W1-7 5–6 + W1-8 5 = 42–44 | W1-2 6 + W1-9 3 = 9 | 51–53 |
| Wave 2 | 5 + 9 + 10 + 3 + 8 = 35 | 0 | 35.0 |
| Wave 3 | 6 + 9 + 4 + 5 + 3 = 27 | 0 | 27.0 |
| Wave 4 | 5 + 4 + 5 + 2 + 1 = 17 | 0 | 17.0 |
| **Total (post-decision range; baseline 131.5)** | **126.5–128.5** | **9.0** | **135.5–137.5** |

**Total remaining engineering effort:** baseline **131.5 nominal engineering-days** (range 115–147; P0 122.5; P1 9.0). W1-8 is mandatory **P0** under F-01 (5 days); total effort is unchanged because it remains in Wave 1. **Approved D-12 waiting-list scope (estimated +3–4 days) and D-08 basic-PWA increment (estimated +1–2 days) produce a post-decision planning range of 135.5–137.5 engineering-days (P0 126.5–128.5; P1 9.0), pending re-estimation [Assumption].** W1-5 includes create/suspend/reactivate/lifecycle retirement safeguards; final legal purge remains out of scope. **D-14 is approved email-only (no phone/OTP +4–6 contingent).** This excludes external vendor lead time, domain/DNS propagation, pentest scheduling, ChatGPT review turnaround and calendar time; no dates are claimed.

### 8.2 Critical path

The controlling path is roughly:

**W3-1 production baseline (D-01 qualified vendor) → W3-2 environments/domain/TLS/secrets/DB/S3 (D-02/D-03/D-04 operational accounts) → W3-3 measured backup drill and W3-4 monitoring (D-10 objectives) → W4-1 acceptance / W4-3 final security-isolation-performance → W4-4 production smoke/GO → W4-5 independent closeout.**

Real-provider paths (**W2-1 approved D-14 email-only → W2-4 recovery security** and **W2-2 Melipayamak transactional SMS + W2-3 consent/privacy**) are also launch-critical when staging/provider accounts are ready; their interface/design work can start before W3. UI tasks W1-1–W1-7 (including D-12 waitlist and D-08 basic PWA) are a broad parallel track. Approximate sequential critical-path effort is **39–49 engineering-days** including the approved D-12/D-08 planning increments before provider/review waiting; that is an effort-ordering statement, not a delivery date.

### 8.3 Main schedule risks

1. **Operational/legal details and vendor lead times** (email provider/account/domain, Melipayamak account/sender/limits, hosting qualification/adr/legal residency, brand/domain/DNS, exact D-15/D-16 retention/data classes, D-10 drill/incident owner): decisions are approved, but unresolved details block W2/W3; mitigation: start approved Wave 1 work after authorization while legal/operational prerequisites are closed.
2. **External dependencies**: domain/DNS/TLS, Melipayamak account/sender-line readiness, email provider/domain for the approved D-14 channel, payment/billing decision, independent pentest/DAST availability; no Hermes action can shorten vendor lead time.
3. **Late privacy/legal policy**: prevents real customer data and can force rework of deletion/retention/backups; front-load D-06.
4. **Production infrastructure surprises**: Nginx prefix mismatch, secret storage, S3 privacy, PgBouncer/tenant orchestration; mitigate with staging-first deployment and rollback drills.
5. **Acceptance surprises from mobile/security/performance**: keep W1-7 and W2-5 earlier than Wave 4; freeze scope and fix only P0 after final candidate.
6. **Team capacity/test flakiness**: effort range and dependency rental; parallelize independent UI and provider-independent work; never compress by skipping evidence.

### 8.4 Tasks that can run in parallel

- **Parallel A:** W1-1 custom fields, W1-3 services, W1-4 reports, W1-5 Super Admin (create/suspend/reactivate; final retirement pending legal), W1-6 appointments including waiting list, W1-7 responsive/basic PWA — independent on existing APIs/interfaces; sequence only shared navigation/UI review and staging dependencies.
- **Parallel B:** under approved D-14 email-only and D-03/D-04 adapters, W2-1 real email, W2-2 Melipayamak transactional SMS, W2-3 consent/privacy design, W2-4 recovery security, W2-5 minimum support/security (deployment header verification waits for W3). Provider accounts/sender/domain remain prerequisites; no phone OTP.
- **Parallel C:** after W3-1, W3-2 environment provisioning can proceed while W3-3 backup tooling/tests and W3-4 monitoring design are prepared; final drill/alerts wait for environment readiness.
- **Parallel D:** W0-3 is closed; W3-1 production baseline can start once the D-01 vendor/region, D-02 domain/DNS and D-10 operational details are qualified; approved decisions alone do not substitute for vendor/legal evidence. Overlap Wave 1/2 but do not wait for every UI task.
- **Parallel E:** W4-1 acceptance-matrix automation, W4-2 mobile/Lighthouse, and W4-3 security/performance run against the same frozen candidate; W4-4 and W4-5 are serial approval gates.

### 8.5 Minimum viable public launch scope

**In scope:** approved D-01–D-16 decisions; Wave 0 baseline/CI gate evidence (W0-3 closed: PR #75; run `52067333726`); all Wave 1 P0 tasks, **including D-12 waitlist and D-08 basic PWA**; all Wave 2 P0 tasks under **D-14 email-only** and **D-04 Melipayamak transactional-only**; all Wave 3 P0 tasks; all Wave 4 P0 gates. W1-8 (D-13 operational financial records/receipts/reports/export) is mandatory **P0** and not deferrable. P1 items (W1-2 CRM import/export, W1-9 categories/tags) should be completed before launch if capacity permits; if deferred, the product owner must record an explicit accepted deferral and confirm it does not leave a §26 criterion or legal obligation unmet. Basic PWA is **in scope** (approved D-08 Option B); advanced PWA is Phase 3 and excluded. No Phase 2/3 feature is required for initial public launch.

**Minimum launch evidence:** 20/20 VERIFIED criteria including D-12 waiting list and D-08 basic-PWA evidence; real email-only D-14 verification/recovery and Melipayamak transactional SMS staging evidence (real delivery, fail-closed config, no phone OTP); current measured backup/restore drill against D-10 target objectives plus monitoring/alerts/named incident owner; staging/production smoke; mobile Lighthouse ≥90/360px; security/DAST/isolation gates; D-06/D-15/D-16 privacy/consent/deletion/retention/export approved data classes/legal terms; minimum D-09 support-access default-deny/no-export; staging/production rollback exercise; ChatGPT release approval. **Do not launch with any criterion unaccounted or any P0 blocker open.**

### 8.6 Optional post-launch improvements (not launch blockers)

- High availability/multi-cluster and automated failover; formal RPO/RTO exercises beyond the initial backup drill.
- Advanced observability/APM/log analytics, cost dashboards, capacity auto-scaling and performance tuning.
- External secret manager/KMS rotation, advanced WAF/DDoS, ongoing penetration test program.
- Automated CD/deployment orchestration and deeper infrastructure-as-code.
- Basic-to-advanced PWA enhancements only after Phase 3 decision; support workflow automation.
- Phase 2/3 features (online booking, marketing automation, retention/loyalty, advanced analytics, employee/commission management, multi-branch, customer portal, AI/voice, inventory/product sales). They remain outside this plan and must not be used to delay or expand MVP launch scope.

---


## 9. Revision 2 — independent review corrections applied (historical record, superseded by Revision 3)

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

## 10. Revision 3 — approved Wave 0 decisions incorporated (historical record, superseded by Revision 5)

This revision is documentation-only and preserves the Revision 2 historical section above (including its then-unresolved decision statements) as history. The approved decisions are authoritative in section 5 and the Wave 0 decision record.

- **Decision closure:** all 16 D-01–D-16 decisions are recorded as APPROVED in `MVP-wave-0-product-owner-decision-packet.md` and `MVP-wave-0-decision-summary.md`; recommendations/options remain historical only. Melipayamak remains final (D-04).
- **D-08:** responsive + basic installable PWA/static read-only offline shell; no offline writes/sync/push/authenticated tenant caching; advanced PWA Phase 3. W1-7 and criterion 19 now require basic-PWA tests.
- **D-12:** waiting list remains in MVP per PRD §9; W1-6 includes customer service/time-window registration, salon management, conversion, duplicate/conflict prevention and concurrency tests; criterion 10 cannot be complete without it.
- **D-14/D-03:** email-only registration verification/recovery; phone optional contact, no phone OTP; preserve email auth contracts/tests; provider-independent email adapter, provider/account/sender unresolved.
- **D-05/D-07:** controlled free pilot by invitation/administrator approval; no paid subscriptions, online subscription payments or gateway; staff-recorded manual payments.
- **D-06/D-15/D-16:** structured data-class retention/consent/opt-out/dry-run/legal hold; staged tenant suspend/grace/retention-safe retirement (no destructive purge); shared CustomerExportService with separate CRM/privacy policies; exact legal periods/data classes unresolved.
- **D-01/D-02/D-09/D-10/D-11/D-13:** conditional Iran-preferred hosting with foreign fallback; brand-first/domain-after-checks (no purchase/DNS); minimum ADR-014 default-deny/read-only/no-export support gateway; RPO/RTO target objectives with measured drill/monitoring/named incident owner; approved 7-item dashboard (returning rate ≠ cohort retention); operational financial records/receipts without tax-invoice claims.
- **Current status unchanged:** approved decisions do not implement features or change the verified product baseline/current criterion statuses (10 VERIFIED / 9 PARTIAL / 1 NOT VERIFIED). W0-3 backup/M18 CI gate remains open. No implementation, provider activation, deployment or launch is authorized.
- **Estimate effect:** approved D-12 waiting list (+3–4 estimated days) and D-08 basic-PWA increment (+1–2 estimated days) raise the baseline 131.5-day plan to an [Assumption] post-decision range of 135.5–137.5 days pending re-estimation; D-14 email-only removes the contingent phone/dual-channel +4–6 days.
- **Boundaries preserved:** no product source/test/schema/infrastructure/CI/branch/commit/PR/tag changes; no CI execution; no Group 4 or protected fixture access; 20/20 acceptance gate and Phase 2/3 exclusion preserved.

## 11. Revision 4 — F-01/F-02 final-readiness remediation (historical record, superseded by Revision 5)

This documentation-only revision resolves only the two approved independent-review findings; no product implementation is authorized and no additional product-owner decision is introduced.

- **F-01 — D-13 mandatory scope:** W1-8 is **mandatory P0/MVP scope** (5 days; Wave 1 P0 37–39 → 42–44 days; total 131.5/135.5–137.5 unchanged); the superseded pre-remediation priority is historical only. W1-8 explicitly covers operational income and expense records, amount/date/category/description, optional receipt/invoice image attachment, basic income/expense/operational-profit reports, simple accounting-review export, permissions/audit and operational-only labeling; no tax/fiscal claim. **Customer-debt management views/features are removed from W1-8 and are outside approved D-13/MVP scope.** P0 baseline/post-decision range becomes 122.5/126.5–128.5; P1 becomes 9.0.
- **F-02 — limited independent work vs formal M1 entry:** independently scoped work may begin only after separate, explicit Product Owner authorization where prerequisites/safety constraints are satisfied; this is **not** formal M1/Wave 1 entry or milestone acceptance and does not bypass W0-3. Formal M1/Wave 1 entry and milestone acceptance remain blocked until W0-3 is evidenced complete or explicitly waived by the Product Owner. This plan implies no implementation authorization.
- **Consistency:** decision summary, readiness report and manifest were updated with the same F-01/F-02 language; D-13 operational vs fiscal distinction preserved; 20/20 gate unchanged.
- **Final consistency reconciliation:** all current Wave 0 documents consistently classify W1-8 as mandatory P0, exclude customer-debt management from execution scope, and identify Revision 4 as the governing plan; historical pre-decision material remains visibly marked as superseded/unauthorized.

## 12. Revision 5 — Wave 0 closure and Wave 1 entry-gate reconciliation

This documentation-only revision reconciles Wave 0 closure and Wave 1 entry-gate status with independently verified GitHub evidence; it does not authorize implementation, deployment, pilot or launch.

- **W0-1 — baseline preparation:** complete/accepted as recorded in §7.1; baseline snapshot and protected-worktree protections preserved; no product source diff.
- **W0-2 — Product Owner decisions:** complete — D-01–D-16 are APPROVED with their exact constraints; unresolved legal/operational details remain as recorded and are not silently resolved.
- **W0-3 — verification gates:** complete — PR #75 `MERGED` at `2026-12-27T11:50:39Z`; merge commit `d539f815eef52b14611e6145c09aa747aa88005d`; main tree `ec719e11777bb726a9f0a8204574a5592dcc2f53`; parents `e208cfc4...` and `c714bc8e...`; hosted `workflow_dispatch` run `52067333726` on `c714bc8e...` completed `SUCCESS`, all 8 jobs passing (six pre-existing jobs, `backup-tests`, `m18-platform-integration`, with M18 57/57 tests passing).
- **Wave 0 final closure:** complete based on W0-1, W0-2 and W0-3 evidence. Remaining qualifications do not reopen W0-3: legal/operational details, provider/hosting readiness and later-wave evidence remain unresolved.
- **Formal Wave 1 entry:** not authorized by Wave 0 closure. Formal M1/Wave 1 entry and milestone acceptance still require a separate explicit implementation authorization and a clean baseline; limited independent work still requires separate authorization and is not formal entry.
- **Launch posture:** production readiness is not claimed; all 20 PRD §26 criteria remain required and current implementation status remains **10 VERIFIED / 9 PARTIALLY VERIFIED / 1 NOT VERIFIED**. No production deployment, pilot, public launch, provider activation or destructive action is authorized.
- **Historical status note:** statements in §§10–11 that W0-3 was open are superseded by this Revision 5 record; those sections remain revision history.
- **Evidence package:** `MVP-wave-0-final-closure-and-wave-1-entry-gate-report.md` and its companion manifest; current core documents are packet, summary, readiness report and this plan.
