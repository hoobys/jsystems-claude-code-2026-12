# ADR-005: Knowledge Base (product cards and known-issue register)

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`, `docs/policies/complaints-policy.md`

---

## 1. Scope

Covers:

- how the 12 product cards in `course-materials/exercise-data/kb/` are loaded and matched to products;
- how the known-issue register drives the rules and Jev;
- how the chat tool `searchProductCards` works;
- the comparison of retrieval options.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Exercise data README (kb section) | `course-materials/exercise-data/README.md` | Card format, RAG notes |
| SQLite FTS5 | https://www.sqlite.org/fts5.html | Next option (not used now) |
| sqlite-vec | https://github.com/asg017/sqlite-vec | Vector option (not used now) |
| Node `DatabaseSync.loadExtension` | https://nodejs.org/docs/latest-v24.x/api/sqlite.html | Would be needed for sqlite-vec |

---

## 3. Component Design

### 3.1 Card loader (`server/kb/cards`)

- **Loading:** at first use, the loader reads all `*.md` files from `KB_DIR` (constant `../course-materials/exercise-data/kb`, resolved from the app root), parses them, and caches the result in memory. The 12 files together are about 10 KB.
- **Per card it parses:**
  - title;
  - `Kategoria`;
  - `Dostawca`;
  - `ID w bazie`, which is the key to `products.id`;
  - the sections split on `## ` headings (`Specyfikacja`, `Gwarancja i zwroty`, `Znane problemy (dla agenta obslugi reklamacji)`).
- **Validation:**
  - Each card's `ID w bazie` must exist in `products`, and its name must equal `products.name`. A mismatch fails startup.
  - Products without a card (48 of 60) return `null`, which gives R-CARD = no.
- **Read-only:** the cards are never modified or copied into the repository's app folder.

### 3.2 Known-issue register (`config/known-issues.json`)

The machine-readable mirror of the register table in `complaints-policy.md`. Each entry has:

- `id` (for example `nexon-x15-battery`);
- `productId` and `cardFile`;
- `issueText`: the sentence from the card's "Znane problemy" section, verbatim;
- `qualifies`: `true`/`false`/`null` for "no serial defects";
- `outcomePl`;
- `policyRule`: `CMP-3` or `CMP-2`;
- `purchaseDateCondition`: `{ op: 'on_or_after' | 'on_or_before', date }` or `null`.

Who uses it:

- **Rules:** R-KNOWN and R-KNOWN-DATE (002 §3.3).
- **Jev state:** the `known_issue` text (002 §3.4). Entries with `qualifies = null` that only state "no serial defects" are not sent to Jev. The Nexon X13 Air hinge note and the Nexon Tab S8 stylus note are, because they carry decision-relevant text.
- **Agent:** the matched entry is quoted in the justification (AC-33).

A parity unit test checks that every row of the policy table has exactly one entry with the same product, qualifies flag and condition, and that each `issueText` is a substring of its card.

### 3.3 Context for the decision steps

The **full card** of the case product (all sections, about 600 tokens) is injected into the proposal and chat `instructions` as a labelled reference block. The Jev state gets only the register entry text (002 §3.4).

### 3.4 Chat tool `searchProductCards`

