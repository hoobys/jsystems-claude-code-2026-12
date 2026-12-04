# Implementation plan — Hardware Service Decision Copilot (`hsdc`)

> **Status: DRAFT, awaiting human review.** Nothing in this plan runs until the reviewer approves it in chat. Approval authorises the orchestrator to execute the whole matrix autonomously. Pushing and opening the pull request still need a separate explicit approval.

| | |
|---|---|
| Plan name | `hsdc` (briefs: `docs/.agent-briefs/hsdc-<task-id>-<short-name>.md`) |
| Scope | The whole application: PRD Phase 1 (MVP) **and** Phase 2 (analytics, override statistics, case list) |
| Sources of truth | [PRD](../PRD.md) · [ADR-000](../ADR/000-main-architecture.md) · [ADR-001](../ADR/001-ai-integration.md) · [ADR-002](../ADR/002-decision-pipeline.md) · [ADR-003](../ADR/003-database.md) · [ADR-004](../ADR/004-frontend.md) · [ADR-005](../ADR/005-knowledge-base.md) · [ADR-006](../ADR/006-analytics.md) · [returns policy](../policies/returns-policy.md) · [complaints policy](../policies/complaints-policy.md) · [design guidelines](../design-guidelines.md) · [root AGENTS.md](../../AGENTS.md) |
| Branch / delivery | Branch `app-implementation`. **One pull request for the whole application** into `main`, opened after explicit approval to push. The human merges |
| Tracking | The **Status** column of the matrix in Section 4. GitHub Issues are disabled on `hoobys/jsystems-claude-code-2026-12`; task IDs `T-xx` are used in this plan and in the orchestrator's task list |
| Orchestrator | Claude Opus 5.5, normally in a new session started with `/goal implement this plan: @docs/plans/hsdc-implementation-plan.md` |

---

## 1. Starting point

- **Branch:** `app-implementation`. `app/` contains only `README.md`, so there is no `package.json`, source, test or entry point yet. The build, test and start commands are created in T-10 and T-11.
- **Prepared and verified, not yet committed** (T-00 commits them):
  - the PRD, the ADRs and the policies;
  - root `AGENTS.md`;
  - `.gitignore`;
  - `opencode.json`;
  - this plan.
- **Runtime:** Node 24.22.1 (`node:sqlite`, SQLite 3.53.4), npm 11.19.1. pnpm is not used.
- **Credentials:** `OPENROUTER_API_KEY` is set as a Windows user environment variable and is visible to processes. No `.env` file is needed. Every other variable has a default (ADR-000 §7).
- **Live endpoints verified:**
  - Jev `typesafe/jev-1.14` with a photo through `POST https://openrouter.ai/api/v1/systemone`: about $0.00004 per call, under 1 s.
  - The LLM `openai/gpt-6-luna` is listed with image, tools and structured outputs.
- **Tools available:**
  - OpenCode 2.2.5: `openrouter/openai/gpt-6-luna` and free `opencode/*` models; permissions in `opencode.json`, verified headless.
  - `npx ctx7` (0.13.1): works without a key.
  - `@playwright/cli` 0.1.25, installed globally.
  - `gh`.
  - Claude Code subagents with `model: sonnet | haiku | opus`.

---

## 2. Operating rules for this plan

### 2.1 Autonomy, gates and budget

- **Execution:** the orchestrator executes the matrix from T-00 to T-61 autonomously, phase after phase, without pausing for review between phases. Independent reviews (T-46, T-55) are done by a fresh Opus subagent.
- **Human gates:** only approval of this plan, approval to push and open the PR (T-62), and the merge.
- **Budget stop:**
  - The orchestrator records the OpenRouter cost of each full `npm test` from the per-step `usage` stored by the app and the eval report.
  - It **stops and asks** the human when a single full `npm test` costs more than **$1.00**, or when the cumulative model spend of this plan passes **$25**.
  - It never reduces cost by skipping, faking or narrowing real-endpoint tests.
- **Ambiguity:** if a worker or the orchestrator finds a difference between this plan, the PRD, the ADRs or AGENTS.md, the row becomes `blocked` and the orchestrator asks the human. It never guesses.

### 2.2 Roles and workers

- **Orchestrator — Claude Opus 5.5.** It:
  - writes every brief, picks the worker per row and reviews every diff;
  - reproduces the checks;
  - is the only agent that stages (`git add <named paths>`), commits or switches branches.
- **Workers** edit only their assigned files, return a diff summary with observed results, and cannot change scope or accept their own work.

| Worker | How it runs | Used for |
|---|---|---|
| Sonnet 5.5 subagent | Agent tool, `subagent_type: general-purpose`, `model: sonnet` | Most implementation rows (TDD, AI SDK v7, multi-file) |
| Haiku 5.5 subagent | Agent tool, `model: haiku` | Small rows that the brief specifies completely |
| OpenCode + GPT-6 Luna | `opencode run -m openrouter/openai/gpt-6-luna` (headless, Section 2.3) | Broad reading or research split into parallel runs, and the bounded coding row T-15 |
| OpenCode free model | `opencode run -m opencode/mimo-v2.6-flash-free` (or `opencode/deepseek-v4.1-flash-free`; check `opencode models` on the day) | Fallback research when OpenRouter credit is not available |
| Fresh Opus 5.5 reviewer | Agent tool, `model: opus`, given only the diff and the documents | Independent reviews T-46 and T-55 |

