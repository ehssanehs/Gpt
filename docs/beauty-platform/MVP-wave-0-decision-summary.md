# MVP Wave 0 — Product Owner Decision Summary

**Date (UTC):** `2026-12-26T19:37:23Z`  
**Governing plan:** `ehssanehs/Gpt/docs/beauty-platform/MVP-completion-execution-plan.md` Revision 2.  
**Full dossier:** `ehssanehs/Gpt/docs/beauty-platform/MVP-wave-0-product-owner-decision-packet.md`.  
**Product baseline verified:** `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` (`main` tree `afdf07984a62bedfcdec813225a339479c3de454`), existing CI `51948729140` success.  
**Revision:** Final remediation after independent review (documentation-only).  
**Status:** decision preparation only. Approved: plan Revision 2 and Melipayamak provider selection only; all D-01–D-16 options remain unresolved; recommendations are proposals. No decision is approved by this summary; no implementation is authorized.

## 1. Decisions requiring immediate attention

### Before Wave 1 dependent work
- **D-08 — PWA boundary (P0):** choose responsive-only versus basic PWA. **Recommendation: basic PWA (installability + static read-only offline shell)**; advanced PWA stays Phase 3. Current web has no manifest/service worker; PRD §22 says PWA and testing journey 12 expects install/offline shell.
- **D-11 — Report metric definitions (P0):** separate **Repeat Customer Rate** from **cohort-based Customer Retention Rate**; do not present them as interchangeable. **Recommendation: label the current `returningCustomers / customersWithCompletedAppointments` ratio Repeat Customer Rate; implement a separate cohort retention metric only if approved; preserve documented `api-design.md` §11 definitions and add missing SMS/upcoming/inactive metrics with exact seeded tests.**
- **D-12 — Appointment MVP scope (P0):** PRD §9 explicitly includes **waiting lists**. **Recommendation: include waiting list with day/week/month, breaks/holidays, working hours/employee availability, recurrence and recorded deposits (Option A).** If waiting list is deferred (Option B), criterion 10 must be recorded **PARTIAL**, testing-strategy §15.1 waitlist test is unverified, and the 20/20 release gate is not met unless the Product Owner signs a written PRD/criterion exception. Current calendar is day/week; recurrence model exists but no waitlist/breaks/holidays code.
- **D-15 — Tenant retirement (P0):** **Recommendation: audited soft retirement with immediate access revocation, configurable grace before policy-based purge, backup retention and reactivation before purge.** Current service only suspends/reactivates.
- **D-16 — CRM vs privacy export (P0):** **Recommendation: one shared `CustomerExportService`, separate CRM operational and privacy data-subject policies/routes; D-16 owner/legal approval of data classes.** Only import exists today.

### Before Wave 2 identity/communication/privacy work
- **D-14 — Registration/verification/recovery channel (P0):** **Recommendation: email-only verification and email password recovery for MVP, phone optional contact; update testing-strategy phone journey afterward.** Current code/tests use email verification; PRD §4 permits email and/or phone; testing §7.1 says phone. No channel is selected by this packet.
- **D-03 — Email provider/sender (P0 if email path):** **Recommendation: managed HTTP transactional provider with verified domain, webhooks and fail-closed startup; vendor owner-selected.** Current mail factory implements mock only and rejects production mock/real adapters.
- **D-04 — Melipayamak operational terms (P0):** **Recommendation: transactional-only controlled pilot with dedicated sender line, credit/pricing and dispatch caps, delivery reconciliation and marketing hard-disabled.** **Melipayamak is fixed; provider selection must not be reopened.** Current real dispatch is deliberately disabled (`REAL_DISPATCH_DISABLED`).
- **D-06 — Privacy/consent/retention/deletion policy (P0):** **Recommendation: structured policy (Option B) with consent history, configurable retention, soft-delete/grace, deletion/anonymization and backup rules; legal approval before real data.** Consent schema exists; no privacy export/deletion/retention workflow found.
- **D-09 — Support-access launch posture (P0):** **Recommendation: minimum ADR-014 read-only masked/bounded gateway before launch, default-deny, no export/impersonation/break-glass.** ADR-014 is accepted but no gateway/grants implementation was found.

### Before Wave 3 production infrastructure
- **D-01 — Hosting/data residency (P0):** **Recommendation: Iranian managed cloud with S3-compatible private storage, PostgreSQL/PgBouncer/Redis, Compose+Nginx v1 — as a conditional preferred option only if legal/data-residency, PostgreSQL/S3, backup/restore, network reliability, security, cost, scalability, vendor-risk and exit/migration evidence pass.** Iran hosting is not an irrevocable decision; ADR-007 is Proposed and current Compose is dev-only.
- **D-02 — Domain/brand/DNS/TLS (P0):** **Recommendation: one branded production origin plus staging subdomain, same-origin `/api/v1` path routing, no per-tenant custom domains in MVP.** Current Nginx strips `/api/` and needs correction; brand/domain are owner choices.
- **D-10 — SLA/RPO/RTO/on-call (P0):** **Recommendation: treat 99.5% availability and RPO ≤5 min/RTO <1h as target objectives, not contractual SLA or proven guarantees; require a current restore drill with recorded environment, measured recovery time, measured data loss and pass/fail evidence before claiming achievement; named on-call/escalation; defer 99.9% HA unless funded.** Monitoring directory is empty.