- **Input:** `query` (2-100 chars) and an optional `productId`.
- **Search:**
  - in memory over all card sections;
  - the query and the text are lowercased, Polish diacritics are stripped (the cards are written without diacritics, the user's questions with them), and the text is split into word tokens;
  - each section is scored by the number of matched query tokens, with a +2 boost when the product name matches;
  - the `productId` filter restricts the search to that card.
- **Output:** the top 3 sections, each with `cardTitle`, `productId`, `section` and `text` (≤ 1500 chars).
- **Empty result:** `{ rows: [] }`, and the agent answers that the cards contain no such information.

---

## 4. Data Structures

- **ProductCard:** `{ productId, title, category, supplier, file, sections: [{ heading, text }] }`
- **KnownIssue:** see 3.2.
- **CardSearchHit:** `{ cardTitle, productId, section, text, score }`

---

## 5. Interface Contracts

- `getCardForProduct(productId) → ProductCard | null`
- `getKnownIssues(productId) → KnownIssue[]`
- `searchCards(query, productId?) → CardSearchHit[]` (≤ 3)

---

## 6. Technical Decisions

### D-501 Full-context injection of the case's card + in-memory keyword search
**Status:** Accepted
**Date:** 2026-12-03
**Context:** 12 cards, about 10 KB in total. The decision needs the card of one known product. The chat occasionally needs to look something up in other cards ("czy Creator ma ten sam problem z baterią?").

**Options compared:**

| Option | Fits 12 cards? | Cost | Weakness |
|---|---|---|---|
| **Full-context injection of the relevant card** (+ in-memory keyword search across cards for the tool) | Yes: the product id → card lookup is exact, and about 600 tokens per call | No infrastructure, no index to rebuild | Lexical search misses paraphrases |
| SQLite FTS5 over sections | Yes, but it adds an index build and a sync step for no gain at this size | A migration + reindex on card change; tokenizer `unicode61 remove_diacritics 2`; no Polish stemming | Still lexical |
| Local embedding model + vector search (sqlite-vec) | Over-engineered | A native loadable extension (`allowExtension`, a prebuilt DLL on Windows), a local embedding model (ONNX, ~100+ MB) or an embedding API, chunking, re-embedding on change | Most moving parts, and harder to test deterministically |

**Decision:** Full-context injection of the case's card plus the in-memory keyword tool. It satisfies AC-33 (exact quote) and AC-42 (search the cards) with no index.
**Rejected alternatives:** FTS5 and vectors, for the reasons in the table. Neither improves accuracy at 12 cards.
**Consequences:**
- (+) Deterministic, exact, and trivially testable.
- (-) The search tool misses synonyms, for example "rozładowuje się" vs "bateria".
**Review trigger:**
- **FTS5** becomes worth it at about **50+ cards or 100+ KB** of text, when an in-memory scan of every section per query and the lack of ranking start to matter, or when cards are edited often and need a persistent index. It is already compiled into `node:sqlite` (003 §2).
- **Embeddings** become worth it at about **1,000+ chunks**, or earlier when the eval or chat logs show lexical misses on paraphrased symptoms (for example customer wording vs card wording) above about 10% of lookups.

---

## 7. Diagrams

```mermaid
flowchart LR
  KB[(exercise-data/kb/*.md)] --> L[card loader + validation vs products]
  REG[config/known-issues.json] --> V[parity check vs complaints-policy.md]
  L --> G[getCardForProduct] --> AG[proposal / chat instructions]
  REG --> K[getKnownIssues] --> RU[rules R-KNOWN, R-KNOWN-DATE]
  K --> JS[Jev state known_issue]
  L --> S[searchCards] --> T[tool searchProductCards]
```

---

## 8. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Card ids match products | Unit (with the real kb files and the seeded DB) | all cards | 12 cards, every `ID w bazie` and name match `products` | — |
| Register parity | Unit | `known-issues.json` vs the policy table and the card text | 1:1 entries; each `issueText` found in its card | — |
| Search with diacritics | Unit | "pęknięcia szkła" | Pixelon P9 Pro "Znane problemy" in the top 1 | "bateria Creator" → Nexon X15 Creator card |
| No product card | Unit | product id 30 | `null`, R-CARD = no | — |
| Tool in chat | Integration (live) | "Czy X15 Creator ma ten sam problem z baterią?" | a tool call to `searchProductCards`; the answer states that Creator is not affected | — |

### Technical acceptance criteria

- TAC-005-01: Startup fails with a named card file when a card's `ID w bazie` or name does not match `products`.
- TAC-005-02: `searchCards` returns at most 3 hits of at most 1500 chars each, in under 5 ms over the 12 cards.