**Escalation:** a row that fails acceptance twice moves up one level (free → Luna → Haiku → Sonnet → Opus), with the failed evidence in the new brief.

**No custom roles:** ad hoc subagents with exact briefs cover every row, so `.claude/agents/` stays empty.

If the harness cannot run subagents, the orchestrator executes the same rows sequentially with the same gates.

### 2.3 OpenCode headless

Run from the repository root in PowerShell 7:

```powershell
New-Item -ItemType Directory -Force .agent-logs | Out-Null
$null | opencode run -m openrouter/openai/gpt-6-luna -f docs/.agent-briefs/hsdc-<task-id>-<short-name>.md "Do the task described in the attached brief. Report contradictions instead of guessing." 2>&1 | Tee-Object -FilePath .agent-logs/hsdc-<task-id>-<short-name>.log
```

- **Model flag:** `-m provider/model`.
- **Brief:** attached with `-f`.
- **Input:** `$null |` closes stdin.
- **Permissions:** the repository `opencode.json` is an ordered ruleset; the last matching rule wins.
  - Everything is denied by default.
  - Read, search and edit are allowed, except `.env*` files and `.git/`.
  - Shell is limited to `npm`, `npx`, `node`, `git status`, `git diff` and `git log`.
  - A headless dry run on 2026-12-04 confirmed that `git commit` is rejected with "Permission denied: shell".
  - Never use `--auto`.
- **Logs:** `.agent-logs/` (gitignored). Use `--format json` for machine-readable output, and `-s <id>` or `-c` to continue a session.

### 2.4 Documentation rule (copied into every brief)

1. Run the tool's own help first: `<tool> --help` or `<tool> <command> --help`.
2. For libraries, use Context7: `npx ctx7 library <name> "<q>"`, then `npx ctx7 docs <id> "<q>"`, with the IDs from [ADR-000 §2](../ADR/000-main-architecture.md), matched to the pinned version. The Context7 MCP is the second option.
3. Use the web only as a fallback, preferring the official links in ADR-000 §2.
4. Research that reads many pages or files goes to a subagent or an OpenCode run, and only conclusions come back.

### 2.5 Testing rules (from ADR-000 D-07 and root AGENTS.md)

- **One command:** `npm test` is the only test command. It runs lint → typecheck → Vitest (unit, integration, eval) → Playwright, against the real OpenRouter LLM and the real Jev endpoint. It fails at once when `OPENROUTER_API_KEY` is missing.
- **No fakes:** there is no fake, stub or replay mode in application code. E2E and manual tests use the real application and real endpoints.
- **Captured responses:** unit tests of pure response-mapping functions use responses captured from real calls in T-20, never shapes taken from documentation.
- **During red/green:** a worker may run the same runner on its own test files (for example `npx vitest run tests/integration/ai/jev.live.test.ts`). These are the same real-endpoint tests.
- **Handoff gate:** the full `npm test`.
- **Photos:** uploads in tests and QA use only `assets/example-images/` under its README rules.
- **Separate checks:** build, test execution (discovery counts, skips, failures) and application startup are reported separately. A green build does not prove startup or the user flow.

### 2.6 Briefs and plan lifecycle

- **When:** each brief is compiled just before dispatch and saved as `docs/.agent-briefs/hsdc-<task-id>-<short-name>.md`.
- **Brief contents:**
  - the goal and the observable outcome;
  - the exact editable files, and the files that must not be touched;
  - the rows running concurrently and their files;
  - predecessor outputs and current contracts (excerpts, not only links);
  - relevant source excerpts;
  - ordered steps, starting with the failing test;
  - test inputs and expected results;
  - the verification commands;
  - the rules in 2.4 and 2.5;
  - links to the PRD and ADR sections;
  - what to report back.
- **Commits:** briefs and status updates are committed while the work runs (`Docs: …`). Worker logs stay out of Git.
- **Cleanup:** after the Definition of Done, the plan, the briefs and `docs/qa/` working files are deleted in one commit. Git history keeps them.

---

## 3. Phases

| Phase | Content | Rows |
|---|---|---|
| P0 | Commit the specification baseline | T-00 |
| P1 | Scaffold, test harness, database, domain logic, knowledge base, contracts | T-10 to T-17 |
| P2 | AI adapters, case write path, decision pipeline, chat | T-20 to T-25 |
| P3 | User interface | T-30 to T-32 |
| P4 | Evaluation, E2E, manual QA, traceability, MVP review | T-40 to T-46 |
| P5 | Phase 2 features: analytics, statistics, case list | T-50 to T-55 |
| P6 | Final verification, documentation sync, pull request, cleanup | T-60 to T-63 |

---

## 4. Dependency matrix (authoritative)

