# AI Development Orchestrator — Using It and Prompting It

This guide is about working with the Orchestrator: how to hand it work, what a good brief looks like,
how the text you write becomes tasks and acceptance criteria, and how to steer a run that is running,
failed or finished.

## 1. The mental model

Think of the Orchestrator as a small engineering team with a strict process. You supply **outcomes and
constraints**; it plans the work, writes the acceptance criteria, assigns roles and models, runs coding
agents, reviews the result independently, may send it back for remediation, and stops at a quality gate
you can trust. You are not writing step-by-step commands, you are writing a brief and a definition of
done.

What your text directly controls:

1. The **objective** (for `NEW_PROJECT`) or the **change request** (for `FEATURE` / `BUGFIX` runs). This
   is the first input to request analysis, product requirements, architecture, milestones and task
   decomposition.
2. The **project policy**: `testCommands`, `maxRemediationLoops`, `maxRunMinutes`, `approvals.*`,
   `allowedPaths` / `deniedPaths`, `allowNetwork`, `defaultEngine`, `maxConcurrentTasks`.
3. The **budget** (`limitUsd`, `hardLimit`).
4. **Project memory notes** (`CONSTRAINT`, `DECISION`, …): durable context that planners, implementers
   and reviewers all see.
5. **Approvals** — a delivery approval, and approval of sensitive actions.
6. Task-level edits when you want to be surgical: add a task, change its acceptance criteria, add a
   dependency, retry or cancel it.

Everything else (requirements, milestones, task split, reviewer prompts) is derived by the
Orchestrator from the above.

## 2. Five ways to give the Orchestrator work

| Way | Best for | How |
|---|---|---|
| New project | A project that does not exist yet | Dashboard home form, Telegram `/new <name> \| <objective>`, or `POST /api/v1/projects` then `POST /api/v1/projects/:id/workflows` with `kind: NEW_PROJECT` |
| Change request | An existing project or an existing repository, including a project already delivered | Telegram `/change <project> \| <request>`, or a run with `kind: FEATURE` and `input.request` |
| Bug fix | A defect on an existing project | Same as a change request, with `kind: BUGFIX` and `input.request` describing symptom, reproduction and expected behaviour |
| Direct task | One precise piece of work | `POST /api/v1/projects/:id/tasks` (title, description, roleKey, acceptanceCriteria), then let a run pick it up or advance the run |
| Constraint / decision | Standing rules the model must respect ("stdlib only", "do not touch `migrations/`") | `POST /api/v1/projects/:id/memory` with kind `CONSTRAINT` or `DECISION` |

A repository-backed project also needs `repositoryUrl` on the project and a GitHub integration record
when you want a pull request. The clone is unauthenticated, so the repository must be public.

## 3. Writing the brief

The brief is the only thing standing between you and a vague plan. What the planners do with it:

- **Request analysis** extracts summary, goals, constraints, open questions and assumptions.
- **Product requirements** produces requirements with criteria.
- **Architecture** produces components, decisions and risks.
- **Milestones** and **task decomposition** produce small, independently verifiable tasks with
  acceptance criteria, roles and dependencies.
- **Reviews** check the delivered work against the task description and the acceptance criteria.

Therefore include, in plain language:

1. **Outcome** — what should exist when the work is done, in one or two sentences.
2. **Where** — repository, module, CLI entry point or file that must change (for change requests).
3. **Behaviour** — the exact inputs and outputs or states that matter. Examples beat adjectives:
   "`--slug "Hello, World!"` prints `hello-world`".
4. **Verification** — the command that proves it (`python3 -m unittest discover -s tests`,
   `npm test`, `make verify`) and, if you have it, put it in `policy.testCommands`.
5. **Constraints** — language, standard library only, no network, style rules, files that must not
   change.
6. **Non-goals** — what must not be built. This is what keeps scope from growing.
7. **Definition of done** — the checks you would run yourself.

Keep every acceptance criterion checkable **offline, inside the workspace**: a unit test, a typecheck, a
lint run, a committed file. A criterion that needs a live API key, a paid account, a third-party
service or a document only you can supply becomes a blocking finding in review, because nothing in the
sandbox can satisfy it. State such external dependencies as a constraint or an open question instead.

## 4. Templates

### 4.1 New project brief

```text
Build nidkit: a small Python package that turns text into URL slugs.

Deliverables
- nidkit/slug.py with slugify(text): lowercase, replace runs of non-alphanumerics with one hyphen,
  trim hyphens at both ends, keep Unicode letters.
- nidkit/__main__.py: `python3 -m nidkit --slug TEXT` prints the slug; `--version` prints 0.1.0.
- tests/test_slugify.py and tests/test_cli.py, runnable with `python3 -m unittest discover -s tests`.
- README.md with usage examples.

Definition of done
- The three commands above work offline; the test suite passes with no external dependencies.

Constraints
- Python 3 standard library only, no network, no third-party packages.
- Fixture examples that must be asserted: "Hello, World!" -> "hello-world"; "  Multiple   Spaces  " ->
  "multiple-spaces"; "---already--slugged---" -> "already-slugged"; "!!!" -> ""; "A1 B2" -> "a1-b2".
```

