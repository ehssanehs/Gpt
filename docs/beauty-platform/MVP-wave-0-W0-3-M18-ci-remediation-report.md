# MVP Wave 0 — W0-3 M18 CI Remediation Report

**Date (UTC):** `2026-12-27T03:08:19Z`  
**Task:** remediate the M18 hosted CI failure in workflow run `52046042942` by adding an ephemeral, per-run MFA key to the M18 CI job.  
**Product repository:** `ehssanehs/beauty-platform`  
**Branch:** `feat/w0-3-verification-gates`  
**Base commit:** `285217e4539c7b62cfd28fb0b5b8980c85958f21`  
**PR:** `#75`  
**Failed job:** `m18-platform-integration`  
**Root cause:** the hosted runner had no `keys/dev-mfa.key`; the M18 platform-identity suite requires that file.  
**Changed file:** `.github/workflows/ci.yml` only.  
**Local M18 result:** **4 files / 57 tests passed, 0 failed, exit 0.**  
**Hosted CI status:** not rerun; no dispatch was performed.  
**Publication commit reference for this report:** `M18_REMEDIATION_REPORT_PUBLICATION_COMMIT_PENDING` (recorded by the initial publication commit; final report/manifest update in the immediately subsequent commit)  
**Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-M18-ci-remediation-report.sha256`  
**Boundary:** local implementation and verification only. No product commit, push, PR update, merge, GitHub Actions dispatch/rerun, source-code change, test change, schema change, migration change, runtime configuration change, Group 4 access, or primary fixture credential access was performed.

## 1. Root cause

Workflow run `52046042942` failed in the `m18-platform-integration` job with:

```
Test Files  1 failed | 3 passed (4)
     Tests  18 failed | 39 passed (57)
```

The primary error repeated across the failing tests was:

```
Error: ENOENT: no such file or directory, open
'/home/runner/work/beauty-platform/beauty-platform/keys/dev-mfa.key'
```

Evidence:

- `scripts/generate-dev-jwks.mjs` generates only:
  - `keys/dev-jwks.json`
  - `keys/dev-auth-grace.key`
- It does not generate `keys/dev-mfa.key`.
- `packages/config/src/auth.ts` defaults the MFA key file to `keys/dev-mfa.key`.
- The M18 platform-identity suite exercises platform MFA enrollment/verification paths and therefore requires that file.
- The earlier local run passed only because the local worktree already contained a gitignored `keys/dev-mfa.key`; the fresh hosted runner did not.

## 2. Exact change

Only `.github/workflows/ci.yml` was modified, inside the existing `m18-platform-integration` job.

### Added key-generation step

```yaml
- name: Generate ephemeral M18 MFA key (gitignored; never printed)
  run: |
    set -euo pipefail
    umask 077
    mkdir -p keys
    node -e "process.stdout.write(require('node:crypto').randomBytes(32).toString('base64') + '\n')" > keys/dev-mfa.key
```

### Added cleanup step

```yaml
- name: Remove ephemeral M18 MFA key
  if: always()
  run: rm -f keys/dev-mfa.key
