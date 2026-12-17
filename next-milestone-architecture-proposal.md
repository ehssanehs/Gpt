# Next Milestone Architecture Proposal

**Repository:** `ehssanehs/beauty-platform`  
**Baseline verified:** `origin/main` at `b419e353bfc88445e19308105f74fa25909663ad`  
**PR #56 merge:** `b419e353bfc88445e19308105f74fa25909663ad` (parents `47df02bc1689fca31186f20411c7e8f68f004e9e` and `5a23cdcdf799fcb2bb5dd4e8299ebc230447b5aa`)  
**Mode:** discovery and architecture only; no implementation, migration, commit, push, PR, or merge was performed.

## 1. Executive Summary

The repository is substantially implemented on the backend and has a real, tested frontend foundation. The M1.10.1 frontend work delivered the authenticated application shell, customer CRUD, services, sessions and service lines, payments and refunds, appointment day/week workflows, photo galleries, business settings, and SMS history/send UI. M1.11.1–M1.11.3 completed the SMS provider contract, Worker safety gate, durable attempt ledger, recovery foundation, and explicit resolution/evidence semantics.

The product is still not self-service-usable by a new business. The largest remaining product-critical gap is **authentication onboarding and account recovery**: registration/verification APIs exist, but there is no registration, verification, resend, or password-recovery UI, the mail transport is an in-memory test sink, and password recovery endpoints do not exist. A separate major gap is the **basic dashboard**, which is still a static welcome/navigation page with no aggregate API. Several operational UI surfaces also remain incomplete: session lifecycle controls, custom fields/profile history/import-export, service images/employee assignments/category management, and the expenses page.

No new P0 tenant-isolation or data-integrity defect was established during this source inspection. The highest-priority blockers are product-delivery and pilot-readiness gaps.

### Recommended next milestone

**M1.12 — Self-Service Onboarding and Account Recovery**

This is the smallest coherent vertical slice that removes the manual-intervention barrier to entering the product. It implements the existing public registration/verification API in the web app, adds a configurable mail transport, and completes password recovery. It is independent of the dashboard and does not require a tenant-database migration if the existing hash-only `verification_tokens` table is reused.

The dashboard, core operational UI completion, privacy, Super Admin, mobile/PWA verification, and production infrastructure are sequenced after M1.12 rather than folded into it. See §8.

## 2. Verified Baseline and Integrity

- Remote `main` verified with `git ls-remote` and GitHub API:
  - Commit: `b419e353bfc88445e19308105f74fa25909663ad`
  - Tree: `dca6bca98881f9a92eb8e5fe0c3b764ad36e8300`
- Local repository remains on `feat/m1.11.3-b-durable-attempt-ledger` at `5a23cdcdf799fcb2bb5dd4e8299ebc230447b5aa`.
- Local `HEAD^{tree}` equals `origin/main^{tree}` (`dca6bca98881f9a92eb8e5fe0c3b764ad36e8300`); therefore the inspected application source is the merged `main` content. No branch switch or worktree checkout was performed.
- Only `git fetch origin main` was executed to update the remote-tracking ref. No product source, migration, workflow, or test file was modified.
- Pre-existing worktree changes were preserved: documentation modifications and untracked `docs/architecture/sms-provider-design.md` and `docs/audits/` remain untouched.
- Protected PostgreSQL correlation files were neither staged, committed, reset, nor edited; fresh local SHA-256 values remain:
  - `tests/architecture/postgresql-privileges/results-audit-correlation.json`: `29b8ece1bb4e0e4f83194f76668b09b7ac9b10eeb57795875172d4f1b2952015`
  - `tests/architecture/postgresql-privileges/results-enforce-correlation.json`: `364d6e40dd1255b7dfbe8d703ddb17e2868921b9746914213c1c963e32d913ad`
- No tests were executed for this discovery report; the findings below are source/document inspection. The prior manual CI run on PR #56 head (same tree) was green, but this report does not present that as a new test run.

## 3. Sources Reviewed

### Product and architecture documents

- `docs/product/prd-v1.0.md` — product vision, target users, authentication/authorization (§4), business management (§5), CRM (§6), customer profiles/custom fields (§7), sessions/photos (§8), appointments (§9), SMS (§11), financial management (§14), services (§15), dashboard (§16), Super Admin (§17), storage/security/privacy (§19–§20), i18n/UX (§21–§22), technology stack, phases, and all 20 MVP acceptance criteria (§25–§26).
- `docs/implementation/m1-execution-plan.md` — M1.0–M1.9 scope, dependencies, testing expectations, and explicit Phase 1/Phase 2 boundaries.
- `docs/architecture/api-design.md`, `security-architecture.md`, `database-design.md`, `erd.md`, `system-architecture.md`, `infrastructure.md`, `testing-strategy.md`, `prd-compliance.md`, and `architecture-decisions.md`.
- `docs/implementation/m1.11.3-e-resolution-auditability.md` — completed M1.11.3-E semantics and safety contract.
- `docs/audits/m1.10.2-a-mvp-gap-audit.md` — prior gap register/addendum (its audited baseline `4f0b5e9...` predates the latest UI changes; its findings were rechecked against current `main` code rather than assumed).
- Repository convention references for frontend foundation, auth/provisioning, RBAC, SMS safety, CI, and the MVP gap-audit method.
- M1.11.1–M1.11.3 completion reports in `ehssanehs/Gpt`, including the M1.11.3-B/C/D/E reports and manual CI verification report.
- No standalone M1.10 completion report was found; M1.10 was reviewed through the frontend contract reference, merged commit history, and the actual current routes/components/clients.

### Actual implementation inspected

- `apps/web` route tree, pages, components, API clients, auth provider, CSS tokens, and tests.
- `apps/api/src/auth/*` — registration, verification, session/me, mail transport, provisioning, auth module wiring.
- `apps/api/src/tenant/business/*` — business settings, customers, custom fields, employees, services, appointments, sessions, payments, expenses, photos.
- `apps/api/src/tenant/sms/*` and `apps/api/src/worker/*` — SMS safety, dispatch ledger, recovery, resolution, provider selection.
- `apps/api/src/platform/*`, `apps/api/src/app.module.ts`, `packages/db-control/prisma/schema.prisma`, `packages/config/src/*`, root scripts, `.github/workflows/ci.yml`, Dockerfiles, Compose, and Nginx configuration.

## 4. Actual Implementation Findings

### 4.1 Authentication, onboarding, and tenant entry

**Backend already present**

- Public registration endpoints in `apps/api/src/auth/registration/registration.controller.ts`:
  - `POST /api/v1/auth/register`
  - `POST /api/v1/auth/register/:id/resend-verification`
  - `POST /api/v1/auth/verify-email`
  - `GET /api/v1/auth/registrations/:id`
