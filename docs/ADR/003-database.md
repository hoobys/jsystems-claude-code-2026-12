# ADR-003: Database (driver, seed, migrations, schema, connections, indexes)

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`

---

## 1. Scope

Covers:

- the SQLite driver choice;
- seeding from `course-materials/exercise-data/`;
- migrations;
- the app's own tables;
- the writer and read-only connections;
- indexes, with measured query plans.

The SQL guard and text-to-SQL decision for analytics are specified in 006. Their storage (audit log) is defined here.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Node.js `node:sqlite` (Node 24.22.1) | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | `DatabaseSync`, `readOnly`, `setAuthorizer`, `timeout` |
| SQLite query planner | https://www.sqlite.org/eqp.html | `EXPLAIN QUERY PLAN` |
| SQLite authorizer | https://www.sqlite.org/c3ref/set_authorizer.html | Action codes for the read-only guard |
| SQLite WAL | https://www.sqlite.org/wal.html | Concurrent reader + writer |
| Exercise data README | `course-materials/exercise-data/README.md` | Loader, tables, rules (never connect to production) |
| Next.js `serverExternalPackages` | https://nextjs.org/docs/app/api-reference/config/next-config-js/serverExternalPackages | Not needed for built-in modules (verify with a smoke test) |

### Facts verified on this machine (2026-12-03)

- **Runtime:** Node `v24.22.1`, npm `11.19.1`, SQLite `3.53.4` (bundled in `node:sqlite`). `require('node:sqlite')` prints no experimental warning. The module is a release candidate since Node 24.15.
- **Loader:** `node course-materials/exercise-data/load-sqlite.mjs` creates `lab.db` in the **current working directory**, **deleting any existing file first**. It loaded 60 products, 800 customers, 5042 orders, 6880 order items and 435 complaints.
- **Read-only mode:** `new DatabaseSync(path, { readOnly: true })` rejects `DROP TABLE` with "attempt to write a readonly database".
- **Authorizer:** `setAuthorizer` that allows only `SQLITE_SELECT`, `SQLITE_READ` and `SQLITE_FUNCTION` denies `PRAGMA writable_schema` and `ATTACH` at prepare time ("not authorized").
- **`prepare` and multiple statements:** `prepare("SELECT 1; DROP TABLE products")` **succeeds and silently ignores the tail**. The single-statement check must therefore be done explicitly (006).
- **Long queries:** `node:sqlite` has no interrupt or progress-handler API. A `worker_threads` worker running a long query **could not be terminated** (`worker.terminate()` did not return within 20 s). Killing a **child process** running the same query stopped it in about 1.5 s. Query timeouts therefore use a child process (006).
- **FTS5** is compiled in (`CREATE VIRTUAL TABLE … USING fts5` works). It is available if the knowledge base grows (005).

---

## 3. Component Design

### 3.1 Driver: built-in `node:sqlite`

See D-301. All DB access goes through `src/server/db/`, which is marked `server-only`.

### 3.2 One file, two connections

- **File:** `DATABASE_PATH`, default `app/data/lab.db`. It is gitignored by the existing `*.db` rule, and `app/data/` keeps only a `.gitkeep`.
- **Writer connection** (`getWriterDb()`):
  - opened with `timeout: 5000` (busy timeout);
  - then `PRAGMA journal_mode = WAL`, `PRAGMA foreign_keys = ON`, `PRAGMA synchronous = NORMAL`.
  - Only `CaseRepository`, `AuditLogRepository` and the migration runner import it. An ESLint `no-restricted-imports` rule allows `getWriterDb` only in those three files.
- **Read-only connection** (`getReadDb()`):
  - opened with `readOnly: true`;
  - installs the authorizer: allow `SQLITE_SELECT`, `SQLITE_READ`, `SQLITE_FUNCTION` and `SQLITE_RECURSIVE`; deny everything else.
  - Used by `OrderReadRepository`, `ComplaintReadRepository`, the chat tools and the case view reads.
- **Analytics executor** (Phase 2): opens its **own** read-only connection with the same authorizer plus a table allowlist, inside a child process (006).
- **Caching:** connections are cached on `globalThis`, so Next.js dev hot reload does not open a new handle on every edit. They are closed on process exit.
- **Smoke test:** the first implementation task is a route handler and an integration test that open both connections under `next dev` and `next start`. This confirms that Next 16 resolves the `node:sqlite` built-in without configuration. If bundling fails, the fix is to keep the import in a `server-only` module and add the module to `serverExternalPackages`. Record the outcome in this ADR.

### 3.3 Seed and setup scripts (`app/scripts/`)

| npm script | Behaviour |
|---|---|
| `db:setup` | If `DATABASE_PATH` does not exist: run the existing loader `../course-materials/exercise-data/load-sqlite.mjs` with the working directory set to the folder of `DATABASE_PATH` (the loader writes `lab.db` there, so the file name must be `lab.db`). Then run `db:migrate`. Idempotent: it never deletes an existing database |
| `db:migrate` | Apply pending migrations (3.4) through the writer connection |
| `db:reset` | Deletes `DATABASE_PATH`, its `-wal`/`-shm` files and `UPLOAD_DIR` contents, then runs `db:setup`. Requires `--yes`; without it, it prints what would be deleted and exits 1 |

- **Not modified:** the loader and the CSVs are not modified or copied, and no new sample data is generated (PRD Out of Scope).
- **Test databases:** integration and E2E tests use a dedicated file `app/data/test.db`. Wiring:
  - `npm test` first runs `db:setup` and then copies `lab.db` (and nothing else) to `test.db`, so tests never touch the developer's cases.
  - The Vitest setup file sets `DATABASE_PATH=./data/test.db` and `UPLOAD_DIR=./data/test-uploads` before any module is imported.
  - The Playwright `webServer` runs `npm run build && npm run start` with the same two variables in its `env`.

### 3.4 Migrations

- **Files:** plain SQL in `app/db/migrations/`, named `NNN_short_name.sql`, applied in lexical order.
- **Runner:**
  - creates `schema_migrations(version TEXT PRIMARY KEY, name TEXT, checksum TEXT, applied_at TEXT)`;
  - applies each pending file inside a transaction on the writer connection;
  - records its SHA-256;
  - fails if an applied file's checksum has changed. Applied migrations are immutable: fix forward with a new file.
- **Startup check:** at server start (`instrumentation.ts` `register`), the server compares the files with `schema_migrations` and **refuses to start** with "Pending migrations: run npm run db:setup" if any are pending. It does not auto-apply.
- **Planned files:**

| File | Content | Phase |
|---|---|---|
| `001_sample_indexes.sql` | Indexes on the sample tables (3.6) | 1 |
| `002_case_tables.sql` | `cases`, `evaluations`, `rule_results`, `jev_judgments`, `agent_proposals`, `chat_messages`, `final_decisions` + indexes | 1 |
| `003_analytics.sql` | `analytics_sessions`, `analytics_messages`, `sql_audit_log` + indexes | 2 |

---

## 4. Data Structures (app tables)

Types are SQLite affinities. Dates are ISO strings: `YYYY-MM-DD` for business dates, and ISO-8601 UTC for timestamps. JSON columns are `TEXT`, so key order is preserved (AI SDK persistence guidance). All app ids are `TEXT` (prefix + random): `case_…`, `eval_…`, `msg_…`.

### cases

| Column | Type | Notes |
|---|---|---|
| id | TEXT PK | `case_` + 12 chars. The URL id |
| case_number | INTEGER UNIQUE | Human-readable sequence shown in the UI (`Sprawa #123`) |
| type | TEXT | `complaint` \| `return` (CHECK) |
| order_id | INTEGER NULL | FK → orders.id when found; the raw entered value is kept in form_json |
| order_item_id | INTEGER NULL | FK → order_items.id |
| product_id | INTEGER NULL | Resolved product (002 §3.2) |
| category | TEXT | Form value |
| model | TEXT | Form value |
| purchase_date_form | TEXT | Form value |
| purchase_date_used | TEXT | Used by the rules |
| purchase_date_source | TEXT | `order` \| `form` |
| reason_category | TEXT | CHECK in the 9 categories |
| description | TEXT NULL | ≤ 2000 chars |
| image_path | TEXT | Relative to `UPLOAD_DIR` |
| image_bytes | INTEGER | Compressed size |
| business_date | TEXT | `BUSINESS_DATE` at submission |
| status | TEXT | `submitted` \| `analyzing` \| `proposal_ready` \| `needs_human` \| `needs_info` \| `decided` \| `failed` |
| form_json | TEXT | Raw validated form payload |
| created_at, updated_at | TEXT | |

