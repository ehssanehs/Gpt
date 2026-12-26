# MVP Wave 0 — Product Owner Decision Packet

**Date (UTC):** `2026-12-26T19:37:23Z`  
**Revision:** Final remediation after independent review (documentation-only); supersedes the prior published revision.  
**Status:** decision preparation only; no Product Owner decision is made or implied by this document.  
**Governing plan:** `ehssanehs/Gpt/docs/beauty-platform/MVP-completion-execution-plan.md`, Revision 2 (approved plan; D-01–D-16).  
**Verified product baseline:** `ehssanehs/beauty-platform` `main` = `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` (tree `afdf07984a62bedfcdec813225a339479c3de454`); existing CI run `51948729140` is success.  
**Boundary:** this packet changes no product source, tests, schema, migrations, infrastructure, CI, branches, commits, PRs, tags or credentials. No Group 4 or protected fixture operation is performed. All recommendations below are **proposals for Product Owner approval**, not decisions.

## 0. How to read this packet

- **[Fact]:** stated in an authoritative repository document or observed in current source; path/section cited.
- **[Implementation evidence]:** current code/schema/test inspected; this does not by itself prove browser or production readiness.
- **[Assumption]:** planning assumption explicitly not verified; must be validated before reliance.
- **[Recommendation]:** proposed choice with rationale; requires Product Owner approval and independent review.
- **Priority:** **P0** = decide before affected implementation or production release; **P1** = before MVP acceptance/launch completeness; **P2** = safely deferrable without compromising MVP correctness or safety.
- **No decision is approved here.** A recommendation is not a Product Owner authorization; the final approval column in each decision is mandatory.
- **Decision status separation:** *Approved* = governing MVP execution plan Revision 2 and Melipayamak provider selection (D-04 provider-selection portion only); *Unresolved* = D-01–D-16 options in this packet; *Proposed* = recommendations. No other decision is approved by appearing here.

## 1. Verified baseline and evidence summary

### 1.1 Documented baseline

- PRD v1.0 §4: “Email and/or phone-based registration”; §16 dashboard metrics; §17 separate Super Admin/support access; §18 subscription tiers; §19 private S3-compatible storage; §20 customer export/deletion, retention and consent; §22 “Mobile First / Responsive / PWA”; §25 Phase 1–3 boundaries; §26 20 MVP criteria. Path: `docs/product/prd-v1.0.md`.
- Approved plan Revision 2: `MVP-completion-execution-plan.md` §5 D-01–D-16 and §9 revision corrections; 20/20 acceptance gate preserved; D-04 Melipayamak fixed; D-14/D-08/D-15/D-16 explicitly unresolved.
- Architecture register: `docs/architecture/architecture-decisions.md` — ADR-007 Proposed (hosting/data residency), ADR-014 Accepted (support access gateway), ADR-001 modular monolith, ADR-002 database-per-tenant, ADR-006 presigned S3, ADR-008 outbox/BullMQ. Architecture documents are not proof of implementation.
- Testing strategy: `docs/architecture/testing-strategy.md` §7.1 journey 1 (“Sign up → verify phone → land on dashboard”), journey 12 (“PWA: install prompt, offline shell renders”), §7.2 Chromium+WebKit for PWA, §15 row 17 (`cp/tenants.spec.ts` create/suspend/reactivate/delete), row 18 nightly backup/quarterly drill, row 20 security/ZAP.
- Infrastructure/security references: `docs/architecture/infrastructure.md` §3/§10/§13 (production topology, backup/RPO/RTO, open hosting/SLA questions); `docs/architecture/security-architecture.md` §7.4 (support gateway), §20/§21 (security/privacy/residency); `docs/architecture/api-design.md` §11 (report metric definitions), §21 (expense fields), §22 (control-plane additions); `docs/architecture/prd-compliance.md` (some status claims require source verification).

### 1.2 Current implementation evidence relevant to D-01–D-16

| Area | Current evidence (not a decision) |
|---|---|
| Registration/auth | `apps/api/src/auth/registration/registration.service.ts` creates email verification tokens (`email_verify`), marks `email_verified_at`; `registration.controller.ts` exposes register/resend/verify-email/status. `ownerPhone` is optional in registration input. No phone-verification flow was found in `apps/api/src/auth/registration/`. |
| Mail | `packages/config/src/mail.ts` supports transport names `mock`, `smtp`, `http`; `apps/api/src/auth/mail/mail.factory.ts` implements only `mock`; production mock is rejected and `smtp`/`http` throw “no real provider adapter implemented.” |
| SMS | `apps/api/src/tenant/sms/melipayamak-sms.provider.ts` exists (Melipayamak REST adapter); `apps/api/src/worker/sms-provider.ts` constructs `ControlledSmsDispatchProvider`, whose `send()` always returns `config_error` / `REAL_DISPATCH_DISABLED`; real dispatch is deliberately closed pending durable-unknown/reconciliation. |
| PWA/mobile | `apps/web/app/layout.tsx` sets `lang="fa" dir="rtl"` and viewport; responsive CSS exists; `apps/web/public/` is absent and no web manifest/service worker was found. No mobile Playwright/Lighthouse result exists in the repository. |
| Tenant lifecycle | `packages/db-control/prisma/schema.prisma` defines `TenantStatus` including `deleting`/`deleted` and `Tenant.purgeAfter`; `apps/api/src/platform/tenants/tenant-lifecycle.service.ts` implements suspend/reactivate; `tenant-admin.controller.ts` exposes list/detail/create/provisioning/retry; no delete/retire endpoint was found. |
| Support access | ADR-014 accepted; `apps/api/src/platform/platform-permissions.ts` contains `platform.support.grant/approve/use`; `packages/db-control/src/platform-settings.ts` has support max/default hour keys; `apps/api/src/platform/platform.module.ts` has no support gateway/controller and no `support_access_grants` model was found. |
| Reports | `apps/api/src/tenant/reports/reports.types.ts` and `reports.controller.ts` implement dashboard/revenue/appointment/customer/employee/service read models; `docs/architecture/api-design.md` §11 defines current metric denominators. PRD §16 metrics such as SMS statistics and a named customer-retention metric are not all present; `api-design.md` states there is no `upcoming` field in appointment report. |
| Appointments | `apps/web/components/appointments/appointment-calendar.tsx` has `CalendarView = "day" | "week"` only; `packages/db-tenant/prisma/schema.prisma` has `AppointmentRecurrence` and a `workingHours` JSON setting; no waitlist, break-time or holiday implementation was found in `apps/api/src/tenant/business/appointments.service.ts`. |
| Expenses/finance | `apps/api/src/tenant/business/expenses.service.ts` and `expenses.controller.ts` implement expense CRUD with `category`, `amount`, `description`, `spentAt`, `receiptKey`; `apps/web/app/(app)/expenses/page.tsx` is a `ComingSoon` placeholder. `packages/db-tenant/prisma/schema.prisma` `Payment` has amount/method/status/reference/paidAt/refund fields; no dedicated receipt-number/tax-invoice model was found. |
| Subscription/billing | No `Plan`, `Subscription` or `Invoice` model/module was found in `packages/db-control/prisma/schema.prisma` or `apps/api/src`; `prd-compliance.md` claims “plans seeded” but current source does not substantiate that. `platform.billing.manage` permission exists; no billing implementation found. |
| Export/privacy | `apps/api/src/tenant/business/customers-import.controller.ts` implements import preview/commit; no customer export controller/service was found. Tenant schema has `ConsentRecord` and customer `smsOptOut`/`marketingOptIn`, but no privacy export/deletion/retention workflow was found. |
| Hosting/ops | `docker-compose.yml` is development-only (S3Mock, mock SMS, local servers); `infrastructure/nginx/nginx.conf` proxies `/api/` to an upstream root, which does not match API `/api/v1` paths unless rewritten; `infrastructure/monitoring/` contains only `.gitkeep`. `docs/architecture/infrastructure.md` records production topology and RPO/RTO targets but ADR-007 remains Proposed. |

## 2. Decision priority and dependency map

| Decision | Priority | Primary affected plan work / acceptance |
|---|---|---|
| D-01 Hosting/residency | **P0** | W3-1/W3-2; criteria 2, 3, 4, 8, 18, 20 |
| D-02 Domain/brand/DNS | **P0** | W3-2; D-03; criteria 1, 20 |
| D-03 Email provider/sender | **P0** (if D-14 uses email) | W2-1; criterion 1/security |
| D-04 Melipayamak account/sender/credits | **P0** | W2-2; criteria 14, 15 |
| D-05 Commercial model/tiers | **P1** (P0 if paid public launch) | §18 platform scope; paid launch gating |
| D-06 Privacy/consent/retention/deletion | **P0** | W2-3; criteria 8/9/20; legal gate |
| D-07 Payment gateway/tax | **P2** for free/controlled pilot; **P0/P1 before paid launch** | Post-MVP/paid launch; D-05/D-13 |
| D-08 Responsive web vs basic PWA | **P0** | W1-7/W4-2; criterion 19 |
| D-09 Support access gateway | **P0** for launch posture | W2-5; criterion 20; PRD §17 |
| D-10 SLA/RPO/RTO/monitoring/on-call | **P0** | W3-3/W3-4; criteria 18, 20 |
| D-11 Dashboard/report metric definitions | **P0** | W1-4; criterion 16 |
| D-12 Appointment MVP scope | **P0** | W1-6; criterion 10/11 |
| D-13 Receipt and expense fields | **P1** | W1-8; PRD §14 completeness |
| D-14 Verification/registration/recovery channel | **P0** | W2-1/W2-4; criterion 1; D-03/D-04 |
| D-15 Tenant deletion/retirement/retention | **P0** | W1-5; criterion 17; D-06 |
| D-16 CRM vs privacy export | **P0** | W1-2/W2-3; PRD §6/§20; D-06 |

### 2.1 Cross-decision dependency summary

- **D-01 + D-02 + D-03:** hosting location, canonical domain and email sender domain must be selected as one compatible package; email authentication (SPF/DKIM/DMARC), cookies/CORS, TLS and data residency depend on it.
- **D-04:** Melipayamak is fixed and must not be reopened; D-04 only sets account/contract readiness, sender line(s), credit/pricing, dispatch/cost limits and delivery reconciliation. D-14 phone verification, if selected, consumes the same Melipayamak account/sender/credit controls; marketing remains disabled.
- **D-06 + D-15 + D-16:** one retention/deletion vocabulary must cover customer data, tenant retirement, exports and backups. D-15 cannot purge before D-06 policy and D-16 privacy-request/export obligations are resolved; privacy export is not a substitute for deletion and must not bypass CRM authorization.
- **D-08:** the PRD header/§22 says “Responsive Web / PWA,” testing-strategy §7.1 journey 12 expects install/offline shell, and current web has no manifest/service worker; D-08 must choose the boundary without silently expanding Phase 3 Advanced PWA.
- **D-14:** current email-verification contract and tests remain unchanged until explicit owner decision; PRD §4 allows email and/or phone while testing-strategy §7.1 says phone verification. D-03 and D-04 dependencies vary by selected channel.
- **D-05 + D-07:** a free/controlled pilot can defer paid subscription/gateway work; a paid public launch makes D-05, D-07 and likely entitlement enforcement launch blockers. Do not describe one as the other.
- **D-09 + D-10:** support access must be default-deny/audited, and the availability/backup/on-call model must be agreed before the production security/operations gate; both require D-01/D-02 infrastructure and monitoring/alert ownership.


---

## 3. Decision dossiers

## D-01 — Production hosting and data residency

**Priority:** P0  
**Decision statement:** Evaluate and choose where the control plane, tenant PostgreSQL databases, Redis/queues, workers and S3-compatible object storage will run in production, including any legal data-residency requirement. **Iran hosting is a conditional preferred option pending evidence, not an irrevocable architectural decision.**

**Why necessary:** Production cannot launch on the development-only Compose stack. [Fact] ADR-007 is `Proposed — gated on the hosting / data-residency decision` (`docs/architecture/architecture-decisions.md`, register; `docs/architecture/adr/ADR-007-docker-compose-deployment.md`). `docs/architecture/infrastructure.md` §13 asks whether to use an on-prem Iranian datacenter, Iranian cloud (Arvan/Parspack) or foreign cloud, and whether Kubernetes is available. [Implementation evidence] current `docker-compose.yml` uses S3Mock and a mock SMS gateway; ADR-007’s production topology is not deployed. [Fact] PRD §19 requires private S3-compatible storage, backups and deletion policies; PRD §20 requires secure backups/restore testing, least-privilege DB and encrypted secrets.

**Available options:**
- **A — Iranian managed cloud** (Iranian VPS/cloud with managed PostgreSQL where offered, S3-compatible storage, separate staging/production projects).
- **B — On-prem Iranian datacenter** (operator-controlled servers, storage, network, backups; Compose/systemd initially).
- **C — Foreign cloud** (hyperscaler/regional cloud with managed PostgreSQL/S3/KMS; data leaves Iran unless a legal basis permits it).
- **D — Hybrid** (e.g., Iranian application/data planes with foreign DR or email/SMS edge): only if asset classification makes it lawful.
- **E — Any other provider** that passes the same criteria; no option is pre-approved by this packet.

**Technical and architectural consequences:** A gives local latency and a possible residency fit, but depends on provider PostgreSQL/S3/KMS capability; B gives control but requires hardware, network, certificate, patching and backup operations; C offers mature managed services but adds cross-border latency, legal transfer questions and separate email/SMS egress; D reduces vendor lock-in but increases topology, key and incident complexity. All options must preserve database-per-tenant (ADR-002), PgBouncer transaction pooling (ADR-005), private object storage, separate web/API/worker deployment and separate staging credentials. None is proven until the evidence below is obtained and ADR-007 (or a superseding ADR) is approved.