- `RegistrationService` handles email/password validation, password hashing, account-takeover protections, verification tokens, resend rotation, status capability tokens, and provisioning trigger.
- `ProvisioningService` wires verified registration to tenant/database provisioning.
- Login/refresh/logout and `GET /api/v1/auth/me` exist in the session/current-user controllers.
- Control-plane `VerificationToken` already has a generic `purpose`, hash-only `tokenHash`, `expiresAt`, and `usedAt` fields (`packages/db-control/prisma/schema.prisma`).
- Rate limiting infrastructure and policy catalog exist; `m1-2-integration` CI already exercises the registration-to-provision-to-login journey.

**Actual gaps**

- The web application has only `/login` as a public auth page. There are no `/register`, email-verification, resend, forgot-password, or reset-password pages. `apps/web/app/login/page.tsx` has no registration or recovery links.
- `apps/api/src/auth/mail/mail.transport.ts` is `MockMailTransport`: messages are stored in process memory and metadata is logged, but **nothing is sent**. `AuthModule` hardcodes `new MockMailTransport()`.
- No `POST /api/v1/auth/password/forgot` or `POST /api/v1/auth/password/reset` implementation exists, although `api-design.md` lists them and the M1.9.3 rate-limiting spec explicitly notes they are absent and only proposed.
- No password-recovery rate-limit policies exist in `packages/config/src/rate-limit.ts`.
- No frontend registration status capability flow, verification-mail handling, first-login guidance, or provisioning progress UI exists.
- A real business cannot currently register, verify an email, provision a tenant, and enter the product without API calls or manual intervention.

### 4.2 Dashboard and reporting

- `apps/web/app/(app)/dashboard/page.tsx` is a static welcome page with permission-filtered quick links, an identity card, and an empty-activity state. It calls no dashboard aggregate API.
- There is no dashboard/reporting controller or service in `apps/api/src/tenant`; `AppModule` imports business modules but no reporting/dashboard module.
- The only existing range aggregate is `GET /api/v1/payments/summary` (gross/refunds/net/adjustments and counts).
- None of the PRD §16 metrics—today's/upcoming appointments, new/inactive customers, daily/monthly revenue, popular services, retention rate, cancellation rate, employee performance, SMS statistics—is exposed through a unified dashboard contract.
- This remains the single outright PRD §26 acceptance-criteria failure in the prior gap audit, and the current source is still consistent with that finding.

### 4.3 Business management and team workflows

- `BusinessSettingsView` and `GET/PATCH /api/v1/tenant/settings` implement a substantial business-management surface: business name, legal name, description, logo upload/presign/confirm, contact details, social links, timezone, currency, locale, calendar, week start, working hours per day, slot minutes, SMS sender, and `allowCredit`.
- The backend settings row also contains `bookingPolicy`, `phoneUnique`, and `retentionDays`; these are not all editable in the current settings UI. There is no holiday management, no booking-policy editor, and no holiday-aware availability.
- There is no employees or roles management page in `apps/web/app`; navigation has no staff/roles route. Backend employees and roles APIs exist (`GET/POST /employees`, `PUT /employees/:id/role`, roles CRUD), but there is no UI for staff creation, role assignment, custom-role editing, deactivation, or invitation flow.
- Employee management is explicitly a Phase 2 module in the M1 plan; the MVP needs the minimum assignment/authorization foundation, which is present. Staff self-service and full employee administration should not be pulled into M1.12 without a product decision.
- There is no separate platform/Super Admin UI under `apps/web/app`; platform APIs exist, but tenant list/suspend/reactivate and audit views have no browser interface.

### 4.4 Customer CRM and profiles

- Customers are functional at the user level: list/search/filter, create, detail, edit, delete (soft), and customer photo gallery exist under `/customers` and the customer components.
- `customer-profile.tsx` currently renders general information, total visits, last visit, notes, and the photo gallery. It does not render session history, appointment history, payments, SMS history, tags, recommended next visit, `totalSpent`, or custom-field values.
- Custom-field definitions and values exist on the API (`custom-fields.controller.ts`, `customers.controller.ts` custom-field endpoints) and schema, but there is no custom-field management UI and no customer custom-field entry/display UI.
- Customer CSV import has an API and preview/commit service, but no web import/export UI; customer export does not exist.
- Customer categories/tags/notes/consent records are present in the tenant schema or as schema-only structures, but there is no complete category/tag/note management API/UI. The customer form writes boolean `smsOptOut`/`marketingOptIn`, not an explicit append-only consent management workflow.
- Customer deletion is soft delete (`deletedAt`); there is no privacy erasure/anonymization or export workflow.

### 4.5 Appointments

- The web appointment workflow is functional for core A1: day/week calendar, create, detail, edit/reschedule, employee filter/selection, service selection/picker, confirm/cancel/no-show, check-in/start/complete status actions, ETag concurrency handling, business-timezone date handling, and backend conflict protection.
- The appointment calendar type is explicitly `day | week`; there is no monthly view.
- Break times, holidays, employee-specific schedule enhancements, appointment deposit enforcement, recurring materialization, and waitlists are not implemented. The prior audit classifies monthly/breaks/holidays/deposits/advanced rules as conditional A2 scope and recurrence/waitlists as A3 by default; those decisions remain product-owner decisions and are not automatic M1.12 scope.
- No browser E2E suite or device verification exists for the appointment workflow.

### 4.6 Sessions and daily service operations

- Backend session lifecycle routes exist in `apps/api/src/tenant/business/sessions.controller.ts`: create/list/get/patch, service-line add/edit/delete, `POST /:id/start`, `POST /:id/complete`, and `POST /:id/cancel`, with existing integration coverage.
- The web sessions client (`apps/web/lib/api/sessions.ts`) exposes list/get/create and service-line mutations only. It does not expose start/complete/cancel or general session PATCH.
- `session-detail.tsx` displays status, notes, service lines, payments, and photos, and permits service-line editing in active states, but provides no start/complete/cancel controls and no notes/next-visit edit action.
- Products-used on sessions remain schema-only; no product-use API/UI exists.
- This is a daily-operation usability gap even though the backend primitive is present.

### 4.7 Services

- Service CRUD and core fields are usable: name, description, category selection, duration, preparation/cleanup buffers, price, tax rate, active status.
- Categories can be read in the service UI, but there is no category CRUD UI, service image upload/display UI, or service employee-assignment UI.
- Backend endpoints exist for employee assignment (`GET/PUT /services/:id/employees`), service image confirmation (`POST /services/:id/image`), and category CRUD. No service-image presign endpoint was found; implementing an image UI requires the corresponding presign/storage contract rather than only frontend work.

