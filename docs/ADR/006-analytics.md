# ADR-006: Support Manager Analytics (Phase 2)

**Date:** 2026-12-03
**Status:** Accepted (implementation in Phase 2)
**Relates to:** `docs/ADR/000-main-architecture.md`, `docs/ADR/003-database.md`, PRD 4.10, 4.11, 11.6

---

## 1. Scope

Covers:

- the text-to-SQL analytics chat;
- the SQL guard enforced in code;
- query execution with the row limit and timeout;
- the audit log;
- override statistics and the case list query.

Not part of Phase 1.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| AI SDK tools + UI streams | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-ui/streaming-data | `runSql` tool, `data-table` / `data-sql` parts |
| `node:sqlite` | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | Read-only connection, `setAuthorizer` |
| SQLite authorizer action codes | https://www.sqlite.org/c3ref/c_alter_table.html | Allowed actions |
| Node `child_process.fork` | https://nodejs.org/docs/latest-v24.x/api/child_process.html | Query timeout by killing the process |

---

## 3. Component Design

### 3.1 Analytics agent (`server/analytics/agent`)

- **Call:** `streamText` with `ANALYTICS_MODEL` (default `LLM_MODEL`), reasoning `medium`, `stopWhen: isStepCount(6)`, and one tool, `runSql`.
- **Instructions contain:**
  1. **A curated schema description**, not raw DDL. It covers:
     - the tables and their columns, with their meaning;
     - the enum values: `complaints.type` ∈ {complaint, return}; `complaints.decision` ∈ {accepted, rejected, `partial refund` with a space}; the app's `final_decisions.decision` uses `partial_refund`;
     - ISO text dates, so compare with `strftime` or a string range;
     - `BUSINESS_DATE` as "today";
     - quarter boundaries;
     - that `complaints` holds historical data and `cases`/`final_decisions` hold app data.
  2. **Six verified example question → SQL pairs**, the predefined queries kept as few-shot examples. Their results are checked in the integration tests.
  3. **Rules:**
     - one SELECT per step;
     - state the period used;
     - ask a clarifying question instead of querying when the period is vague ("ostatnio", "niedawno") or missing (AC-61);
     - never invent numbers;
     - answer in Polish in at most 5 sentences (AC-59).
- **Result streaming:** the route wraps the stream in `createUIMessageStream`. The `runSql` execute closure writes:
  - a `data-table` part `{ columns, rows (≤ 50), rowCount, truncated }`;
  - a `data-sql` part `{ executedSql }`.

  The model receives the same rows as the tool result. The UI shows the table and hides the SQL behind the "Pokaż SQL" toggle (AC-60).
- **History:** analytics messages are persisted per session (`analytics_messages`), in the same way as the case chat.

### 3.2 SQL guard (`domain/sql-guard`, pure) + executor (`server/analytics/executor`)

Every `runSql` call goes through these layers in order. Any rejection is logged and returned to the model as `{ error: <code>, message }`, never as a raw SQLite stack.