Status values: `todo` · `in progress` · `review` · `done` · `blocked`. Only the orchestrator updates the column.

Every implementation row follows TDD:

1. **Red:** a failing behavioural test, run, and its failure message recorded.
2. **Green:** the minimal code that makes it pass.
3. **Refactor:** clean up while the tests stay green.
4. **Handoff gate:** `npm test`.

Every row ends in **one focused commit** (`Area: summary`), made by the orchestrator after it has read the diff and reproduced the checks. Paths are relative to `app/` unless they start with `docs/`, `assets/` or the repository root.

### P0 — Specification baseline

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-00 Commit baseline | The approved specification and agent configuration are in Git | All sources of truth | Plan approved | Orchestrator (Opus) | None (staging only): `docs/PRD.md`, `docs/ADR/*`, `docs/policies/*`, `AGENTS.md`, `.gitignore`, `opencode.json`, `docs/plans/hsdc-implementation-plan.md` | Every relative link in `docs/` resolves. `git status` shows no `.agent-logs/` entries. Commits: `Docs: PRD, ADRs and policies for HSDC`, `Tooling: agent rules, ignores and OpenCode permissions`, `Docs: implementation plan hsdc` | done |

### P1 — Scaffold and foundations

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-10 Scaffold | A Next.js 16.5 app in `app/` with pinned dependencies, shadcn and the 4 AI Elements components, and smoke routes for `node:sqlite` and sharp | ADR-004 §3 steps 1-10, D-401-D-403, §9; ADR-000 §3 | T-00 | Sonnet 5.5. Owns the **lockfile**; no concurrent rows | All of `app/`, with the original `app/README.md` content merged back; `app/AGENTS.md` per ADR-004 §9 | `npm run build` passes; `npm run dev` and `npm run start` both serve `/api/_smoke/db` (product count 60 from a temporary seeded DB) and `/api/_smoke/image` (`../assets/example-images/phone-2.jpeg` compressed to baseline JPEG, 387×516); `npm ls` shows the pinned versions; `next.config.ts` has no `cacheComponents`/`reactCompiler` (TAC-004-04). Build, startup and smoke results reported separately. Commit `Tooling: scaffold Next.js app` | todo |
| T-11 Test harness and env | `npm test` is the only test script (lint → typecheck → Vitest projects unit/integration/eval → Playwright); env validation with defaults; key guard; `test.db` wiring; ESLint boundary and TypeScript rules | ADR-000 §7, D-07, §10 TAC-01/02/04/05; ADR-003 §3.3; ADR-004 §9 | T-10 | Sonnet 5.5 | `package.json` (scripts only), `vitest.config.mts`, `playwright.config.ts`, `eslint.config.mjs`, `tests/setup/*`, `tests/lint-fixtures/*`, `src/server/env.ts`, `.env.example` | Red: running `npm test` with `OPENROUTER_API_KEY` removed from the child environment exits within 5 s with "OPENROUTER_API_KEY is required for tests" → green. Unset `LLM_MODEL` resolves to `openai/gpt-6-luna` and unset `JEV_MODEL` to `typesafe/jev-1.14` (unit). Lint fixtures for `any`, `as`, `stepCountIs`, `generateObject` and `components → server` imports fail lint. Commit `Tests: single real-endpoint test command` | todo |
| T-12 Database layer | `db:setup`, `db:migrate`, `db:reset`; writer and read-only connections; migrations 001 and 002; `scripts/explain-plans` | ADR-003 §3, §4, §7, D-301-D-303; PRD AC-69 | T-11 | Sonnet 5.5 | `src/server/db/*`, `db/migrations/001_sample_indexes.sql`, `db/migrations/002_case_tables.sql`, `scripts/db-*.mjs`, `scripts/explain-plans.mjs`, `instrumentation.ts`, `data/.gitkeep`, `tests/integration/db/*` | Red: setup idempotency, checksum guard, startup refusal with pending migrations, read-only refusal of INSERT/DROP/PRAGMA/ATTACH, each of the four query plans using its index → green. TAC-003-01 row counts 60/800/5042/6880/435. Concurrent with T-14 and T-17. Commit `Backend: SQLite setup, migrations and connections` | todo |
| T-13 Read repositories and read APIs | `GET /api/orders/{id}` and `GET /api/meta` return the ADR-000 §6 DTOs from the seeded DB | PRD AC-02, AC-11-AC-16; ADR-000 §6; ADR-003 §5 | T-12, T-17 | Haiku 5.5: fully specified read-only queries | `src/server/repositories/order-read.ts`, `complaint-read.ts`, `product-read.ts`, `src/app/api/orders/[orderId]/route.ts`, `src/app/api/meta/route.ts`, `tests/integration/api/orders.test.ts`, `tests/integration/api/meta.test.ts` | Red: real order ids picked by documented queries (single item, multi item, cancelled, pending, missing, non-numeric) → green; response under 2 s. Concurrent with T-15, T-16, T-30, T-40. Commit `Backend: order lookup and meta API` | todo |
| T-14 Domain: dates, rules, policies, register | Pure `domain/dates`, `domain/rules`, `domain/policies`; `config/known-issues.json`; register↔policy parity test | ADR-002 §3.2, §3.3, §3.7; ADR-005 §3.2; PRD AC-21-AC-26; policies | T-11 | Sonnet 5.5: boundary-critical logic | `src/domain/dates/*`, `src/domain/rules/*`, `src/domain/policies/*`, `config/known-issues.json`, `tests/unit/domain/{dates,rules,policies}*` | Red first for each ADR-002 §8 boundary (day 0/14/15; 2024-07-01 vs 2024-06-30; 29 Feb; month-end clamp; batch dates) → green. 100% branch coverage (TAC-002-01). No I/O imports. Concurrent with T-12 and T-17. Commit `Backend: date and rule engine` | todo |
| T-15 Knowledge base | Card loader validated against `products`; `getCardForProduct`, `getKnownIssues`, `searchCards` | ADR-005 §3-§5, D-501 | T-12, T-14 | OpenCode + GPT-6 Luna: a bounded module with a complete spec. Escalate to Sonnet after 2 failed acceptances | `src/server/kb/*`, `tests/unit/kb/*`, `tests/integration/kb/*` | Red: ADR-005 §8 scenarios (12 cards match the DB; "pęknięcia szkła" → Pixelon P9 Pro; product 30 → null) → green; search under 5 ms. Concurrent with T-13, T-16, T-30, T-40. Commit `Backend: product card knowledge base` | todo |
| T-16 Domain: combination and thresholds | Pure `combine`, `checkProposal`; the thresholds schema and the initial `config/decision-thresholds.json` (`jevModel: typesafe/jev-1.14`) | ADR-002 §3.5, §3.6, D-203; PRD 11.4, AC-29-AC-31, AC-35, AC-37, AC-52 | T-14 | Sonnet 5.5 | `src/domain/combination/*`, `src/domain/thresholds/*`, `config/decision-thresholds.json`, `tests/unit/domain/combination*` | Red: one test per outcome line and per next-step line, plus the precedence pairs from ADR-002 §8 (rule-locked + injection → `rejected` + `send_to_human`; Jev unavailable + rule-locked → human; seller + rule-locked → human; `image_usable = false` → ask) → green. 100% branch coverage. Commit `Backend: decision combination logic` | todo |
| T-17 Shared contracts | The zod schemas and types used by both the UI and the API: case form, order DTO, case view model, `CaseUIMessage` with `progress` and `evaluation` data parts, error shape, Polish dictionary | ADR-000 §6; ADR-001 §5; ADR-004 §4.5, §5 | T-11 | Orchestrator (Opus): a contract hotspot | `src/lib/schemas/*`, `src/lib/ui-message.ts`, `src/lib/errors.ts`, `src/lib/i18n-pl.ts`, `tests/unit/lib/*` | Unit tests on the schemas with the exact Polish messages of AC-04-AC-10 and AC-09. Later contract changes go through the orchestrator. Commit `Backend: shared API and message contracts` | todo |