### 4.8 Payments, expenses, and financial reporting

- The payments UI is implemented substantially: list/filter/date range, summary cards, create payment/deposit/adjustment, detail, refunds, customer/session selection, and permission-gated financial fields.
- `/expenses` remains `ComingSoon`; there is no web expenses client or UI, although the expenses API/service exists.
- There is no reports API/UI beyond payment summary; no payment receipt representation, no customer-debt/outstanding listing, and no daily/monthly/annual reports surface.

### 4.9 SMS and M1.11.3 safety posture

- SMS history, detail, templates, send form, and dispatch status UI exist in `apps/web`.
- The credits panel explicitly renders an unavailable state; there is no `/sms/credits` ledger or route.
- The new `POST /api/v1/sms/messages/:id/resolve` endpoint and attempt projection are implemented on the API, but no operator resolution UI was found in the web SMS detail/panel.
- Actual safety state remains as required:
  - API `SmsModule` constructs only the mock provider; unsupported API provider names fail closed.
  - Worker `createWorkerSmsProvider` supports constructing the Melipayamak adapter, but wraps it in `ControlledSmsDispatchProvider`, which always returns `REAL_DISPATCH_DISABLED`; `DEFAULT_WORKER_SMS_PROVIDER` is `"mock"`.
  - Marketing SMS is hard-disabled at API, Worker, Mock provider, OutboxRelay, and Reconciler; existing marketing consent cannot bypass the hard-disable.
  - No production verifier is injected for provider-confirmed resolution; provider-confirmed categories fail closed.
- Real SMS production delivery, credits, delivery reconciliation, and an operator resolution UI are later work and must not be enabled by M1.12.

### 4.10 Persian RTL and localization

- `apps/web/app/layout.tsx` sets `<html lang="fa" dir="rtl">`; Vazirmatn is bundled via `@fontsource-variable/vazirmatn`.
- The design system in `globals.css` uses RTL-aware logical properties, Persian typography, 44px touch targets, mobile breakpoints, and reduced-motion handling.
- Dates/numbers use Persian formatting (`Intl` with Persian calendar/digits in `customer-format.ts` and appointment formatting), and appointment calculations explicitly use the server/business timezone rather than the browser timezone.
- There is no general i18n framework or English/LTR locale runtime; strings are predominantly hard-coded Persian. `locale` and `calendar` settings exist in business settings, but the UI is not yet a multi-language implementation. That is consistent with the initial Persian market, but the PRD §21 architecture requirement for future English/LTR/Gregorian support is not yet realized.
- Dark mode is listed in PRD §22 but is not implemented; the fixed light theme is documented in the frontend reference as deliberate for the brand and should not be added without a product decision.

### 4.11 Mobile and PWA

- Responsive source exists: mobile drawer with focus trap/Escape handling, skip link, 44px controls, responsive breakpoints, file inputs for photo/logo upload, and auth refresh-cookie bootstrap.
- There is no `apps/web/public` directory, manifest, icons, service worker, or offline shell. No installability/PWA behavior exists.
- There is no Playwright/Cypress dependency or browser E2E suite in the root/web packages. No real-device or browser mobile validation has been recorded.
- Mobile usability is therefore source-present but **not verified** against PRD §26 criterion 19; advanced offline PWA remains Phase 3 and must not be pulled forward.

### 4.12 Production readiness and deployment

- `docker-compose.yml` is explicitly a local-development stack with throwaway credentials; API/web Dockerfiles are development containers.
- `infrastructure/nginx/nginx.conf` uses `proxy_pass http://api_upstream/;` for `/api/`, which strips the `/api/` prefix; this conflicts with the Next.js same-origin rewrite expectations.
- Compose sets `API_URL: http://api:4000` for the web service, while `apps/web/next.config.ts` reads `API_INTERNAL_URL`.
- There is no production TLS, secret manager, monitoring service (`infrastructure/monitoring/.gitkeep`), deployment/rollback automation, or production topology. ADR-007 (Docker Compose deployment) remains Proposed and hosting/data-residency is an open product decision.
- Backup scripts and 17 backup tests exist, but they are outside the pnpm workspace/default test path and absent from CI. There is no current scheduled backup/restore evidence in this discovery.
- API `main.ts` only bootstraps Nest, enables shutdown hooks, and listens; no security-header/CSP configuration was found. Platform auth has MFA/CSRF, but support-access grants, production secret management, and production security hardening remain open.
- M1.8 platform integration is configured via `M18_INTEGRATION=1` in the API vitest config, but the current CI workflow has no dedicated platform job.

### 4.13 Privacy and data lifecycle

- `Customer` has `smsOptOut`, `marketingOptIn`, and `deletedAt`; `ConsentRecord`/`ConsentType` exist in the schema and are read by SMS consent handling.
- There is no consent-record write/list API/UI, no customer export, no hard deletion/anonymization workflow, and no retention/purge worker. `CustomerService.deleteCustomer` soft-deletes by setting `deletedAt`.
- This is a product/legal exposure for identifiable customer data and remains a pilot-readiness gap separate from M1.12.

### 4.14 Testing and CI baseline

- `.github/workflows/ci.yml` has five jobs:
  - `build-test` — build, lint, unit tests, compose validation, permission cross-check, key-material guard.
  - `m1-2-integration` — real PG16 + Redis, migration cycle, M1.2 journey.
  - `m1-3-integration` — PG16 + Redis + PgBouncer, connection/registry/isolation/bootstrap.
  - `m1-4-integration` — tenant business integration including migration/tenant/roles/SMS/worker suites.
  - `architecture-harness` — 289 PostgreSQL privilege assertions.
- CI is manually dispatched (`workflow_dispatch` only). Default unit suite runs API and web tests; API integration specs are directory-globbed under `M12_INTEGRATION`, `M13_INTEGRATION`, `M14_INTEGRATION`, or `M18_INTEGRATION`.
- The M1.11.3 B/C/D/E tests are included in the manual CI run’s tenant integration battery; the recent run on PR #56 head was successful.
- Missing from CI: browser/E2E tests, backup tests, dedicated platform integration job, and staging deployment/security checks. Any CI workflow change requires explicit owner authorization.

## 5. Remaining Product-Critical Gaps and Sequencing Inputs