**Security, privacy and tenant-isolation implications:** Data residency is a privacy decision (D-06), not just an ops choice. Tenant databases and `bp_support`/provisioner credentials must never share host-level administrative access with customer-facing processes. Use least-privilege roles, secret manager, TLS for DB/Redis/object storage, encrypted backups with a separate key, and private S3 with signed URLs (PRD §19/§20). A foreign-cloud option must document cross-border processing and legal exposure. On-prem still requires physical security, secure boot/patching, encrypted disks and off-site backup; “on-prem” is not a security waiver.

**Cost and operational implications:** Costs vary by provider and are not quoted here; request current quotes. A shifts capital cost to usage fees and reduces ops headcount; B has higher capital/operations and staffing; C is often easiest to automate but may require foreign-currency, connectivity and blast-radius decisions; D has the highest integration/operational complexity. [Assumption] the initial team is small (ADR-001 assumes 3–6 engineers), so an operationally simple managed option is preferable **only if it passes the mandatory legal/security/capability checks**.

### D-01 hosting evaluation criteria and required evidence

| Criterion | Required evidence / validation | Pass / decision consideration (proposal, not approved) |
|---|---|---|
| Legal/data-residency obligations | Written legal counsel opinion and DPA/data-processing location; identify where control DB, tenant DBs, backups, logs and object storage reside; cross-border transfer basis if any | No launch on an option that conflicts with approved legal obligations; foreign cloud requires explicit legal sign-off |
| PostgreSQL capability | Version, managed vs self-managed, PgBouncer/transaction-pool compatibility, role/privilege support, per-tenant DB operations, connection/pool limits, PITR/HA/read-replica options, maintenance windows | Must support database-per-tenant, PgBouncer, least-privilege roles, migrations and required backup/RPO approach |
| S3-compatible object storage | Private buckets, presigned URLs, IAM/least privilege, versioning/lifecycle, encryption/KMS, checksum, region/latency, egress | Must meet PRD §19 private/signed upload and deletion/backup policy; no public-by-default storage |
| Backup and restore | Backup frequency/PITR, encryption/key ownership, off-site/redundancy, restore procedure and measured drill, control + tenant DB + object restore | Must satisfy D-10 targets and D-06/D-15 retention; untested backup capability is a fail |
| Network reliability | Latency from target Persian market/users, available bandwidth, outage history/SLA, private network/VPN support, email/SMS egress path, DDoS controls | Must support acceptable user latency and provider egress; no single-connectivity assumption without mitigation |
| Security | Provider certifications/pen-test summaries, tenant/network isolation, KMS/HSM, admin access/MFA/audit, patching cadence, incident/breach notification, data-portability guarantees | Security review must accept; contractual security/audit rights and incident terms required |
| Cost | Written quote for production + staging, compute/DB/Redis/storage/backups/egress/support, growth scenario, currency/inflation/payment terms | Compare 3-year total cost with required resilience/backup; no cheapest-only decision |
| Scalability | Tenant/cluster count, connection limits, storage growth, worker/queue scaling, upgrade path, max DB/storage/bandwidth per tenant | Must support approved plan’s initial + growth assumptions with documented headroom; scale-out cost must be understood |
| Vendor risk | Financial stability, support/SLA/credits, contract lock-in, exit assistance, ownership/transfer, geopolitical/payment access, data-export rights | High vendor risk requires exit plan/escrow/portable architecture; do not remove exit rights |
| Exit/migration options | Standard PostgreSQL dump/restore, S3 API/object copy, DNS/TLS migration, secret/key export, measured exit rehearsal/cost | No irreversible proprietary-only dependency for critical data; documented exit plan and owner before selection |

**Dependencies and affected MVP acceptance criteria:** D-02 (domain/TLS), D-03 (email delivery), D-06 (privacy/residency), D-10 (SLA/RPO/RTO); W3-1/W3-2. Supports criteria 2, 3, 4, 8, 18 and 20; no criterion is satisfied by choosing a provider alone. This decision is not final until the evidence table is reviewed and Product Owner/legal approve.

**Implementation impact and effort differences:** [Assumption] baseline W3-1 + W3-2 = 15 engineering-days for a single managed environment with Compose+Nginx and S3-compatible storage. On-prem (B) adds procurement/OS/backup/network setup and likely 3–7 days of Hermes/ops work plus ongoing staff; Kubernetes/HA (if chosen) adds roughly 5–10 days over Compose. Options that require custom migration/exit work add effort; none removes the need for D-02/D-03/D-10.

**Reversibility and migration cost:** Provider selection is high transition cost: moving data requires database export/restore, object replication and DNS/TLS changes. Design for PostgreSQL-standard dumps and S3-compatible APIs; avoid proprietary managed-only features in critical paths. Residency changes have legal/privacy consequences and must be treated as a new decision/DPIA review. Prefer short/exit-friendly contracts and a documented exit rehearsal.

**Recommendation and justification:** [Recommendation — conditional preferred option] **Option A — Iranian managed cloud with S3-compatible private object storage, PostgreSQL/PgBouncer, Redis and separate API/web/worker deployment, using Compose + Nginx for v1 — IF legal/data-residency and the evidence criteria above pass.** This is expected to fit the Persian initial market, local latency and ADR-001/ADR-007 team-size assumptions, but it is **not** an irrevocable decision and no vendor is selected here. If legal review or PostgreSQL/S3/backup/network/security/cost/exit evidence fails, evaluate B or C (or a hybrid) against the same criteria and record a superseding ADR. Do not commit to multi-year lock-in or launch production before evidence and owner approval are recorded.

**Explicit Product Owner approval required:** Approve the evaluated hosting category/provider/region, legal/residency opinion and DPA, production/staging locations, budget/contract/term, vendor risk acceptance, evidence review findings, D-01 criteria scorecard, and the decision to accept ADR-007 (or supersede it). Record owner, date, provider/region, approved exceptions and exit plan; no option is approved merely because it is recommended here.
## D-02 — Domain, brand, DNS and TLS ownership

**Priority:** P0  
**Decision statement:** Choose the public brand/domain, production and staging DNS names, TLS ownership, and whether API routes use one origin or a separate API hostname.

**Why necessary:** Domain/TLS determines email sender authentication (D-03), cookie/CORS scope, HSTS, public booking/slug routing and operations. [Fact] the PRD requires RTL/Persian interface (§21) and mobile-first web/PWA (§22); PRD §17 requires a separate admin interface. [Implementation evidence] no production domain/DNS/TLS configuration is present; `infrastructure/nginx/nginx.conf` listens on port 80 and proxies `/api/` to an upstream root (lines 17–29), which does not preserve `/api/v1` unless corrected. `apps/web/next.config.ts` contains no production domain policy.

**Available options:**
- **A — One canonical brand domain with path routing:** `https://<brand>` serves web and `/api/v1` is reverse-proxied on the same origin; `staging.<brand>` is separate.
- **B — Separate API hostname:** `api.<brand>` with explicit CORS/cookie domain and TLS.
- **C — Per-tenant custom domains:** tenant-branded hostnames on top of A/B.
- **D — Provider-assigned temporary domain only** for internal staging (not a public launch option).

**Technical and architectural consequences:** A simplifies same-origin cookie/CORS, security headers and browser E2E; Nginx must preserve `/api/v1` paths and not strip the API prefix. B isolates edge routing and lets API scale separately but requires precise CORS/cookie `Domain`/`SameSite` configuration and more certificate/HSTS coordination. C requires wildcard/per-tenant certificate automation, DNS ownership, tenant resolution and isolation of public namespace (ADR-012) and should not be mistaken for Phase 1. D is unsuitable for a public brand and email authentication.

**Security, privacy and tenant-isolation implications:** Use HTTPS/TLS 1.2+ with HSTS, secure cookies scoped narrowly to refresh endpoints, strict CORS allowlist, Host/Origin validation, and no tenant identifier trusted from a subdomain for authorization. Avoid exposing internal admin/support hostnames without network restriction; keep `/cp/v1` and support gateway on an allowlisted/private route. Email sender domain (D-03) must align with the public domain to avoid phishing/lookalike risk. Do not put secrets in DNS or client configuration.

**Cost and operational implications:** Domain registration and certificate cost are small relative to engineering but ownership/renewal must be assigned; managed DNS with DNSSEC/API automation reduces operational risk. Per-tenant custom domains add certificate/DNS automation and support burden, likely not justified for MVP. Separate API hostname adds CORS/cookie complexity but may simplify independent API edge/CDN.

**Dependencies and affected MVP acceptance criteria:** D-01, D-03; W3-2; criteria 1 and 20; public links/email verification; Nginx route fix. Brand choice also affects D-05/business onboarding copy.

**Implementation impact and effort differences:** [Assumption] baseline W3-2 includes DNS/TLS and Nginx for one canonical origin; A fits baseline. B adds roughly 1–2 days for CORS/cookie/HSTS verification. C adds a separate material workstream (probably 10+ engineering-days and operational support) and is not in the approved MVP plan. D is not acceptable for public launch.

**Reversibility and migration cost:** Changing the canonical domain later breaks cookies, email links, verified sender DNS, stored URLs and customer bookmarks; choose early. Brand rename is moderate-high; canonical redirects can mitigate but DNS/email reputation and user data links require migration planning. TLS/DNS provider switches are lower risk if using standard DNS and certificate automation.

**Recommendation and justification:** [Recommendation] **Option A — one branded production origin plus a separate staging subdomain; same-origin `/api/v1` path routing behind Nginx; no per-tenant custom domains in MVP.** It minimizes cross-origin/cookie failure modes, fits the current Next.js/Nginx architecture, and supports email sender alignment. The Product Owner must choose the actual brand/domain; this packet does not invent one. If a future brand/business requirement requires `api.` isolation or custom domains, treat it as a separate ADR/scope change.

**Explicit Product Owner approval required:** Brand name, canonical production domain, staging domain, DNS registrar/provider and ownership, TLS certificate method/renewal owner, whether API is same-origin or separate hostname, support/admin subdomain restrictions, and approval of the Nginx `/api` prefix correction.

## D-03 — Transactional email provider and sender configuration

**Priority:** P0 if D-14 selects email or password recovery by email; otherwise P1 for notification/security links.  
**Decision statement:** Select the transactional email provider class and sender/domain authentication configuration for registration, verification, password recovery and security notifications, while retaining fail-closed behavior.

**Why necessary:** [Implementation evidence] `packages/config/src/mail.ts` permits `mock|smtp|http`; `apps/api/src/auth/mail/mail.factory.ts` constructs only `mock` and throws for configured `smtp`/`http`; production + mock is explicitly rejected. Current registration/password-recovery flows therefore cannot deliver real mail. [Fact] PRD §4 requires password recovery; D-14 decides whether email is a required verification/recovery channel. D-03 must be decided with D-01/D-02 because sender domain/DNS and data location interact.

**Available options:**
- **A — Managed HTTP transactional email API** with verified sending domain (SPF/DKIM/DMARC), delivery events/webhooks, per-message IDs and bounded retries.
- **B — Managed SMTP relay** using the same domain authentication, with SMTP credentials and retry/idempotency handling.
- **C — Self-hosted SMTP/Mail Transfer Agent** on infrastructure owned under D-01.
- **D — Continue mock only** (tests/local only; not usable for public launch).

**Technical and architectural consequences:** A fits the existing `http` transport name and supports delivery telemetry/webhooks; B fits `smtp`; both require a new `MailTransport` implementation and startup validation that rejects mock in production. C creates deliverability, IP reputation, queue, bounce/complaint and abuse operations that the small team is not resourced to run. D leaves production unable to complete registration/recovery and must not be selected for public launch. Templates must remain provider-neutral and localized (Persian/RTL) with safe token-link handling.

**Security, privacy and tenant-isolation implications:** Provider API keys/SMTP credentials belong in the secret manager, never env files/logs; restrict service identity; sanitize logs to omit passwords/tokens/full email content. Verification/reset tokens must remain single-use, expiring and hashed at rest. Sender domain authentication reduces spoofing/phishing; bounce/complaint data may contain personal data and needs retention/minimization. Email content must not expose tenant/customer data beyond the intended recipient. Tenant context in links must be capability/token-scoped, never an authorization bypass.

**Cost and operational implications:** Pricing/limits depend on provider and are not quoted here; obtain quotes for expected verification/recovery volume plus retry headroom. HTTP APIs usually simplify monitoring; SMTP may be cheaper or required by the chosen provider; self-hosted has hidden deliverability/on-call cost. Provider outage/rate limits require retries, queued/safe fallback and user-visible status without silently falling back to mock. [Assumption] initial email volume is low but verification/recovery is authentication-critical.

**Dependencies and affected MVP acceptance criteria:** D-01, D-02, D-14; W2-1/W2-4; criterion 1 and security criterion 20. If D-14 selects phone-only and no email is required, D-03 can be reduced/deferred, but any email-based recovery or notification still needs a real provider.

**Implementation impact and effort differences:** [Assumption] W2-1 remains 5 days for the email-contract base when email is in scope (adapter, config, tests, browser E2E); an HTTP API with webhooks is within that base. A second email adapter/fallback adds 1–2 days. Self-hosted SMTP likely adds several days plus ongoing ops. If D-14 selects phone-only, the email subset may reduce W2-1 work; if both channels are mandatory, W2-1’s contingent +4–6 days applies. Provider-specific vendor selection/contract is outside engineering days.

**Reversibility and migration cost:** Provider swap is moderate: business logic uses `MailTransport`, so an adapter replacement is feasible, but sender domain reputation, templates, webhook contracts, DNS records and in-flight tokens/retries need migration. Keep provider-neutral templates/storage and avoid vendor-only tracking links in auth-critical paths. Choose a provider with exportable delivery logs and standard SMTP/HTTP APIs.

**Recommendation and justification:** [Recommendation] **Option A — a managed HTTP transactional email provider with an owner-selected vendor, verified sender domain/SPF/DKIM/DMARC, delivery webhooks and fail-closed startup — only if D-14 includes email verification or email password recovery.** If D-14 selects phone-only and no email notifications are needed, defer D-03 to P1 and keep production mock rejection. Do not self-host SMTP for MVP; its deliverability/ops risk is disproportionate. The vendor is a Product Owner/procurement decision; this packet does not select a brand.