### evaluations

| Column | Type | Notes |
|---|---|---|
| id | TEXT PK | |
| case_id | TEXT FK | |
| run_no | INTEGER | UNIQUE (case_id, run_no) |
| from_step | TEXT | `image` \| `rules` |
| status | TEXT | `running` \| `done` \| `failed` |
| failed_step | TEXT NULL | `image` \| `jev` \| `proposal` |
| error_code | TEXT NULL | Sanitised code only |
| image_description_json | TEXT NULL | 001 §4.2 + model, prompt_version |
| facts_json | TEXT | CaseFacts |
| jev_response_id, jev_model_snapshot | TEXT NULL | |
| jev_unavailable | INTEGER | 0/1 |
| combined_outcome | TEXT NULL | |
| combined_next_step | TEXT NULL | Final next step after the proposal check |
| rule_locked, conflict | INTEGER | 0/1 |
| combination_trace_json | TEXT | |
| thresholds_json | TEXT | Thresholds file content used |
| chat_additions_json | TEXT NULL | |
| usage_json | TEXT | Tokens and cost per step |
| started_at, finished_at | TEXT | |

### rule_results

| Column | Type | Notes |
|---|---|---|
| evaluation_id | TEXT FK | PK (evaluation_id, rule_id) |
| rule_id | TEXT | R-ORDER … R-MISMATCH |
| value | TEXT | |
| indicator | TEXT | `pass` \| `fail` \| `neutral` |
| detail_json | TEXT NULL | e.g. known-issue entries |

