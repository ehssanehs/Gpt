# M8 — Cost Accounting & Governance

Status: **Complete**

## Implemented
- `CostEntry` per provider call / attempt (tokens in/out, model, pricing status, estimated USD).
- Pricing source: model registry (`inputCostPer1M`, `outputCostPer1M`, `pricingKnown`). Unknown pricing is
  recorded as `UNKNOWN`, counted in `unknownPricingEntries`, and never silently estimated.
- Project cost summary (`GET /api/v1/projects/:id/cost-summary`) and global usage (`GET /api/v1/costs/usage`,
  ADMIN), shown in the dashboard.
- Budget policy: per-run, per-project and monthly limits enforced inside the workflow (hard stop with
  explicit error and run state; no infinite loops).

## Verification
- `tests/integration/stack.test.ts` — cost computation, unknown pricing counters, budget hard-block.
- `tests/workflow/workflow.test.ts` — budget POLICY path stops execution explicitly.
- Live smoke: project cost summary returned `totalEstimatedUsd: 0.006653`, `unknownPricingEntries: 0`.
