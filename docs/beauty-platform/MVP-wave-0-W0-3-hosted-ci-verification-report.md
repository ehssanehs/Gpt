# MVP Wave 0 — W0-3 Hosted CI Verification Report

**Date (UTC):** `2026-12-27T02:52:40Z`  
**Task:** exactly one authorized GitHub Actions `workflow_dispatch` for the W0-3 verification gates, monitored to completion.  
**Repository:** `ehssanehs/beauty-platform`  
**PR:** `#75` — `W0-3 — Backup and M18 verification gates` (OPEN, not merged)  
**Branch:** `feat/w0-3-verification-gates`  
**Exact commit:** `285217e4539c7b62cfd28fb0b5b8980c85958f21`  
**Workflow:** `.github/workflows/ci.yml` (ID `420821497`, state `active`)  
**Run ID:** `52046042942`  
**Run URL:** `https://github.com/ehssanehs/beauty-platform/actions/runs/52046042942`  
**Event:** `workflow_dispatch`  
**Overall conclusion:** **FAILURE**  
**Run started:** `2026-12-27T02:43:26Z`  
**Run completed:** `2026-12-27T02:48:16Z` (4m 50s)  
**Publication commit reference for this report:** `HOSTED_REPORT_PUBLICATION_COMMIT_PENDING` (recorded by the initial publication commit; final report/manifest update in the immediately subsequent commit)  
**Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-hosted-ci-verification-report.sha256`  
**Boundary:** exactly one dispatch was performed; no second run, retry, merge, source change, push, branch change, or workflow-trigger change was made. No Group 4 file or primary fixture credential was accessed.

## 1. Pre-dispatch verification

Before dispatch, the following were confirmed:

- **PR #75 state:** `OPEN`
- **PR head branch:** `feat/w0-3-verification-gates`
- **PR head commit:** `285217e4539c7b62cfd28fb0b5b8980c85958f21`
- **Remote branch head:** `285217e4539c7b62cfd28fb0b5b8980c85958f21`
- **Workflow state:** `active`
- **Workflow path:** `.github/workflows/ci.yml`
- **Trigger set at the authorized commit:** only `workflow_dispatch`
- **Job count at the authorized commit:** 8
- **Authorized job keys present:**
  - `build-test`
  - `m1-2-integration`
  - `m1-3-integration`
  - `m1-4-integration`
  - `architecture-harness`
  - `m1-14-auth-e2e`
  - `backup-tests`
  - `m18-platform-integration`

All pre-dispatch conditions matched the authorization, so the single `workflow_dispatch` was sent against the authorized branch/commit.

## 2. Dispatch and single-run evidence

- **Dispatch command target:** `ci.yml` on `feat/w0-3-verification-gates`
- **Run created:** `52046042942`
- **Head SHA recorded by GitHub:** `285217e4539c7b62cfd28fb0b5b8980c85958f21`
- **Event recorded by GitHub:** `workflow_dispatch`
- **Status after completion:** `completed`
- **Conclusion:** `failure`
- **Run list for the branch after completion:** exactly one run (`52046042942`); no second run was created.

## 3. Job-level results

| Job | Job ID | Status | Conclusion | Started / completed |
|---|---:|---|---|---|
| Build, lint, unit tests, compose validation | `160925781163` | completed | **success** | `02:43:42Z` / `02:47:58Z` |
| M1.2 control-plane integration (real PG16 + Redis) | `160925780909` | completed | **success** | `02:43:35Z` / `02:45:48Z` |
| M1.3 tenant connection manager (real PG16 + Redis + PgBouncer) | `160925780930` | completed | **success** | `02:43:35Z` / `02:45:41Z` |
| Tenant business integration — M1.4 + M1.5 + M1.7 (real PG16 + Redis + PgBouncer + S3Mock) | `160925781143` | completed | **success** | `02:43:36Z` / `02:48:15Z` |
| PostgreSQL architecture verification harness (289 assertions) | `160925780872` | completed | **success** | `02:43:35Z` / `02:44:16Z` |
| M1.14.1-C browser auth smoke (built web + real API + PG16 + Redis) | `160925780980` | completed | **success** | `02:43:36Z` / `02:47:11Z` |
| Backup and restore tests (Node test runner) | `160925781074` | completed | **success** | `02:43:35Z` / `02:43:45Z` |
| M18 platform integration (real PG16 + Redis + S3Mock) | `160925780715` | completed | **FAILURE** | `02:43:36Z` / `02:44:59Z` |

**Summary:** 7 of 8 jobs succeeded. The new `backup-tests` job succeeded. The new `m18-platform-integration` job failed. No job was skipped in a way that would conceal a gate result; the failed M18 job’s `Post Run actions/setup-node@v4` cleanup step was skipped as a consequence of the job failure, and the job itself is recorded as `failure`.

## 4. M18 failure analysis

The M18 job completed all setup steps successfully:

- checkout, pnpm/Node setup, `pnpm install --frozen-lockfile`
- ephemeral dev-key generation
- workspace package builds
- control-plane migration + seed
- S3Mock startup
- integration-spec discovery guard

The failure occurred in the final step:

```
Run M18 platform integration suite (fail closed on any failure)
```

Vitest summary from the job log:

```
 Test Files  1 failed | 3 passed (4)
      Tests  18 failed | 39 passed (57)