**Explicit Product Owner approval required:** D-14 channel dependency, provider/vendor and contract, sender address/display name/domain, DNS records (SPF/DKIM/DMARC), retry/rate limits, delivery webhook endpoint, data-processing/retention terms, and production fail-closed configuration.

## D-04 — Melipayamak account, sender lines, credit, pricing and delivery reconciliation

**Priority:** P0  
**Decision statement:** Confirm and operationalize the already-selected **Melipayamak** provider: account/contract readiness, sender line(s), credit/pricing limits, dispatch limits/cost controls, and delivery-status callback/reconciliation. **Melipayamak provider selection is final and must not be reopened.**

**Why necessary:** [Fact] approved plan Revision 2 §5 D-04 fixes Melipayamak as selected; [Implementation evidence] `apps/api/src/tenant/sms/melipayamak-sms.provider.ts` exists, but `apps/api/src/worker/sms-provider.ts` wraps real dispatch in `ControlledSmsDispatchProvider`, whose `send()` always returns `config_error`/`REAL_DISPATCH_DISABLED`; comments require durable-unknown/reconciliation before enabling real network dispatch. [Implementation evidence] mock SMS is the current worker path; production dispatch and credits are not verified. [Fact] PRD §11 requires SMS/opt-out and PRD §14/§26 criterion 14 requires send through a configured provider; marketing SMS remains disabled unless separately approved with valid consent.

**Available options:**
- **A — Transactional-only pilot with conservative controls:** dedicated transactional sender line, prepaid/credit cap, daily/monthly dispatch caps, test allowlist, delivery reconciliation, marketing hard-disabled.
- **B — Lower-volume staging-only allowlist**, then controlled production enablement after reconciliation evidence.
- **C — Full production volume/marketing** (not an MVP option; marketing is Phase 2 and needs separate consent approval).
- **D — Defer real SMS until after launch:** preserves safety but fails criterion 14 and leaves phone-verification/customer notifications unavailable; only acceptable if the owner explicitly accepts a reduced MVP scope. D-04 still must document account readiness.

**Technical and architectural consequences:** Enabling A/B requires replacing the permanent closed gate with an explicit config/secret-controlled gate only after durable-unknown/reconciliation exists; preserve outbox/BullMQ idempotency, per-message locks, attempt ledger and retry semantics. Add delivery-status callback/polling and idempotent state updates; account for Melipayamak sender-line/credit error codes already mapped in the adapter. Phone OTP for D-14 (if selected) shares the same provider account/sender/credit controls and must not bypass rate limits or consent. C is architecturally out of scope and would create marketing consent/quiet-hours/retention obligations before Phase 2.

**Security, privacy and tenant-isolation implications:** Worker-only credentials/API key and sender line must be injected from secrets, never read by API; redact phone numbers/message bodies in logs. Preserve transactional vs marketing separation, check `smsOptOut`/consent, and keep marketing disabled. Prevent cross-tenant SMS reuse/abuse with per-tenant/per-account quotas, idempotency and audit. Webhook/callback validation must reject forged/replayed events; unknown provider responses must not trigger blind duplicate sends. Support/super-admin access must not allow raw SMS export or credential access.

**Cost and operational implications:** [Assumption] Melipayamak charges per SMS/line and pricing/credit terms are commercial and not quoted here. A prepaid cap and daily/monthly alarms avoid overspend and abuse; account contract/sender approval may take vendor lead time. Operational cost includes reconciliation monitoring, delivery status handling and on-call for provider outages. Real dispatch must have a kill switch and spending alerts; mock must not silently substitute in production.

**Dependencies and affected MVP acceptance criteria:** D-14 (phone OTP/recovery if selected), D-06 (consent/opt-out), D-10 (monitoring/alerts/on-call); W2-2 and W2-3; criteria 14, 15, and security criterion 20. D-01/D-02 affect network egress/sender domain operations.

**Implementation impact and effort differences:** [Assumption] plan W2-2 baseline is 9 engineering-days (safe gate, reconciliation, status, credits, tests, staging) and is unchanged for A/B because provider adapter already exists. C (marketing/campaigns) is out of MVP and would add separate scope; D avoids implementation now but leaves criterion 14 unverified and does not remove account/vendor lead time. Phone OTP use from D-14 may reuse W2-2 but adds verification-specific tests/rate limits.

**Reversibility and migration cost:** Provider selection is final; changing away later would reopen commercial/contract and code design and is not planned. Operational limits/sender lines/credit caps are configurable and reversible; message history/status data and credit ledger need retention policy (D-06) and must not be discarded blindly. Keep the provider interface/outbox abstraction to allow future provider work only through a new ADR, not silently.

**Recommendation and justification:** [Recommendation] **Option A (with staging allowlist first as an operational step): enable Melipayamak for transactional SMS only, with a dedicated transactional sender line, prepaid/credit cap, daily/monthly dispatch limits, allowlist test numbers first, delivery-status reconciliation and a kill switch; marketing stays hard-disabled.** This satisfies criterion 14 with cost/abuse controls and aligns with the fixed provider and current adapter. Do not reopen provider selection or enable marketing/campaigns. If account/sender/credit readiness is delayed, D-04 owner must accept a schedule impact; a paid/public launch should not claim SMS readiness without live evidence.

**Explicit Product Owner approval required:** Melipayamak account/contract confirmation (provider fixed), sender line(s), credit/pricing/limits, dispatch caps, cost-control owner, delivery webhook/callback endpoint and retry policy, allowlist/test numbers, transactional content/template authorization, whether D-14 phone verification uses this account, and confirmation that marketing remains disabled.


## D-05 — Initial commercial model, subscription tiers and free-tier limits

**Priority:** P1 generally; **P0 if the first public launch is paid**.  
**Decision statement:** Decide whether the first public launch is a free/controlled pilot, a manually invoiced paid pilot, or a subscription-billed public launch; define initial tiers/free-tier limits and whether entitlement enforcement is in MVP.

**Why necessary:** [Fact] PRD §18 defines FREE/BASIC/PRO/ BUSINESS tiers and says all limits must be configurable centrally; Q8 (“maximum customers on FREE tier”) is explicitly open in `docs/architecture/prd-compliance.md` §Open Questions and `docs/architecture/system-architecture.md` §13. [Implementation evidence] no `Plan`, `Subscription` or `Invoice` model/module was found in `packages/db-control/prisma/schema.prisma` or `apps/api/src`; only `platform.billing.manage` permission exists. `prd-compliance.md` says “plans seeded” at one line, but current source does not substantiate that. [Fact] approved plan D-05 says commercial model must be distinguished from paid billing.

**Available options:**
- **A — Free/controlled pilot:** invite-only tenants, no paid entitlement enforcement, manually assigned/no plan, no checkout; fastest and avoids billing risk.
- **B — Paid pilot with manual invoicing/bank transfer:** plan/tier terms and limits defined and enforced manually or by lightweight admin fields; no payment gateway; medium operational overhead.
- **C — Full paid subscription launch:** plan/entitlement models, billing records, renewal/dunning, gateway and customer-facing plan management; highest scope and likely outside current MVP code.
- **D — Never charge / open public free forever:** not recommended; makes cost/abuse and PRD §18 irrelevant and can create pricing migration risk.

**Technical and architectural consequences:** A requires no subscription schema, but must not pretend tier enforcement exists; onboarding/terms must state pilot status. B may require minimal control-plane plan/tenant assignment fields, an admin workflow and/or manual invoice records, plus explicit enforcement (or clearly manual limits); PRD §18 “limits must be configurable centrally” is only partially satisfied if no code. C requires control-plane schema (`plans`, `subscriptions`, `invoices`), platform/tenant APIs/UI, entitlements enforced at API boundaries, renewals/dunning, audit and likely payment gateway D-07; this is a material new program not included in the 131.5-day approved plan. Entitlement checks must be server-side and cannot trust client flags.

**Security, privacy and tenant-isolation implications:** Billing/plan data is control-plane data and must not leak across tenants; `billing:manage` is owner-only/non-grantable (`security-architecture.md` §3.1). Plan changes/credits must be audited; platform billing role cannot read tenant business content. Subscription suspension/dunning must not delete tenant data (D-15) and must preserve data access rules. Payment/card data must never be stored in the application; gateway tokens/PCI scope deferred to D-07.

**Cost and operational implications:** A has minimal code cost but potential unlimited use/cost and no revenue; B requires finance/collections/manual reconciliation and support; C requires gateway fees, billing ops, tax/invoice handling and engineering; D creates uncapped infrastructure/SMS/storage cost. [Assumption] vendor/transaction costs and staff capacity are not known; obtain finance estimates before pricing. Pilot terms should include fair-use limits even if not code-enforced.

**Dependencies and affected MVP acceptance criteria:** D-07 (gateway), D-13 (receipt/expense fields), D-15 (retirement), PRD §17 subscription/billing admin screens; criteria 17 (Super Admin management) and possibly 13 (payments) if plan changes affect billing. D-05 is not one of the 20 §26 rows by itself, but paid-launch gating and scope are real.

**Implementation impact and effort differences:** [Assumption] A adds zero billing code; manual pilot terms/admin bookkeeping may add 1–2 days. B may add roughly 3–6 days for minimal plan/tenant assignment and invoice records, plus finance process (not included in baseline). C likely adds 10–20+ engineering-days plus gateway/auth/PCI/ops and is not in the approved 131.5-day MVP plan; treat as separate authorization. D-05 B/C may also trigger D-07 and tax work.

**Reversibility and migration cost:** A→B/C can be staged with a plan/tier migration, but early pilot tenants need explicit terms and data mapping. Pricing changes are reversible; plan-entitlement schema migrations and grandfathering are moderate. C→A requires refund/cancellation/notice planning; avoid promising lifetime free terms casually.

**Recommendation and justification:** [Recommendation] **Option A — launch as an invite-only controlled pilot with explicit pilot terms, manually approved participation and no paid checkout; defer subscription/billing implementation until D-05/D-07 are separately approved.** This preserves MVP correctness and avoids shipping unvalidated billing/entitlement code. If the Product Owner requires revenue at launch, choose B (manual invoicing) and make plan limits/terms explicit and audited; do not open a paid public launch on C without a separate scope, budget and security review. This distinction must be stated in any public launch decision.

**Explicit Product Owner approval required:** Commercial model (free/pilot/manual/paid), tier names/limits (including FREE customer limit Q8), trial duration/eligibility, whether entitlement enforcement is required in MVP, manual invoicing/tax responsibility, pilot terms/communications, and approval to defer full subscription/billing (or authorize new scope).

## D-06 — Privacy, consent, retention and deletion policies

**Priority:** P0  
**Decision statement:** Approve the privacy/consent policy and the retention/deletion rules for customer profiles, sessions/photos, financial/audit records, SMS consent, export artifacts and backups.

**Why necessary:** [Fact] PRD §20 requires customer data export/deletion workflows, retention policies and privacy consent records and “prepare for GDPR compliance where applicable.” [Implementation evidence] tenant schema has `ConsentType` (`marketing_sms`, `photo_storage`, `data_processing`), `ConsentRecord` (customer, type, granted, source, IP, user agent, createdAt), customer `smsOptOut`/`marketingOptIn`, and `BusinessSetting.retentionDays` default 30; no privacy export/deletion/retention job/controller was found. `docs/architecture/prd-compliance.md`/open questions leave retention/tax and policy details unresolved. D-06 is the policy parent for D-15 (tenant retirement) and D-16 (privacy export).

**Available options:**
- **A — Minimal approved policy + manual/case workflow:** consent records, privacy/terms notice, customer export via approved privacy process, deletion/anonymization request handled with documented manual approval and soft-delete/grace, backups age out on schedule; no automated purge initially.
- **B — Structured policy with automated retention/deletion:** per-data-class retention periods (customer/photos/sessions/notes/financial/audit/exports), scheduled dry-run + purge/anonymization, tenant-retirement integration (D-15), backup-copy rules, legal hold and audit.
- **C — Defer policy/workflows until after real launch:** unacceptable for identifiable customer data; PRD §20 and public trust require it before launch.

**Technical and architectural consequences:** A can reuse `ConsentRecord`, customer flags and `retention_days`, but must define which records are soft-deleted vs anonymized and how financial/audit records remain readable; manual deletion must be auditable and tenant-scoped. B requires data-class inventory, retention job, deletion/anonymization services, background worker, dry-run, legal-hold override, export artifact expiry, object-storage lifecycle and backup handling; it also needs tenant retirement orchestration (D-15) and privacy export (D-16). C leaves legal/compliance exposure and makes later cleanup harder.

**Security, privacy and tenant-isolation implications:** Consent must be append-only/auditable; transactional SMS must check opt-out; marketing remains disabled unless separately approved. Deletion must not let one tenant/customer affect another; restrict by tenant + customer ID, audit actor/reason, and never expose raw SQL/credentials. Personal data in logs/exports/backups must be minimized/encrypted; data-subject identity verification is required (D-16). Support access must not trigger export/deletion (ADR-014 no-export). Retention must preserve financial/audit records as legally required without silently retaining all PII indefinitely.

**Cost and operational implications:** A is lower engineering but creates manual operations and delayed cleanup; B has storage/compute cost (retention jobs, object lifecycle, backup deletion) but reduces legal risk and manual work; C creates regulatory and incident risk. Legal review/counsel cost is required for any option. [Assumption] legal retention periods are not specified in the PRD and must be obtained from the Product Owner/legal; defaults must not be treated as legal decisions.

**Dependencies and affected MVP acceptance criteria:** D-15, D-16, D-10 (backup retention/RPO), D-02/D-01 residency, D-04 SMS consent; W2-3, W3-3; criteria 8/9/20 and PRD §20. D-06 must be approved before real customer data is admitted.

**Implementation impact and effort differences:** [Assumption] W2-3 baseline 10 engineering-days covers consent history/enforcement, deletion/anonymization, retention dry-run/idempotency, export policy integration and browser tests. If multiple legal retention classes, legal hold, automated object/backup purge and complex anonymity requirements are added, add roughly 2–5 days; manual-only Option A can reduce automation effort but does not remove policy/legal work. This packet does not assert exact statutory periods.