| Gap | Current state (source-verified) | Priority / dependency |
|---|---|---|
| **G-01 — Web onboarding and verification delivery** | Registration API exists; no public web onboarding; `MockMailTransport` sends nothing | P1 pilot blocker; needs email-provider decision D-02; **next milestone** |
| **G-02 — Password recovery** | API design lists forgot/reset; no routes/service/tokens/UI; no password reset rate-limit policies | P1 pilot blocker; shares mail transport; **next milestone** |
| **G-03 — Basic dashboard/reporting** | Static dashboard; no aggregate API/UI; only payments summary | P1 blocker; metric definitions D-09; independent of M1.12 |
| **G-06 — Session lifecycle UI** | Backend start/complete/cancel/PATCH exists; web client/UI lacks them | P1 daily-operation gap; independent backend already present |
| **G-04 / G-05 — CRM operational surfaces** | Custom fields/import APIs exist; no custom-field UI, profile history, export, categories/tags/notes UI | P1; existing customer/profile APIs; can follow core operations |
| **G-09 — Service configuration UI** | Core CRUD works; no image/employee assignment/category management UI; no service-image presign route found | P1; existing service/media APIs; needs small backend contract for image presign |
| **G-07 — Financial completion** | Expenses API exists; `/expenses` is `ComingSoon`; no reports/receipts/debt views | P1; depends on dashboard/reporting definitions for reports |
| **G-18 — Basic privacy workflows** | Consent schema/internal read only; no export/hard delete/retention workflow | P1 legal/product; needs D-11; parallel to infrastructure except backups |
| **G-12 — Super Admin MVP** | Platform APIs and lifecycle service exist; no UI; suspend/reactivate routes absent | P1; platform decisions/UI shell |
| **G-14 — Mobile/PWA verification** | Responsive source; no manifest/SW/browser/device tests | P1 verification gate; after sufficient screens + staging; D-10 |
| **G-15 — Backup/CI verification** | Backup scripts/tests exist outside default/CI; no current scheduled restore evidence | P1 pilot gate; D-08; CI edit authorization |
| **G-08 — Appointment A1 verification / A2–A3** | A1 implementation present; no browser/E2E verification; month/breaks/holidays/deposits/recurrence/waitlists absent | A1 pilot verification; A2/A3 product decisions; not M1.12 |
| **G-10/G-11 — Production SMS provider/credits/delivery/resolution UI** | Adapter exists but Worker real-dispatch gate is permanently disabled; mock/API safety; no credits; no resolution UI | Later production scope; keep real dispatch hard-disabled and marketing disabled; requires provider/credit decisions and verifier |
| **G-16/G-17 — Production deployment/security** | Dev-only Compose/Dockerfiles; Nginx/env mismatch; no TLS/monitoring/deploy/rollback; no security headers; ADR-007 Proposed | P2 production launch; pilot subset requires hosting/storage/support/backup decisions |
| **G-13 — Commercial administration** | Plans/subscriptions/billing/support/storage/backup status absent | P2/commercial; product decision |

**Dependency observations**

- Onboarding and password recovery are the entry gate; their only external product decision is the mail provider (D-02); UI/API work can proceed with the test mail transport while real staging delivery awaits that decision.
- Dashboard/reporting reads existing tenant tables and does not depend on completing CRM/session/expense UI; it can be developed after/in parallel with M1.12.
- Session lifecycle UI is mostly a web-client/UI exposure of existing backend routes; it does not depend on dashboard completion.
- CRM/profile work can reuse existing customer/custom-field/import APIs; some profile sections need existing payment/appointment/session/SMS read APIs, not new backend complexity.
- Mobile/PWA verification comes after the relevant screens exist; staging and backup/CI gates should precede a real pilot.
- Real SMS dispatch and marketing remain hard-disabled throughout; no onboarding work may introduce a marketing-consent bypass.

## 6. Proposed Next Milestone — M1.12

### 6.1 ID, title, and objective

**Milestone ID:** `M1.12`  
**Title:** **Self-Service Onboarding and Account Recovery**

**Objective:** A new business can create an account, verify its email through a configured mail transport, automatically provision its tenant, and enter the authenticated product without SQL/manual intervention; an existing owner can recover a forgotten password through a secure, single-use, rate-limited email flow.

**Primary PRD closure:** PRD §4 (authentication/recovery), PRD §26 criteria 1 and 2, and the user path required by PRD §25 Phase 1 authentication/tenant provisioning.

### 6.2 Why this milestone is next

1. It is the only remaining barrier that prevents a real business from entering the product at all. The backend registration/provisioning journey is already implemented and covered by the M1.2 integration suite; the missing half is user-facing onboarding and real mail delivery.
2. It is smaller and lower-risk than a "complete the entire frontend" milestone. It adds two password-recovery endpoints, a mail transport adapter, public pages, and tests. It does not require a new tenant database, new permission model, new reporting schema, or changes to SMS/worker safety.
3. It is a prerequisite for meaningful product validation of every later UI milestone: dashboard, CRM, sessions, services, and mobile validation all assume a user can enter the product.
4. It can proceed immediately on the UI and mail abstraction while D-02 selects the real email provider; only real staging delivery is blocked until that decision is made.

### 6.3 Scope

**In scope**

- Public web routes and components:
  - `/register` — business name, optional slug (or auto-generated slug), owner email, optional owner phone, password and confirmation; validation, submission lock, Persian error states, RTL/mobile layout.
  - `/verify-email` — verification link/registration token handling, verified/provisioning status, resend path, login guidance.
  - `/forgot-password` — email form with enumeration-safe generic result.
  - `/reset-password` — token handling, new password/confirmation, expired/invalid/replayed states, login link.
  - Login page links to registration and recovery.
- Existing registration/verification/resend/status API integration in the web client; provisioning status polling with the existing capability-token flow where available; safe fallback messaging when the status capability is not available in the browser.
- Real mail transport behind the existing `MailTransport` interface:
  - explicit provider configuration (mock vs configured SMTP/HTTP provider selected by product-owner decision);
  - mock remains the development/test default;
  - production configuration missing/invalid fails closed rather than silently using mock;
  - no tokens, message bodies, credentials, or unnecessary customer data in logs.
- Password recovery API:
  - `POST /api/v1/auth/password/forgot`
  - `POST /api/v1/auth/password/reset`
  - reuse of hash-only `verification_tokens` with `purpose = "password_reset"` (no new table/migration recommended);
  - rate-limit policies for forgot/reset;
  - audit events;
  - password update plus existing session invalidation (`token_version` increment and refresh-token revocation where already supported by the auth model).
- Environment/documentation/runbook updates for mail provider configuration, link base URL, sender identity, staging verification, and support/escalation behavior.
- Tests and CI wiring described in §6.7–§6.9.

**Explicitly out of scope**