### Before paid launch (not blockers for a free/controlled pilot)
- **D-05 — Commercial model (P1; P0 if paid launch):** **Recommendation: invite-only free/controlled pilot; defer subscription/billing implementation.** No Plan/Subscription/Invoice model or billing module found.
- **D-07 — Payment gateway/tax (P2 for free pilot; P0/P1 before paid launch):** **Recommendation: no gateway in MVP; manual/recorded payments and refunds; defer gateway/tax automation.** Payment records exist; no gateway found.

### Completeness decision
- **D-13 — Receipt/expense fields (P1):** **Recommendation: existing expense fields + receiptKey attachment, payment-derived printable receipt and customer debt view; no formal tax invoice numbering unless legally required.** Expense UI is `ComingSoon`; payment model lacks dedicated tax invoice fields.

## 2. Recommended options at a glance

| Decision | Priority | Recommendation (not approved) |
|---|---|---|
| D-01 | P0 | Conditional Iranian managed cloud; evidence-gated; not irrevocable |
| D-02 | P0 | One brand domain + staging subdomain; no per-tenant custom domains; fix Nginx prefix |
| D-03 | P0 if email used | Managed HTTP transactional email, domain auth, webhooks, fail-closed |
| D-04 | P0 | **Melipayamak fixed**; transactional-only controlled pilot with limits/reconciliation; marketing off |
| D-05 | P1 | Invite-only free/controlled pilot; defer billing code |
| D-06 | P0 | Structured privacy/consent/retention/deletion policy with legal approval |
| D-07 | P2 (P0/P1 paid) | No gateway in MVP; manual/recorded payments |
| D-08 | P0 | Basic PWA installability + static offline shell; advanced PWA Phase 3 |
| D-09 | P0 | Minimum ADR-014 read-only gateway; no impersonation/export |
| D-10 | P0 | Target objectives (not contractual SLA); restore-drill evidence/pass-fail; named on-call |
| D-11 | P0 | Label current ratio Repeat Customer Rate; separate cohort retention if approved; add missing metrics |
| D-12 | P0 | Full PRD §9 incl. waiting list; if deferred, criterion 10 PARTIAL + written waiver |
| D-13 | P1 | Minimal operational receipts/expenses; no tax invoice unless required |
| D-14 | P0 | Email-only verification/recovery for MVP; phone optional contact |
| D-15 | P0 | Audited soft retirement; grace then policy purge; backup retention |
| D-16 | P0 | One shared export engine; separate CRM/privacy policies |

## 3. Decisions safely deferrable

- **D-07 (P2)** and **D-05 (P1)** may be deferred **only if the launch is explicitly a free/controlled pilot**; a paid public launch makes them launch blockers (billing/entitlement and gateway/tax scope).
- **Advanced PWA (D-08 option C)** is Phase 3 unless the PRD is explicitly changed; do not include in MVP.
- **Waiting list** is explicitly required by PRD §9; deferring it requires an explicit owner decision recording criterion 10 as **PARTIAL**, the missing `appointments/waitlist.spec.ts` evidence and a written PRD/criterion/20-20-gate exception. Recurrence is included in the proposed W1-6 scope; if deferred, the same criterion-impact rule applies.
- **D-13** may be deferred only with explicit approval of the PRD §14 expense/receipt UI gap; it is P1, not a §26 blocker.
- **D-09 full impersonation/break-glass** may be deferred while keeping default-deny/no-export posture; the minimum gateway/launch posture itself is P0.
- **Phone verification/phone recovery (D-14 B/C)** may be deferred if D-14 chooses email-only; this must be recorded and testing-strategy updated. Do not defer the D-14 decision itself.
- **No deferral is valid without an explicit owner-recorded decision and accepted criterion/PRD gap.** The 20/20 §26 acceptance gate remains.

## 4. Critical dependencies

1. **D-01 + D-02 + D-03:** hosting/residency, canonical domain and transactional email sender must be one compatible package (SPF/DKIM/DMARC, cookies/CORS, TLS, residency).
2. **D-04 fixed:** Melipayamak remains the provider; D-14 phone channel, sender line, credit/pricing and dispatch limits must use it; no alternative-provider work.
3. **D-06 + D-15 + D-16:** retention/deletion policy must be consistent across consent, tenant retirement, privacy export, CRM export and backups; D-15 cannot purge before D-06/D-16 obligations are resolved.
4. **D-14 + D-03 + D-04:** current email contract stays unchanged until D-14; email-only depends on D-03; phone-only/dual depends on D-04/W2-2 and adds 4–6 days.
5. **D-08 + PRD §22/testing §7:** choose the PWA boundary before W1-7/W4-2 acceptance; no silent expansion of Phase 3 Advanced PWA.
6. **D-05 + D-07:** free/controlled pilot can defer billing/gateway; paid public launch cannot.
7. **D-09 + D-10:** support default-deny/audit and SLA/RPO/RTO/on-call must be reflected in production security and operational gates.
8. **D-11 + D-12:** report metric definitions depend on appointment scope/status definitions and SMS data availability; D-13 depends on D-07 if tax/gateway is chosen.