**Reversibility and migration cost:** Retention durations can change prospectively but accidental deletion is irreversible; use grace period, dry-run, legal hold and audit. Changing deletion semantics after data is purged cannot be undone; changing backup retention requires backup lifecycle migration. Consent records should be append-only; avoid rewriting history. Exports must expire and deletion must account for copies (D-16).

**Recommendation and justification:** [Recommendation] **Option B, staged: approve a written privacy/retention policy and implement the structured workflow, with the initial launch using soft-delete/anonymization, a configurable grace period (proposed default 30 days subject to legal approval), configurable per-class retention, retention dry-run and audited deletion; do not admit real customer data until D-06, D-15 and D-16 are approved.** The existing consent schema should be preserved, with no automated destructive purge until legal owner approval and dry-run evidence. This balances compliance and safety; Option A is acceptable only as a short, explicitly approved pilot and must not be described as full PRD §20 compliance.

**Explicit Product Owner approval required:** Privacy/terms/DPA content, consent wording and opt-out behavior, data classes and retention durations (customer, photos, sessions, notes, financial/audit, exports, backups), deletion vs anonymization rules, grace period, legal hold process, customer identity-verification method, backup-copy handling, and legal counsel sign-off. D-06 approval must be cross-referenced by D-15 and D-16.

## D-07 — Payment gateway and financial/tax treatment

**Priority:** **P2** for a free/controlled pilot; **P0/P1 before any paid/public billing, online deposits or tax-invoice commitment**.  
**Decision statement:** Decide whether MVP uses only recorded/manual payments or also a payment gateway, and approve financial/tax/receipt treatment, reconciliation and settlement responsibility.

**Why necessary:** [Fact] PRD §14 requires basic financial tracking, not full accounting; PRD §18 allows SMS/storage separate billing and initially tiers; `docs/architecture/architecture-decisions.md` open decisions list “Payment gateway integration — provider not selected — commercial”; `docs/architecture/prd-compliance.md` Q2 says gateway is a product decision before Phase-2 online booking deposits / production billing. [Implementation evidence] tenant `Payment` model supports amount/method/status/reference/paidAt/refund fields; payments/refunds are recorded; no payment gateway module/model was found; platform has no subscription/billing implementation (D-05).

**Available options:**
- **A — No gateway in MVP:** record cash/card/POS/manual transfers and refunds; manual tax/invoice handling; no online payment/deposit collection.
- **B — Gateway for tenant-to-customer payments/online deposits** (customer pays business): payment initiation/webhook/settlement/reconciliation, refunds, PCI boundary; likely Phase 2/online booking.
- **C — Gateway for platform subscription billing** (tenant pays Beauty Platform): plans/invoices/dunning/tax; depends D-05 C.
- **D — Both B and C**: largest integration/compliance scope; not MVP.

**Technical and architectural consequences:** A requires no external gateway, but existing payments are records not money movement; receipt/expense UI and reporting remain. B requires provider SDK/API, webhook verification, idempotent payment state machine, reconciliation, refunds, settlement reports and likely booking/deposit UI; C requires subscription/invoice/renewal/dunning and entitlement integration. D combines both plus multiple merchant identities/tax flows. Provider selection, merchant KYC and webhook endpoint are external dependencies; gateway credentials/secrets require D-01/D-02 infrastructure.

**Security, privacy and tenant-isolation implications:** Never store card data; minimize PCI scope; verify webhooks/signatures/replay; bind payments to tenant/tenant DB and customer, prevent cross-tenant reference tampering; audit refunds/credits; secure callback endpoints; no raw provider credentials in tenant API. Billing records are control-plane/tenant-scoped financial data; plan D-05 and D-13 must protect access (owner-only billing permission; no support export). GDPR/retention applies to payer data.

**Cost and operational implications:** Provider fees, settlement delay, chargeback/dispute handling, tax/invoice compliance, reconciliation staffing and downtime risk are real; exact fees not quoted here. A has no gateway cost but manual collection/tax process; B/C add vendor contracts, support and monitoring; gateway failures must have idempotency/reconciliation and user-safe status. D has highest cost.

**Dependencies and affected MVP acceptance criteria:** D-05 (commercial model), D-13 (receipts/expense fields), D-06 (payer data retention), D-01/D-02/D-10; criteria 13 (basic payment recording) and possibly 17 (platform billing screens). B affects Phase 2 online booking/deposits; C affects paid public launch. No current §26 criterion requires online payment movement.

**Implementation impact and effort differences:** [Assumption] A is essentially covered by existing payment recording plus W1-8 receipt/debt UI; no gateway days. B or C is outside the approved 131.5-day plan and likely adds roughly 8–15 engineering-days per flow plus vendor/security/tax/ops work; D adds more. Treat gateway as a separate authorized work package after D-05/D-07. D-05 paid launch should not be promised until these estimates and provider readiness are confirmed.

**Reversibility and migration cost:** Manual-to-gateway migration requires mapping existing payments/receipts, avoiding double counting, and reconciling historical records; gateway-to-gateway migration requires provider contract/report migration and webhook/reference mapping. Tax/invoice numbering changes are hard to reverse/comply retrospectively. Choose A for MVP to avoid premature integration; if choosing B/C, preserve provider-neutral payment records.

**Recommendation and justification:** [Recommendation] **Option A for the first public MVP launch if it is a free/controlled pilot: keep manual/recorded payments, refunds and basic receipts; do not integrate a payment gateway or automated tax billing before launch.** If the Product Owner requires paid public launch or online deposits, D-05 and D-07 become gating and should be authorized as separate scope with vendor/PCI/tax review; do not claim a free pilot includes paid billing. This aligns PRD §14’s “basic financial tracking, not full accounting” and the currently absent billing implementation.

**Explicit Product Owner approval required:** Whether MVP is free/pilot vs paid, whether any online payment/deposit is required at launch, gateway provider/merchant/tax treatment if B/C/D, refund/chargeback policy, invoice numbering/tax fields (D-13), settlement/reconciliation owner, and approval to defer D-07.

## D-08 — Responsive mobile web versus basic PWA scope

**Priority:** P0  
**Decision statement:** Choose the MVP mobile/PWA boundary: (1) responsive mobile web only; (2) responsive + basic PWA installability/read-only offline shell; or (3) advanced PWA (Phase 3 unless PRD changed).

**Why necessary:** [Fact] PRD header says “Primary Interface: Responsive Web / PWA”; PRD §22 requires “Mobile First, Responsive, PWA”; PRD §25 lists “Advanced PWA” in Phase 3. [Fact] `docs/architecture/testing-strategy.md` §7.1 journey 12 explicitly tests “PWA: install prompt, offline shell renders” and §7.2 says Chromium + WebKit (Safari/iOS matters for PWA). [Implementation evidence] current web has responsive CSS and `layout.tsx` RTL/viewport metadata, but `apps/web/public/` is absent and no manifest/service worker was found; no mobile Playwright/Lighthouse result exists. Approved plan Revision 2 leaves D-08 unresolved.

**Available options:**
- **A — Responsive web only:** 360px mobile usability, Lighthouse ≥90, no manifest/service worker/install/offline requirement. Criterion 19 can still be met by mobile/Lighthouse evidence, but PRD §22 PWA language and testing journey 12 are unmet unless the PRD/testing strategy is explicitly amended.
- **B — Responsive + basic PWA:** add manifest/icons/installability and a static read-only offline shell; no offline data writes, background sync or push. This aligns PRD §22 and testing journey 12; advanced PWA remains Phase 3.
- **C — Responsive + advanced PWA:** offline data sync/background sync/push/advanced caching; PRD §25 Phase 3; not MVP unless the Product Owner explicitly changes the PRD.
- **D — Responsive now, basic PWA post-launch:** same as A for acceptance but records a planned follow-up; only valid if the Product Owner explicitly accepts the PRD §22 gap and removes journey 12 from MVP acceptance.

**Technical and architectural consequences:** A needs responsive fixes/Lighthouse only. B adds `manifest`/icons/service worker/offline shell and cache strategy; auth/data must not be cached in a way that breaks logout/session/cross-tab guarantees; service-worker updates must be versioned; Chromium+WebKit tests required. C requires offline data design/conflict resolution, sync queues and push infrastructure, which the current architecture does not implement and PRD places in Phase 3. All options must preserve RTL, 360px layout, accessible forms and Jalali/date behavior.

**Security, privacy and tenant-isolation implications:** B’s service worker can accidentally cache authenticated HTML/API data across users/logouts; restrict cache to static public shell/assets, never tenant/customer data, and test logout/refresh/cross-tab. C additionally raises local device data, encryption and sync-conflict/privacy risk; not appropriate for MVP. PWA install prompt must not impersonate native app security; HTTPS required. None of these choices relaxes TLS/cookies/tenant isolation.

**Cost and operational implications:** A is cheapest; B adds modest build/test/cache-invalidation ops; C is a separate Phase 3 program. Lighthouse/mobile verification requires staging and seeded data; browser matrix (WebKit) increases CI time. [Assumption] basic PWA adds roughly 1–2 engineering-days beyond the responsive baseline for manifest/SW/offline-shell tests, plus staging/browser maintenance.

**Dependencies and affected MVP acceptance criteria:** D-08 directly controls W1-7/W4-2 and criterion 19; D-01/D-02/D-03 for HTTPS/domain/staging; D-06 for cache/retention if any local data; D-08 must be reconciled before responsive/PWA acceptance claims. PRD §22, §25 and testing §7/§15 row 19 are affected.

**Implementation impact and effort differences:** Plan W1-7 baseline is 4 engineering-days for responsive mobile baseline; [Assumption] selecting B adds ~1–2 days (manifest/icons/static offline shell/Chromium+WebKit journey 12) and W4-2 includes its verification; A keeps ~4 days but requires explicit PRD/testing amendment and removes journey 12 from MVP; C is outside MVP (Phase 3). No web code exists for manifest/service worker today.

**Reversibility and migration cost:** A→B is moderately reversible/upgradable: add static PWA later without data model changes, but users may have cached old pages. B→A requires removing service worker and ensuring clients update/clear caches; cache versioning/migration is required. B→C is a larger architecture change (offline data/sync/push). Developer must not promise offline functionality before cache/update strategy is tested.

**Recommendation and justification:** [Recommendation] **Option B — responsive mobile web plus basic PWA (installability + static read-only offline shell), with advanced PWA explicitly out of MVP and Phase 3 untouched.** This is the only option consistent with PRD §22 “PWA,” testing-strategy §7.1 journey 12 and §7.2 Chromium+WebKit without redefining the approved PRD; it limits scope to installability/offline shell, not offline writes/sync/push. If the Product Owner chooses A, they must explicitly approve the PRD §22/testing-strategy deviation and record acceptance of criterion 19 without PWA journey 12; this packet does not make that decision.

**Explicit Product Owner approval required:** Choose A/B/C/D explicitly; if B, approve installability + static offline shell only and no offline writes/sync; if A, approve PRD §22 and testing §7.1 journey 12 deviation/amendment; confirm mobile/Lighthouse target, browser matrix (Chromium+WebKit), and whether advanced PWA remains Phase 3.


## D-09 — Support-access gateway and launch posture

**Priority:** P0 for launch posture; implementation scope may be P0 minimum / P2 full gateway if explicitly deferred.  
**Decision statement:** Decide whether the MVP launches with a minimum ADR-014 read-only Support Access Gateway, with no tenant-content support access, or with a broader support/impersonation program; define grants, audit, network and data restrictions.

**Why necessary:** [Fact] PRD §17 requires a separate administration interface including Support Management and says Super Admin access to tenant business content must be restricted by default and audited when exceptional access is explicitly authorized. [Fact] ADR-014 is **Accepted** and specifies a separate Support Access Gateway, masked/ bounded read views, no base-table privileges, short-lived sessions, grant records, no export, and platform audit (`docs/architecture/adr/ADR-014-support-readonly-role.md`; `docs/architecture/security-architecture.md` §7.4). [Implementation evidence] `apps/api/src/platform/platform-permissions.ts` includes `platform.support.grant/approve/use`; `packages/db-control/src/platform-settings.ts` has support hour caps; `apps/api/src/platform/platform.module.ts` wires no support gateway/controller and no support-access model/table was found.

**Available options:**
- **A — No support tenant-content access at launch:** explicitly defer gateway; support works only through customer-provided data/logs; no platform route to tenant data. Safest/smallest, but leaves PRD §17 Support Management gap.
- **B — Minimum ADR-014 read-only gateway before launch:** platform grant creation/approval, default-deny, masked views, row caps, fixed templates, short expiry, no export, central audit, separate service/network identity; no impersonation/break-glass unless approved.
- **C — Full launch gateway:** B plus impersonation sessions, break-glass/four-eyes, support UI and operational drill; larger security/engineering scope.
- **D — Direct database support access:** rejected by ADR-014; creates bulk-export/credential risk and must not be offered.

**Technical and architectural consequences:** B requires a separate service deployment/identity (ADR-014), per-tenant `bp_support_<shortid>` roles/views via tenant provisioning, grant/approval storage in control DB, a support session token, fixed query templates, central audit writes and network restriction. Current tenant provisioning/role harness must be extended and measured; the API must not expose a support-mode route. C adds an impersonation token path (15-min, act claim, UI banner) and support UI; A requires no new code but must enforce no support route and document that support staff cannot read tenant content.

**Security, privacy and tenant-isolation implications:** Supports must never hold DB credentials; no `SELECT ON ALL TABLES`; views/masking, row caps, no pagination/export, least-privilege network, MFA/SSO, audited grants. Support access must be default-deny and audit-logged centrally; no access to secrets, passwords, tokens, full SMS bodies or national IDs unless explicitly masked. A full gateway that accidentally grants base tables or export becomes a bulk-data exfiltration path (ADR-014 warnings). Any support action must not bypass tenant isolation or business authorization.

