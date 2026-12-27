# M9 — GitHub & Telegram Integrations

Status: **Complete (code + wire tests); live delivery requires owner credentials**

## Implemented
- GitHub client (`src/modules/github/client.ts`): App JWT (RS256) or PAT resolution, `getRepo`,
  `getRefSha`, `createBranch`, `createPullRequest`, `createIssue`, `getCommitStatus`; typed errors
  (`NOT_FOUND` etc.); webhook route with timing-safe signature verification on the raw body.
- Telegram service (`src/modules/telegram/service.ts`): owner link codes (single use, expiring), webhook
  verification, commands `/projects`, `/status`, `/new`, `/approvals`, `/approve`, `/reject`, `/pause`,
  `/resume`, `/cancel`; role checks on commands; replies are explicit on errors.
- Notifications service: durable rows, delivery attempts, failures recorded without throwing.

## Verification
- `tests/recovery/recovery.test.ts` — GitHub wire tests against a local fake server (paths, auth header,
  bodies, PR/issue mapping, 404 mapping), App JWT structure, PAT resolver; Telegram link + commands incl.
  viewer denial; notification failure recording.

## Open item
Live GitHub write (branch/PR) and live Telegram Bot API delivery need credentials the owner controls; both
are documented in `docs/integrations/README.md` and `docs/deployment/deployment-guide.md`.