### 4.2 Change request on an existing project

```text
Add a --uppercase flag to the CLI entry point of nidkit.
- When --uppercase is passed, the printed slug is upper-cased; without it behaviour is unchanged.
- Cover both paths in tests (flag on and flag off).
- Document --uppercase in the existing README usage section.
Do not change the slug rules themselves. Verify with `python3 -m unittest discover -s tests`.
```

Send it from Telegram:

```text
/change cmy85qv9e000fo1ivsse8ghve | Add a --uppercase flag to the CLI entry point …
```

or from the API:

```bash
curl -s -X POST $API/api/v1/projects/$PROJECT_ID/workflows \
  -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"kind":"FEATURE","idempotencyKey":"uppercase-flag","input":{"request":"Add a --uppercase flag to the CLI entry point …"}}'
```

What happens next: the run plans **only** that change (the list of delivered tasks is given to the
planners so they do not re-plan it), creates new tasks, executes, reviews and gates them; older
delivered tasks stay `DONE`.

### 4.3 Bug-fix request

```text
Bug: `python3 -m nidkit --slug ""` crashes with IndexError instead of printing an empty line.
Reproduction: run the command above.
Expected: prints an empty line and exits 0.
Fix it minimally and add a regression test in tests/test_slugify.py.
```

### 4.4 Constraints that apply to every task

Add a memory note once and it stays context for planners and reviewers:

```bash
curl -s -X POST $API/api/v1/projects/$PROJECT_ID/memory \
  -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"kind":"CONSTRAINT","title":"Stdlib only","content":"Use the Python standard library only; no third-party packages and no network access.","importance":5}'
```

### 4.5 Standard verification commands

```bash
curl -s -X PATCH $API/api/v1/projects/$PROJECT_ID \
  -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"policy":{"testCommands":["python3 -m unittest discover -s tests"],"maxRemediationLoops":6}}'
```

`testCommands` are run by the orchestrator itself after each attempt and recorded as `test_run`
evidence, so reviewers see them regardless of what the agent claims.

## 5. Tuning the process per project

| Policy key | Effect | Advice |
|---|---|---|
| `maxRemediationLoops` | How many review → remediation cycles a run may spend (default 6) | Keep 6 for real work; lower only when you want a quick signal |
| `testCommands` | Commands the orchestrator runs itself as evidence | Put the real project test command here |
| `maxRunMinutes` | Wall-clock ceiling for a run (default 240) | Raise for large repositories, lower for experiments |
| `approvals.deliveryApproval` | Whether delivery needs the owner (default true) | Leave true; set false only for sandboxes |
| `approvals.unapprovedSpendThresholdUsd` | Spend above which approval is required | Use it as a spend tripwire |
| `allowedPaths`, `deniedPaths` | Paths the agent may or may not touch | `deniedPaths: ["migrations/"]` is a cheap guard |
| `allowNetwork` | Whether agents may use the network | `false` makes runs reproducible and cheap |
| `defaultEngine`, `maxConcurrentTasks` | Engine and parallelism | Keep defaults unless you know why |

Budget: every project gets a hard limit (`DEFAULT_PROJECT_BUDGET_USD`, default 25 USD). Change it
with `PUT /api/v1/projects/:id/budget {"limitUsd":5,"hardLimit":true}`.

## 6. Reading a run

Everything is in `GET /api/v1/workflows/:id` (and Telegram `/status`):