### jev_judgments

| Column | Type | Notes |
|---|---|---|
| evaluation_id | TEXT FK | PK (evaluation_id, question_key) |
| question_key | TEXT | |
| question_type | TEXT | `noul` \| `choice` |
| value | TEXT | incl. `unavailable`, `not_applicable` |
| shown_probability | REAL NULL | |
| raw_probabilities_json | TEXT NULL | |
| threshold | REAL NULL | |
| below_threshold, overridden_by_rule | INTEGER | 0/1 |

### agent_proposals

| Column | Type | Notes |
|---|---|---|
| evaluation_id | TEXT PK FK | |
| model, prompt_version | TEXT | |
| decision | TEXT | `accepted` \| `rejected` \| `partial_refund` |
| next_step | TEXT | As proposed by the agent |
| cited_rules_json | TEXT | |
| known_issue_id | TEXT NULL | |
| conflict | INTEGER | |
| proposal_json | TEXT | Full structured output |
| message_id | TEXT NULL | First message id |

### chat_messages

| Column | Type | Notes |
|---|---|---|
| id | TEXT PK | `msg_…` from the AI SDK id generator |
| case_id | TEXT FK | |
| evaluation_id | TEXT NULL | Set for proposal messages |
| role | TEXT | `user` \| `assistant` |
| ui_message_json | TEXT | Full `UIMessage` (parts incl. `data-*`, tool parts) |
| seq | INTEGER | Order within the case. UNIQUE (case_id, seq) |
| created_at | TEXT | |

### final_decisions