### P2 — AI adapters and decision pipeline

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-20 Real response captures | Verbatim captures of live Jev calls (complaint and return question sets, each with a compressed real photo) and one live vision call, with date, endpoint, request (photo replaced by its file name, no key), status, headers, body and snapshot; Jev answer mapping tested on them | AGENTS.md capture rule; ADR-002 §2, §3.4 mapping; ADR-000 D-07 | T-16, T-17 | Sonnet 5.5 | `tests/fixtures/captures/*.json`, `tests/fixtures/captures/README.md`, `scripts/capture-*.mjs`, `src/domain/jev-mapping/*`, `tests/unit/domain/jev-mapping*` | No `sk-or-` string in any capture (grep). Snapshot `typesafe/jev-1.14-…`. Red: noul/choice/refusal mapping tests on the captures (ADR-002 §8) → green. Usage and cost per call reported (input for the budget in 2.1). Commit `Tests: recorded real Jev and vision responses` | todo |
| T-21 Jev adapter | `JevClient.judge` with `fetch` to `/api/v1/systemone`, photo asset, image header, timeout and retry, zod validation; state builder; both question sets including `instructions_in_case_text` | ADR-002 §3.4, D-201, D-202; ADR-000 D-04; PRD AC-27, AC-28 | T-20 | Sonnet 5.5 | `src/server/ai/jev/*`, `tests/unit/ai/jev-state.test.ts`, `tests/integration/ai/jev.live.test.ts` | Red: the state contains no ISO date and no number except booleans and counts (TAC-002-02); live contract test (5 answers, probabilities in [0,1], snapshot prefix, unreferenced asset → `unavailable`); logs contain no base64 or customer text → green. Concurrent with T-22 and T-23. Commit `Backend: Jev decision adapter` | todo |
| T-22 LLM provider and vision | `modelFor(role)` with per-role settings and defaults; versioned vision prompts (complaint/return); structured `ImageDescription` | ADR-001 §4.1, §4.2, D-101; ADR-000 D-03 | T-20 | Sonnet 5.5 | `src/server/ai/openrouter/*`, `src/server/ai/vision/*`, `src/server/ai/prompts/vision-*.md`, `tests/integration/ai/vision.live.test.ts` | Red: live tests on every compressed photo from `assets/example-images/` (schema-valid, Polish `summary_pl`, no assertion about the visible condition) → green. TAC-001-01 lint passes. Concurrent with T-21 and T-23. Commit `Backend: OpenRouter provider and image analysis` | todo |
| T-23 Case write path | `POST /api/cases` (multipart, magic-byte detection, compression per ADR-000 D-05), `GET /api/cases/{id}`, `GET /api/cases/{id}/image`, `POST /api/cases/{id}/decision`, `CaseRepository` | PRD AC-04-AC-10, AC-17, AC-45-AC-50; ADR-000 §6, D-05; ADR-003 §4, §5; ADR-004 §4.4 | T-12, T-17 | Sonnet 5.5 | `src/server/repositories/case-repository.ts`, `src/server/images/*`, `src/app/api/cases/route.ts` (POST), `src/app/api/cases/[id]/route.ts`, `src/app/api/cases/[id]/image/route.ts`, `src/app/api/cases/[id]/decision/route.ts`, `tests/integration/api/cases*.test.ts` | Red, one test per AC: complaint without a description → 400; 11 MB → 413; GIF → 415; `laptop-1.png` accepted as JPEG; WEBP accepted; stored file is a baseline JPEG ≤ 1568 px, ≥ 280 px, without metadata; phone-2 not upscaled; confirm twice → 409; override reason < 10 chars → 400; case saved before any model call. → green. Concurrent with T-21 and T-22. Commit `Backend: case submission and decisions` | todo |
| T-24 Pipeline and evaluate route | `POST /api/cases/{id}/evaluate` streams `data-progress`, `data-evaluation` and the first message; persists everything; resumes from the failed step; finishes on client disconnect | PRD 4.1-4.7, AC-19, AC-20, AC-32-AC-37, AC-43, AC-51-AC-53; ADR-001 §4.3, §4.4, §4.6, D-102, D-103; ADR-002 §3.1, §3.6 | T-15, T-21, T-22, T-23 | Sonnet 5.5 (high effort). Escalate to Opus if the conflict check or the stream persistence fails review twice | `src/server/pipeline/*`, `src/server/ai/agent/proposal.ts`, `src/server/ai/agent/first-message.ts`, `src/server/ai/agent/context.ts`, `src/server/ai/prompts/proposal-*.md`, `src/server/ai/prompts/message.md`, `src/app/api/cases/[id]/evaluate/route.ts`, `tests/integration/pipeline/*` | Red: live pipeline tests, one per path (qualifying known issue; day 15 rule-locked; seller fault; cancelled order; injection on an expired case → `rejected` + `send_to_human`; Jev failure forced with `JEV_TIMEOUT_MS=1` → human), plus the disconnect-persistence test → green. Time to first token measured against AC-32. This is the integration checkpoint for T-15, T-21, T-22 and T-23. Commit `Backend: decision pipeline and streamed proposal` | todo |
| T-25 Case chat with tools | `POST /api/cases/{id}/chat` with full case context and the read-only tools `lookupOrder`, `getCustomerHistory`, `searchProductCards` | PRD 4.8, AC-40-AC-44; ADR-001 §4.5, TAC-001-04; ADR-005 §3.4 | T-24 | Sonnet 5.5 | `src/server/ai/agent/chat.ts`, `src/server/ai/agent/tools/*`, `src/server/ai/agent/context.ts` (extend only), `src/app/api/cases/[id]/chat/route.ts`, `tests/integration/chat/*` | Red: live tests from ADR-001 §9 (tool count equals a DB query; refusal to change data with the DB unchanged; "jaka była data zakupu?" recall; off-topic decline) → green. Commit `Backend: case chat with read-only tools` | todo |

