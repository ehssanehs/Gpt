# M7 — Quality Gates & Independent Reviews

Status: **Complete**

## Implemented
- Review model: `Review` (kind, verdict, summary, reviewer role) + `Finding` (severity, status, detail).
- Reviewer roles are distinct from the executor role (independent review stage).
- Quality gate (`src/domain/quality/gate.ts`): BLOCKING severities (CRITICAL/HIGH) block delivery; findings
  can be resolved; remediation tasks are generated for open blocking findings and the review is repeated.
- Verification evidence: test runs reported by the agent are recorded (`testsRun`); missing evidence is
  treated as verification failure rather than success.

## Verification
- `tests/domain/domain.test.ts` — gate evaluation for blocking/non-blocking findings.
- `tests/workflow/workflow.test.ts` — remediation + re-review resolves findings before delivery; persistent
  failures do not reach DONE.