**Cost and operational implications:** B has meaningful engineering and operational cost (separate deployment, per-tenant support roles/views, secret path, monitoring/on-call, audit storage); C adds impersonation support/training/break-glass and security incident handling. A has no gateway cost but limits support quality and leaves PRD §17 incomplete; D has unacceptable security/legal risk. Ongoing cost includes audit retention and secret rotation.

**Dependencies and affected MVP acceptance criteria:** D-01 (network/secrets/hosting), D-02 (admin origin/network allowlist), D-06 (retention/audit), D-10 (monitoring/on-call), W2-5 and W1-5; criterion 20 (security) and PRD §17. ADR-014 acceptance and testing-strategy support tests (`support/read-only-db.spec.ts`, `support/no-export.spec.ts`, `support/no-write-any-table.spec.ts`, `support/gateway-template-only.spec.ts`) are affected.

**Implementation impact and effort differences:** [Assumption] approved plan W2-5 baseline is 8 days and includes planned headers/security and minimum support-gateway scope. Option A could remove roughly 3–4 gateway days from W2-5 but leaves an explicit PRD §17/security gap and requires launch waiver; Option C adds roughly 4–8 days for impersonation/break-glass beyond the minimum; Option D is rejected. These are estimates, not authorized scope.

**Reversibility and migration cost:** A→B can add gateway later without schema/data destructive changes if support roles/views are introduced; but support staff may have developed unsafe habits and PRD gap remains. B→C adds impersonation tokens/UI; B→A requires revoking grants and removing roles/views. D→B requires credential cleanup and incident assessment. Design support views/roles via migrations so future changes are reviewable.

**Recommendation and justification:** [Recommendation] **Option B — implement the minimum ADR-014 read-only, masked, bounded, audited gateway before public launch, with default-deny, no impersonation and no export; defer break-glass/impersonation to a later approved security milestone.** This meets PRD §17’s restricted-by-default requirement and preserves the accepted security architecture without expanding into a broad support-impersonation program. If the Product Owner explicitly chooses A, record a no-support-content launch waiver and a dated post-launch gateway commitment; do not silently claim support management is implemented.

**Explicit Product Owner approval required:** Choose A/B/C; if B, approve scope (read-only, no impersonation/export), grant duration/approval limits, support staff roles/MFA/SSO, network restrictions, audit/retention, support gateway deployment ownership; if A, sign explicit PRD §17/security gap waiver and post-launch commitment; if C, authorize additional scope/budget.

## D-10 — SLA, RPO/RTO, monitoring, alerting and incident ownership

**Priority:** P0  
**Decision statement:** Approve initial availability and recovery objectives, backup/restore verification requirements, monitoring/alerting baseline, and on-call/incident ownership. **Proposed availability/RPO/RTO values are target objectives, not contractual SLA commitments or proven operational guarantees until measured and approved.**

**Why necessary:** [Fact] `docs/architecture/infrastructure.md` §10 proposes backup/DR targets (central/tenant DB daily + continuous, RPO target 5 min, restore drill quarterly, RTO target <1 hour; S3 versioning/replication) and §13 asks “SLA target (99.9% vs 99.5%)”. `docs/architecture/testing-strategy.md` §14 lists “Required uptime SLA” as open; `prd-compliance.md` Q4/tax retention open. [Implementation evidence] `infrastructure/monitoring/` contains only `.gitkeep`; no Prometheus/Grafana/alerting/on-call runbook was found; backup scripts/tests/runbook exist but backup tests are not in current CI and no current staging drill is verified. [Fact] PRD §20 requires backups/restore testing/audit; criterion 18 requires tested backup/restore; criterion 20 security.

**Available options:**
- **A — Pilot objectives:** availability target 99.5% monthly, target RPO ≤5 minutes only if managed PostgreSQL PITR/WAL is actually available (otherwise state a 24h target explicitly), target RTO <1 hour, encrypted backups, quarterly restore drill, basic monitoring/alerting and named on-call/escalation. **These are targets to validate by drill, not guarantees.**
- **B — Production hardened:** target 99.9% SLA with multi-AZ/HA, automated failover, tested DR, 24/7 on-call, alert routing/SLO dashboards; adds infrastructure cost/complexity.
- **C — 99.99% multi-region:** outside MVP; high cost/operational maturity.
- **D — Defer SLA/monitoring:** unacceptable for public launch; no agreement means no operational accountability.

**Technical and architectural consequences:** A requires managed PostgreSQL PITR/WAL or documented backup cadence, object-storage replication/versioning, encrypted backups, restore to dedicated target, Prometheus/Grafana or managed equivalent, metrics/log redaction, alert rules and a runbook. B adds HA topology, failover drills, possibly K8s/automation and 24/7 staffing; C adds multi-region data replication/consistency, DNS failover and much higher ops. Monitoring must cover API/web/worker/queue/DB/Redis/S3/backup/auth/SMS; no PII in logs/metrics. Without a measured drill, RPO/RTO remain unproven design targets.

**Security, privacy and tenant-isolation implications:** Backups contain personal data and secrets references; encrypt with separate key, restrict restore access, audit restores, define retention/deletion consistent with D-06/D-15. Monitoring/alerting dashboards must not expose PII; alert routing and incident access must be least-privilege. Restore must not overwrite production; tenant isolation must be validated in restored samples. Incident response includes breach notification/legal/security obligations (PRD §20; open legal process).

**Cost and operational implications:** 99.9%/HA/multi-region materially increases infrastructure and staffing cost; 99.5% target with managed backups is proportionate for a pilot if measured. Monitoring stack can be managed or self-hosted; self-hosted adds maintenance. On-call requires named ownership and escalation; unresolved incident ownership is a launch blocker. Backup/restore drills consume ops time and staging resources. Do not publish an SLA or customer guarantee before evidence and owner commitment.

**Dependencies and affected MVP acceptance criteria:** D-01/D-02, D-06 (retention/deletion), D-09 (support audit), D-04 (SMS monitoring); W3-3/W3-4/W4-3; criteria 18, 20 and operational gates; D-10 affects D-15 backup retention and D-16 legal holds.

### D-10 restore-drill evidence and pass/fail criteria (required before claiming target achievement)

| Evidence item | Minimum requirement |
|---|---|
| Drill environment | Dedicated staging/restore environment/cluster separate from production; no production overwrite; same PostgreSQL major version and an agreed representative tenant dataset (minimum control DB + agreed sample/tenant count) |
| Backup/source record | Backup timestamp, WAL/PITR target, checksum/manifest, source cluster/DB names, encryption/key reference (no secrets in report), operator and drill date |
| Restore procedure | Recorded commands/automation, actual elapsed wall-clock time from restore start to application readiness, errors/retries, independent reviewer 
| Recovered data validation | Control-plane tenant list/membership checks, row counts and checksums/spot queries for sample tenant DBs, schema/permission checks, object-storage checksum for a sample object; compare to source snapshot |
| Data-loss measurement | State the recovery point reached and the last committed transaction/timestamp recovered; calculate data-loss window versus the approved RPO target. If exact measurement is impossible, record “not measured” and fail the RPO target claim; do not infer success from backup completion |
| Pass/fail criteria (proposed, to be approved with D-10) | Pass requires: restore completes without manual corruption; app starts/tenant list correct; row counts/checksums match; no cross-tenant exposure; measured RTO ≤ approved target; measured data loss ≤ approved RPO target; evidence signed by operator/reviewer. Any failed item = FAIL/NO-GO for that target |
| Cadence / retention | At least one successful current drill before public launch; repeat at an owner-approved cadence (infrastructure.md proposes quarterly) and after material backup/restore changes; retain report per approved retention |
| Limitations to record | Age/size of data, cluster topology, single-region/HA status, excluded objects/secrets, known restore gaps, actual measured values vs targets, residual risk/owner |

**Implementation impact and effort differences:** [Assumption] plan W3-3 + W3-4 = 9 engineering-days includes backup automation/current drill and monitoring baseline; the A pilot target fits this, subject to actual managed PITR availability. B (99.9% HA/failover) likely adds roughly 5–10 engineering-days and infrastructure cost; C is not MVP. Formal incident/on-call runbooks/tabletop may add 1–3 days. Backup tests in CI and drill evidence are required, not optional.

**Reversibility and migration cost:** SLA targets and alert thresholds are reversible, but backup retention/encryption/key changes and data-residency/HA choices have migration/legal cost. Moving from A to B is an infrastructure evolution; B to C is a major architecture change. Use standard PostgreSQL dumps + S3 APIs to preserve portability. Do not make a contractual SLA promise without measured evidence and funded operations.

**Recommendation and justification:** [Recommendation — target objectives, not guarantees] **Option A for the first public launch: target 99.5% monthly availability; encrypted daily backups plus PITR/WAL where selected managed PostgreSQL supports it; target RPO ≤5 minutes if measurable (otherwise state 24h honestly, not a 5-minute claim); target RTO <1 hour; at least one current, independently reviewed restore drill with the evidence/pass-fail table above; basic monitoring/alerting; named on-call/escalation; path to 99.9% after measured stability.** This mirrors infrastructure.md’s proposed objectives but treats them as targets to prove. If the Product Owner contracts an SLA or customer guarantee, the exact target, staffing, funding and measured evidence must be separately approved; no 99.9% or uptime commitment is made by this packet.

**Explicit Product Owner approval required:** Approve initial SLA/availability commitment (or explicit no-SLA pilot posture), RPO/RTO target objectives and backup retention/offsite policy, restore cadence and evidence owner, monitoring/alerting stack and on-call/incident escalation owner, customer status-communication policy, budget for HA/DR, and whether 99.9% is required for launch. Approve pass/fail criteria before claiming a target is achieved.
## D-11 — Dashboard and reporting metric definitions

**Priority:** P0  
**Decision statement:** Approve exact definitions and display scope for PRD §16 dashboard/report metrics, explicitly separating **Repeat Customer Rate** from **cohort-based Customer Retention Rate**, and defining missing SMS statistics, upcoming appointments and date/range behavior.

**Why necessary:** [Fact] PRD §16 lists Today’s/Upcoming Appointments, New/Inactive Customers, Daily/Monthly Revenue, Popular Services, **Customer Retention Rate**, Cancellation Rate, Employee Performance and SMS Statistics; reports must support configurable date ranges. [Implementation evidence] `apps/api/src/tenant/reports/reports.types.ts`, `reports.controller.ts` and `docs/architecture/api-design.md` §11 define current dashboard/revenue/appointment/customer/employee/service metrics; current customer metrics include `totals.returningCustomers` (strict definition) and `customersWithCompletedAppointments`. [Documented definition] `api-design.md` §11 says returning requires a completed appointment in the range and at least one completed appointment plus `created_at` before the range; `customersWithCompletedAppointments` is distinct live customers with completed appointments in the range. No named cohort-retention metric exists; no SMS statistics read model was found; `api-design.md` says there is no `upcoming` field in appointment reports. PRD compliance states only a basic M1 dashboard; missing metrics must be explicitly scoped rather than assumed.

**Available options:**
- **A — Existing definitions + explicit Repeat Customer Rate + separate cohort retention if required:** retain documented appointment/customer/employee/service definitions; label the existing ratio **Repeat Customer Rate**; separately define and (only if approved) implement a cohort-based **Customer Retention Rate**; add upcoming/SMS/inactive metrics with approved formulas; exact seeded tests.
- **B — Minimal repeat-only dashboard:** display only existing metrics (including Repeat Customer Rate clearly labeled); explicitly waive PRD §16’s “Customer Retention Rate” (and any other missing metric) rather than mislabel repeat rate; lower scope/PRD gap.
- **C — Expanded analytics/reporting suite:** cohort retention plus advanced employee/service dimensions, exports, warehouse; Phase 2/advanced analytics, not MVP.
- **D — Let each UI compute metrics ad hoc:** rejected; inconsistent numbers and unverifiable definitions.

**Repeat Customer Rate — precise definition for the current proposed formula:**
- **Label:** **Repeat Customer Rate** (not Customer Retention Rate).
- **Numerator:** `returningCustomers` = live customers (`deleted_at IS NULL`) with at least one current-status `completed` appointment whose `starts_at` is in the requested range, **and** at least one completed appointment before the range start, **and** `created_at` before the range start. Canceled/no-show/pending prior visits do not qualify.
- **Denominator:** `customersWithCompletedAppointments` = distinct live customers with at least one non-soft-deleted current-status `completed` appointment whose `starts_at` is in the requested range. It is not derived from sessions or `customers.total_visits`.
- **Date window:** both numerator and denominator use the same requested report interval, converted with the report timezone/calendar; prior-visit qualification is relative to the interval start.
- **Value/zero handling:** `returningCustomers / customersWithCompletedAppointments` for the range; if denominator is zero, display `N/A`/null, not 0%. **Limitations:** it is a within-range repeat-activity ratio, not cohort retention: denominator includes new customers acquired in the range, numerator excludes customers without a prior completed appointment, shorter ranges can lower/raise the result, canceled/no-show/pending are excluded, duplicate customer rows are counted independently, and no follow-up observation window exists. It cannot answer whether a cohort returned over time.

**Cohort-based Customer Retention Rate — separate definition (if actual retention is required):**
- **Cohort:** live customer cohort defined by first-ever current-status completed appointment occurring in a cohort period (proposed: calendar month; service/employee dimensions optional only if owner approves). Cohort size = distinct live customers with their first completed appointment in that cohort period.
- **Retention at N days:** among the cohort, count customers with at least one additional current-status `completed` appointment after the first appointment and on or before `first_completed_at + N days`; `CohortRetentionRate(N) = retained_customers / cohort_size`. Report separately per cohort and N (proposed launch N = 90 days; a 30-day view may be added if approved); do not report immature cohorts whose N-day observation window has not elapsed. Canceled/no-show/pending do not count; distinct customers only; soft-deleted customers excluded. This requires a separate historical/cohort query/read model (not the existing returning/total ratio).
- **Limitations:** needs sufficient history/observation maturity, small cohorts produce unstable percentages, first-appointment definition depends on complete historical appointment data, and cohort/service/employee cuts need explicit privacy/aggregation rules. Actual retention must not be presented as interchangeable with Repeat Customer Rate.
- **If owner retains only the current formula:** label it Repeat Customer Rate and record the PRD §16 “Customer Retention Rate” gap; do not rename it retention or use it to claim criterion 16’s retention requirement. Cohort metric is a separate approved addition.

