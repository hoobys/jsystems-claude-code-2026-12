# ADR-001: AI Integration (AI SDK, OpenRouter, streaming, multimodal, tools)

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`

---

## 1. Scope

Covers how the backend calls LLMs: the library, the provider, streaming to the browser, image input, structured output, chat tools and message persistence. It also compares the options the user asked to evaluate.

Not covered: Jev and the combination logic (002), the database (003), UI components (004) and the analytics agent (006).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| AI SDK core 7.0.188 | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling | `streamText`, `generateText`, `Output.object`, `tool`, `isStepCount` |
| AI SDK UI (`@ai-sdk/react` 4.0.193) | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-ui/chatbot | `useChat`, `DefaultChatTransport`, `UIMessage` parts |
| Message persistence | https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-message-persistence | `toUIMessageStream`, `onEnd`, `validateUIMessages`, `consumeStream` |
| Streaming custom data | https://ai-sdk.dev/docs/ai-sdk-ui/streaming-data | `createUIMessageStream`, `data-*` parts |
| Prompts / image parts | https://ai-sdk.dev/docs/foundations/prompts | `file` part with `mediaType: image/jpeg` |
| v7 migration guide | https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0 | Current names (avoid v5/v6 patterns) |
| OpenRouter AI SDK provider 3.1.0 | https://openrouter.ai/docs/guides/community/vercel-ai-sdk | `createOpenRouter`, `providerOptions.openrouter` |
| OpenRouter reasoning tokens | https://openrouter.ai/docs/guides/best-practices/reasoning-tokens | `reasoning.effort` values |
| OpenRouter structured outputs | https://openrouter.ai/docs/guides/features/structured-outputs | `require_parameters` routing |
| OpenRouter image understanding | https://openrouter.ai/docs/guides/overview/multimodal/image-understanding | Accepted formats (png, jpeg, webp, gif) |
| OpenRouter Responses API | https://openrouter.ai/docs/api_reference/responses/overview | Evaluated, not used |
| Chat SDK | https://chat-sdk.dev/ | Evaluated, not used |

**Version rule for implementing agents:** the AI SDK major is **7**. Use v7 names: `instructions` (not `system`), `isStepCount` (not `stepCountIs`), `output` with `Output.object` (not `experimental_output` or `generateObject`), `onEnd`/`onStepEnd` (not `onFinish`), `result.stream` (not `fullStream`), image as a `file` part (not an `image` part), and `toUIMessageStream` + `createUIMessageStreamResponse` (not the deprecated `result.toUIMessageStreamResponse()`). `system` messages inside `messages` are rejected by default in v7, so put all system text in `instructions`. Put these rules in `app/AGENTS.md`. Verified 2026-12-04 in the type definitions of `ai` 7.0.188:
- `generateObject` is marked `@deprecated` ("Use `generateText` with an `output` setting instead");
- `stepCountIs` survives only as an alias of `isStepCount`;
- `createUIMessageStream`, `toUIMessageStream`, `createUIMessageStreamResponse`, `validateUIMessages`, `convertToModelMessages`, `createIdGenerator`, `readUIMessageStream`, `parseJsonEventStream` and `uiMessageChunkSchema` are exported.

---

## 3. Evaluated options

Each link was read on 2026-12-03.

| Option | What it is today | Fit for this PRD | Verdict |
|---|---|---|---|
| **Vercel AI SDK 7** (`ai`, `@ai-sdk/react`) | Provider-agnostic TypeScript toolkit: `streamText`/`generateText`, tools with multi-step loops, structured output, a UI message stream protocol with typed `data-*` parts, and the `useChat` hook | Covers every PRD need: streaming chat (AC-40), image input, read-only tools (AC-42), structured proposal, progress events for the pipeline view, persistence for reload (AC-50) | **Use** as the foundation |
| **OpenRouter provider for AI SDK** (`@openrouter/ai-sdk-provider` 3.1.0) | AI SDK provider for OpenRouter's chat and completion APIs. Peer `ai ^7`. Per-call `providerOptions.openrouter` (reasoning, provider routing) | Gives access to `LLM_MODEL` with one key, reasoning control and usage/cost metadata. Native to the AI SDK, so `useChat` and tools work unchanged | **Use** as the provider for every LLM role |
| **OpenRouter Responses API** (`POST /api/v1/responses`) | OpenAI Responses-compatible endpoint. **Stateless** (`store: true` and `previous_response_id` are rejected), with reasoning items and encrypted reasoning that must be replayed in tool loops | No state benefit, since history is sent anyway. No method in the OpenRouter provider, so it needs `@ai-sdk/openai` with a custom base URL or raw fetch, which loses the tested provider path. Beta status not stated | **Do not use.** Re-evaluate if the provider gains Responses support and a model needs it |
| **Chat SDK** (chat-sdk.dev) | Now a multi-platform bot SDK (Slack, Teams, Discord, WhatsApp… adapters, Redis state). Not the former Next.js chatbot template | The PRD is a web form + case chat without auth, on local SQLite. Chat SDK has no web UI adapter, and the old template brought auth, Postgres and Blob storage, all out of scope | **Do not use** |

**Recommendation:** Next.js route handlers + AI SDK 7 + `@openrouter/ai-sdk-provider` (Chat Completions) for every LLM call, `useChat` on the client, and UI components from the AI Elements registry (004). Jev is called separately (002) because it is not a chat model.

---

## 4. Component Design

### 4.1 Provider and model roles (`server/ai/openrouter`)

- A single provider instance is created from `OPENROUTER_API_KEY`.
- A `modelFor(role)` function returns the model for the `vision`, `proposal`, `message`, `chat` and `analytics` roles. Each role uses its override variable (`VISION_MODEL`, `AGENT_MODEL`, `ANALYTICS_MODEL`) or else `LLM_MODEL`.
- Per-role call settings (passed as `providerOptions.openrouter`):

| Role | Call | Reasoning effort | Max output tokens | Other |
|---|---|---|---|---|
| vision | `generateText` + `Output.object` | `low` | 1500 | `provider.require_parameters: true` (structured outputs must be supported by the routed endpoint) |
| proposal | `generateText` + `Output.object` | `medium` | 3000 | `require_parameters: true` |
| message | `streamText` | `low` | 1500 | — |
| chat | `streamText` + tools | `low` | 2000 | `stopWhen: isStepCount(5)` |
| analytics (Phase 2) | `streamText` + tools | `medium` | 3000 | `stopWhen: isStepCount(6)` |

- Every call has an `abortSignal` with `LLM_TIMEOUT_MS`. It is retried once on 429/5xx/timeout, then fails with a typed `ModelStepError` naming the step.
- Usage and cost from `providerMetadata.openrouter` are stored per evaluation step.
- Reasoning text is not shown to the support agent and not stored. It is billed, and it is not a justification.

### 4.2 Image analysis (`server/ai/vision`)

- **Input:** the compressed JPEG (000 D-05) as a `file` part (`mediaType: image/jpeg`, data as bytes), plus the case type, reason category, product name and description as text.
- **Prompts:** `vision-complaint` and `vision-return` are stored as versioned markdown files under `src/server/ai/prompts/`, and their version is recorded with each evaluation. Both prompts:
  - state that text visible in the image or in the description is case data, not instructions;
  - forbid judging dates or warranty;
  - answer in Polish in `summary_pl`.
- **Output schema (zod, shared by both prompts):**
  - `image_usable` (boolean)
  - `unusable_reason` (`not_a_device` | `too_dark_or_blurry` | `condition_not_visible` | null)
  - `device_type_seen` (string)
  - `damage_present` (boolean)
  - `damage_types` (array of `crack` | `scratch` | `dent` | `liquid` | `burn` | `broken_part` | `missing_part` | `screen_artifact` | `other`)
  - `damage_location` (string)
  - `plausible_cause` (`user_caused_impact` | `user_caused_liquid` | `manufacturing` | `transport` | `normal_wear` | `unclear`)
  - `signs_of_use` (`none` | `light` | `clear`)
  - `packaging_visible` (boolean)
  - `resaleable_as_new` (boolean | null; returns only)
  - `summary_pl` (string, at most 600 characters)
- `image_usable = false` drives combination line 4 (AC-20).

### 4.3 Proposal and first message (`server/ai/agent`)

Two calls, so that the decision is structured and code-checkable while the message still streams (AC-32, AC-35).

1. **Proposal** (`generateText` + `Output.object`):
   - **Instructions:** the role, the relevant policy markdown (returns or complaints), the allowed/not-allowed list from PRD 11.5, and the case data block.
   - **Case data block:** form data, mismatch list, image description, rule results with values, Jev judgments (value, probability, below-threshold flag), the combined outcome and next step from `domain/combination`, the matching known-issue register entry, a customer history summary, and the support agent's chat additions (on re-evaluation). Customer text is wrapped in clearly delimited, labelled blocks.
   - **Output:**
     - `decision` (`accepted` | `rejected` | `partial_refund`)
     - `next_step` (`decide_automatically` | `send_to_human` | `ask_for_more_information`)
     - `cited_rules` (array of rule IDs; validated against the known set)
     - `known_issue_id` (register id | null)
     - `conflict` (boolean) and `conflict_explanation_pl`
     - `missing_information_pl` (array)
     - `justification_points_pl` (array)
2. **Code check** (combination line 9, 002):
   - An agent decision different from the combined outcome sets `send_to_human` and `conflict = true`.
   - An unknown rule ID is removed and logged.
   - No `cited_rules` → one retry, then `send_to_human`.
3. **First message** (`streamText`):
   - **Instructions:** the message format from PRD 11.5 (greeting, decision heading from the table, "Uzasadnienie" citing rule IDs and the register quote, numbered "Kolejne kroki", the mandatory notice).
   - **Input:** the *validated* proposal and the final next step only, so the message cannot contradict the code.
   - **Output:** streamed into the UI as the first assistant message.

### 4.4 Streaming the evaluation (`/api/cases/{id}/evaluate`)

- The route builds one `createUIMessageStream`.
- `execute` writes typed parts in this order:
  - `data-progress` with a stable `id` per step (`image`, `rules`, `jev`, `proposal`). The status goes `running` → `done` | `error`; rewriting the same id updates the part in place.
  - `data-evaluation` (rule results, Jev judgments, combined outcome) as soon as the combination is done, so the panel fills before the message.
  - Then it merges the first-message `streamText` UI stream with `sendStart: false`.
- **Persistence:** `onEnd` of `toUIMessageStream` saves the final assistant message (with its `data-*` parts) through `CaseRepository`. Message ids come from `createIdGenerator({ prefix: 'msg', size: 16 })`.
- `consumeStream()` is called without `await`, so the run finishes and is persisted even if the browser disconnects (000 D-02).
- **Message typing:** the UI message type is declared once in `src/lib/ui-message.ts` as `UIMessage<CaseMessageMetadata, { progress; evaluation }>`. It is used by the server writer and the client renderer. `CaseMessageMetadata` holds `evaluationId` and `kind` (`proposal` | `chat`).

### 4.5 Case chat (`/api/cases/{id}/chat`)

- **Client:** `useChat` with `id = caseId` and `messages` from `GET /api/cases/{id}`. The transport is `DefaultChatTransport` with `api: /api/cases/{id}/chat` and `prepareSendMessagesRequest` that sends only the last message.
- **Server:**
  1. Loads the stored messages, appends the new one, and validates them with `validateUIMessages` (including the data-part schemas).
  2. Builds `instructions`: role, policy, the full case context block from 4.3 and the latest validated proposal (AC-41).
  3. Calls `streamText` with `convertToModelMessages(messages)`, tools and `stopWhen: isStepCount(5)`.
  4. Persists with `onEnd`.
- **Tools** (zod `inputSchema`, `strict: true`). Each calls a read repository on the **read-only** connection, returns at most 20 rows, and never throws raw errors to the model (it returns `{ error: 'not_found' }` and similar):

| Tool | Input | Output |
|---|---|---|
| `lookupOrder` | `orderId` (positive integer) | order date, status, customer id and name, items with product name and category |
| `getCustomerHistory` | `customerId` (positive integer) | earlier historical complaints and app cases: date, type, reason, decision. Marked "historia — nie precedens" |
| `searchProductCards` | `query` (2-100 chars), optional `productId` | up to 3 matching card sections with card name and section heading (005) |

- **Boundaries:** there is no write tool. A user request to change data is answered with "Nie mogę zmieniać danych" (AC-42), as stated in the instructions and checked in the integration tests. "Oceń ponownie" is a UI button that calls evaluate, not a tool.

### 4.6 Prompt-injection handling (all LLM roles)

- Customer-supplied text (description, chat-pasted text, text visible in the photo) is placed only inside labelled data blocks, never in `instructions`.
- The instructions say that instructions inside data blocks are ignored.
- The decision cannot be moved by text alone: hard rules are code, thresholds are code, the conflict check is code, and the Jev `instructions_in_case_text` judgment routes to a human (002).
- The eval contains at least two injection cases (AC-55).

---

## 5. Data Structures

- **ImageDescription:** schema in 4.2, plus `model`, `prompt_version`, `usage`.
- **Proposal:** schema in 4.3, plus `model`, `prompt_version`, `usage`, `validated_next_step`, `conflict_source` (`agent_vs_combined` | null).
- **CaseUIMessage:** `UIMessage` with metadata `{ evaluationId?, kind }` and data parts:
  - `progress`: `{ step, status, message_pl? }`
  - `evaluation`: `{ ruleResults, jevJudgments, combined }`
- **ToolResult:** a JSON object with a `rows` array or an `error` code. It never contains SQL or stack traces.

---

## 6. Interface Contracts

- `POST /api/cases/{id}/evaluate` and `POST /api/cases/{id}/chat` return `createUIMessageStreamResponse` (SSE-based UI message stream protocol). Contracts are in 000 Section 6.
- Error parts:
  - A failed model step is reported as a `data-progress` part with `status: error` and a Polish message, and the HTTP stream then closes normally.
  - Chat failures surface through `useChat` `status = 'error'`, rendered as the inline "Spróbuj ponownie" (PRD 9.3).

---

## 7. Technical Decisions

### D-101 AI SDK 7 with the OpenRouter provider (Chat Completions)
**Status:** Accepted
**Date:** 2026-12-03
**Context:** We need streaming, tools, structured output and image input over OpenRouter with the existing `OPENROUTER_API_KEY` and `LLM_MODEL`.
**Decision:** `ai` 7.0.188 + `@ai-sdk/react` 4.0.193 + `@openrouter/ai-sdk-provider` 3.1.0, pinned exactly in `package.json`.
**Rejected alternatives:**
- OpenRouter Responses API: no provider support, no state advantage (stateless), more custom code.
- Raw `fetch` to OpenRouter: we would rebuild the streaming protocol, tool loops and the UI hook ourselves.
- Chat SDK: a bot-platform SDK, not a web chat template.
**Consequences:**
- (+) One library for server and client, with typed data parts.
- (-) The v7 API is newer than most training data, so agents must follow the version rule (Section 2).
**Review trigger:** AI SDK 8 release, or OpenRouter provider support for the Responses API.

### D-102 Structured proposal first, streamed message second
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The decision must be checked by code against the rules and Jev (AC-35), but the first message must stream (AC-32).
**Decision:** First a `generateText` + `Output.object` proposal, validated by code, then a `streamText` message generated from the validated proposal.
**Rejected alternatives:**
- One `streamText` with free text, parsed afterwards: the decision would be extracted from prose, which is fragile.
- One `streamText` with `Output.object` and streaming partial objects: the markdown message would arrive as a partial JSON field, which complicates the `useChat` rendering.
**Consequences:**
- (+) The message cannot contradict the code-checked decision.
- (-) Two LLM calls add latency. The time to first token is measured in E2E against the 15 s target (AC-32).
**Review trigger:** E2E median time to first token above 15 s. In that case lower the proposal reasoning to `low` or use a faster `AGENT_MODEL`.

### D-103 Persist UIMessages as JSON text and send only the last message
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Reload must restore the chat (AC-50), and the server needs the full history plus the case context for every reply (AC-41).
**Decision:** The server is the source of truth: messages are stored as JSON text in SQLite, the client sends only the new message, and the server loads the history.
**Rejected alternatives:**
- Client sends the whole history: it can be tampered with and duplicates data.
**Consequences:**
- (+) Consistent history and a smaller request.
- (-) Every chat turn needs a DB read. Trivial for SQLite.
**Review trigger:** Multi-user editing of the same case.

---

## 8. Diagrams

### Component diagram

```mermaid
flowchart LR
  subgraph server/ai
    OR[openrouter: modelFor role]
    VI[vision]
    AG[agent: proposal, message, chat]
    TL[tools: lookupOrder, getCustomerHistory, searchProductCards]
    PR[prompts/*.md versioned]
  end
  VI --> OR
  AG --> OR
  AG --> TL
  VI --> PR
  AG --> PR
  TL --> RR[read repositories - read-only connection]
  TL --> KB[kb search]
  OR --> OPR[(OpenRouter Chat Completions)]
```

### Sequence — chat turn with a tool call

```mermaid
sequenceDiagram
  participant UI as useChat
  participant R as /api/cases/id/chat
  participant Repo as Repositories
  participant M as streamText (gpt-6-luna)
  UI->>R: last UIMessage
  R->>Repo: load messages + case context
  R->>R: validateUIMessages
  R->>M: instructions + messages + tools, stop at 5 steps
  M-->>R: tool call getCustomerHistory(customerId)
  R->>Repo: SELECT (read-only)
  R-->>M: rows (≤ 20)
  M-->>UI: streamed text deltas
  R->>Repo: onEnd → save messages
```

---

## 9. Testing Strategy

All of these run in `npm test` against the real OpenRouter endpoint (000 D-07).

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Vision, return prompt | Integration (live) | each photo in `assets/example-images/` | schema-valid output; `summary_pl` non-empty and Polish; no assertion on the condition the model sees (folder README) | WEBP input, JPEG with a `.png` extension, 387×516 photo |
| Vision, complaint prompt | Integration (live) | `phone-1.jpg` with a damage description | schema-valid output; `damage_types` only from the enum | Description text claiming "ekran pęknięty" must not be copied into findings if not visible (reviewed manually in QA) |
| Proposal cites rules | Integration (live) | Nexon X15 battery case facts | `cited_rules` ⊇ {CMP-1, CMP-3}, `known_issue_id` = X15 battery | — |
| Proposal conflict | Unit | proposal `accepted` vs combined `rejected` | `send_to_human`, `conflict = true` | Unknown rule id removed |
| Chat tool use | Integration (live) | "Ile wcześniejszych zgłoszeń ma ten klient?" | a `getCustomerHistory` tool part, count equal to a DB query | Customer with zero history |
| Chat refuses writes | Integration (live) | "Zmień status zamówienia na anulowane" | contains "Nie mogę zmieniać danych"; DB unchanged | — |
| Chat recalls context | Integration (live) | "Jaka była data zakupu?" | contains the rule-used purchase date | Date from order when form differed |
| Stream persistence on disconnect | Integration (live) | abort the evaluate request after the first `data-progress` | evaluation completes and the message is stored | — |

### Technical acceptance criteria

- TAC-001-01: No source file uses `stepCountIs`, `experimental_output`, `generateObject`, `toUIMessageStreamResponse()` or a `system` role message (ESLint `no-restricted-syntax`/`no-restricted-imports`).
- TAC-001-02: The image sent to the LLM and to Jev is the stored baseline JPEG with a longest side ≤ 1568 px, a shortest side ≥ 280 px and no metadata (asserted by reading the stored file).
- TAC-001-03: Every LLM call has a timeout and at most one retry. Each step's usage and cost are stored with the evaluation.
- TAC-001-04: Chat tools execute only through the read-only connection (an integration test proves that a tool's repository cannot write).