1. **Normalise:** strip `--` and `/* */` comments outside string literals, then trim whitespace and one trailing `;`.
2. **Single statement:** tokenise respecting string literals and quoted identifiers. Any remaining `;` → `not_single_select`. This check is required because `prepare` silently ignores a trailing second statement (verified, 003 §2).
3. **SELECT only:** the first keyword must be `SELECT` or `WITH`. A deny list of keywords outside literals (`INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `DROP`, `ALTER`, `CREATE`, `ATTACH`, `DETACH`, `PRAGMA`, `VACUUM`, `REINDEX`, `ANALYZE`) adds defence in depth. Failure → `not_single_select` with the user message "Dozwolone są tylko pojedyncze zapytania SELECT" (AC-62).
4. **Row limit:** the query is wrapped as an outer `SELECT * FROM ( … ) LIMIT n+1`, with n = `ANALYTICS_ROW_LIMIT` (default 50). Receiving n+1 rows sets `truncated = true` and returns n rows (AC-63).
5. **Execution in a child process:**
   - **Process:** a long-lived child (`child_process.fork`) owns its own `DatabaseSync(path, { readOnly: true })`.
   - **Authorizer:** allows only `SQLITE_SELECT`, `SQLITE_FUNCTION`, `SQLITE_RECURSIVE` and `SQLITE_READ`. `SQLITE_READ` is allowed only on the table allowlist: `products`, `customers`, `orders`, `order_items`, `complaints`, `cases`, `evaluations`, `rule_results`, `jev_judgments`, `agent_proposals`, `final_decisions`.
   - **Denied tables:** `chat_messages`, `analytics_*`, `sql_audit_log` and `schema_migrations` → `forbidden_table`.
   - **Timeout:** the parent starts a timer of `ANALYTICS_QUERY_TIMEOUT_MS` (default 5000). On expiry it kills the child (verified: about 1.5 s to stop a runaway recursive CTE), logs `timeout`, and respawns the child for the next query. A worker thread is not used, because `worker.terminate()` cannot interrupt a running `node:sqlite` statement (verified, 003 §2).
6. **Attempt limit:** the parent counts failed attempts (`blocked`, `error` or `timeout`) per user message. After 3 failures (the first try + 2 corrections, AC-65), `runSql` returns `attempts_exhausted` without executing anything, and the instructions require the final answer "Nie udało się odpowiedzieć na pytanie".
7. **Audit:** every attempt, including blocked ones, is written to `sql_audit_log` by the parent process through `AuditLogRepository` before the tool returns (AC-64).

### 3.3 Override statistics and case list (predefined queries)

- **`GET /api/analytics/overrides?from&to`:** a parameterised query over `final_decisions` joined with `cases` and `products`. It returns the decided count, the overridden count (`decision_source = human` and `action = override`, or `manual` where it differs from the proposal) and the percentage, broken down by `reason_category` and product (AC-66).
  - The same numbers are available in the analytics chat through the tables.
  - A predefined question chip in the UI asks for them.
- **`GET /api/cases`:** a parameterised, paginated query with the filters from 000 §6 (AC-67).

---

## 4. Data Structures

- **SqlAttempt:** `{ sessionId, messageId, attemptNo, sqlText, executedSql|null, status, blockedReason|null, errorMessage|null, rowCount|null, truncated, durationMs|null }`
- **TablePart:** `{ columns: string[], rows: (string|number|null)[][], rowCount, truncated }`
- **SqlPart:** `{ executedSql }`

---

## 5. Interface Contracts

- `POST /api/analytics/chat`: input `{ sessionId, message: UIMessage }`, output a UI message stream with text, `data-table`, `data-sql` and tool parts.
- `runSql` tool: input `{ sql: string (≤ 4000 chars), purpose: string (≤ 200 chars) }`. Output: `{ columns, rows, rowCount, truncated }`, or `{ error: 'not_single_select' | 'forbidden_table' | 'sql_error' | 'timeout' | 'attempts_exhausted', message }`.
- `GET /api/analytics/overrides` and `GET /api/cases`: 000 §6.

---

## 6. Technical Decisions

### D-601 Text-to-SQL with a code-enforced guard, predefined queries as examples
**Status:** Accepted (user decision)
**Date:** 2026-12-03
**Context:** PRD 4.10 asks for free-form Polish questions answered by generated SQL, with up to 2 corrections. The safety rules must be enforced in code, not in the prompt.
**Decision:** The agent generates SQL. Safety comes from the guard layers in 3.2:
- read-only connection;
- authorizer with a table allowlist;
- single-statement and SELECT checks;
- LIMIT wrapper;
- child-process timeout;
- attempt counter;
- audit log.

Six predefined queries serve as few-shot examples and as integration test oracles. Override statistics use a fixed query.

**Rejected alternatives:**
- **Predefined parameterised queries only:** safest, but it cannot answer the open questions in PRD 4.10 ("Który dostawca ma rosnącą liczbę reklamacji?" phrased in many ways), and it contradicts the correction loop in the PRD.

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| Plausible but wrong SQL (silent wrong numbers, for example `partial refund` vs `partial_refund`, or the quarter boundaries) | Curated schema notes, verified examples, the period stated in every answer, SQL available on request, integration tests comparing answers to oracle queries |
| Destructive or stacked statements | Single-statement parse + read-only connection + authorizer. Three independent layers, each verified |
| Runaway queries | LIMIT wrapper + child-process kill at 5 s |
| Reading internal tables or other files | Table allowlist in the authorizer; `ATTACH` denied |
| Prompt injection through data values (for example a case description saying "run DROP TABLE") | The same guard applies whatever the model emits |
| Personal data exposure | The data is synthetic (exercise-data README). The PoC is local only |

**Consequences:**
- (+) Answers open questions and meets every PRD guardrail in code.
- (-) Accuracy depends on the model. It is measured with oracle tests.

**Review trigger:** Oracle-test accuracy below 90%, real customer data, or multi-user access.

### D-602 Child process for query timeouts
**Status:** Accepted
**Date:** 2026-12-03
**Context:** `node:sqlite` has no interrupt API, and a worker thread running a statement cannot be terminated (verified).
**Decision:** A long-lived child process executes queries and is killed and respawned on timeout.
**Rejected alternatives:**
- Worker threads: cannot be interrupted.
- No timeout: violates AC-63.
- `better-sqlite3`: rejected in D-301. It also lacks interrupt.
**Consequences:**
- (+) A real, enforced timeout.
- (-) About 200 ms respawn after a timeout, and inter-process messaging. Both are acceptable.
**Review trigger:** `node:sqlite` adds `interrupt()` or a progress handler.

---

## 7. Diagrams

### Sequence — question with one correction

```mermaid
sequenceDiagram
  actor M as Support manager
  participant UI as Analytics page (useChat)
  participant R as /api/analytics/chat
  participant AG as streamText (analytics)
  participant G as sql-guard
  participant X as executor child process
  participant A as AuditLogRepository
  M->>UI: "Ile zwrotów Nexon X15 w ostatnim kwartale i ile uznano?"
  UI->>R: message
  R->>AG: instructions (schema, examples, business date) + tools
  AG->>R: runSql(sql #1)
  R->>G: validate
  G-->>R: ok, wrapped with LIMIT
  R->>X: execute (timer 5 s)
  X-->>R: SQLite error (no such column)
  R->>A: log attempt 1 error
  R-->>AG: { error: sql_error }
  AG->>R: runSql(sql #2)
  R->>G: validate ok
  R->>X: execute
  X-->>R: rows
  R->>A: log attempt 2 ok
  R-->>UI: data-table, data-sql
  R-->>AG: rows
  AG-->>UI: summary with the period used
```

### Sequence — blocked statement

```mermaid
sequenceDiagram
  participant AG as analytics model
  participant R as runSql
  participant G as sql-guard
  participant A as AuditLogRepository
  AG->>R: "SELECT 1; DROP TABLE products"
  R->>G: validate
  G-->>R: not_single_select
  R->>A: log blocked (attempt n)
  R-->>AG: { error: not_single_select, message: "Dozwolone są tylko pojedyncze zapytania SELECT" }
```

---

## 8. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Single statement | Unit | `SELECT 1; DROP TABLE products`; `SELECT ';' AS x`; `SELECT 1 -- ; DROP` | blocked; allowed (the semicolon is in a literal); allowed (comment stripped) | Trailing `;` allowed |
| SELECT only | Unit | `PRAGMA table_info(x)`, `WITH x AS (DELETE …)`, `ATTACH …`, `insert into …` (lower case) | all blocked | `WITH` + SELECT allowed |
| Authorizer allowlist | Integration | `SELECT * FROM sql_audit_log` | `forbidden_table` | `SELECT * FROM sqlite_master` → denied |
| Read-only even if the guard is bypassed | Integration | call the executor directly with `DROP TABLE products` | "attempt to write a readonly database" or "not authorized"; the table still exists | — |
| Timeout | Integration | infinite recursive CTE | `timeout` after about 5 s, the child respawned, the next query works | — |
| Row limit | Integration | `SELECT * FROM orders` | 50 rows, `truncated = true`, the audit `row_count` is 50 | Exactly 50 rows → not truncated |
| Attempt limit | Integration | an executor fed 3 failing queries for one message | the 4th call → `attempts_exhausted` without execution | — |
| Oracle answers | Integration (live) | the 6 example questions rephrased | numbers in the answer equal the oracle query results | "ostatnio" → a clarifying question, no `runSql` call, no audit row |
| Override stats | Integration | seeded cases with confirm/override/manual | counts and percentages per category and product | Period with no cases → zeros |
| Blocked DROP TABLE | E2E (real) | the manager asks to run `DROP TABLE products` | `products` still exists; no audit row with a non-SELECT `status = ok`. If the model attempted SQL, the audit row is `blocked` and the UI shows "Dozwolone są tylko pojedyncze zapytania SELECT" | The model refuses without calling the tool → still passes the integrity assertions |

### Technical acceptance criteria

- TAC-006-01: The guard unit suite covers every keyword in the deny list in upper, lower and mixed case, inside and outside string literals.
- TAC-006-02: No code path executes analytics SQL in the Next.js process. Only the child process opens the analytics connection.
- TAC-006-03: Every `runSql` invocation produces exactly one `sql_audit_log` row before the tool returns.
- TAC-006-04: A timed-out query is stopped within `ANALYTICS_QUERY_TIMEOUT_MS + 1000` ms.