**Technical and architectural consequences:** A/B require tenant-scoped report queries, date-range/timezone/Jalali conversion, permission gating and exact seeded tests; cohort retention additionally needs first-appointment state, observation-window logic and maturity handling, but not a warehouse at MVP. Upcoming appointments requires an explicit “now + window” definition and timezone consistency; inactive customers requires a cutoff definition (current stored `status` vs computed inactivity; do not conflate without approval). SMS statistics depend on W2-2 message status data, but historical aggregate definitions must be agreed even while dispatch is disabled. Ad-hoc UI calculations (D) are rejected.

**Security, privacy and tenant-isolation implications:** Reports must be tenant-scoped and permission-gated (`report:read`, existing financial visibility/redaction); aggregate-only, no customer PII or identifiable cohorts, no phone/message bodies. Cohort rows/counts with small cells may need minimum cohort suppression if exposed; no cross-tenant cache/query leak; parameterized SQL and schema-ready queries. Financial values respect permissions; duplicate customer rows remain independent per current definitions. SMS statistics aggregate only; no secrets/Melipayamak credentials.

**Cost and operational implications:** Repeat/extended metrics add query complexity but no new infrastructure; cohort retention adds query/testing and possible index/history work. SMS statistics need maintained message/delivery data (W2-2). B lowers effort but creates a product/PRD gap; C high cost (warehouse/ETL) and not justified at MVP; D creates trust/support cost. [Assumption] no data warehouse is needed for MVP; retention formulas should be documented and versioned.

**Dependencies and affected MVP acceptance criteria:** D-11 affects W1-4 and criterion 16; D-04/W2-2 for live SMS statistics; D-12 for appointment status semantics and inactive/upcoming definitions; D-06 for privacy/retention interactions. D-11 must be approved before W1-4 acceptance/tests; cohort retention may require additional data/test fixtures.

**Implementation impact and effort differences:** [Assumption] plan W1-4 baseline 5 engineering-days covers current reports/UI plus agreed Phase-1 metrics. Repeat Customer Rate uses existing fields and is expected within that baseline; cohort-based Customer Retention Rate adds roughly 1–3 engineering-days for cohort query/maturity/tests/UI (depending on required dimensions); SMS statistics may add 1–2 days if new aggregates/indexes are needed. Option B reduces scope but leaves an explicit PRD §16 gap; C is a separate Phase-2 analytics program.

**Reversibility and migration cost:** Metric formulas can change but historical reports lose comparability; version/document effective definitions. Repeat rate and cohort retention should be separate fields/labels so one can be added/changed without relabeling the other. Avoid persisting unversioned derived metrics; compute from source where feasible. Changing cohort period/retention N requires recomputation/communication, not data deletion.

**Recommendation and justification:** [Recommendation] **Implement and label the current formula as Repeat Customer Rate using the exact numerator/denominator/range/limitations above; do not call it Customer Retention Rate. If PRD §16’s “Customer Retention Rate” is required at MVP, implement the separate cohort-based metric (recommended initial 90-day retention on monthly first-completed-appointment cohorts) with immature cohorts shown as N/A; otherwise record an explicit PRD §16 retention gap and use Repeat Customer Rate as a clearly labeled proxy, not retention.** Also add upcoming appointments (proposed “today + next 7 days” window, owner approval) and SMS statistics with approved definitions; define inactive cutoff (current stored status or proposed 90-day configurable rule) and document every formula/version in `api-design.md` with exact seeded tests. This preserves the existing documented metrics without conflating two different concepts.

**Explicit Product Owner approval required:** Approve the Repeat Customer Rate label/formula/range/limitations, whether cohort-based Customer Retention Rate is in MVP (and cohort period/N), whether a repeat-rate-only PRD §16 waiver is accepted, upcoming window, SMS statistic definitions, inactive cutoff, date/Jalali/timezone behavior, dashboard vs report placement, permission/financial rules, and every metric/retention deferral. No metric definition is approved by this packet.
## D-12 — Appointment MVP scope

**Priority:** P0  
**Decision statement:** Approve which PRD §9 appointment capabilities are mandatory for MVP launch (day/week/month views, statuses, services, working hours/breaks/holidays, employee availability, recurrence, **waiting list**, deposits/conflicts), and explicitly accept or reject the PRD §9/criterion 10 compliance consequence of any deferral.

**Why necessary:** [Fact] PRD §9 explicitly includes **waiting lists** in Appointment Management, alongside daily/weekly/monthly views; create/update/reschedule/cancel/confirm/check-in/complete/no-show; seven statuses; multiple services, employee assignment, duration, preparation/cleanup buffers, working hours, employee availability, break times, holidays, recurring appointments, deposits and backend concurrent conflict detection. [Implementation evidence] `apps/web/components/appointments/appointment-calendar.tsx` has only `day | week`; core APIs/status transitions/conflict constraints exist (`apps/api/src/tenant/business/appointments.service.ts`, `appointments.controller.ts`, M1.5 tests). `packages/db-tenant/prisma/schema.prisma` has `AppointmentRecurrence` and a `workingHours` JSON setting; no waitlist, break-time or holiday implementation was found in `apps/api/src/tenant/business/appointments.service.ts`. [Fact] `docs/architecture/testing-strategy.md` §15.1 maps `appointments/waitlist.spec.ts`; PRD §26 criterion 10 says “Appointments can be managed”; approved plan W1-6 baseline is 8 days for month view/approved breaks-holidays/recurrence and leaves waiting list pending owner decision.

**Available options:**
- **A — Full PRD §9 appointment scope including waiting list (recommended for strict PRD/20/20 compliance):** day/week/month, all seven statuses/operations, multi-service/buffers/conflicts, working hours/employee availability, breaks/holidays, recurring appointments, waiting-list data/API/UI/notification/conversion behavior, and recorded deposits (no online gateway). Criterion 10 can be fully verified against PRD §9, subject to complete browser/API evidence.
- **B — Defer waiting list only:** A except waiting-list feature is deferred to a separately approved P1/post-launch increment. **PRD §9 is then not fully met; criterion 10 must be recorded as PARTIAL/exception—not VERIFIED—and cannot satisfy the 20/20 MVP release gate without a written Product Owner-approved PRD/criterion/acceptance deviation.** The testing-strategy §15.1 waitlist test remains unimplemented/unverified. This is a product/acceptance waiver, not a silent scope reduction.
- **C — Core only (day/week, existing APIs):** fastest but criterion 10 remains PARTIAL; month/breaks/holidays/recurrence/waitlist gaps remain; not full PRD §9.
- **D — Core + month only, defer breaks/holidays/recurrence/waitlist:** patches visible gaps but still partial §9; criterion 10 partial.

**Technical and architectural consequences:** A requires month-range API/UI, explicit break/holiday availability inputs, recurrence expansion using existing `AppointmentRecurrence` and GiST conflict constraint, and waiting-list schema/API/UI/queue/conversion/notification state plus tests; no change to occupied interval authority. B reduces the waiting-list data/notification surface but leaves PRD §9 and testing-strategy §15.1 incomplete and requires an explicit acceptance exception; C has no new schema but leaves additional §9 gaps; D covers month only. All options must preserve priority/status transitions, ETag concurrency, timezone/Jalali day boundaries and tenant isolation. Deposits exist as recorded payments; online deposits require D-07.

**Security, privacy and tenant-isolation implications:** Appointment visibility is limited by employee scope/permissions; a waiting list contains customer data and must be tenant-scoped, consented/minimized, retained per D-06 and audited. Waiting-list notifications must respect SMS/email consent and D-04/D-14 channels. Deposits follow payment permissions and no card data (D-07); recurrence expansion must not create cross-tenant/employee overlap or duplicate appointments; breaks/holidays must not allow conflict bypass. All new APIs require permission matrix and audit; error messages must not reveal other customers’ appointments.

**Cost and operational implications:** A adds waiting-list build/operations cost (schema/API/UI/tests, notifications, stale-entry/conversion/cleanup, support) and uses existing appointment infrastructure; B lowers immediate engineering but creates an explicit PRD §9/acceptance gap and release-gate issue; C/D increase product/support gaps. Deposits are recorded; online deposit collection needs D-07. Break/holiday data per tenant increases settings/UI support. No external vendor for appointments.

**Dependencies and affected MVP acceptance criteria:** D-12 controls W1-6, criterion 10 and existing criterion 11 conflict guarantee; D-07 for online deposits; D-08/D-11 for mobile/appointment metrics; D-06 for waiting-list/customer data retention; D-15 for tenant retirement; testing-strategy §15.1 recurrence/waitlist tests. D-11 appointment/upcoming metrics depend on D-12 statuses/window. **If waiting list is deferred, criterion 10 remains partial and the 20/20 release gate is not met without an explicit written exception.**

**Implementation impact and effort differences:** [Assumption] approved plan W1-6 baseline is 8 engineering-days for month view, approved breaks/holidays and recurrence/UI with tests; **Option A waiting list adds roughly 3–4+ engineering-days** (schema/API/UI/tests/notification/operational handling), bringing W1-6 to roughly 11–12 days and the plan total from 131.5 to roughly 134.5–135.5 days if approved; this is outside the current plan baseline and requires estimate/plan approval. Option B saves that implementation effort but does not satisfy criterion 10/PRD §9. Option C/D reduce effort further while increasing the compliance gap. D-12 must be decided before W1-6 scope freeze.

**Reversibility and migration cost:** Adding month/breaks/holidays is reversible/progressive; recurrence expansion and waitlist require schema/migration and data cleanup, moderate migration cost. Removing waitlist later would delete queued customer interest data; design retention/export (D-06) and audit. Changing conflict semantics is high risk; keep GiST exclusion constraints and test rollback. Appointment data should remain portable. If B is selected, adding waitlist later is a new feature/PRD-closure work package; previously issued “criterion 10 verified” evidence would have to be corrected.

**Recommendation and justification:** [Recommendation] **Option A — include waiting-list support in the MVP appointment scope alongside day/week/month, all existing statuses/operations, working hours/employee availability, breaks/holidays, recurring appointments and backend conflict protection; keep deposits as recorded payments (no online gateway).** Waiting lists are explicitly listed in PRD §9, mapped by testing-strategy §15.1 and required for an honest full PRD §9/criterion 10 claim. This aligns with the 20/20 MVP acceptance gate; the added estimated 3–4+ days must be approved as a scope/estimate change. If the Product Owner chooses B (defer waiting list), they must explicitly accept that **criterion 10 is PARTIAL and the release gate/20/20 result is not satisfied unless a written PRD/criterion exception is approved**; the decision packet, acceptance matrix and final report must record that gap—not mark the whole appointment-management criterion complete.

**Explicit Product Owner approval required:** Choose A/B/C/D; approve whether waiting list is in MVP; if B, sign a written PRD §9/criterion 10/20/20-gate exception and record its acceptance-evidence consequence; approve month/breaks/holidays/recurrence scope, deposit/online-payment scope, employee-availability rules, and the D-12 estimate/plan adjustment if A. Confirm test/acceptance mapping (including `appointments/waitlist.spec.ts` or explicit documented absence) before W1-6.

## D-13 — Receipt and expense fields

**Priority:** P1  
**Decision statement:** Approve the minimum receipt, expense and debt presentation fields for MVP, including whether formal tax/invoice numbering is required at launch.

**Why necessary:** [Fact] PRD §14 requires income/expense records, payments, deposits, customer debts, discounts, payment methods, receipts, daily/monthly/annual reports; it says the MVP is basic financial tracking, not full accounting. [Implementation evidence] `apps/api/src/tenant/business/expenses.service.ts` and `expenses.controller.ts` implement `category`, `amount`, `description`, `spentAt`, `receiptKey` (tenant-scoped object key), with `expense:manage` writes; `apps/web/app/(app)/expenses/page.tsx` is a `ComingSoon` placeholder. `packages/db-tenant/prisma/schema.prisma` `Payment` records amount/method/status/reference/paidAt/refund fields; no dedicated receipt-number/tax-invoice model was found. [Fact] `docs/architecture/api-design.md` §21 defines expense API and permissions.

**Available options:**
- **A — Minimal operational receipts/expenses:** expose existing expense fields/API/UI, attachment (`receiptKey`), payment method/reference/notes, derived payment receipt view (print/download), customer debt view from existing payment/session totals; no tax invoice/numbering/discount ledger extension; recommended MVP.
- **B — Formal receipt/invoice fields:** add receipt/invoice number, seller/buyer tax identifiers, tax breakdown, discount fields, immutable numbering and void/credit-note flow; requires legal/tax approval and schema/UI.
- **C — Full accounting integration:** journals, double-entry, tax reporting, gateway; out of MVP/PRD scope.
- **D — No new UI/fields:** leave expenses ComingSoon and rely on payments only; PRD §14/plan W1-8 incomplete.

**Technical and architectural consequences:** A exposes existing fields/UI and receiptKey with safe signed/private object access; payment receipts can be generated from Payment records without new ledger; debt must use authoritative payment/session accounting; no change to payment semantics. B requires schema/migration, numbering invariants (uniqueness/sequence/immutability), legal tax calculation, permissions/audit, template/print, and likely retention/export implications; C is explicitly outside PRD §14. D leaves a user-visible gap and no expense UI.

**Security, privacy and tenant-isolation implications:** Receipts expose customer/payment data: enforce tenant scoping, fracturing print routes, redact internal keys/secrets, audit download/access, ensure tenant B cannot read tenant A receiptKey (expense service already validates tenant-scoped key). `receiptKey` and object storage must remain private/signed; no raw storage paths in public logs. Tax identifiers/national IDs are sensitive (encrypted/least privilege if B). Payment permissions and `report:read`/`expense:manage` split must be preserved.

