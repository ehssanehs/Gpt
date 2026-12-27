# MVP Wave 0 — W0-3 Remediated Hosted CI Verification Report

**Date (UTC):** `2026-12-27T06:20:00Z`  
**Task:** exactly one authorized GitHub Actions `workflow_dispatch` for PR #75 after the M18 MFA-key remediation.  
**Repository:** `ehssanehs/beauty-platform`  
**Workflow:** `.github/workflows/ci.yml`  
**Branch:** `feat/w0-3-verification-gates`  
**Authorized HEAD SHA:** `c714bc8e493fef0d1248837c0130d7f303eeee6d`  
**PR:** `#75` — `W0-3 — Backup and M18 verification gates`  
**Run ID:** `52067333726`  
**Run URL:** `https://github.com/ehssanehs/beauty-platform/actions/runs/52067333726`  
**Overall conclusion:** **SUCCESS**  
**Run started:** `2026-12-27T06:12:54Z`  
**Run completed:** `2026-12-27T06:17:21Z`  
**Publication commit reference for this report:** `CI_REMEDIATED_RUN_REPORT_PUBLICATION_COMMIT_PENDING` (recorded by the initial publication commit; final report/manifest update in the immediately subsequent commit)  
**Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-remediated-hosted-ci-verification-report.sha256`  
**Boundary:** exactly one dispatch was performed against the authorized SHA. No retry, rerun, second dispatch, merge, source change, push, branch change, or workflow-trigger change was made. No Group 4 file or primary fixture credential was accessed.

## 1. Pre-dispatch verification

Before dispatch, the following were confirmed:

- **PR #75 state:** `OPEN`
- **PR head branch:** `feat/w0-3-verification-gates`
- **PR head SHA:** `c714bc8e493fef0d1248837c0130d7f303eeee6d`
- **Remote branch head:** `c714bc8e493fef0d1248837c0130d7f303eeee6d`
- **Workflow state:** `active`
- **Workflow path:** `.github/workflows/ci.yml`
- **Trigger at the authorized commit:** `workflow_dispatch` only
- **Job count at the authorized commit:** 8
- **All 8 expected job keys present:**
  - `build-test`
  - `m1-2-integration`
  - `m1-3-integration`
  - `m1-4-integration`
  - `architecture-harness`
  - `m1-14-auth-e2e`
  - `backup-tests`
  - `m18-platform-integration`

All pre-dispatch conditions matched the authorization.

## 2. Dispatch evidence

- **Dispatch target:** `ci.yml` on `feat/w0-3-verification-gates`
- **Run created:** `52067333726`
- **Head SHA recorded by GitHub:** `c714bc8e493fef0d1248837c0130d7f303eeee6d`
- **Event recorded by GitHub:** `workflow_dispatch`
- **Status after completion:** `completed`
- **Conclusion:** `success`
- **Run list for the branch after completion:** exactly two runs total:
  - New authorized run `52067333726` at SHA `c714bc8...` — **success**
  - Earlier run `52046042942` at SHA `285217e...` — **failure**
- No second dispatch was made.

## 3. Job-level results

All eight jobs completed successfully.

| Job | Job ID | Conclusion | Duration |
|---|---:|---|---:|
| Build, lint, unit tests, compose validation | `160993899011` | **success** | 3m 48s |
| M1.2 control-plane integration (real PG16 + Redis) | `160993898961` | **success** | 2m 22s |
| M1.3 tenant connection manager (real PG16 + Redis + PgBouncer) | `160993899106` | **success** | 1m 44s |
| Tenant business integration — M1.4 + M1.5 + M1.7 (real PG16 + Redis + PgBouncer + S3Mock) | `160993899051` | **success** | 4m 18s |
| PostgreSQL architecture verification harness (289 assertions) | `160993899096` | **success** | 44s |
| M1.14.1-C browser auth smoke (built web + real API + PG16 + Redis) | `160993898718` | **success** | 3m 41s |
| Backup and restore tests (Node test runner) | `160993899136` | **success** | 10s |
| M18 platform integration (real PG16 + Redis + S3Mock) | `160993899209` | **success** | 1m 23s |

**Summary:** 8/8 jobs succeeded. No job was skipped in a way that concealed a gate result.

## 4. M18 verification evidence

The remediated M18 job executed the expected sequence:

- Checkout, pnpm/Node setup, `pnpm install --frozen-lockfile`
- Generate ephemeral dev keys
- Generate ephemeral M18 MFA key
- Build workspace packages
- Apply control-plane migration + seed
- Start S3Mock
- Assert M18 integration specs are discoverable
- Run M18 platform integration suite
- Remove ephemeral M18 MFA key

Hosted M18 result:

```
Test Files  4 passed (4)
     Tests  57 passed (57)
```

The ephemeral MFA-key generation and cleanup steps both completed successfully. The key value was not printed or uploaded.

## 5. PR state after the run

- **PR #75 state:** `OPEN`
- **Head SHA:** `c714bc8e493fef0d1248837c0130d7f303eeee6d`
- **Commit count:** 2
- **Merged:** No (`mergedAt: null`)
- **URL:** `https://github.com/ehssanehs/beauty-platform/pull/75`

No merge was performed.

## 6. Limitations and next required approval

- This run verifies the **W0-3 CI gates on the remediated commit**.
- The run does not authorize or imply PR merge.
- The next required approval is an explicit merge authorization for PR #75.
- No Wave 1 implementation, formal M1 entry, production deployment, provider activation, destructive deletion, or launch is authorized.

## 7. Publication and integrity

- **Report path:** `docs/beauty-platform/MVP-wave-0-W0-3-remediated-hosted-ci-verification-report.md`
- **Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-remediated-hosted-ci-verification-report.sha256`
- **Publication commit reference:** `CI_REMEDIATED_RUN_REPORT_PUBLICATION_COMMIT_PENDING` (initial publication; final report/manifest update in the immediately subsequent commit)
- **Verification method:** local SHA-256 and byte counts recalculated; report and manifest identity checked against GitHub raw content after publication; no unperformed hash or byte claim is made.
- **No second dispatch, no merge, no source change, no protected Group 4 access, no primary fixture credential access.**