### P3 — User interface

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-30 Theme and layout | Brand tokens in Tailwind `@theme`, Poppins, logo and favicon, header with nav and business date, status colours | PRD 9.1; ADR-004 §4.5; [design guidelines](../design-guidelines.md); `assets/design-tokens.json` | T-10, T-17 | Haiku 5.5: mechanical token mapping. Escalate to Sonnet on a visual mismatch | `src/app/globals.css`, `src/app/layout.tsx`, `src/components/layout/*`, `public/logo.svg`, `public/favicon.png`, `tests/unit/ui/layout/*` | Red: a render test (logo, app name, business date from `/api/meta` mocked in jsdom; a UI unit test, not an endpoint test) → green. A `playwright-cli` screenshot of `/` compared with `assets/homepage.png` (primary `#800000`, Poppins). Concurrent with T-13-T-16 and T-40. Commit `Frontend: brand theme and layout` | todo |
| T-31 Case form page | `/cases/new` with every PRD 9.2 element and validation; navigates to `/cases/{id}` after submit | PRD 4.7, 9.2, AC-01-AC-16; ADR-004 §4.1, §4.2 | T-13, T-17, T-23, T-30 | Sonnet 5.5 | `src/app/cases/new/page.tsx`, `src/app/page.tsx`, `src/components/form/*`, `tests/unit/ui/form/*` | Red: UI unit tests for each validation message and the multi-item order select → green. Manual check against the running app with a real order id and a real photo, with a screenshot. Concurrent with T-24/T-25. Commit `Frontend: case form` | todo |
| T-32 Case page | `/cases/[id]`: progress, streamed chat with AI Elements components, "Dlaczego?" panel, decision bar in 4 states, reload and resume | PRD 4.1-4.9, 9.3, AC-36, AC-38-AC-41, AC-43, AC-45-AC-51; ADR-004 §4.2, §4.3; ADR-001 §4.4, §4.5 | T-24, T-25, T-30, T-31 | Sonnet 5.5 | `src/app/cases/[id]/page.tsx`, `src/components/case/*`, `src/components/ai-elements/*` (styling only), `tests/unit/ui/case/*` | Red: UI unit tests for the decision bar states and the panel labels ("poniżej progu", "bez wpływu — decyduje reguła", "nie dotyczy") → green. One complaint run end to end against real models, with a screenshot. Commit `Frontend: case chat, panel and decision bar` | todo |