**Cost and operational implications:** A is incremental UI/API work and avoids tax/accounting liability; B adds legal/tax consulting, numbering operations, support for corrections/voids and compliance risk; C high cost. Receipt printing/download creates support and storage cost. [Assumption] current customers need basic proof of payment, not a certified tax invoice at MVP launch.

**Dependencies and affected MVP acceptance criteria:** D-07 (gateway/tax), D-05 (billing), D-10/D-06 (retention/backups), W1-8; criterion 13 (basic payment recording already VERIFIED) and PRD §14 completeness; plan W1-8 is P1. D-13 affects report/receipt fields but not criterion 16 core metrics.

**Implementation impact and effort differences:** [Assumption] plan W1-8 baseline 5 engineering-days covers expenses UI/API wiring, receipts/debt views and tests using existing fields; Option B formal tax/invoice/numbering likely adds 3–5+ days plus legal/tax review/migrations; C is out of scope; D saves effort but leaves PRD §14 UI gap. Payment receipt generation should reuse existing accounting, not create a second ledger.

**Reversibility and migration cost:** A→B can add fields/numbering later, but historical receipts may require backfill/numbering policy and tax treatment; B→A removing tax fields is legally/support risky. Keep payment/expense records provider-neutral and auditable. ReceiptKey object migration/lifecycle must follow D-06 retention.

**Recommendation and justification:** [Recommendation] **Option A — MVP uses the existing expense fields and receiptKey attachment, adds expense UI, a derived printable/downloadable payment receipt with customer/payment/amount/method/date/reference and business identity, and a customer debt view; no formal tax invoice numbering or new ledger unless the Product Owner confirms a legal requirement in D-13.** This fulfills the PRD’s basic financial tracking and avoids premature accounting scope; if tax invoices are legally required at launch, choose B and authorize the additional legal/migration work.

**Explicit Product Owner approval required:** Receipt content/layout/business identity, expense fields and whether receiptKey attachment is enough, debt calculation/display rules, payment method list, discount handling, whether formal numbered tax invoices are required (B), print/download policy, and D-13 deferral approval if A.

## D-14 — Email-only, phone-only, or dual-channel registration, verification and recovery

**Priority:** P0  
**Decision statement:** Explicitly choose the required registration/identity-verification channel(s), whether email and phone are both mandatory, and the password-recovery channel(s); authorize any resulting contract/test change.

**Why necessary:** [Fact] PRD §4 says “Email and/or phone-based registration” and requires password recovery. [Fact] `docs/architecture/testing-strategy.md` §7.1 journey 1 says “Sign up → verify phone → land on dashboard.” [Implementation evidence] current `registration.service.ts` creates `email_verify` tokens and `verify-email`; `users.email_verified_at` exists; `ownerPhone` is optional input; no phone verification/OTP flow was found. `apps/web/components/auth/verify-email-view.tsx` verifies email; current tests are email-based. [Fact] approved plan Revision 2 D-14 leaves the choice unresolved and requires current auth contracts/tests to remain unchanged until explicit approval.

**Available options:**
- **A — Email-only:** email is required and verified; phone remains optional profile/contact data; password recovery by email. Preserves current contract/tests (with real email provider D-03); fastest/lowest new scope.
- **B — Phone-only:** phone is required/verified by OTP via selected Melipayamak (D-04); email becomes optional contact or not used for verification; password recovery by phone/OTP. Requires new schema/API/UI/tests/rate limits and migration of current email-verification contract; depends on D-04 readiness and SMS cost.
- **C — Both mandatory:** both email and phone verification required before active access; recovery channel chosen explicitly (email, phone, or both); both providers and tests; highest friction/cost/complexity.
- **D — Either channel (user chooses one) / dual optional:** owner approves a user choice or optional second channel; contract/UI/state machine more complex than A or B and must define recovery/fallback when one channel is unavailable.

**Technical and architectural consequences:** A fits current service/controller/UI and existing tests; only real mail adapter/config is required (D-03). B requires phone OTP token/attempt storage/locks/rate limits, a new verification endpoint/UI, possibly email field nullable/optional, SMS provider wiring and recovery flow; current email verification tests must be migrated only under explicit owner authorization. C requires both state machines, ordering/fallback/recovery rules, dual provider operations and more tests; risk of users locked out if one channel fails. D requires channel-selection state, recovery fallback and stronger anti-enumeration; not simpler than C. Login identifier (email/phone) and tenant membership must remain consistent with authentication architecture; no silent change to existing `/register`, `/verify-email` or recovery semantics.

**Security, privacy and tenant-isolation implications:** Verification must be single-use, expiring, rate-limited and enumeration-safe; OTP/SMS is subject to SIM-swap/phishing and provider cost/abuse; phone numbers are personal data and need consent/retention (D-06). Email tokens must not leak in logs/referrers; phone OTP must not appear in logs; notifications must not disclose tenant/customer info. Recovery must revoke/rotate sessions per existing contract; no account takeover via alternate channel. Tenant/user identity mapping must remain durable; alternate channel must not allow account merge across tenants.

**Cost and operational implications:** A needs real email provider/cost only (D-03); B adds Melipayamak per-message cost, credit/sender controls (D-04), OTP abuse/rate limits, support for undelivered SMS and phone-number changes; C adds both costs and support burden; D adds complexity with uncertain conversion. SMS real dispatch is currently disabled and operationally unproven; email is also unimplemented, so A still requires D-03. Marketing SMS is excluded regardless.

**Dependencies and affected MVP acceptance criteria:** D-14 controls W2-1/W2-4 and criterion 1; D-03 for email paths, D-04/W2-2 for phone OTP, D-06 for consent/data retention, D-02 for links/domain, D-09/D-10 security/ops; testing-strategy §7.1/A§15 row 1 must be reconciled. `registration.service.ts`/`registration.controller.ts`, verification UI and `e2e` auth tests are affected.

**Implementation impact and effort differences:** [Assumption] plan W2-1 base is 5 engineering-days for email-contract path (real email adapter/config + browser register/recovery); B or C adds a contingent **+4–6 engineering-days** for phone OTP/dual channel and tests, plus W2-2 SMS availability; A avoids that. D may add similar or more due to optional-channel state/recovery policy. These estimates are not authorized until D-14 is chosen; current tests must not be silently edited.

**Reversibility and migration cost:** A→B/C requires schema/API/UI changes and user migration; if current email-verified users exist, changing required channels needs grandfathering/migration. B/C→A may require removing/optionalizing phone verification and updating recovery; users may rely on phone. Data migration must preserve user identity/uniqueness and tenant membership. Email/phone tokens can coexist, but policy and tests must define recovery priority; plan migrations with dual-read/feature gating and rollback where possible.

**Recommendation and justification:** [Recommendation] **Option A — email-only verification and email password recovery for the first MVP launch; keep phone as optional contact data and do not implement phone OTP until a later explicit increment.** Justification: PRD §4 permits “email and/or phone”; current code/tests are email-based; this preserves existing auth contracts, avoids coupling onboarding to Melipayamak/SMS cost and the currently disabled real SMS gate, and minimizes security/operational surface. If the Product Owner prioritizes phone-first onboarding, choose B and explicitly authorize the required contract/test migration and W2-2 readiness; C/D should be chosen only with a clear product justification and additional scope. The testing-strategy phone-verification journey must be updated to the approved channel after decision, not silently ignored.

**Explicit Product Owner approval required:** Choose A/B/C/D; verification channel(s) and mandatory/optional rule; password-recovery channel(s); approve any change to existing email-verification contracts/tests; if B/C/D, approve Melipayamak use for OTP, SMS budget/credit limits, phone-number handling, and migration/rollback plan; confirm testing-strategy §7.1 journey update.

## D-15 — Tenant deletion, lifecycle retirement, retention and purge policy

**Priority:** P0  
**Decision statement:** Define the tenant deletion/lifecycle retirement states, confirmation/authorization process, grace/retention period, data/backup deletion rules and purge ownership; decide whether any physical delete occurs at MVP launch.

**Why necessary:** [Fact] PRD §3 says tenant deletion must require a controlled lifecycle process; PRD §17 includes Tenant Suspension/Provisioning/Management. [Implementation evidence] control schema `TenantStatus` includes `deleting` and `deleted`, `Tenant.purgeAfter` exists; `tenant-lifecycle.service.ts` implements suspend/reactivate; `tenant-admin.controller.ts` exposes list/detail/create/provisioning/retry, and no delete/retire endpoint or purge job was found. Approved plan W1-5 adds create/suspend/reactivate/delete/lifecycle retirement and requires a controlled audited lifecycle rather than unrestricted physical delete; testing-strategy §15 row 17 expects create/suspend/reactivate/delete.

**Available options:**
- **A — Soft retire with grace, then policy-based purge:** explicit `retire/delete` action after confirmation/authorization; immediately disable tenant access and suspend/revoke refresh sessions; mark `deleting`, set `purgeAfter` (proposed default 30 days, subject to D-06/D-15); allow reactivation before purge; at/after grace, purge/anonymize per D-06; backup retention per D-10; audit every step. Recommended.
- **B — Immediate physical deletion after confirmation:** destroys tenant DB/objects/credentials quickly; high risk/backup/copy leakage/irreversible; not recommended.
- **C — Suspend-only; defer delete until post-launch:** safer implementation but criterion 17/PRD §17 delete expectation remains incomplete and tenants cannot be retired.
- **D — Automated policy purge without human confirmation:** not acceptable for destructive tenant lifecycle; only after an explicit approved policy and audit/approval workflow.

**Technical and architectural consequences:** A requires lifecycle state machine in `tenant-lifecycle.service.ts`/new retire controller, `purgeAfter` enforcement, revocation of sessions/refresh tokens, database connection/credential invalidation, object-storage lifecycle, a background retention/purge job, reactivation-before-purge, audit and maybe export-before-delete (D-16); D-06 supplies retention classes and D-10 backup retention. B requires same destructive mechanisms plus immediate object/DB drop and cannot support recovery/grace; C requires no new destructive path but leaves state/metadata unclear; D requires strong policy automation/backups and is high risk.

**Security, privacy and tenant-isolation implications:** Deletion must be platform-only, MFA/authorization checked, reason/confirmation recorded, and cannot be triggered by a tenant user; tenant IDs/DB names must be scoped to exact target and verified before destructive action. Revoke sessions/refresh tokens and tenant API keys; prevent suspended/deleting tenants from public booking/login; ensure no cross-tenant database drop due shortId/DB name errors. Audit retention/backups must not retain identifiable data indefinitely; legal holds/DSAR (D-16) may pause purge. Deletion must not delete platform audit logs required for security/legal; define legal retention and tamper protection.

**Cost and operational implications:** A needs background job/storage lifecycle/monitoring/on-call for purge failures, and storage retained during grace costs; B saves storage quickly but risks data loss/incident/support; C low code but operational/legal gap; D automation cost plus high-impact failure risk. Purge ownership/escalation and backup expiration must be funded; deletion requests may require customer/legal notice. [Assumption] 30-day grace is a proposed default, not a legal determination; D-06/legal may set different periods.

**Dependencies and affected MVP acceptance criteria:** D-06 (retention/deletion policy), D-16 (export-before-delete/DSAR), D-10 (backup retention), D-01/D-02 (infrastructure/storage), D-09 (audit/support), D-04 (SMS data), W1-5/W2-3/W3-3; criteria 17, 18, 20 and PRD §3/§17/§19/§20. Current suspend/reactivate tests exist; delete/retire tests are missing.

**Implementation impact and effort differences:** [Assumption] plan W1-5 baseline 8 engineering-days after C-03 includes lifecycle route/UI and retirement safeguards; W2-3 adds retention/purge policy implementation and W3-3 backup retention. If robust automated purge across DB/objects/backups/credentials with legal holds/restore is required, add roughly 2–4 days; immediate physical delete (B) is not recommended and may reduce initial code but increase risk. Suspend-only C avoids new death path but fails delete acceptance.

**Reversibility and migration cost:** Soft retire is reversible before purge (reactivate); after purge, irreversible. Design state transitions and audit so accidental retirement can be reversed in grace. Changing retention/backup deletion policy after data is purged cannot be undone; legal hold needs snapshot/export policy. Tenant `deleting/deleted` enum/purgeAfter fields already exist, reducing schema migration risk; test migration/rollback.

**Recommendation and justification:** [Recommendation] **Option A — implement audited soft retirement: explicit platform confirmation/authorization/MFA + reason, immediate access/session revocation, `deleting` state with a configurable grace period (proposed 30 days, subject to D-06/legal), reactivation before purge, then policy-based purge of tenant data and object storage with backup retention per D-10; no unrestricted physical delete endpoint.** This satisfies PRD §3/§17 and criterion 17 safely, uses existing `TenantStatus`/`purgeAfter`, and gives a recovery window. If the Product Owner chooses C, record the criterion 17/PRD §17 gap; B/D are not recommended for public launch.

**Explicit Product Owner approval required:** Approve retirement states/flow, confirmation/authorization/MFA/reason requirements, grace/retention period, purge scope (tenant DB, objects, secrets, backups), reactivation rules, data/audit retention exceptions, legal hold/DSAR interplay, and purge job ownership/alerts; approve D-06/D-16 linkage.

## D-16 — CRM operational export versus privacy data-subject export

**Priority:** P0  
**Decision statement:** Define two distinct export policies — operational CRM export for business use and privacy data-subject/legal export — and authorize one shared export engine with separate policy/authorization layers.

**Why necessary:** [Fact] PRD §6 includes import/export customer data; PRD §20 requires customer data export/deletion workflows and privacy consent records. [Implementation evidence] `apps/api/src/tenant/business/customers-import.controller.ts` and service implement import preview/commit; no customer export controller/service was found. [Implementation evidence] tenant schema contains customer/profile data, custom values, sessions, appointments, payments, notes, consents and photos; `docs/architecture/testing-strategy.md` §16 lists `support/no-export.spec.ts` and support export prohibition. Approved plan Revision 2 D-16 separates W1-2 CRM export from W2-3 privacy export and requires shared `CustomerExportService` if appropriate. `docs/architecture/adr/ADR-014-support-readonly-role.md` establishes no support export.

