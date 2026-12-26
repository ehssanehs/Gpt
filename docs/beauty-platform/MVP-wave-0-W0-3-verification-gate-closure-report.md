# MVP Wave 0 — W0-3 Verification Gate Closure Report

**Date (UTC):** `2026-12-26T23:29:12Z`  
**Task:** documented W0-3 implementation and local validation: backup test CI wiring and M18 platform integration CI wiring, under the authorized Revision 4 W0-3 scope.  
**Product repository:** `ehssanehs/beauty-platform` (local worktree `/root/beauty-platform-w0-3`, detached at `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5`); **no product commit or push was made**.  
**Planning repository:** `ehssanehs/Gpt`, `docs/beauty-platform/`.  
**Publication commit reference:** `e7dfa2bc7b58b0694d36b13dbcebfae8885c657f` (added by this report's publication commit; final report/manifest update recorded in the immediately subsequent commit).  
**Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-verification-gate-closure.sha256`.  
**Boundary:** documentation/CI-test wiring only; no product source, tests, migrations, infrastructure, runtime configuration, production credentials or CI execution was changed or triggered. No Wave 1 implementation, formal M1 entry, deployment, provider activation, destructive deletion or launch is authorized.

## 1. Initial worktree and baseline state

- **Product `main`:** `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` (confirmed by `git rev-parse origin/main` and GitHub API). Existing CI run `51948729140` is **SUCCESS**, event `push`, head `e208cfc4...`; it is pre-existing evidence and was **not** triggered or rerun by this task.
- **Primary local worktree `/root/beauty-platform`:** branch `feat/m1.14.1-c-browser-auth-smoke`, HEAD `dace20f7...`; it had pre-existing modified architecture docs, the two protected PostgreSQL harness result JSON files, and pre-existing untracked docs/audits. It was left untouched and is not used for W0-3 changes.
- **W0-3 working worktree `/root/beauty-platform-w0-3`:** clean detached worktree at `e208cfc4f182a1b4ca69fb8e8a8dec72eb4007f5` before changes. Changes are local and uncommitted as required; `git diff --name-only` contains only the three W0-3 files listed below.
- **W0-3 governing scope:** `MVP-completion-execution-plan.md` Revision 4 W0-3: add CI path/job for existing backup tests; add `M18_INTEGRATION=1` platform integration gate with disposable services; document changed-path selection; keep all six existing jobs intact; no product logic changes.
- **Policy conflict resolved explicitly:** Revision 4 §2/§8 says to preserve existing job names/PR/main triggers, while this mission states the manual-only `workflow_dispatch` policy takes precedence. The inspected baseline `ci.yml` actually contained `push`, `pull_request` and `workflow_dispatch` (so it was not manual-only at baseline). Per the mission's explicit manual-only precedence, the top-level `on:` was reduced to `workflow_dispatch` only, with no push/PR/schedule trigger. No job body was edited. This is the only deviation from the baseline trigger configuration and is reported as a baseline conflict, not hidden.

## 2. Implementation checklist

1. Confirm product baseline, origin/main, worktree state and existing six job keys.
2. Identify all existing backup tests (`tests/backup/*.test.mjs`) and M18 platform integration specs.
3. Confirm the existing `apps/api/vitest.config.ts` `M18_INTEGRATION=1` include glob (`src/platform/**/*.integration.spec.ts`) — already present, so no source/config change is needed.
4. Add `backup-tests` CI job with discovery guard and `node --test tests/backup/*.test.mjs`.
5. Add `m18-platform-integration` CI job with disposable PostgreSQL 16 and Redis 8 services, control-plane migrate/seed, required disposable S3Mock, discovery guard, and `M18_INTEGRATION=1 pnpm --filter @beauty/api test`.
6. Add root scripts `test:backup` and `test:m18` for local discovery/reproduction.
7. Document changed-path selection and test discovery/execution mapping in `docs/architecture/testing-strategy.md` §11.1.
8. Preserve all six existing jobs, manual-only trigger policy, no external secrets, and no product logic changes.
9. Run local backup tests, targeted/full M18 integration tests with disposable services, YAML/structure assertions, and diff checks.
10. Publish this report and companion manifest to `ehssanehs/Gpt`; do not begin Wave 1.

## 3. Exact files changed (product worktree)

| Path | Change | Reason |
|---|---|---|
| `.github/workflows/ci.yml` | Top-level `on:` reduced to `workflow_dispatch` only; appended `backup-tests` and `m18-platform-integration` jobs. Existing six job definitions remain structurally identical. | W0-3 CI wiring; manual-only precedence; preserve six existing jobs. |
| `package.json` | Added `"test:backup": "node --test tests/backup/*.test.mjs"` and `"test:m18": "M18_INTEGRATION=1 pnpm --filter @beauty/api test"`. | Local discovery/execution mapping; no runtime behavior change. |
| `docs/architecture/testing-strategy.md` | Version 1.11; added §11.1 manual CI job, changed-path and test-discovery map. | W0-3 required documentation of changed-path selection and test mapping. |

No changes to `apps/api/vitest.config.ts`: the M18 gate and include glob already exist on baseline and are reused unchanged. No source code, tests, migrations, infrastructure, runtime configuration, production data, or existing test assertions were changed.

## 4. Backup test wiring and results

**Workflow job:** `backup-tests`, name `Backup and restore tests (Node test runner)`; no services and no external secrets.

**Wiring:**
- Checkout, Node 22 setup.
- Discovery guard: `test -n "$(find tests/backup -maxdepth 1 -name '*.test.mjs' -print -quit)"` (empty discovery fails closed).
- Run: `node --test tests/backup/*.test.mjs`.

**Local verification:** `tests/backup/` contains **16** `*.test.mjs` files. Running `pnpm test:backup` (and the direct `node --test tests/backup/*.test.mjs` command) completed with **101 tests passed, 0 failed, exit 0**:

```
ℹ tests 101
ℹ pass 101
ℹ fail 0
ℹ duration_ms 2376.851111
EXIT:0
```

This is a **locally verified** result; it is not a GitHub-hosted CI run.

## 5. M18 platform integration wiring and results

**Workflow job:** `m18-platform-integration`, name `M18 platform integration (real PG16 + Redis + S3Mock)`.

**Wiring:**
- Disposable GitHub Actions services: `postgres:16` with `POSTGRES_USER=dev`, `POSTGRES_PASSWORD=dev-only`, `POSTGRES_DB=bp_control`, loopback port 5432; `redis:8-alpine` port 6379, both with health checks.
- Dedicated disposable S3Mock `adobe/s3mock:5.2.3` on `127.0.0.1:9090` with readiness wait. S3Mock is required because `m18-platform-identity.integration.spec.ts` boots `AppModule`, whose media bootstrap calls `ensureBucket()` on application bootstrap; the existing M1.2 job uses the same pattern. This does not add external secrets.
- Environment: `CONTROL_DATABASE_URL` and `CONTROL_DATABASE_ADMIN_URL` on the disposable PG service, `REDIS_URL`, `S3_ENDPOINT_URL=http://127.0.0.1:9090`, `S3_CORS_OPTIONAL=true`, `S3_MEDIA_BUCKET=bp-w03-m18-media`, `WEB_ORIGIN=http://127.0.0.1:3000`.
- Steps: checkout, pnpm/Node 22 setup, `pnpm install --frozen-lockfile`, ephemeral dev keys, build `@beauty/config`, `@beauty/shared`, `@beauty/db-control`, `@beauty/db-tenant`, control-plane `db:migrate` + `db:seed`, start S3Mock, discovery guard `find apps/api/src/platform -name '*.integration.spec.ts' -print -quit`, then `M18_INTEGRATION=1 pnpm --filter @beauty/api test`.
- **Existing Vitest gate reused unchanged:** `apps/api/vitest.config.ts` already selects `src/platform/**/*.integration.spec.ts` when `M18_INTEGRATION=1`. The gate discovers **4** files:
  - `src/platform/m18-platform-identity.integration.spec.ts`
  - `src/platform/admin/platform-admin.integration.spec.ts`
  - `src/platform/tenants/tenant-admin.integration.spec.ts`
  - `src/platform/tenants/tenant-lifecycle.integration.spec.ts`

**Local verification:** a fresh database `bp_w03_control` was created in the dedicated disposable PostgreSQL container, migrations applied (`init_control_plane`, `m18_platform_identity`, `m18_s3_administration`) and seed run (`cluster local-dev, 4 system roles, 7 platform settings`). Then `pnpm test:m18` against loopback disposable PG/Redis/S3 completed **4 test files passed, 57 tests passed, 0 failed, exit 0**:

```
 Test Files  4 passed (4)
      Tests  57 passed (57)
   Duration  23.30s
EXIT:0
```

The M18 job command is fail-closed: discovery guard exits non-zero if no spec exists; any Vitest test failure fails the step; `M18_INTEGRATION=1` is set in the command itself. This is **locally verified**, not a GitHub-hosted CI run.

## 6. Disposable service isolation evidence

Local validation used dedicated, already-running disposable containers, with no production or persistent customer data:

| Service | Container | Loopback port | Use |
|---|---|---|---|
| PostgreSQL 16 | `w03-m18-pg` | `127.0.0.1:55436` | New isolated database `bp_w03_control`; migrations + seed; M18 fixtures |
| Redis 8 | `w03-m18-redis` | `127.0.0.1:6384` | M18 rate-limit/session/cache fixtures |
| S3Mock 5.2.3 | `w03-m18-s3` | `127.0.0.1:9094` | App boot media bucket bootstrap (`S3_CORS_OPTIONAL=true`) |

The local ports differ from the CI job's service ports (`5432`, `6379`, `9090`) only to avoid colliding with other disposable test stacks; CI configuration is static and uses its own fresh per-job services. No external secrets were introduced; CI uses only the existing dev-only service credentials. Protected Group 4 files and primary fixture credentials were not accessed, printed, reset, recovered or rotated.

## 7. Workflow trigger and six-job preservation evidence

**Static YAML/structure check** (Node `js-yaml` from the repo pnpm tree, not an uninstalled parser):

- `on` keys: `["workflow_dispatch"]` — **only manual trigger**. No `push`, `pull_request`, `schedule` or other automatic trigger.
- Job count: **8** (six existing + two new).
- Existing job keys preserved with parsed job-object equality against baseline `HEAD`:
  `build-test`, `m1-2-integration`, `m1-3-integration`, `m1-4-integration`, `architecture-harness`, `m1-14-auth-e2e` — **6/6 preserved**.
- New jobs: `backup-tests`, `m18-platform-integration`.
- Existing job display names unchanged; no existing job body edited.
- `git diff --name-only` (product worktree): `.github/workflows/ci.yml`, `package.json`, `docs/architecture/testing-strategy.md` only.
- `git diff --check`: exit 0.
- No GitHub Actions dispatch, trigger or rerun was performed (local validation only).

**Static workflow lint limitation:** `actionlint` is not installed in the environment and no external installation was attempted; YAML 1.2 parsing plus structural/job-equality assertions and `git diff --check` were run successfully. A future manual GitHub Actions run is required for hosted workflow execution validation.

## 8. Changed-path selection / test discovery mapping validation

The committed-in-worktree documentation is `docs/architecture/testing-strategy.md` **§11.1**. It states that the workflow is manual-only (no path filters), maps changed-path surfaces to job keys, and documents discovery/commands. Validation results:

- Backup discovery: `find tests/backup -maxdepth 1 -name '*.test.mjs' | wc -l` = **16**.
- M18 discovery: `find apps/api/src/platform -name '*.integration.spec.ts' | wc -l` = **4**.
- Existing M18 Vitest gate present: `process.env.M18_INTEGRATION === "1"` and `src/platform/**/*.integration.spec.ts` in `apps/api/vitest.config.ts`.
- Static job assertions: backup command/guard present; M18 PG/Redis service images present; M18 command, discovery guard, S3Mock and env endpoint present.
- No automatic trigger means a manual dispatch runs **all** jobs; changed-path mapping is the documented ownership/local-selection map, not an automatic workflow filter.

## 9. Local command results and exit codes

| Command | Result | Exit |
|---|---|---:|
| `node --test tests/backup/*.test.mjs` | 101 tests passed, 0 failed (16 discovered files) | 0 |
| `pnpm test:backup` | 101 tests passed, 0 failed | 0 |
| `pnpm test:m18` with disposable PG/Redis/S3 env | 4 files passed, 57 tests passed, 0 failed | 0 |
| `pnpm --filter @beauty/api test` with `M18_INTEGRATION=1` and disposable env | same M18 gate: 4 files / 57 tests passed | 0 |
| `pnpm --filter @beauty/db-control db:migrate` | fresh `bp_w03_control`: 3 migrations applied | 0 |
| `pnpm --filter @beauty/db-control db:seed` | cluster + 4 system roles + 7 platform settings | 0 |
| Node `js-yaml` parse + structural assertions | only `workflow_dispatch`; 6/6 existing jobs equal; 8 total jobs | 0 |
| `git diff --check` | clean | 0 |

No unrelated expensive suites were rerun; existing product CI evidence from run `51948729140` was reused as historical baseline only.

## 10. Unresolved issues and limitations

- **No GitHub-hosted run for the new jobs:** per the mission, no dispatch/rerun was allowed. The two added jobs are statically configured and locally command-verified, but a future manually authorized GitHub Actions run is required to produce hosted CI evidence. Do not describe local passes as GitHub-hosted CI success.
- **Product changes are uncommitted:** they remain in `/root/beauty-platform-w0-3` only; the mission prohibited product commit/push. A future authorized commit/PR plus manual dispatch is needed for hosted evidence.
- **Policy/baseline discrepancy:** baseline had push/PR triggers despite the mission's manual-only wording; manual-only was enforced and documented above.
- **Local vs CI ports:** local validation used dedicated loopback ports 55436/6384/9094; CI uses fresh per-job services on 5432/6379/9090. Logic and commands are equivalent.
- **S3Mock dependency:** the M18 job includes disposable S3Mock because the booted platform API media bootstrap requires an S3-compatible endpoint; this is not an external secret or production service.
- **No `actionlint`:** not installed; no network install was attempted. YAML parse/structure checks passed.
- **Formal Wave 0 exit:** W0-3 implementation is locally verified, but the hosted CI execution evidence remains pending. Formal Wave 0 exit should not be declared solely from local output; after a manually authorized run passes all eight jobs, W0-3 gate evidence can be closed and Wave 0 exit recommendation revisited.

## 11. W0-3 acceptance matrix

| Acceptance criterion | Evidence class | Status |
|---|---|---|
| Backup tests discoverable and executable through CI workflow | Static workflow + local command | **Locally verified / static wired**; future hosted run pending |
| Backup tests pass locally | `node --test` / `pnpm test:backup`: 16 files, 101 pass, exit 0 | **Verified locally** |
| `M18_INTEGRATION=1` platform tests wired to disposable PG16/Redis | Static workflow + existing Vitest gate | **Locally verified / static wired**; future hosted run pending |
| M18 tests pass locally against disposable services | 4 files, 57 tests pass, exit 0 | **Verified locally** |
| All six existing CI jobs intact | Parsed base-vs-head job equality, 6/6; 8 total | **Verified statically** |
| Manual-only trigger policy | `on` keys = `["workflow_dispatch"]` only | **Verified statically**; no dispatch performed |
| Changed-path selection and test discovery documented | `testing-strategy.md` §11.1 + command checks | **Verified** |
| No unrelated product logic/protected file change | `git diff --name-only` = 3 allowed files; no product source/test/migration changes | **Verified locally** |
| Reproducible local commands and exit codes | §9 table and logs; all exit 0 | **Verified locally** |
| GitHub-hosted CI run of new jobs | Not run (explicitly prohibited) | **Pending future manual authorization** |

**Technical W0-3 status:** implementation and local verification are complete within the authorized scope. **Formal Wave 0 exit recommendation:** **conditional / not yet unconditional** — recommend a single manually authorized GitHub Actions `workflow_dispatch` on the future authorized product commit; after all eight jobs pass (including `backup-tests` and `m18-platform-integration`), W0-3 CI gate evidence can be accepted and formal Wave 0 exit recommended. No Wave 1, formal M1 entry, deployment, provider activation or launch is authorized.

## 12. Publication and integrity

- **Companion manifest:** `docs/beauty-platform/MVP-wave-0-W0-3-verification-gate-closure.sha256`; it contains the path, exact byte count, SHA-256 and GitHub blob SHA-1 for this report, plus post-publication verification evidence.
- **Publication commit reference:** `PUBLICATION_COMMIT_PENDING` (final report/manifest corrected in the following publication commit; the manifest records the final values).
- **Local product-worktree file hashes** (reported and independently recalculated from the local working files; these are *local* uncommitted values, not GitHub blob claims):

| Product worktree path | Bytes | SHA-256 |
|---|---:|---|
| `.github/workflows/ci.yml` | 26761 | `297f24f8d1d8dd238bbc8b4e0023c5eada2ee7859cf320ca048e5996678603de` |
| `package.json` | 1099 | `a86376b50aaa2e7553395305a5e16227dcacbebc1aee7059e19b5a15e3afd4d0` |
| `docs/architecture/testing-strategy.md` | 42331 | `e05797dc319be9b582a5125c5cd7dbc3697e563d308a7fbe9ded4c0f98f6e9aa` |

- **Verification method:** local SHA-256 and byte counts recalculated; workflow parsed with repo `js-yaml`; base-vs-head job objects compared; no claimed GitHub-hosted execution. Report publication/manifest identity is verified after publication and recorded in the companion manifest; values not independently recalculated are not presented as verified.
- **No product commit/push/PR/merge/tag, no CI dispatch/rerun, no product source/test/migration/infrastructure change, no protected Group 4 access, no primary fixture credential access.**