- Basic dashboard/reporting API or dashboard metrics (M1.13; see §8).
- Session lifecycle UI, customer profile completion, custom-field UI, customer import/export, categories/tags/notes, service image/employee/category UI, expenses UI, financial reports/receipts/debt views.
- Appointment monthly view, breaks/holidays, enhanced employee-specific scheduling, appointment deposit enforcement, recurring materialization, or waitlists; A2/A3 product decisions remain separate.
- Mobile-device validation, Playwright-based product-wide E2E, PWA manifest/service worker/offline shell, Lighthouse/axe work (except the minimal onboarding browser tests described below if Playwright is approved).
- Privacy export/deletion/consent/retention workflows.
- Super Admin UI and tenant suspend/reactivate routes.
- Production deployment, TLS, monitoring, secrets manager, backup automation, support-access workflow, or hosting/data-residency acceptance.
- Real SMS production dispatch, SMS credits/accounting, delivery callbacks/polling, or operator SMS resolution UI. **Real SMS dispatch remains hard-disabled; Marketing SMS remains disabled.**
- Employee invitations, full employee management, custom role UI, multi-membership/tenant switching, phone/OTP registration, MFA enrollment, password change for authenticated users, social login, or email-change workflows.
- Any tenant-database schema or tenant permission changes.

### 6.4 Dependencies on existing backend capabilities

- `apps/api/src/auth/registration/registration.controller.ts` and `registration.service.ts` — existing register/verify/resend/status endpoints and account-takeover guards.
- `apps/api/src/auth/provisioning/provisioning.service.ts` — existing automatic provisioning trigger after verification.
- `apps/api/src/auth/session/session.controller.ts`, `session.service.ts`, `refresh.service.ts`, `current-user.controller.ts` — login/refresh/logout/me and existing session-generation behavior.
- `packages/db-control/prisma/schema.prisma` — existing `User`, `BusinessRegistration`, and `VerificationToken` (with `purpose`, `tokenHash`, `expiresAt`, `usedAt`) models.
- `apps/api/src/auth/mail/mail.transport.ts` and `auth.module.ts` — existing `MailTransport` abstraction, currently wired to `MockMailTransport`.
- `packages/config/src/auth.ts`, `rate-limit.ts` and the M1.9.3 rate-limiting infrastructure — configuration and policy integration.
- `apps/api/src/auth/audit/audit.service.ts` — append-only audit records and redaction conventions.
- `apps/web/app/login/page.tsx`, `components/auth/*`, `lib/api/auth.ts`, `lib/auth-client.ts`, existing visual primitives (`Button`, `TextField`, `BrandMark`, `AuthSplash`) and `globals.css` tokens.
- Existing CI jobs `build-test` and `m1-2-integration`; current route-authorization matrix tests and protected correlation hashes.

No dependency on M1.11 SMS functionality, dashboard/reporting, or new tenant schema exists.

### 6.5 Architecture and implementation approach

#### Backend

1. **Mail transport adapter**
   - Keep `MailTransport` as the domain interface.
   - Replace the hardcoded `MockMailTransport` provider in `AuthModule` with a configuration-driven factory, using a `MAIL_CONFIG`/`MAIL_TRANSPORT` configuration object in `@beauty/config`.
   - Development/test default remains `mock`. A real provider adapter (recommended: SMTP-compatible or the product-owner-approved provider API) is selected only by explicit configuration in staging/production.
   - Missing required provider configuration must fail closed at startup or on send; it must not silently downgrade to mock in a production environment.
   - The adapter sends metadata and message body only to the provider; application logs record recipient/subject/result category, never verification/reset tokens or full bodies.
   - Email content should include a usable verification/reset link. Add a non-secret web-base configuration (`AUTH_EMAIL_LINK_BASE_URL` or equivalent) and keep the mock sink test helper able to extract the token for tests.
   - Provider credentials are supplied through deployment/environment secrets, never committed; local Compose uses only a throwaway local sink if needed.

2. **Password recovery service/routes**
   - Implement in the auth module/controller without creating a second authorization mechanism:
     - `POST /api/v1/auth/password/forgot` — normalize email; return a generic `202`-style response for every valid request (existing, unknown, disabled, locked, unverified); enforce forgot rate limits; only eligible active/verified users receive a reset message; revoke prior open `password_reset` tokens for that user; store only a SHA-256 token hash with `purpose = "password_reset"` and a short expiry; send mail; write audit event without raw token.
     - `POST /api/v1/auth/password/reset` — validate token and new-password policy; atomically consume a matching unexpired, unused `password_reset` token; update `passwordHash`; increment `tokenVersion` and revoke existing refresh sessions through the established session mechanism; commit and audit in one transaction. Invalid/expired/replayed/concurrent requests return the same generic failure and make no password or session change.
   - Do not consume email-verification tokens for password reset; scope token queries by `purpose`.
   - Do not activate an unverified/disabled/locked account through recovery. Unverified users should use verification/resend; disabled/locked accounts receive no reset mail and no account-state mutation.
   - Keep existing registration and verification semantics intact, including the existing "never modify an existing user during public registration" takeover guard.

3. **Rate limiting and audit**
   - Add proposed policies to `packages/config/src/rate-limit.ts`, following the M1.9.3 style and fail-closed behavior:
     - forgot: IP + normalized-email identifier; proposed `3 per IP / 15 min` and `3 per email / 1 hour`;
     - reset: IP + hashed-token identifier; proposed `10 per IP / 15 min` and `5 per token / 1 hour`.
   - Enforce through the existing `RateLimitService` on the public routes, with `@ApiRateLimitExempt` only for dedicated policies as registration does.
   - Audit `auth.password.reset.requested` and `auth.password.reset.completed` (or equivalent existing naming convention) with no raw token, password, or unnecessary PII; record IP/actor where consistent with existing auth auditing.

4. **Database/API changes**

   | Area | Proposed change |
   |---|---|
   | Tenant database | None |
   | Control database | **No new table/migration recommended.** Reuse `verification_tokens` with `purpose = "password_reset"`, `tokenHash` SHA-256 only, `expiresAt`, `usedAt`; use existing unique `tokenHash` and `(userId, purpose)` index. |
   | Auth API | Add `POST /api/v1/auth/password/forgot`; add `POST /api/v1/auth/password/reset`. Existing register/resend/verify/status/login/refresh/logout/me contracts remain unchanged. |
   | Config | Add mail provider/transport configuration, sender/link-base configuration, and password-forgot/reset rate-limit policy entries. No secrets in repository. |
   | Web routes | Add `/register`, `/verify-email`, `/forgot-password`, `/reset-password`; add links on `/login`. |
   | Route authorization matrix | Add the two new public routes and any new auth-only declarations to the canonical route matrix; all remain `@Public()` only — no permission weakening on existing routes. |

   If focused security review concludes that reusing `verification_tokens` is too implicit, a separate `password_reset_tokens` migration may be proposed separately, but it is unnecessary for the first implementation because the existing model already carries purpose, hash, expiry, and single-use consumption fields.