### P4 — Evaluation, E2E, QA and MVP review

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-40 Evaluation set | `eval/cases.jsonl` with ≥ 30 cases covering ADR-002 §3.8 (fixed and image-consistency labels, real order ids, real photos); `eval/README.md` with the queries used to pick the order ids | PRD AC-54, AC-55, AC-58; ADR-002 §3.8; policies | T-00, T-12 | Sonnet 5.5: careful policy labelling. The orchestrator reviews every label against the policies | `eval/cases.jsonl`, `eval/README.md`, `tests/unit/eval/cases-schema.test.ts` | A schema-validation unit test over the file: every case valid; tags cover all 9 reason categories, every register entry, day 14/15, month 24/25, 2 injection cases, order not found, cancelled order, mismatch. Orchestrator label review recorded in the commit message. Concurrent with P1-P3 (disjoint files). Commit `Tests: labelled evaluation set` | todo |
| T-41 Eval runner and tuner | The eval Vitest project runs every case through the real pipeline, writes `eval/results/<run>.jsonl` (gitignored) and `eval/reports/<date>-<snapshot>.md`, and fails on critical errors or AC-58 cases; `npm run eval:tune` (no model calls); option-order bias rerun | ADR-002 §3.8, D-203, TAC-002-04; ADR-000 TAC-06 | T-24, T-40 | Sonnet 5.5 | `tests/eval/*`, `scripts/eval-tune.mjs`, `eval/reports/.gitkeep` | Red: scorer unit tests on hand-made `EvalResult` objects (pure scoring, no endpoint) → green; a live run of 3 cases. Commit `Tests: evaluation runner and threshold tuner` | todo |
| T-42 First eval and tuning | A committed eval report; tuned `config/decision-thresholds.json` linked to it; a second `npm test` run that validates the tuned values | PRD AC-56-AC-58 | T-41, T-32 | Orchestrator (Opus): error analysis. Prompt fixes go back as new rows for the T-22/T-24 files | `config/decision-thresholds.json`, `eval/reports/*.md` | Zero critical errors; AC-58 cases correct; per-category table present; option-order disagreement ≤ 10%. Commit `Tests: tuned Jev thresholds from eval run` | todo |
| T-43 MVP E2E | Playwright against `next build && next start` with real models: one complaint (qualifying known issue, confirm → `ai`), one return (override with a reason → `human`), reload and resume | ADR-000 §10, TAC-07; PRD AC-32, AC-45, AC-46, AC-50 | T-32 | Sonnet 5.5 | `tests/e2e/complaint.spec.ts`, `tests/e2e/return.spec.ts`, `tests/e2e/helpers/*` | Asserts code-determined facts (rule rows, status badge, DB row, `decision_source`), not LLM wording. Photos from `assets/example-images/` via `setInputFiles`. Time to first token logged. Commit `Tests: MVP end-to-end journeys` | todo |
| T-44 MVP Manual QA | AGENTS.md Manual QA with `playwright-cli` on the running app: every touched screen screenshotted, the full flow with a follow-up question, the Jev error state (`JEV_TIMEOUT_MS=1`), Polish UI, no console errors, brand comparison | AGENTS.md "Manual QA"; ADR-004 TAC-004-03 | T-42, T-43 | Orchestrator (Opus) | `docs/qa/mvp-qa.md`, `docs/qa/img/*` | The report lists steps, screenshots and findings. Every defect becomes a new matrix row before the MVP is done. Commit `Docs: MVP manual QA evidence` | todo |
| T-45 MVP traceability | A table mapping each Phase 1 PRD AC to its test, eval or QA evidence | PRD §6 Phase 1 ACs | T-44 | Haiku 5.5. The orchestrator verifies a 20% sample | `docs/qa/traceability.md` | No Phase 1 AC is left without evidence; gaps become rows. Commit `Docs: MVP AC traceability` | todo |
| T-46 MVP independent review | Findings from a fresh reviewer, all resolved | AGENTS.md "Code Review Rules"; ADR TACs | T-45 | Fresh Opus 5.5 subagent: `/code-review high` on the branch diff, plus `/security-review` | None. Fixes become new rows | The orchestrator verifies each finding; no open `important` finding remains | todo |