```

No other job, trigger, step, test, source file, migration, schema, or runtime configuration was changed.

## 3. Security properties

- **Randomness:** the key is generated with `crypto.randomBytes(32)` in Node, producing a cryptographically random 32-byte value.
- **Encoding:** Base64, written as one line with a trailing newline.
- **Permissions:** `umask 077` ensures the file is created with mode `600` (owner read/write only).
- **Path:** written to the expected, gitignored `keys/dev-mfa.key` path.
- **Isolation:** the value is generated per M18 job run and is independent of all existing fixture credentials, repository secrets, and other jobs.
- **No logging:** the generation command writes directly to the file and does not print the key. The value was not echoed, logged, uploaded, or otherwise emitted.
- **Cleanup:** a dedicated `if: always()` step removes the key after the test step, including on failure or cancellation.
- **No persistence:** the file is never committed; `keys/` is already gitignored.
- **No repository secret:** no static key or GitHub Actions secret is introduced.

## 4. Local verification

### Workflow structure

Parsed with the repository’s `js-yaml`:

- Top-level trigger keys: `["workflow_dispatch"]` only.
- Job count: **8**.
- All 8 expected job keys are present:
  - `build-test`
  - `m1-2-integration`
  - `m1-3-integration`
  - `m1-4-integration`
  - `architecture-harness`
  - `m1-14-auth-e2e`
  - `backup-tests`
  - `m18-platform-integration`
- The seven non-M18 jobs are byte-for-byte equivalent to their definitions at the base commit.
- Only `m18-platform-integration` changed.
- The M18 job now contains the new key-generation and cleanup steps.
- `git diff --check`: clean, exit 0.

### Ephemeral key verification

Locally generated with the same command used by the workflow:

```
mode=600 size=45
.gitignore:47:keys/    keys/dev-mfa.key
```

- Mode: `600`.
- Size: `45` bytes (44-character Base64 value plus newline).
- Gitignore match: `keys/` ignores `keys/dev-mfa.key`.
- The key value was not printed.

### Disposable service setup

Local verification used the existing dedicated disposable stack:

- PostgreSQL 16: `w03-m18-pg` on `127.0.0.1:55436`
- Redis 8: `w03-m18-redis` on `127.0.0.1:6384`
- S3Mock 5.2.3: `w03-m18-s3` on `127.0.0.1:9094`
- Fresh control-plane database: `bp_w03_m18_remediation`

Fresh migrations and seed were applied:

```
applied 20260903000000_init_control_plane
applied 20261201000000_m18_platform_identity
applied 20261215000000_m18_s3_administration
seed ok: cluster local-dev, 4 system roles, 7 platform settings
EXIT:0
```

### M18 integration suite

Command:

```bash
M18_INTEGRATION=1 pnpm test:m18
```

with disposable PostgreSQL, Redis, and S3Mock endpoints and the generated ephemeral `keys/dev-mfa.key`.

Result:

```
 Test Files  4 passed (4)
      Tests  57 passed (57)
   Duration  24.27s
EXIT:0
```

All **57** M18 tests passed. No test was skipped, suppressed, or weakened.

### Key non-disclosure check

The generated key value was searched against the local test log:

- Key present in log: **false**
- `dev-mfa.key` path mentions in log: **0**

The local ephemeral key was then removed:

```
key_removed
```

## 5. Diff and worktree preservation

- `git status --short`: only `.github/workflows/ci.yml` is modified.
- `git diff --name-only`: only `.github/workflows/ci.yml`.
- `git diff --stat`:

```
.github/workflows/ci.yml | 9 +++++++++
1 file changed, 9 insertions(+)
```

- No product source, tests, migrations, schemas, runtime configuration, infrastructure, or protected files were changed.
- No Group 4 file was inspected or modified.
- No primary fixture credential was accessed, printed, reset, recovered, or rotated.
- No commit, push, PR update, merge, or GitHub Actions dispatch/rerun was performed.

## 6. Limitations

- **Hosted CI remains unverified after this remediation.** No dispatch was authorized in this task.
- The remediation is local-only until a new single-dispatch authorization is granted for the updated commit.
- The cleanup step runs with `if: always()`, but GitHub-hosted runners are already ephemeral; the explicit cleanup is a defense-in-depth measure.
- No unrelated expensive suites were rerun.

## 7. Recommendation

1. Review the single-file, 9-line workflow diff.
2. After explicit authorization, commit the change to the existing W0-3 branch and update PR #75.
3. After a new single-dispatch authorization, run the workflow once against the remediated commit.
4. Do not merge PR #75 until the hosted `m18-platform-integration` job passes.

## 8. Publication and integrity

- **Report path:** `docs/beauty-platform/MVP-wave-0-W0-3-M18-ci-remediation-report.md`
- **Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-M18-ci-remediation-report.sha256`
- **Publication commit reference:** `M18_REMEDIATION_REPORT_PUBLICATION_COMMIT_PENDING` (initial publication; final report/manifest update in the immediately subsequent commit)
- **Verification method:** local SHA-256 and byte counts recalculated; report and manifest identity checked against GitHub raw content after publication; no unperformed hash or byte claim is made.
- **No product commit/push, no PR update, no merge, no CI dispatch, no product source/test/migration/infrastructure change, no protected Group 4 access, no primary fixture credential access.**