#### Frontend

- Add a public auth layout/route group outside the authenticated `(app)` shell; do not require an authenticated principal. Existing `AuthProvider` remains the only auth transport and should redirect an already-authenticated visitor away from public auth pages to `/dashboard`.
- Reuse the existing design primitives and CSS tokens; do not add Tailwind, TanStack Query, React Hook Form, Zod, Radix, or another UI framework for this milestone.
- Registration page:
  - fields: business name, optional slug (show generated slug/preview or an explicit optional field), owner email, optional owner phone, password, password confirmation;
  - validation from the server remains authoritative; map `REGISTRATION_ALREADY_OPEN` and other existing errors without account enumeration where applicable;
  - after successful submission, store `registrationId`/`statusCheckToken` only in session-scoped browser storage, show "check your email", offer resend with cooldown, and link to verification.
- Verification page:
  - parse the verification link's registration id and token, submit `POST /api/v1/auth/verify-email`, handle success, already-verified/expired/replayed, and provisioning states;
  - poll the existing `GET /api/v1/auth/registrations/:id?statusCheckToken=...` endpoint when the capability token is available; show `pending`/`verified`/`provisioned`/`failed` states with a login link after provisioning;
  - clear verification token from the URL after use; do not place tokens in analytics or client logs;
  - if the link is opened without the browser-held status token, show a verified message and login guidance rather than inventing a status result.
- Recovery pages:
  - forgot form has a single generic success state regardless of account existence; no password-reset "email sent" conditional that reveals eligibility;
  - reset page validates token presence, new password confirmation, handles invalid/expired/replayed tokens generically, and links back to login;
  - after reset success, existing sessions must be invalidated by the server; the UI directs the user to sign in with the new password.
- All pages preserve Persian RTL, `lang="fa" dir="rtl"`, Vazirmatn typography, logical CSS properties, 44px controls, keyboard/focus behavior, loading/disabled states, accessible error associations, and mobile layouts. Error messages should be usable Persian copy and must not expose tokens or internal details.
- No new localization framework or dark mode is required for M1.12; follow the established initial Persian product surface.

### 6.6 Security, tenant-isolation, and authorization requirements

1. **Public endpoint discipline:** every new auth route is `@Public()`; no authenticated tenant route or permission declaration is weakened. Add both routes to the route-authorization matrix and guard tests.
2. **No client-supplied tenant identity:** onboarding and recovery operate in the control plane only; tenant IDs are never accepted from query/body/headers. Tenant provisioning remains server-side after email verification.
3. **Account enumeration:** forgot-password responses, status codes, and observable UI behavior must not reveal whether an email exists, is disabled, or is locked. Ineligible accounts receive no mail and no state changes.
4. **Token safety:** reset tokens are opaque, single-use, stored hash-only, scoped by purpose, short-lived (recommended 30 minutes), and never logged, audited, returned in responses, or placed in persistent localStorage. Verification tokens remain single-use as currently implemented.
5. **Atomicity:** reset consumption + password hash update + session invalidation + audit write either commit together or roll back; concurrent reset requests have at most one winner. Failed verification/reset leaves message/user/session state unchanged.
6. **Session invalidation:** a successful reset increments `token_version` and revokes/rotates refresh-token families using the existing session model; old access/refresh sessions cannot continue.
7. **Rate limiting:** forgot/reset policies are fail-closed and enforced before account lookup/mail side effects where possible; 429 behavior is covered by tests.
8. **Mail transport security:** provider credentials only in deployment secrets; explicit non-mock provider in production; provider errors do not leak tokens internally; no raw token or message body in logs; no real provider credentials in CI.
9. **Account-takeover preservation:** existing registration rule that public registration never modifies a disabled/locked user or an existing user with a membership remains intact. Verification cannot reactivate a disabled/locked account.
10. **Audit:** recovery requests and completions produce bounded audit metadata without passwords/tokens; audit failure handling follows existing auth audit semantics and must not yield a successful password change without a durable audit record.
11. **No SMS/marketing regression:** M1.12 makes no changes to dispatch provider wiring or marketing handling; existing safety tests (`DEFAULT_WORKER_SMS_PROVIDER=mock`, `REAL_DISPATCH_DISABLED`, marketing hard-disable, no provider verifier) must remain green.
12. **Tenant isolation:** no tenant database or tenant authorization change is introduced; existing 289-assertion PostgreSQL harness and tenant-isolation suites remain required gates.

### 6.7 Acceptance criteria

A validated implementation of M1.12 must satisfy all of the following. Where a criterion depends on D-02 or staging credentials, the automated portion is required now and the real-delivery portion is explicitly marked **NOT RUN** until that decision exists; it must not be claimed as PASS.