```

The failed file was:

```
src/platform/m18-platform-identity.integration.spec.ts
```

The primary error repeated throughout the failed tests was:

```
Error: ENOENT: no such file or directory, open
'/home/runner/work/beauty-platform/beauty-platform/keys/dev-mfa.key'
```

Representative downstream assertion failures included:

- `AssertionError: expected 500 to be 201`
- `AssertionError: expected 401 to be 200`
- `AssertionError: expected 403 to be 200`
- `AssertionError: expected 500 to be 200`
- `AssertionError: expected 0 to be greater than 0`

### Root cause evidence

- `scripts/generate-dev-jwks.mjs` generates only:
  - `keys/dev-jwks.json`
  - `keys/dev-auth-grace.key`
- It does **not** generate `keys/dev-mfa.key`.
- `packages/config/src/auth.ts` defaults the MFA key file to:

```
resolve(keysDir, "keys/dev-mfa.key")
```

- `e2e/README.md` explicitly documents that `dev-mfa.key` is intentionally not generated by the Stage E workflow because that browser-auth suite does not exercise platform MFA routes.
- The M18 platform-identity suite **does** exercise platform MFA enrollment/verification routes and therefore requires the missing key.
- The local validation environment already had `keys/dev-mfa.key`, which is why the earlier local M18 run passed; the fresh hosted runner did not have it.

**Assessment:** the failure is a W0-3 CI environment/provisioning defect in the new M18 job, not a product regression. The job correctly failed closed instead of skipping the affected tests.

## 5. W0-3 hosted verification status

| Gate | Hosted result |
|---|---|
| Backup tests wired and executable in hosted CI | **PASS** — `backup-tests` succeeded |
| M18 platform integration wired and executable in hosted CI | **FAIL** — job ran but the platform-identity suite failed due to missing `dev-mfa.key` |
| Six existing CI jobs preserved and passing | **PASS** — all six existing jobs succeeded |
| Manual-only workflow policy preserved | **PASS** — only `workflow_dispatch`; exactly one run exists |
| No merge or second run | **PASS** — PR #75 remains OPEN; run list shows only `52046042942` |

**W0-3 hosted verification closure: NOT achieved.**

The backup gate and all six pre-existing jobs are now hosted-verified. The M18 gate is not.

## 6. Limitations and boundaries

- Exactly one `workflow_dispatch` was authorized and performed. No retry or second dispatch was made.
- No source file, workflow trigger, branch, or PR state was changed after the run.
- PR #75 remains open and unmerged.
- No Group 4 file or primary fixture credential was accessed.
- The failed M18 job’s log was inspected only to identify the failure; no credential value was printed or recovered.
- No claim is made that the M18 gate passed. Its hosted result is explicitly recorded as **failure**.

## 7. Recommendation

1. **Do not close W0-3 hosted verification yet.** The M18 platform-integration job must pass on a hosted runner before W0-3 CI evidence can be accepted.
2. **Recommended remediation (future authorized change only):** in the M18 CI job, generate a per-run, non-committed `keys/dev-mfa.key` containing a 32-byte base64 secret before running the M18 suite. This can be done by extending the existing dev-key generation step/script or adding a narrowly scoped M18-only key-generation step. The file must remain gitignored and disposable.
3. **After remediation is committed and reviewed under the same three-file or narrowly scoped authorization**, request a new explicit single-dispatch authorization for the remediated commit. Do not infer authorization for another run from this report.
4. **Do not merge PR #75** until the M18 gate passes in a hosted run and the Product Owner accepts the evidence.

## 8. Publication and integrity

- **Report path:** `docs/beauty-platform/MVP-wave-0-W0-3-hosted-ci-verification-report.md`
- **Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-hosted-ci-verification-report.sha256`
- **Publication commit reference:** `HOSTED_REPORT_PUBLICATION_COMMIT_PENDING` (initial publication; final report/manifest update in the immediately subsequent commit)
- **Verification method:** local SHA-256 and byte counts recalculated; report and manifest identity checked against GitHub raw content after publication; no unperformed hash or byte claim is made.
- **No second dispatch, no merge, no source change, no protected Group 4 access, no primary fixture credential access.**