| Column | Type | Notes |
|---|---|---|
| case_id | TEXT PK FK | One final decision per case (AC-49) |
| evaluation_id | TEXT FK | Proposal it relates to |
| decision | TEXT | |
| decision_source | TEXT | `ai` \| `human` (CHECK) |
| action | TEXT | `confirm` \| `override` \| `manual` |
| proposal_decision | TEXT NULL | AI proposal at decision time (for override statistics) |
| reason | TEXT NULL | Required for override/manual, ≥ 10 chars (CHECK) |
| decided_at | TEXT | |

### Phase 2: analytics_sessions, analytics_messages, sql_audit_log

- `analytics_sessions(id TEXT PK, created_at)`
- `analytics_messages`: same shape as `chat_messages`, keyed by session.
- `sql_audit_log`:

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| session_id | TEXT | Chat session id (AC-64) |
| message_id | TEXT NULL | |
| attempt_no | INTEGER | 1-3 (AC-65) |
| sql_text | TEXT | As generated |
| executed_sql | TEXT NULL | After the LIMIT wrapper; NULL when blocked |
| status | TEXT | `ok` \| `blocked` \| `error` \| `timeout` |
| blocked_reason | TEXT NULL | e.g. `not_single_select`, `forbidden_table` |
| error_message | TEXT NULL | SQLite message (internal; not shown raw to the user) |
| row_count | INTEGER NULL | |
| truncated | INTEGER | 0/1 |
| duration_ms | INTEGER NULL | |
| executed_at | TEXT | |

The audit log is written by `AuditLogRepository` on the writer connection, from the parent process, **before** the response is sent. Blocked attempts are logged as well.

---

## 5. Interface Contracts (repositories)

| Repository | Connection | Methods |
|---|---|---|
| `OrderReadRepository` | read-only | `getOrderWithItems(orderId)`, `getCustomer(customerId)` |
| `ComplaintReadRepository` | read-only | `getCustomerHistory(customerId)` (historical `complaints` + app `cases` joined through orders, newest first, max 50) |
| `ProductReadRepository` | read-only | `listCategories()`, `findByName(name)`, `getById(id)` |
| `CaseRepository` | writer | `createCase`, `startEvaluation`, `saveImageDescription`, `saveRules`, `saveJev`, `saveCombination`, `saveProposal`, `appendMessages`, `finishEvaluation`, `failEvaluation`, `saveFinalDecision` (in a transaction with a status update; 409 if one exists), `getCaseView` (reads may use the writer to see its own uncommitted state, otherwise read-only) |
| `AuditLogRepository` | writer | `logSqlAttempt` |

All SQL uses parameterised statements (`?` placeholders). String concatenation of values into SQL is forbidden (ESLint rule over the `prepare(` template literals).

---

## 6. Technical Decisions

### D-301 Built-in `node:sqlite` instead of `better-sqlite3`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The VMs run Windows Server 2025 without C++ build tools. `better-sqlite3` is a native module that needs a matching prebuilt binary or a compiler. The course loader already uses `node:sqlite`.
**Decision:** Use `node:sqlite` (`DatabaseSync`) on Node 24.22.1. Its synchronous API is acceptable for a single-user local app.
**Rejected alternatives:**
- `better-sqlite3`: a native build risk on these VMs (prebuilds can be missing for new Node ABIs), and a second dependency to keep in sync with Node.
- An ORM (Drizzle/Prisma): an extra layer and code generation for 10 tables. Raw parameterised SQL in repositories is easier for agents to verify.
**Consequences:**
- (+) Zero install, the same engine as the loader, verified `readOnly` and `setAuthorizer`.
- (-) No query interrupt API, so analytics timeouts need a child process (006).
- (-) The module is a release candidate, so pin Node 24.x in `engines`.
**Review trigger:** Node marks `node:sqlite` stable with an interrupt API, or the app moves to a multi-user server database.

