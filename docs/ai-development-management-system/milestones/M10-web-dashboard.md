# M10 — Web Dashboard

Status: **Complete (build verified; pages served)**

## Implemented
- Next.js 15 App Router + React 19 + Tailwind CSS 4 (`web/`), client-side auth with bearer token
  (`localStorage`), API base via `NEXT_PUBLIC_API_URL`.
- Pages: Dashboard (stats, create project + start workflow, projects table), Login, Project detail
  (runs, milestones, approvals approve/reject, tasks with retry/cancel, reviews, memory add, cost),
  Registry (providers with write-only keys + check + models refresh + delete, models, coding agents with
  discovery, execution engines, roles + seed defaults, routing preview), Approvals, Executions (project
  selector, cancel running), Reviews (findings + resolve), Costs, Settings (system status, provider health,
  Telegram link code, settings editor, recent jobs).
- Production build succeeds: 10 routes, each page type-checked and prerendered/SSR.

## Verification
- `cd web && npm run build` → success (routes listed in build output).
- `next start` served `/`, `/login`, `/registry` with HTTP 200 on the host while the API/worker were live.