- `status` — `RUNNING`, `WAITING_APPROVAL`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`.
- `stage` — where the run is in the pipeline (see the features guide for the stage list).
- `state.remediationLoops` and `state.gateHistory` — how many remediation cycles were spent and how many
  blocking findings each gate saw. A series like `[13, 5, 0]` is convergence; a flat series triggers
  `REMEDIATION_STAGNATED`.
- `error` — `{class, code, message}` when the run failed: `QUALITY_GATE_FAILED`, `REMEDIATION_STAGNATED`,
  `REMEDIATION_EXHAUSTED`, `BUDGET_BLOCKED`, `RUN_LIMIT_EXCEEDED`, …
- Reviews: `GET /api/v1/projects/:id/reviews` — kind, verdict, summary, findings.
- Tasks: `GET /api/v1/projects/:id/tasks` — status, attempts, acceptance criteria.
- Cost: `GET /api/v1/projects/:id/cost-summary`.
- Events: `GET /api/v1/workflows/:id/events` — the ordered history, including
  `QUALITY_GATE_EVALUATED` with reasons and blocking finding ids.

Typical gate reasons and what to do:

| Reason | Meaning | Your move |
|---|---|---|
| `TASKS_NOT_DONE` | A task failed or is blocked | Look at that task's attempts and error; retry it or fix the blocking dependency |
| `BLOCKING_FINDINGS_OPEN` | Open CRITICAL/HIGH findings | Let remediation run; if the finding is wrong, resolve it with a justification (`POST /api/v1/findings/:id/resolve`) |
| `REVIEWS_MISSING` | A required review has not run yet | Usually transient; the next pass runs it |
| `REVIEWS_FAILED` | A required review is failing | Inspect the review summary; if only reviews failed, the orchestrator schedules another review pass |
| `BUDGET_BLOCKED` | Budget exhausted | Raise the budget or switch to a cheaper model |

## 7. Steering a run

- **Approve** — the run stops at `OWNER_APPROVAL`; approve with `POST /api/v1/approvals/:id/decide
  {"decision":"APPROVED"}` or Telegram `/approve <id>`. Rejecting fails the delivery.
- **Pause / resume / cancel** — `POST /api/v1/workflows/:id/pause`, `/resume`, `/cancel`
  (Telegram `/pause`, `/resume`, `/cancel <runId>`).
- **Resume a failed run** — `POST /api/v1/workflows/:id/resume` clears the error, resets the remediation
  budget and re-enters at the right stage (`IMPLEMENTATION` when tasks are unfinished, `QUALITY_GATE`
  when every task is in review). Use it after you fixed the cause (a provider key, a budget, a finding,
  a task's acceptance criteria), not as a blind retry.
- **Mid-run instructions** — a new message does not change tasks of a run that is already running. Pause
  or cancel it, or wait for it to finish, then send a change request. Editing the project objective
  affects only future planning; already created tasks keep their criteria.
- **Task edits** — `PATCH /api/v1/tasks/:id` for description or acceptance criteria,
  `POST /api/v1/tasks/:id/retry` after a failure, `POST /api/v1/tasks/:id/cancel` to drop a task.

## 8. Anti-patterns

- **Vague outcome** — "make the app better", "clean this up". The planners cannot turn that into
  verifiable criteria; you get generic tasks and generic reviews.
- **Unverifiable criteria** — "send a message on Slack", "use the production database", "compare with the
  document I have". Nothing in the sandbox can satisfy these, and reviewers correctly block them. Write
  the offline-checkable part as the criterion and the external part as a constraint.
- **Scope dump** — one brief with five features produces dozens of tasks, a long run and a large bill.
  One outcome per run; use change requests for the rest.
- **Adjectives instead of examples** — "handle punctuation nicely" versus "`!!!" -> `""`". Give the
  fixtures.
- **Fighting the gate** — resolving findings without changing the work, or repeatedly resuming a stalled
  run, only spends budget. Fix the cause, then resume.
- **Secrets in the brief** — never paste API keys or passwords into an objective, a change request or a
  memory note; they end up in prompts, artifacts and the audit trail. Provider keys belong in the
  provider registry.

## 9. Two real examples

**New project to a pull request** (project `cmy8fje010003o13lh6fj2s5z`, 13 minutes, $0.057): the
objective asked for a Python package `nidkit` with `--version` and `--slug`, unit tests and a README,
all verifiable offline. The run was created against a real repository, the orchestrator planned 13
tasks, converged through gates `13 → 5 → 0`, committed the workspace to `orchestrator/run-n9wuz1ba` and
opened PR #1.

**Change request on a delivered project** (run `cmy8otkkh0004o17yiaay8lqv`, 6 minutes, $0.040): the
request "Add a `--uppercase` flag to the CLI entry point …" produced exactly five change tasks
(register the flag, apply the casing, tests, verification, README), one remediation cycle and
`COMPLETED`, leaving the 17 earlier tasks untouched.

## 10. FAQ

**Why did my run fail?** Open the run: `error.code` gives the class (`QUALITY_GATE_FAILED`,
`BUDGET_BLOCKED`, `REMEDIATION_STAGNATED`, `RUN_LIMIT_EXCEEDED`, …), `state.gateHistory` shows the
trend, and the blocking findings say what the reviewers saw. Fix the cause and resume.

**Why does a review demand something my brief never asked for?** Reviewers check the task description,
the acceptance criteria and the project constraints. Something in one of them implied it. Adjust the
task criteria or add a `CONSTRAINT` memory note, then let the next pass re-review.

**Can I change the model in the middle of a project?** Yes — edit the model registry or the role
routing; the next selection uses it. Tasks that already finished keep their reviews.

**Can I add my own task?** Yes: `POST /api/v1/projects/:id/tasks` with a title, a description, a
`roleKey` and acceptance criteria. Give it dependencies if the order matters.

**What does a run cost?** It depends entirely on your provider and models. The two examples above were
0.04 and 0.06 USD on paid DeepSeek/Qwen models on OpenRouter. The project budget caps it.