1. **End-to-end onboarding:** from a fresh browser session on staging, a visitor can register a new business through `/register`, receive a verification email from the configured provider, verify through the link, observe provisioning reach `provisioned`, log in, and reach `/dashboard` as the new tenant owner without SQL, seed intervention, or manual tenant creation.
2. **Mobile/RTL onboarding:** the complete onboarding flow is usable at desktop and 390px mobile widths in Persian RTL, with accessible labels, keyboard navigation, focus handling, clear validation errors, disabled/loading states, and 44px touch targets.
3. **Registration integrity:** invalid business name/slug/email/password and duplicate-open-registration errors are handled correctly; existing account-takeover protections remain intact; a public registration cannot modify disabled/locked/existing-with-membership accounts.
4. **Verification integrity:** verification tokens remain single-use and expiry-checked; replay, invalid, expired, and concurrent verification requests fail safely; verification triggers provisioning at most once; resend rotates tokens and obeys rate limits; no token is logged.
5. **Password recovery happy path:** a verified active owner can request recovery, receives a reset message, submits a new password, and can log in with the new password; the old password fails; existing refresh/access sessions are invalidated by the completed reset.
6. **Recovery abuse paths:** unknown email, disabled account, locked account, unverified account, missing token, malformed token, expired token, already-used token, and concurrent reset requests produce safe generic responses; no account-state or password change occurs for invalid requests; no reset message is sent to ineligible/unknown accounts.
7. **Token/rate-limit invariants:** reset tokens are hash-only, purpose-scoped, single-use, and expire within the configured TTL; reset consumption is atomic under concurrency; forgot/reset rate-limit thresholds return 429 with no side effect; tests assert both successful and abuse paths.
8. **Mail provider safety:** mock transport remains default for development/test; a non-mock provider is explicitly configured for staging/production; missing/invalid provider config fails closed in production; no provider credentials or raw tokens appear in repository/logs/response bodies; staging real-email delivery is verified once D-02 is approved and otherwise reported NOT RUN.
9. **Authorization and isolation:** new routes are declared public in the canonical route matrix and protected by the global guard semantics; no tenant ID is accepted from the client; existing RBAC/route-matrix tests, tenant-isolation tests, and the 289-assertion harness remain green; no new tenant schema/permission changes.
10. **UI resilience:** forgot/reset pages render generic success/failure states without enumeration; verification status handles `pending`/`verified`/`provisioned`/`failed` and missing status capability; reset token is cleared from the URL/UI after use; errors do not expose internal implementation details.
11. **Test coverage:** new API unit tests, auth integration journey tests with `MockMailTransport`, web component/page tests, and browser E2E tests for onboarding/recovery pass; build, lint, unit suite, relevant integration suites, and architecture harness pass in CI. No existing test assertions are weakened.
12. **Documentation/operations:** environment variables, provider configuration, sender/domain prerequisites, staging mail verification steps, support path for lost registration capability, deployment/rollback notes, and security/privacy notes are documented without committed secrets.
13. **Safety invariants preserved:** real SMS dispatch remains hard-disabled, Marketing SMS remains disabled, mock remains the Worker SMS default, provider-confirmed resolution remains fail-closed, and no SMS provider/worker workflow is enabled by this milestone.
14. **Stop gates:** each stage below ends with verification and an independent review stop; no merge or production activation happens without explicit product-owner authorization.

### 6.8 Testing strategy

- **API unit tests**
  - Password-recovery service: forgot for existing/unknown/disabled/locked/invited users; token hashing/expiry/single-use; purpose isolation; replay; concurrent consumption; password policy; password hash update; tokenVersion/refresh revocation; audit payload redaction; mail failure behavior; rate-limit integration.
  - Mail transport factory: mock default; explicit configured provider; missing/invalid config fail-closed; no token/body logging; adapter contract tests with fake fetch/transport.
  - Route-authorization matrix updates for the new public routes; existing auth guard/registration tests remain unchanged and green.
- **API integration tests**
  - Extend `apps/api/src/auth/integration/m1.2*.integration.spec.ts` (or add an auth integration spec included by the M1.2 gate) to cover registration → verification mail via `MockMailTransport` → provisioning → login and full forgot/reset journey on disposable PG16/Redis.
  - Test two tenants/accounts for enumeration-safe responses and no cross-account effect; verify refresh/session invalidation after reset; verify existing registration takeover tests still pass.
  - Run the existing M1.2 migration-cycle and provisioning journey; no new tenant DB migration.
- **Web component/unit tests**
  - Registration page field validation/submission/success/error/loading/duplicate registration; verification page token handling and status states; forgot generic response; reset invalid/expired/success; login links; RTL labels and accessible error associations; sessionStorage status token handling; no token in localStorage/logs.
  - Run in the existing `@beauty/web` Vitest/jsdom setup and build-test job.
- **Browser E2E**
  - Add a minimal Playwright suite for `/register` → verification link/test mailbox → status → `/login` → `/dashboard`, and forgot/reset flow, at desktop and 390px mobile viewport, with disposable local stack and mock mail transport. No real email/provider contact in automated CI.
  - If Playwright infrastructure cannot be added within this milestone, browser evidence must be explicitly reported **NOT RUN**, not synthesized from jsdom tests.
- **Manual/staging validation**
  - Once D-02 is approved: send a real verification and reset message through the selected provider to a controlled test inbox; inspect expiry, single-use behavior, sender/domain deliverability, and log redaction. Do not use production customer data.
  - Check staging API/Web `/api` proxy and cookie behavior for both flows.
- **Regression gates**
  - Existing API unit suite, web unit suite, M1.2 integration, relevant tenant integration suites, build/lint, Compose validation, 289-assertion PostgreSQL architecture harness; protected correlation files unchanged.
  - Existing M1.11.3 SMS safety tests and marketing hard-disable tests remain green; no real SMS credentials or provider calls.

### 6.9 CI requirements

1. Extend the existing `build-test` job (already runs `pnpm test`) with the new API/web unit/component tests; no new service requirement is needed for unit tests.
2. Extend the existing `m1-2-integration` job to run the password-recovery/onboarding integration cases under the existing M1.2 gate using real disposable PG16 + Redis and `MockMailTransport`; no real provider secrets.
3. Add a browser E2E job (e.g. `web-e2e`) only after owner authorization for workflow/dependency changes; use disposable services/mock mail and minimal Playwright config. Preserve existing job keys and branch-protection references; do not rename/remove current jobs.
4. CI must run in mock-mail mode with no external provider calls; staging real-mail verification is a separate manual/staging gate with provider credentials supplied externally and never committed.
5. Keep the key-material guard, permission cross-check, Compose validation, migration suites, and architecture harness required; do not weaken assertions or skip suites to make a red run pass.
6. Workflow edits remain a separate authorization gate; this proposal does not modify `.github/workflows/ci.yml`.

### 6.10 Incremental implementation stages

**Stage A — Control-plane recovery semantics and mail abstraction**
- Add password-forgot/reset routes and service logic using `verification_tokens` purpose `password_reset` (no migration).
- Add config-driven mail transport factory with mock default and fail-closed production configuration; add mail/provider config contracts and tests.
- Add forgot/reset rate-limit policies, audit events, token expiry/single-use/concurrency tests, session invalidation.
- Verify with focused API unit tests, route matrix, M1.2 integration, build/lint.

**Stage B — Public onboarding web surface**
- Add `/register`, `/verify-email`, and registration status/resend UI; add login links.
- Integrate existing registration/verify/status endpoints; handle provisioning states and errors.
- Add web component tests, RTL/mobile checks, and update web API client only where needed.
- Stop for review after this stage; no SMS/dashboard/other feature changes.

**Stage C — Password recovery web surface**
- Add `/forgot-password` and `/reset-password` pages, generic responses, token clearing, password confirmation, login flow.
- Add component tests and complete client error mapping.
- Stop for review; verify session invalidation and no enumeration in tests.

**Stage D — Browser E2E, CI integration, and staging mail validation**
- Add minimal Playwright onboarding/recovery suite and CI job if authorized; run against disposable local services and mock mail.
- Extend CI integration coverage; validate docs/runbook and environment examples.
- If D-02 is approved, run real-provider staging verification with a controlled inbox; otherwise explicitly report real delivery as NOT RUN/blocked.
- Final verification: build/lint/unit/integration/browser/harness; protected hashes; SMS safety regression; report evidence.