### D-302 Single database file with separate writer and read-only connections
**Status:** Accepted (user decision)
**Date:** 2026-12-03
**Context:** Analytics and the customer history need to join sample tables with app cases. Agents must not be able to write.
**Decision:** One file (`lab.db`). The sample tables are created by the loader and the app tables by migrations. Writes happen only through `CaseRepository`/`AuditLogRepository` on the writer connection. Every agent-facing read uses the read-only connection with the authorizer.
**Rejected alternatives:**
- Two files with `ATTACH`: `ATTACH` would have to be allowed on the read connection, which weakens the guard, and there are more files to manage.
**Consequences:**
- (+) Joins are simple. Read-only access is enforced by SQLite itself, not by a prompt.
- (-) `db:reset` destroys both the sample data and the cases. Mitigated by the `--yes` flag and the reproducible seed.
**Review trigger:** Cases must survive a reseed of the sample data.

### D-303 Plain SQL migrations with a checksum runner, no auto-apply
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The app tables must be created reproducibly on every participant VM, and agents must not edit the schema silently.
**Decision:** Numbered SQL files, a small runner with checksums, explicit `db:setup`/`db:migrate`, and a startup check that refuses to run with pending migrations.
**Rejected alternatives:**
- Auto-migrate on startup: hides schema changes and can race under `next dev` reloads.
- ORM migrations: rejected together with the ORM (D-301).
**Consequences:**
- (+) Schema history is in Git and reviewable.
- (-) One more command for a fresh checkout (documented in `app/README.md`).
**Review trigger:** More than about 15 migrations, or a need for down-migrations.

---

## 7. Indexes and query plans

`schema.sql` deliberately has no indexes. The queries below are the agent and API lookups and the Phase 2 analytics examples. The plans were measured on 2026-12-03 on the seeded `lab.db` (SQLite 3.53.4) with `EXPLAIN QUERY PLAN`.

| Query (purpose) | Plan before | Index added in `001_sample_indexes.sql` | Plan after |
|---|---|---|---|
| Items of an order with product (order lookup, `lookupOrder`) | `SCAN oi` · `SEARCH p USING INTEGER PRIMARY KEY` | `ix_order_items_order ON order_items(order_id)` | `SEARCH oi USING INDEX ix_order_items_order (order_id=?)` · `SEARCH p USING INTEGER PRIMARY KEY` |
| Customer complaint history (`getCustomerHistory`) | `SCAN c` · `SEARCH o USING INTEGER PRIMARY KEY` | `ix_orders_customer ON orders(customer_id)`, `ix_complaints_order ON complaints(order_id)` | `SEARCH o USING COVERING INDEX ix_orders_customer (customer_id=?)` · `SEARCH c USING INDEX ix_complaints_order (order_id=?)` |
| Complaints per supplier per month since a date (analytics: "rosnąca liczba reklamacji") | `SCAN c` · `SEARCH p …` · `USE TEMP B-TREE FOR GROUP BY` | `ix_complaints_created ON complaints(created_at)` | `SEARCH c USING INDEX ix_complaints_created (created_at>?)` · `SEARCH p …` · `USE TEMP B-TREE FOR GROUP BY` |
| Returns of a product in a quarter and how many accepted (analytics example 2) | `SCAN c` | `ix_complaints_product_type_created ON complaints(product_id, type, created_at)` | `SEARCH c USING INDEX ix_complaints_product_type_created (product_id=? AND type=? AND created_at>? AND created_at<?)` |

More indexes:

- **Sample data:** `ix_orders_date ON orders(order_date)` for orders by period. The `products` table (60 rows) needs no index.
- **App tables (in `002`):**
  - `cases(created_at)`;
  - `cases(order_id)`, used by the customer history join with app cases;
  - `cases(status)`;
  - `evaluations(case_id, run_no)` UNIQUE;
  - `chat_messages(case_id, seq)` UNIQUE;
  - `rule_results(evaluation_id)` and `jev_judgments(evaluation_id)` (primary-key prefix);
  - `final_decisions(decision_source, decided_at)`, used by override statistics.