### P5 — Phase 2 features

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-50 SQL guard and audit storage | Pure `sql-guard`; migration `003_analytics.sql`; `AuditLogRepository` | PRD AC-62, AC-64; ADR-006 §3.2 steps 1-4 and 7; ADR-003 §4 | T-46 | Sonnet 5.5 | `src/domain/sql-guard/*`, `db/migrations/003_analytics.sql`, `src/server/repositories/audit-log.ts`, `tests/unit/domain/sql-guard*`, `tests/integration/db/audit*` | Red: the ADR-006 §8 guard cases in upper, lower and mixed case (TAC-006-01) → green; the migration applies on a copy of `lab.db`. Commit `Backend: analytics SQL guard and audit log` | todo |
| T-51 Query executor | Child-process executor with an authorizer allowlist, row limit, timeout kill and respawn, and an attempt counter | PRD AC-63, AC-65; ADR-006 §3.2 steps 5-6, D-602 | T-50 | Sonnet 5.5 | `src/server/analytics/executor/*`, `tests/integration/analytics/executor*` | Red: forbidden table; direct `DROP TABLE` with the table surviving; infinite CTE stopped within the timeout + 1 s; respawn; 50-row truncation; attempts exhausted → green (TAC-006-02/04). Concurrent with T-53. Commit `Backend: sandboxed analytics query executor` | todo |
| T-52 Analytics agent, route and page | `POST /api/analytics/chat` with `runSql`, `data-table` and `data-sql` parts and a clarifying question for vague periods; `/analytics` page with example chips and the "Pokaż SQL" toggle | PRD 4.10, 9.5, AC-59-AC-61, AC-65; ADR-006 §3.1, D-601 | T-51 | Sonnet 5.5 | `src/server/analytics/agent/*`, `src/server/ai/prompts/analytics.md`, `src/app/api/analytics/chat/route.ts`, `src/app/analytics/page.tsx`, `src/components/analytics/*`, `tests/integration/analytics/agent*`, `tests/unit/ui/analytics/*` | Red: live oracle tests (6 rephrased questions whose numbers equal the oracle SQL); "ostatnio" → a clarifying question and no audit row → green. Commit `Feature: support manager analytics chat` | todo |
| T-53 Override statistics and case list | `GET /api/analytics/overrides`, `GET /api/cases`, the `/cases` page with filters | PRD 4.11, 9.4, AC-66, AC-67; ADR-006 §3.3 | T-50 | Haiku 5.5: parameterised queries with a fixed spec. Escalate to Sonnet on failure | `src/server/repositories/stats-read.ts`, `src/app/api/analytics/overrides/route.ts`, `src/app/api/cases/route.ts` (add the GET export only; the POST from T-23 stays unchanged), `src/app/cases/page.tsx`, `src/components/cases/*`, `tests/integration/api/cases-list*`, `tests/integration/api/overrides*` | Red: counts and percentages over cases created through the real `POST /api/cases` in the test setup → green. Concurrent with T-51. Commit `Feature: override statistics and case list` | todo |
| T-54 Phase 2 E2E and QA | E2E for the blocked `DROP TABLE` attempt and for an analytics question with a table and the SQL toggle; manual QA of `/analytics` and `/cases`; Phase 2 traceability rows | ADR-006 §8; PRD AC-59-AC-67 | T-52, T-53 | Sonnet 5.5 (E2E); orchestrator (QA) | `tests/e2e/analytics.spec.ts`, `docs/qa/phase2-qa.md`, `docs/qa/traceability.md` (append) | E2E asserts the table survives, there is no successful non-SELECT audit row, and the refusal message is shown when SQL was attempted. Screenshots compared with the brand. Commit `Tests: analytics end-to-end and QA` | todo |
| T-55 Phase 2 independent review | Fresh reviewer findings resolved | AGENTS.md "Code Review Rules" | T-54 | Fresh Opus 5.5 subagent: `/code-review high` + `/security-review`, focused on the SQL path | None. Fixes become new rows | No open `important` finding | todo |

### P6 — Delivery

| Task | Observable outcome | PRD/ADR links | Prerequisites | Owner/model | Editable files | Verification and handoff | Status |
|---|---|---|---|---|---|---|---|
| T-60 Final verification | `npm run db:reset -- --yes` and `npm run db:setup`; `npm test` green against real endpoints (per-project discovery counts, 0 skips, 0 failures); `next build && next start` startup confirmed separately; a final manual QA smoke | Section 6 | T-55 | Orchestrator (Opus) | `app/README.md` (run instructions) | Evidence (commands, counts, cost of the run) quoted in the commit message and the PR description. Commit `Docs: run instructions` | todo |
| T-61 Documentation sync | ADRs and `app/AGENTS.md` describe the implemented system | ADR-000 §1; ADR-004 §9 | T-60 | Orchestrator (Opus) | `docs/ADR/*`, `app/AGENTS.md` | Link check; diff review. Commit `Docs: sync ADRs with implementation` | todo |
| T-62 Pull request | One PR `app-implementation` → `main`: summary, AC traceability, eval report, QA evidence, test counts | — | T-61, approval to push | Orchestrator (Opus) | None | `git push` and `gh pr create` only after explicit approval. The agent never merges | todo |
| T-63 Plan cleanup | The plan, briefs and `docs/qa/` working files are deleted after the merge | Section 2.6 | PR merged | Orchestrator (Opus) | Deletions only | One commit or a follow-up PR, as the human prefers | todo |