### 6.11 Risks and decisions requiring product-owner input

| ID | Decision / risk | Recommendation | Impact if unresolved |
|---|---|---|---|
| **D-02** | Email provider, sender identity/domain, credentials, DNS/SPF/DKIM/DMARC | Choose one provider and staging/from address; keep SMTP/API adapter behind `MailTransport`; mock for dev/test | Real verification/reset delivery cannot be piloted; UI and test adapter can still proceed |
| **M1.12-D1** | Reset token TTL and forgot/reset rate limits | Recommend 30-minute single-use TTL and the proposed limits (forgot 3/IP/15m + 3/email/h; reset 10/IP/15m + 5/token/h) | Security review needs explicit bounds before implementation |
| **M1.12-D2** | Reset eligibility for invited/unverified accounts | Recommend recovery mail only for active verified accounts; unverified users use verification/resend; disabled/locked remain ineligible | Could create support confusion or an account-takeover path if changed casually |
| **M1.12-D3** | Verification/reset link and status capability behavior | Recommend email link to web verify/reset pages; keep status token in session-scoped storage; clear tokens from URL after use; cross-device verify shows verified/login guidance | UX/support edge cases if no decision; avoid exposing capability tokens in logs/analytics |
| **M1.12-D4** | Email provider outage / mail send failure behavior | Forgot must remain generic; alert/record operational failure; registration should surface a safe retry path without leaking account state | Silent "check your email" for failed sends harms onboarding; enumeration risk must be balanced |
| **M1.12-D5** | Browser E2E dependency/CI job | Add minimal Playwright only with explicit authorization; otherwise mark browser evidence NOT RUN | Cannot claim browser-level G-01 acceptance without it |
| **D-01** | Staging/hosting/data residency | Needed for a real staging email environment and later pilot; can defer for mock-only development | Blocks real staging/pilot verification, not local UI/API work |
| **M1.12-D6** | Phone/OTP, MFA, employee invites, multi-membership | Keep out of M1.12; email onboarding only; record as later product decisions | Scope creep; no blocker to initial email onboarding |
| **M1.12-D7** | Registration status capability recovery (e.g., lost browser session) | Keep existing capability token flow for MVP; document support path; do not invent an account-enumeration oracle | Users who lose the browser context may need support; a later generic email-based resend can be separately designed |

Additional risks: provisioning trigger is currently fire-and-forget after verification, so UI must not promise immediate tenant readiness and must handle `pending`/`failed`; provider selection may add a package/dependency; email deliverability depends on domain setup; existing login/auth rate-limit behavior must not be weakened; real-provider tests must remain out of CI to avoid credentials/network side effects.

## 7. Recommended Implementation Sequence Beyond M1.12

The following sequence is recommended but is **not authorized** by this proposal. Milestone IDs after M1.12 are provisional working labels.

| Order | Milestone / scope | Gaps | Dependencies / notes |
|---|---|---|---|
| **1 (next)** | **M1.12 — Self-Service Onboarding and Account Recovery** | G-01, G-02 | D-02 for real staging mail; existing auth/provisioning; no tenant migration; preserves SMS safety |
| **2** | **M1.13 — Dashboard and Reporting Contract** (aggregate API + dashboard UI; metric definitions) | G-03 | D-09 metric definitions; reads existing tables; can run in parallel with M1.14; no dependency on session/expense UI |
| **3** | **M1.14 — Core Daily Operations UI** (session lifecycle start/complete/cancel/edit; service image, employee assignment, category management UI) | G-06, G-09 | Existing backend routes; service-image presign contract; can run in parallel with M1.13; mobile check later |
| **4** | **M1.15 — CRM Operational Surfaces** (custom-field UI, profile history sections, import/export, categories/tags/notes/consent surfaces) | G-04, G-05, part of G-18 | Existing customer/custom-field/import APIs; privacy/consent policy may split into separate milestone |
| **5** | **M1.16 — Financial Completion** (expenses UI, reports, receipts/debt views per approved scope) | G-07 | Depends on M1.13 reporting definitions; integer IRR and existing financial primitives preserved |
| **6** | **M1.17 — Basic Privacy and Super Admin MVP** (consent/export/deletion/retention per approved policy; platform UI shell and tenant lifecycle routes; separate UI decision) | G-18, G-12 | D-11 legal/product policy; platform auth/MFA/lifecycle service; basic privacy can run parallel to core UI except backup-retention clause |
| **7** | **M1.18 — Pilot Verification Gates** (mobile/browser validation and approved PWA baseline; backup/CI job and current restore drill; appointment A1 verification; A2/A3 decisions) | G-14, G-15, G-08 | After enough implemented screens; D-08/D-10; A2/A3 only if explicitly approved |
| **8** | **M1.19 — Pilot Staging Infrastructure and Security** (TLS, proxy/routing correction, secrets, persistence, health/readiness, monitoring, deploy/rollback, security headers/bucket policy/support access pilot subset) | G-16/G-17 pilot subset | D-01, D-06, D-07, D-08; follows core functionality and backup/CI gate |
| **Later** | Production operations/security, commercial administration, and production SMS provider/credits/delivery/resolution UI | G-10/G-11, G-13, G-16/G-17 production subset | D-03/D-04/D-05; keep real SMS hard-disabled and marketing disabled until explicit authorization and a genuine provider verifier/ledger design |

**Sequencing principle:** finish M1.12 to give real users an entry path; keep dashboard and core operations as separate reviewable milestones; do not claim pilot readiness from a green unit/CI run alone; use browser/staging evidence for each user-visible gate; keep real SMS and marketing safety invariants untouched.

## 8. Conclusions and Recommendation

- Verified main after PR #56: `b419e353bfc88445e19308105f74fa25909663ad`; local tree matches main.
- The product is not yet self-service-usable primarily because onboarding/verification mail and password recovery are missing from the customer-facing product; the dashboard is still static; session lifecycle/CRM/service/expense UI completion and mobile/PWA verification remain after that.
- **Recommend approving M1.12 — Self-Service Onboarding and Account Recovery** as the next milestone, with Stages A–D above and D-02 email-provider selection as the first product-owner decision.
- Do not expand M1.12 into dashboard, core UI completion, production infrastructure, or SMS enablement; those are separately sequenced.
- No implementation was begun. No product code, migration, test, workflow, branch, commit, or pull request was changed. The protected PostgreSQL correlation files remain local-modification-only with their expected hashes. This proposal awaits product-owner review and authorization.