- **Analytics tables (in `003`):** `sql_audit_log(session_id, executed_at)`.

The plan comparison is repeatable: `scripts/explain-plans` prints the plans for the queries in this table, and an integration test asserts that each "after" plan contains `USING INDEX` or `USING COVERING INDEX`.

---

## 8. Diagrams

### Entity relationship

```mermaid
erDiagram
  customers ||--o{ orders : places
  orders ||--o{ order_items : contains
  products ||--o{ order_items : sold_as
  orders ||--o{ complaints : historical
  products ||--o{ complaints : historical
  orders |o--o{ cases : "verified by"
  order_items |o--o{ cases : "selected item"
  products |o--o{ cases : resolved
  cases ||--o{ evaluations : has
  evaluations ||--o{ rule_results : has
  evaluations ||--o{ jev_judgments : has
  evaluations ||--o| agent_proposals : has
  cases ||--o{ chat_messages : has
  cases ||--o| final_decisions : has
  analytics_sessions ||--o{ analytics_messages : has
  analytics_sessions ||--o{ sql_audit_log : logs
```

### Connections

```mermaid
flowchart LR
  subgraph Next.js process
    CR[CaseRepository] --> W[(writer connection)]
    AL[AuditLogRepository] --> W
    MR[migration runner] --> W
    OR[Order/Complaint/Product read repos] --> R[(read-only connection + authorizer)]
    TOOLS[chat tools] --> OR
  end
  subgraph Child process - Phase 2
    EX[analytics executor] --> R2[(read-only connection + authorizer + table allowlist)]
  end
  W --> F[(data/lab.db WAL)]
  R --> F
  R2 --> F
```

### Sequence — setup on a fresh checkout

```mermaid
sequenceDiagram
  actor Dev
  participant S as npm run db:setup
  participant L as exercise-data/load-sqlite.mjs
  participant M as migration runner
  participant DB as data/lab.db
  Dev->>S: run
  alt lab.db missing
    S->>L: node load-sqlite.mjs (cwd = app/data)
    L->>DB: schema.sql + 5 CSV tables
  end
  S->>M: apply pending
  M->>DB: 001_sample_indexes, 002_case_tables (transactions, checksums)
  M-->>Dev: applied versions
```

---

## 9. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Setup is idempotent | Integration | run `db:setup` twice on a temp folder | the second run applies nothing and deletes nothing | Missing CSV → loader error surfaced |
| Checksum guard | Integration | edit an applied migration | runner exits 1 naming the file | — |
| Startup refuses pending migrations | Integration | DB without `002` | server start fails with the message | — |
| Read-only rejects writes | Integration | INSERT, UPDATE, DELETE, DROP, CREATE on `getReadDb()` | error, data unchanged | `PRAGMA`, `ATTACH`, `VACUUM` denied by the authorizer |
| Writer restricted by lint | Unit (lint) | import `getWriterDb` in a tool file | ESLint error | — |
| Order lookup | Integration | real single-item, multi-item, cancelled and missing order ids | DTOs per 000 §6; under 2 s | id `0`, negative, text |
| Customer history merges app cases | Integration | create a case on a customer's order | the history includes the historical complaints and the new case | Customer with no history |
| Final decision once | Integration | confirm twice | the second call → 409, one row | Concurrent confirm and override |
| Query plans | Integration | the `scripts/explain-plans` queries | each plan uses its index | — |

### Technical acceptance criteria

- TAC-003-01: `npm run db:setup` on a fresh clone creates `app/data/lab.db` with 60/800/5042/6880/435 rows in the sample tables and all migrations applied, and `git status` shows no new tracked files.
- TAC-003-02: No module except `CaseRepository`, `AuditLogRepository` and the migration runner can obtain a writable connection (lint rule + integration test).
- TAC-003-03: Every SQL statement in `src/` uses placeholders for values; no template literal with interpolation is passed to `prepare`.
- TAC-003-04: The four query plans in Section 7 use their indexes.