## 5. Estimated impact on MVP schedule

Baseline approved execution plan: **131.5 nominal engineering-days** (range 115–147), excluding vendor lead time/review/pentest. [Assumptions; no dates claimed]

| Choice | Estimated engineering impact vs baseline |
|---|---|
| D-14 email-only | Baseline W2-1 5 days |
| D-14 phone-only or dual | **+4–6 days** (W2-1 contingent; may reuse W2-2/SMS work) |
| D-08 basic PWA | **+1–2 days** over responsive-only baseline (manifest/SW/offline tests) |
| D-08 responsive-only | Baseline but requires explicit PRD §22/testing journey 12 waiver |
| D-12 include waitlist | **+3–4+ days** beyond W1-6 baseline; not in 131.5 |
| D-09 full gateway/impersonation | **+4–8 days** beyond minimum; deferring minimum gateway may save 3–4 days but leaves PRD §17 gap |
| D-10 99.9% HA | **+5–10 days** plus infrastructure cost; 99.5% target fits baseline only as a validated objective |
| D-01 on-prem/Kubernetes | On-prem adds ops work; Kubernetes adds roughly 5–10 days; conditional Iranian managed option fits W3-1/W3-2 15 days if evidence passes |
| D-05/D-07 paid launch | Gateway/billing/entitlements likely **+10–20+ days** plus vendor/tax work; not in approved plan |
| D-13 formal tax invoices | **+3–5+ days** plus legal/tax review |
| D-06/D-15/D-16 complex legal policy/backup purge | **+2–5 days** depending legal classes; shared export avoids duplicate 3–5 days |

**No schedule/capacity date is asserted.** These are effort deltas, not calendar commitments; product-owner decision latency and vendor lead time are additional.

## 6. Explicit questions requiring Product Owner approval

1. **D-01:** Which hosting category/provider and region, and does data (customer/photos/backups) have to remain in Iran? What legal/residency evidence, PostgreSQL/S3 capability, backup/restore, network/security, cost, scalability, vendor-risk and exit/migration evidence is required before final selection, and who approves it?
2. **D-02:** What is the brand and canonical domain, staging domain, DNS/TLS owner, and should API be same-origin?
3. **D-03:** If D-14 uses email, which transactional email provider/sender address/domain authentication and data-processing terms are approved?
4. **D-04:** Confirm Melipayamak account/contract readiness, sender line(s), credit/pricing limits, dispatch/cost caps, delivery callback and transactional-only launch; **confirm provider selection is not reopened**.
5. **D-05:** Is the first public launch free/invite-only, manually invoiced, or paid subscription? What tiers/free limits/pilot terms apply? Do you authorize deferring billing code?
6. **D-06:** Approve privacy/terms/consent wording, retention periods per data class, deletion/anonymization/grace, legal hold, backup-copy handling and legal sign-off.
7. **D-07:** If paid: which gateway/tax/settlement approach and provider? If free pilot: do you explicitly approve deferring gateway and online payments?
8. **D-08:** Choose responsive-only, basic PWA, advanced PWA, or responsive-now/basic-later; if responsive-only, do you approve the PRD §22 and testing journey 12 deviation?
9. **D-09:** Approve minimum ADR-014 gateway, no-support-content posture, or full gateway/impersonation; define support grants/audit/network.
10. **D-10:** Approve whether any contractual SLA is offered (or a no-SLA pilot target), RPO/RTO target objectives, restore-drill environment/evidence/pass-fail criteria, backup retention/offsite, monitoring stack, on-call/escalation and budget.
11. **D-11:** Approve the Repeat Customer Rate label/formula/limitations, whether cohort-based Customer Retention Rate is in MVP and its cohort/N, exact SMS/upcoming/inactive definitions, formulas and any partial-dashboard waiver.
12. **D-12:** Approve full PRD §9 including waiting list (Option A) or an explicit deferral recording criterion 10 PARTIAL and a written PRD/acceptance/20-20-gate exception; approve deposits as recorded payments or online deposits.
13. **D-13:** Approve receipt/layout/expense/debt fields and whether formal tax invoice numbering is legally required.
14. **D-14:** Choose email-only, phone-only, both mandatory, or either-channel/optional; specify whether both are mandatory and password-recovery channel(s); approve any contract/test migration and Melipayamak OTP use.
15. **D-15:** Approve retirement states, confirmation/authorization/MFA, grace period, purge scope, backup retention, reactivation and legal-hold rules.
16. **D-16:** Approve CRM export columns/roles and privacy export data classes/identity verification/audit/retention; approve shared engine and no support export.

**Await explicit Product Owner decisions and separate implementation authorization. This summary does not authorize implementation.**