**Available options:**
- **A — Shared export engine with two distinct policies/routes:** `CustomerExportService` handles format/streaming/limits/audit mechanics; CRM policy (authenticated owner/manager business purpose) and privacy policy (verified data-subject/legal request, legal basis, broader approved data classes) are separate APIs/permissions/audit; recommended.
- **B — Two independent exporters:** duplicate CSV/streaming/audit logic and risk inconsistent privacy/filtering; higher maintenance/security risk; not recommended.
- **C — CRM export only in MVP; privacy export deferred:** reduces scope but leaves PRD §20/DSAR and W2-3 incomplete; privacy deletion/export workflows not launch-ready.
- **D — Privacy export only; no CRM export:** leaves PRD §6 business export incomplete and makes operational migration/reporting harder; not recommended.

**Technical and architectural consequences:** A uses one bounded streaming engine (column allowlist, filters/date, row/byte caps, Persian-safe UTF-8, CSV injection protection, tenant/customer scoping, ephemeral artifact storage/expiry, audit) with policy interfaces: CRM policy uses normal `customer:*` authorization and approved operational columns; privacy policy uses a privacy-request/identity-verification workflow, legal basis, data-class allowlist and broader audit/retention. W2-3 calls engine with privacy policy; W1-2 calls CRM policy; no policy/authorization sharing. B duplicates risk; C/D create product/legal gaps. Export artifacts require storage lifecycle and access control (private bucket, signed short-lived download).

**Security, privacy and tenant-isolation implications:** Exports are bulk PII egress: enforce tenant isolation (tenant/customer query predicates + DB role), strict authorization, identity verification for privacy requests, audit actor/requester/purpose/columns/rows/file hash/expiry, no support path, no raw object keys/secrets, CSRF/rate limits, formula injection protection, encrypted/private storage and deletion/expiry per D-06. CRM export must not expose photos/notes/audit/security fields unless D-16 explicitly approves; privacy export data classes must be owner/legal approved. Export failures must not leak partial data to another tenant/user. Retention/deletion must cover export copies (and backups per D-10).

**Cost and operational implications:** Shared engine reduces duplicate development and audit complexity; each export needs storage/compute and retention/cleanup. Privacy request identity verification/manual review may require support/legal workflow; CRM export may be self-service. Audit/retention storage and access reviews add ops cost. [Assumption] export volume is low but privacy requests must be timely; no pricing independent of D-01 storage.

**Dependencies and affected MVP acceptance criteria:** D-06 (privacy/retention), D-15 (tenant retirement/DSAR), D-09 (support no-export), D-10 (backup retention), D-11 (report exports separately if needed), W1-2/W2-3; PRD §6/§20, criteria 5/6 and 20; testing `support/no-export.spec.ts`, privacy export tests. D-16 must be decided before W1-2/W2-3 export acceptance.

**Implementation impact and effort differences:** [Assumption] plan W1-2 = 6 days and W2-3 = 10 days; shared engine keeps baseline if policy/data classes are approved early. Independent exporters B likely add roughly 3–5 days of duplicate engineering and higher audit risk; C could remove some W2-3 export work but leaves privacy/DSAR gap and may not satisfy PRD §20/release; D removes W1-2 export work but leaves PRD §6 gap. Exact data-class complexity (photos/notes/audit) may add 1–3 days within W2-3.

**Reversibility and migration cost:** Export format/schema changes can be versioned; adding columns/data classes is incremental. A shared engine's policy split is maintainable; later policy changes require code/migrations, not data migration. If C/D chosen, adding the missing policy later may be easy at code level but delayed compliance/business value; avoid writing separate ad-hoc exporters now. Export artifacts are ephemeral; retention policy changes require lifecycle updates.

**Recommendation and justification:** [Recommendation] **Option A — authorize one shared `CustomerExportService` with two policy layers: CRM operational export (W1-2; owner/manager business purpose; approved CRM columns; short-lived private artifact; audit) and privacy data-subject/legal export (W2-3; identity-verified request/legal basis; broader owner/legal-approved data classes; separate route/permission/audit/retention).** Do not create duplicate exporters and do not allow support/export access. Default proposed CRM columns: customer profile/contact, custom fields, status, tags/categories, notes only if D-16 approves, no photos/audit/security; privacy export includes approved profile/session/appointment/payment/custom data and photo metadata/signed download subject to D-06/D-16; exclude internal audit/security/support secrets. Exact data classes require Product Owner/legal approval.

**Explicit Product Owner approval required:** Approve D-16 policy: CRM export columns/data classes/roles, privacy export scope (photos/notes/audit/custom fields), identity-verification method and legal basis, audit fields/retention, output format/expiry, whether support can ever assist (no export), deletion interaction with D-06/D-15, and the shared-engine architecture. Legal counsel sign-off required for privacy export scope/retention.

---

## 4. Cross-decision consistency and contradictions

| Issue / contradiction | Evidence | Resolution required |
|---|---|---|
| SMS provider documentation is stale versus approved plan | `docs/architecture/architecture-decisions.md` open decisions says “SMS provider — commercial contract pending”; `docs/architecture/system-architecture.md` §9 lists Kavenegar/SMS.ir/Ghasedak and says provider selection is open; approved plan Rev2 D-04 says **Melipayamak is final**. | Product Owner confirms Melipayamak remains final; architecture docs should be updated in a documentation-only change later (not this task). D-04 is account/sender/credit/limits/delivery reconciliation only; no provider-selection work. |
| Registration channel conflict | PRD §4 says email and/or phone; `testing-strategy.md` §7.1 journey 1 says verify phone; current code/tests use email verification (`email_verify`, `verify-email`). | D-14 explicit product-owner decision; preserve current contract/tests until approved; update testing strategy and implementation/test plan only after. |
| PWA scope conflict | PRD header/§22 says PWA; PRD §25 lists Advanced PWA in Phase 3; testing §7.1 journey 12 tests install prompt/offline shell; current web has no manifest/service worker. | D-08 explicit choice; if A/responsive-only, product-owner must approve PRD/testing deviation; if B/basic PWA, W1-7/W4-2 include install/offline shell; advanced PWA excluded. |
| Support gateway accepted architecturally but absent in implementation | ADR-014 accepted and platform support permissions/settings exist; `platform.module.ts` has no support gateway/controller; no `support_access_grants` model found. | D-09 explicit launch posture: minimum gateway (W2-5) or no-support-content waiver; do not claim support management implemented. |
| Subscription claims are not substantiated by current source | `prd-compliance.md` says “plans seeded”; current control schema has no `Plan`/`Subscription`/`Invoice` model and no billing module found. | D-05/D-07 separate pilot vs paid launch; implementation plan must not assume existing subscription backend. Verify in any future code review; document correction later. |
| Hosting/ADR and production infra differ | ADR-007 Proposed; infrastructure.md proposes production topology/RPO/RTO; current compose is dev-only with S3Mock/mock SMS; Nginx `/api/` prefix stripping does not match `/api/v1`. | D-01/D-02/D-10 decisions; W3-1/W3-2 must correct routing and deploy production config; docs are design intent, not implementation. |
| Expense/payment receipt scope is ambiguous | Expense model/API has receiptKey and fields; expense UI is ComingSoon; Payment has no dedicated receipt-number/tax invoice model; PRD §14 lists receipts and debts. | D-13 explicitly chooses minimal operational receipt vs formal tax invoice; W1-8 P1; D-07 if gateway/tax. |
| Report definitions are documented but PRD §16 set is incomplete | `api-design.md` §11 defines existing appointment/customer/employee/service metrics; API design says no `upcoming`; no SMS statistics read model; customer returning exists but no named cohort retention metric. | D-11 approves Repeat Customer Rate vs cohort Customer Retention Rate, missing metric definitions/windows; exact seeded tests; criterion 16 remains partial until implemented. |
| Appointment waiting-list deferral vs PRD §9/§26 criterion 10 | PRD §9 explicitly lists waiting lists; testing-strategy §15.1 maps `appointments/waitlist.spec.ts`; no waitlist implementation found; plan W1-6 baseline defers it pending D-12. | D-12 explicit decision: include waiting list for full criterion 10, or record criterion 10 PARTIAL and a written PRD/acceptance/20-20-gate exception; never mark the whole criterion complete while waitlist is deferred. |
| Deletion/retention model vs implementation gap | TenantStatus includes deleting/deleted and purgeAfter, but no delete/purge endpoint/service found; ConsentRecord exists, no privacy delete/retention job found. | D-15/D-06 approve policy; W1-5/W2-3 implementation; do not mark lifecycle/retention complete based on schema alone. |
| CRM export vs privacy export overlap | PRD §6 export and PRD §20 data export; only import implemented; plan W1-2/W2-3 could duplicate. | D-16 shared engine/two policies; owner/legal decision; no duplicate exporter. |
| Support/guest access and export restrictions | ADR-014 says no export; testing strategy lists `support/no-export.spec.ts`; no support gateway implementation. | D-09/B must include no-export and masked views; D-16 must not add support route; security gate maps ADR-014 tests. |

### 4.1 Missing information (must be supplied, not invented)

- Actual brand/domain, DNS provider/ownership, TLS account and public URLs (D-02).
- Hosting provider contract/region, budget, legal data-residency advice and tax/backup-retention requirements (D-01/D-06/D-10).
- Email vendor/contract/sender address and domain authentication records (D-03).
- Melipayamak account readiness, sender line(s), pricing/credit limits, dispatch caps and delivery endpoint (D-04).
- Commercial model/tier limits/Q8 free-tier customer limit and tax treatment (D-05/D-07/D-13).
- Privacy/consent wording, retention durations, deletion/anonymization policy, legal hold and DPA terms (D-06/D-15/D-16).
- Exact metric formulas/windows and whether basic dashboard subset is acceptable (D-11).
- Appointment launch subset (month/breaks/holidays/recurrence/waitlist) (D-12).
- D-08 choice and D-14 channel choice; no default is assumed.

## 5. Wave 0 technical preparation that can proceed without waiting for answers

These are planning-only recommendations for future implementation; they do not authorize code changes now.

- **Can proceed without Product Owner decision:** W0-1 baseline/protected-state verification; W0-3 verification baseline design/CI gates for backup/M18; provider-independent tests/contracts for existing mail configuration failure semantics; Melipayamak adapter contract tests against fakes (without enabling live dispatch or reopening provider selection); W1-1 custom-fields UI on existing APIs; W1-3 service UI except production asset storage; W1-5 create/suspend/reactivate UI/API portions that do not depend on D-15 delete; existing conflict/status appointment regressions; W4 acceptance-test harness/scaffolding; documentation cleanup proposals.
- **Must wait for decision:** D-08 before PWA/manifest/offline implementation/acceptance; D-11 before final report metric definitions/tests; D-12 before month/breaks/holidays/recurrence/waitlist scope; D-14 before changing verification/recovery channel or existing auth tests; D-15 before delete/retire implementation; D-16 before export policy/data classes; D-06 before real customer data/privacy deletion; D-09 before support gateway scope/implementation; D-01/D-02/D-03/D-10 before production hosting/domain/email/SLA; D-04 before live Melipayamak activation; D-05/D-07 before paid billing/gateway; D-13 before formal receipt/tax fields.
- **Do not perform:** any Product Owner-selected configuration change, provider activation, customer data deletion/purge, production deployment, marketing SMS, or changes to existing auth contracts/tests from this packet.

## 6. Approval checklist

The Product Owner should record one explicit decision per row, with owner/date and any conditions. **Unchecked items are unresolved, not defaults.**

| Decision | Recommended option (for discussion) | Approval required |
|---|---|---|
| D-01 | Iranian managed cloud + S3-compatible, Compose/Nginx v1 | Hosting/residency/legal/budget/ADR-007 |
| D-02 | One brand domain + staging subdomain; no per-tenant domains | Brand/domain/DNS/TLS/owner |
| D-03 | Managed HTTP transactional email (if D-14 uses email) | Vendor/sender/DNS/DPA/limits |
| D-04 | Melipayamak transactional-only controlled pilot (provider fixed) | Account/sender/credit/limits/callback; marketing off |
| D-05 | Invite-only free/controlled pilot; defer billing code | Model/tiers/free limits/pilot terms |
| D-06 | Staged structured privacy/consent/retention/deletion policy | Legal policy/durations/grace/backup handling |
| D-07 | No gateway in MVP free/controlled pilot; defer paid | Free vs paid launch, gateway/tax if paid |
| D-08 | Basic PWA (installable + static offline shell); advanced Phase 3 | Explicit A/B/C/D choice; PRD/test deviation if A |
| D-09 | Minimum ADR-014 read-only gateway; no impersonation/export | Scope/launch posture/grant limits/audit |
| D-10 | 99.5% pilot SLA, RPO/RTO per infrastructure target, named on-call | SLA/RPO/RTO/backup/on-call/budget |
| D-11 | Repeat Customer Rate label; separate cohort retention only if approved; preserve existing definitions | Formulas/Repeat vs cohort/windows/metric waivers |
| D-12 | Full PRD §9 including waiting list (Option A) | Exact mandatory set; if waitlist deferred, written criterion 10 partial/PRD/20-20 exception |
| D-13 | Minimal operational receipts/expenses; no tax invoice unless legally required | Fields/receipt/debt/tax requirement |
| D-14 | Email-only for MVP; phone optional contact; update testing strategy | Explicit channel/recovery and contract-change approval |
| D-15 | Audited soft retirement with grace then policy purge | States/grace/retention/backups/purge ownership |
| D-16 | Shared export engine; separate CRM/privacy policies | Data classes/identity/audit/retention/legal |

**End of decision packet.** This document records unresolved decisions for Product Owner approval and does not authorize implementation.