---

## 5. Critical path, parallelism, hotspots, failure handling

**Critical path:**

T-00 → T-10 → T-11 → T-14 → T-16 → T-20 → T-21 → T-24 → T-25 → T-32 → T-43 → T-42 → T-44 → T-45 → T-46 → T-50 → T-51 → T-52 → T-54 → T-55 → T-60 → T-61 → T-62

**Parallel batches** (disjoint files; each worker's brief names the concurrent rows):

| Batch | Rows | Why safe |
|---|---|---|
| B1 | T-12 ∥ T-14 ∥ T-17 (orchestrator) | `server/db` vs `domain` vs `lib` |
| B2 | T-13 ∥ T-15 ∥ T-16 ∥ T-30 ∥ T-40 | Disjoint folders; no dependency installs (the lockfile is frozen after T-10) |
| B3 | T-21 ∥ T-22 ∥ T-23 | `ai/jev` vs `ai/openrouter + vision` vs `repositories + images + case routes` |
| B4 | T-31 ∥ T-24 | UI form vs pipeline |
| B5 | T-51 ∥ T-53 | `analytics/executor` vs `stats + case list` |

**Shared-file hotspots** (serialised; after the first row only the orchestrator changes them):

- `package.json` / `package-lock.json`: only T-10 installs. A later dependency is added by the orchestrator between batches.
- `src/lib/*` contracts (T-17).
- `db/migrations/*` (T-12, T-50; never edited after commit).
- `config/decision-thresholds.json` (T-16 creates it, T-42 tunes it).
- `src/app/api/cases/route.ts` (T-23 POST, then T-53 GET).
- `src/server/ai/agent/context.ts` (T-24, then T-25).
- `eslint.config.mjs`, `vitest.config.mts`, `playwright.config.ts` (T-10/T-11).
- `app/AGENTS.md` and root `AGENTS.md` (orchestrator only).

**Checkout:** one checkout and no worktrees, because no row needs parallel edits of the same file.

**Failure handling and rollback:**

- **Worker failure:** one retry with a rewritten brief containing the evidence, then escalation (2.2).
- **Worker reports a contradiction:** the row becomes `blocked` and the orchestrator asks the human (2.1).
- **Bad commit:** `git revert <sha>` of that task's single commit.
- **Database:** `npm run db:reset -- --yes` rebuilds it from the CSVs. Migrations are immutable: fix forward with a new numbered file.
- **Eval regression after a prompt or threshold change:** restore the prompt file or `config/decision-thresholds.json` from the last commit that has a passing report.
- **OpenRouter outage or exhausted credit:** execution pauses at the next test gate. Research rows may continue on OpenCode free models; tests are never skipped or faked.
- **Context7 unavailable:** use the official links in ADR-000 §2 and say so in the report.

**Smaller fallback**, applied in this order if time or model access runs out:

1. Stop after T-46. The MVP is complete; Phase 2 (P5) is a separate PRD phase.
2. Reduce the chat tools to `lookupOrder` and record the partial AC-42 in the PR.
3. Minimum demonstrable slice: T-00-T-24 + T-31 + a reduced T-32 + the T-43 complaint journey, which shows form → image → rules → Jev → proposal → confirm on real endpoints.

---

## 6. Definition of Done (whole plan)

1. Every PRD acceptance criterion AC-01 to AC-69 has evidence (a test, the eval report or a QA screenshot) in `docs/qa/traceability.md`.
2. All TACs in ADR-000 to ADR-006 hold.
3. `npm test`, the only test command, passes against the real OpenRouter LLM and Jev endpoints, with per-project discovery counts, zero skips and zero failures reported.
4. The committed eval report has zero critical errors and all AC-58 cases correct, and the thresholds in `config/decision-thresholds.json` link to it.
5. `next build && next start` startup is verified separately from the build and the tests. Manual QA of every screen is done with screenshots compared to the brand reference, and no console errors.
6. The independent reviews T-46 and T-55 have no open `important` finding.
7. The ADRs and `app/AGENTS.md` describe the implemented system (T-61).
8. One PR into `main` is opened after approval and merged by the human.
9. After the merge, this plan, `docs/.agent-briefs/hsdc-*` and the `docs/qa/` working files are deleted (T-63).

---

## 7. First task and review gate

- **Review gate:** the human reviews this draft and approves it in chat.
- **First task after approval: T-00.** The orchestrator commits the specification baseline in three focused commits. T-10 (scaffold) follows immediately.
