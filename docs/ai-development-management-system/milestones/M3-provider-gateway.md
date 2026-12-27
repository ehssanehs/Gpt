# M3 — Provider Gateway

Status: **Complete** (mock + wire-level validated; live provider run needs owner credential)

## Implemented
- Provider registry CRUD (`src/routes/registry.ts`): keys are write-only; `apiKey`/`headers` encrypted at
  rest (AES-256-GCM, key from `ORCHESTRATOR_ENCRYPTION_KEY`); responses expose only `hasApiKey`.
- Model registry per provider with capability flags, context window and pricing (`pricingKnown` explicit).
- Adapters: OpenAI-compatible (covers OpenRouter, DeepSeek, self-hosted via baseUrl), Anthropic (native
  Messages API), Gemini (native generateContent), Mock.
- Gateway (`src/modules/providers/gateway.ts`): retry with exponential backoff on retryable errors,
  ordered provider fallback, rate-limit classification, timeout, token usage extraction, cost computation
  and `CostEntry` recording (unknown pricing recorded as such — never guessed).
- Health check and model discovery endpoints (`POST /api/v1/providers/:key/check`,
  `GET /api/v1/providers/:key/models`), plus `GET /api/v1/providers` never returning secrets.

## Verification
- `tests/adapters/adapters.test.ts` — wire-format assertions for each adapter against a local fake HTTP
  server (headers, paths, payload shape, response parsing, error mapping).
- `tests/integration/stack.test.ts` — retry + fallback, rate-limit handling, cost accounting, unknown
  pricing, budget hard-block.
- `tests/api/api.test.ts` — secret never returned/listed; DB ciphertext is prefixed `v1:` and does not
  contain the plaintext; invalid provider kind rejected (422).

## Open item
A real provider call from inside the Orchestrator requires an owner-provided API key (no key was
provisioned for this environment; the host's Hermes key is not reused by design).
