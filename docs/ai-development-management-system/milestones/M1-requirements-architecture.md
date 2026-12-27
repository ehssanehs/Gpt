# M1 — Requirements & Architecture

Status: **Complete**

## Deliverables
- `docs/product/prd.md` — goals, personas, functional requirements, non-functional requirements, cost policy,
  approval policy, degraded-mode rules, explicit non-goals.
- `docs/architecture/system-architecture.md` — components, boundaries, data flow, deployment topology.
- `docs/architecture/data-model.md` — 30 models / 17 enums, relationships, indexes, retention notes.
- `docs/architecture/api-contracts.md` — every HTTP route, auth level, request/response shape, error codes.
- `docs/architecture/adapter-contracts.md` — provider/agent/engine contracts + extension rules.
- `docs/architecture/workflow.md` — stages, transitions, approvals, remediation, delivery, cancellation.
- `docs/security/security-model.md` — identity, RBAC matrix, secrets, isolation, audit, threat notes.
- `docs/testing/testing-strategy.md` — test pyramid, environment, gates.
- `docs/deployment/deployment-strategy.md` — compose/systemd, backups, upgrades.
- ADRs 0001–0012 — modular monolith, Fastify, PostgreSQL+Prisma, provider gateway, agent/engine separation,
  Postgres durable queue (no Redis), Hermes CLI adapter, Cloudroom boundary, secret storage, auth/RBAC,
  fetch clients, web/Telegram are clients not sources of truth.

## Acceptance
Every later milestone maps to a requirement section here; no code was written before these specifications.
