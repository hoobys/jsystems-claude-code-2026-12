# ADR-004: Frontend and Project Initialisation

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** `docs/ADR/000-main-architecture.md`, PRD Section 9, `docs/design-guidelines.md`

---

## 1. Scope

Covers:

- how the agent scaffolds the empty `app/` folder;
- the UI component libraries;
- pages and their components;
- client state and how the pipeline stream is rendered;
- the image upload on the client and on the server (compression);
- branding.

API contracts are in 000 and AI streaming internals are in 001.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| create-next-app 16.5.0 | https://nextjs.org/docs/app/api-reference/cli/create-next-app | Scaffolding flags |
| Next.js 16.5 App Router | `/vercel/next.js` · https://nextjs.org/docs/app | Pages, route handlers, `instrumentation.ts` |
| shadcn/ui CLI 4.24.0 | https://ui.shadcn.com/docs/cli | `init`, `add` |
| shadcn/ui AI components | https://ui.shadcn.com/docs/components | Successor of AI Elements (Message, Prompt Input, Reasoning, Tool…) |
| AI Elements 1.9.1 | https://elements.ai-sdk.dev/docs · https://github.com/vercel/ai-elements | Conversation, Message, MessageResponse, Loader |
| Streamdown 2.8.1 | https://github.com/vercel/streamdown | Streaming markdown (used by MessageResponse) |
| assistant-ui | https://www.assistant-ui.com/docs/runtimes/ai-sdk/use-chat | Evaluated, not used |
| AI SDK UI | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-ui/chatbot | `useChat`, `DefaultChatTransport` |
| Tailwind CSS 4.3 | https://tailwindcss.com/docs/theme | `@theme` tokens |
| sharp 0.35.6 | https://sharp.pixelplumbing.com/install | Prebuilt `@img/sharp-win32-x64`, no compiler |
| react-hook-form + zod resolver | https://ui.shadcn.com/docs/forms/react-hook-form | Form state and validation (shadcn Form pattern) |

---

## 3. Project initialisation (done by the implementing agent)

The `app/` folder holds only `README.md`. `create-next-app` 16.5.0 **refuses a non-empty folder** unless every file in it is on its allowlist (`.git`, `.gitignore`, `docs`, `LICENSE`, logs…). `README.md` is not on that list. The flags below were verified with `npx create-next-app@16.5.0 --help` and `npx shadcn@4.24.0 init --help` on 2026-12-04.

Steps, run from the repository root in PowerShell:

1. Move `app/README.md` to a temporary location outside `app/`.
2. Scaffold:
   `npx create-next-app@16.5.0 app --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --disable-git --agents-md --no-agent-feedback --yes`
   - `--src-dir` avoids the confusing `app/app/` path: pages live in `app/src/app/`.
   - `--disable-git`: the folder is already inside the repository.
   - There is no `--turbopack` flag in 16.5.0; Turbopack is the default bundler.
   - Do not pass `--cache-components` or `--react-compiler`. After scaffolding, `next.config.ts` must not enable `cacheComponents` or `reactCompiler`; if `--yes` defaults enabled either, remove it. Cache Components may prerender database reads as static (vercel/next.js#86379), and our pages fetch from route handlers.
   - `--agents-md` creates `app/AGENTS.md`. Replace its content with the scoped rules in Section 9.
3. Merge the original README content back into `app/README.md` and add the run commands (`db:setup`, `dev`, `test`).
4. In `tsconfig.json`, keep `"strict": true` (template default) and add `"noUncheckedIndexedAccess": true`. Set `engines.node` to `>=24.15 <25` in `package.json`.
5. In `app/`: `npx shadcn@4.24.0 init -t next -b radix --no-monorepo --css-variables --no-rtl -y`.
6. Chat components come from the **AI Elements registry**, installed with the shadcn CLI:
   `npx shadcn@4.24.0 add https://elements.ai-sdk.dev/api/registry/conversation.json https://elements.ai-sdk.dev/api/registry/message.json https://elements.ai-sdk.dev/api/registry/tool.json https://elements.ai-sdk.dev/api/registry/shimmer.json`
   - The code is copied into `src/components/ai-elements/` and owned by the repository, so the announced move of AI Elements into shadcn/ui does not affect the build.
   - Verified 2026-12-04: these four registry items exist; `loader` does not (use `shimmer` for the "working" state).
   - The shadcn registry (65 items) has `message`, `bubble` and `message-scroller`, but no tool-call view and no streaming markdown response, so it is not used for the chat.
   - `message` brings `streamdown` and its plugins, plus the shadcn `button`, `button-group` and `tooltip`.
7. Add the Streamdown source line to `globals.css`, as the MessageResponse docs require.
8. Install pinned dependencies:
   - runtime: `ai@7.0.188`, `@ai-sdk/react@4.0.193`, `@openrouter/ai-sdk-provider@3.1.0`, `zod@4.6.7`, `sharp@0.35.6`, `react-hook-form`, `@hookform/resolvers`, `server-only`, `@fontsource/poppins`. There is no Jev SDK: Jev is called with `fetch` (002 D-201);
   - dev: `vitest@5.1.2`, `@vitejs/plugin-react`, `jsdom`, `@testing-library/react`, `@testing-library/dom`, `vite-tsconfig-paths`, `@types/node@24`, `@playwright/test@1.65.2`, `prettier`, `eslint-config-prettier`, `eslint-plugin-import`.
   - Do not use `--omit=optional`, because sharp needs its optional `@img/sharp-win32-x64` package.
9. Run `npx playwright install chromium`. Manual QA uses the globally installed `@playwright/cli` 0.1.25 (`npx --no-install playwright-cli --help`).
10. Smoke checks before any feature:
    - `npm run build`;
    - a route handler that opens `node:sqlite` (003 §3.2);
    - a route handler that runs sharp on `assets/example-images/phone-2.jpeg`.

Do not scaffold features, API routes or pages beyond these smoke checks before the TDD tasks start (AGENTS.md).

---

## 4. Component Design

### 4.1 Pages (App Router, under `src/app/`)

| Route | Kind | Content |
|---|---|---|
| `/` | server redirect | → `/cases/new` |
| `/cases/new` | client page | Case form (PRD 9.2) |
| `/cases/[id]` | client page | Chat + "Dlaczego?" panel + decision bar (PRD 9.3) |
| `/cases` | client page (Phase 2) | Case list (PRD 9.4) |
| `/analytics` | client page (Phase 2) | Analytics chat (PRD 9.5) |
| `layout.tsx` | server | Header: logo, app name, nav, business date (read from `GET /api/meta` on the client to keep one source) |

### 4.2 Components

| Component | Responsibility |
|---|---|
| `form/CaseForm` | react-hook-form + a zod schema shared with `POST /api/cases` (`src/lib/schemas/case-form.ts`). Polish error messages exactly as in AC-04 to AC-10 |
| `form/OrderLookup` | Order number input + "Wczytaj" button + lookup on blur. Calls `GET /api/orders/{id}`, renders the found/not-found/status warning, the item select (auto-select for one item) and `CustomerHistory` |
| `form/MismatchWarning` | Compares the form values with the selected item (same rules as 002 §3.2) and lists each difference with both values (AC-15) |
| `form/ImageDropzone` | One file. Client checks for size ≤ 10 MB and type by magic bytes (JPEG/PNG/WEBP). Thumbnail via object URL, "Usuń", hint text per case type. A second file replaces the first (AC-08) |
| `case/CaseHeader` | Case number, type, product, reason, status badge |
| `case/PipelineProgress` | Renders the `data-progress` parts: four steps with running/done/error icons and "Spróbuj ponownie" on error |
| `case/CaseChat` | `Conversation` + `Message` + `MessageResponse` (markdown, streaming) for text parts. A collapsible `Tool` view for tool parts, labelled in Polish. Textarea with "Wyślij" (Enter sends, Shift+Enter new line) and the "Oceń ponownie" and "Popraw zgłoszenie" buttons |
| `case/WhyPanel` | "Dane zgłoszenia", "Opis zdjęcia" (thumbnail from `/api/cases/{id}/image`), "Reguły" (indicator + value), "Ocena Jev" (value, probability bar with a threshold marker, "poniżej progu", "bez wpływu — decyduje reguła", "nie dotyczy"), "Historia klienta" |
| `case/DecisionBar` | The four states from PRD 9.3. Calls `POST /api/cases/{id}/decision` and refetches the case on success |
| `ui/*` | shadcn primitives (Button, Select, Input, Textarea, Badge, Card, Tooltip, Alert, Separator, ScrollArea) |

### 4.3 Client state on the case page

- **Load:** `GET /api/cases/{id}` returns the view model. It seeds:
  - `useChat({ id: caseId, messages: view.messages, transport: DefaultChatTransport({ api: /api/cases/{id}/chat, prepareSendMessagesRequest: last message only }) })`;
  - local state `evaluation` (rules, Jev, combined) and `finalDecision`.
- **Evaluate stream:**
  - When the case is `submitted` (first visit after the form), or the user clicks "Oceń ponownie" or "Spróbuj ponownie", the page calls `POST /api/cases/{id}/evaluate` with `fetch`.
  - It turns the response body into UI message chunks with `parseJsonEventStream({ stream: response.body, schema: uiMessageChunkSchema })`, keeps the successfully parsed chunks, and passes them to `readUIMessageStream({ stream })`. All three are exported by `ai` 7.0.188 (verified in the package's type definitions on 2026-12-04).
  - Each yielded message state is upserted into the `useChat` messages with `setMessages`, so the stream renders through the same `Message` components.
  - `data-progress` parts update `PipelineProgress`; the `data-evaluation` part updates `WhyPanel`.
  - Chat input and decision buttons are disabled while an evaluation or a chat reply is streaming.
- **Reload during a running evaluation:** the view model has `evaluation.status = running`, and the page polls `GET /api/cases/{id}` every 2 s until it changes (000 §9.3).
- **After a final decision:** `DecisionBar` shows the decided state and disables its buttons (AC-49). The chat stays usable for questions.

### 4.4 Upload and compression (server, `POST /api/cases`)

1. Parse `multipart/form-data` with the Web `Request.formData()` in the route handler.
2. Reject files over 10 MB (413). Detect the real format from magic bytes, not the extension or the client MIME type. `assets/example-images/laptop-1.png` is a JPEG with a `.png` extension and must be accepted as JPEG. Anything other than JPEG/PNG/WEBP returns 415 with "Dozwolone formaty: JPEG, PNG, WEBP".
3. sharp, following 000 D-05 and PRD AC-17:
   - rotate by EXIF so the pixels are upright;
   - resize to fit inside 1568×1568 without enlargement;
   - if the shorter side is below 280 px, upscale it to 280 px;
   - encode a baseline JPEG (`progressive: false`, no mozjpeg preset) at quality 85;
   - strip all metadata.

   None of the example photos needs upscaling: the smallest is `phone-2.jpeg` at 387×516. `laptop-1.png` (3024×3135) becomes about 1512×1568.
4. Write `UPLOAD_DIR/{caseId}.jpg`, then insert the case row. If the insert fails, the file is deleted.

### 4.5 Branding and language

- **Tokens:** values from `assets/design-tokens.json` are mapped once into Tailwind v4 `@theme` CSS variables in `globals.css`.
  - Brand maroon `#800000` for primary buttons, the header and active nav.
  - Success/warning/error colours for the indicators and the Jev bars.
  - Poppins via `@fontsource/poppins`.
  - The logo comes from `assets/logo.svg` and the favicon from `assets/favicon.png`, both copied into `app/public/`.
- **Status colours:**

| Status | Colour |
|---|---|
| `proposal_ready` | success |
| `needs_human` | warning |
| `needs_info` | info |
| `failed` | error |
| `decided` | neutral |

- **Language:** all visible strings are Polish and live in `src/lib/i18n-pl.ts`, including the labels for categories, reasons, statuses, rule IDs and Jev keys. No string is hard-coded in components, so AC-68 can be checked by a unit test that renders each component with the dictionary.
- **Layout:** desktop only, minimum width 1280 px. On the case page the chat takes about 2/3 and the panel about 1/3; the decision bar is fixed below the chat.

---

## 5. Data Structures

- **CaseFormValues:** the zod schema shared by the client and the route (000 §6 fields).
- **CaseViewModel:** `{ case, evaluation: { status, failedStep, ruleResults, jevJudgments, combined, imageDescription } | null, messages: CaseUIMessage[], finalDecision | null, thresholds }`.
- **CaseUIMessage:** 001 §5.

---

## 6. Interface Contracts

The UI consumes the routes in 000 §6 only. Components never import from `src/server/` (an ESLint boundary rule enforces this).

---

## 7. Technical Decisions

### D-401 AI SDK `useChat` with AI Elements chat components
**Status:** Accepted
**Date:** 2026-12-04
**Context:** We need streaming markdown messages, tool-call display, custom `data-*` parts (progress, evaluation) next to the chat, and a side panel, all with our own backend routes and OpenRouter models.
**Decision:** Use `useChat` from `@ai-sdk/react` directly, with the copied-in, owned AI Elements components `conversation`, `message`, `tool` and `shimmer` (Section 3, step 6). Streamdown renders the markdown.
**Rejected alternatives:**
- **assistant-ui** (`@assistant-ui/ai-sdk`, 0.0.x): a full Thread UI and runtime layer on top of `useChat`. It adds an abstraction between our typed data parts and the UI, is very young, and its prebuilt thread layout does not match our three-zone layout (chat, panel, decision bar).
- **Chat SDK:** not a web UI (001).
- **Hand-written markdown rendering:** streaming partial markdown is a solved problem in Streamdown.
- **shadcn/ui registry chat components:** `message`, `bubble` and `message-scroller` exist, but there is no tool-call view and no streaming markdown response (registry checked 2026-12-04).
**Consequences:**
- (+) Plain `useChat`, owned component code, and easy TDD with Testing Library.
- (-) AI Elements is moving into shadcn/ui. The copied code keeps working; a later migration is an optional refactor.
**Review trigger:** The shadcn AI components reach a stable release with a documented `useChat` integration. Migrate the copied components then.

### D-402 sharp for compression, with format detection by content
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The backend must compress images before the LLM call (AC-17). The VMs have no build tools. Real customer files have wrong extensions (see `assets/example-images/README.md`).
**Decision:** sharp 0.35.6, whose prebuilt `@img/sharp-win32-x64` needs no compiler and which Next.js already treats as an external package. Detect the format by content.
**Rejected alternatives:**
- **jimp** (pure JS): no WebP decoding, and slow and memory-heavy on a 3024×3135 photo.
- **Client-side compression only:** the server must not trust the client, and AC-17 requires the backend to compress.
**Consequences:**
- (+) Fast and handles JPEG/PNG/WEBP.
- (-) Optional dependencies must not be omitted, and the lockfile must be generated on Windows.
**Review trigger:** sharp fails to install on the course VM. Then stop and ask the human: the alternative (jimp) cannot decode WEBP, which would change PRD AC-06.

### D-403 Client pages fetching route handlers, Cache Components off
**Status:** Accepted
**Date:** 2026-12-03
**Context:** All data comes from SQLite and must be fresh. Cache Components may prerender database reads.
**Decision:** Pages are client components backed by the API routes. Cache Components stays disabled in `next.config.ts` (Section 3, step 2).
**Rejected alternatives:**
- Server Components reading the DB directly: needs explicit dynamic markers, and the UI and E2E would exercise different paths.
**Consequences:**
- (+) One data path. API routes are tested in integration.
- (-) A loading state on the first render.
**Review trigger:** Performance issues on the case page.

---

## 8. Diagrams

### Component diagram

```mermaid
flowchart TD
  L[layout: Header] --> NEW[/cases/new/]
  L --> CASE[/cases/id/]
  NEW --> CF[CaseForm]
  CF --> OL[OrderLookup] --> CH[CustomerHistory]
  CF --> MW[MismatchWarning]
  CF --> ID[ImageDropzone]
  CASE --> HDR[CaseHeader]
  CASE --> PP[PipelineProgress]
  CASE --> CC[CaseChat: Conversation, Message, MessageResponse, Tool]
  CASE --> WP[WhyPanel]
  CASE --> DB[DecisionBar]
  CC -. useChat .-> API1[/api/cases/id/chat/]
  CASE -. fetch + stream reader .-> API2[/api/cases/id/evaluate/]
  DB -. fetch .-> API3[/api/cases/id/decision/]
  OL -. fetch .-> API4[/api/orders/id/]
  CF -. multipart .-> API5[/api/cases/]
```

### Sequence — form to case page

```mermaid
sequenceDiagram
  actor SA as Support agent
  participant F as CaseForm
  participant API as /api/cases
  participant P as Case page
  SA->>F: fill fields, attach photo
  F->>F: zod validation, magic-byte type check, size check
  alt invalid
    F-->>SA: field errors in Polish
  else valid
    F->>API: multipart POST
    API-->>F: 201 caseId (or 400 with field errors mapped back to fields)
    F->>P: router.push(/cases/caseId)
    P->>P: GET view, start evaluate stream
  end
```

---

## 9. Scoped agent instructions (`app/AGENTS.md`)

Replace the generated content with short, stack-specific rules. Keep the root `AGENTS.md` universal.

- **Stack versions** (Next 16.5, ai 7, @ai-sdk/react 4, OpenRouter provider 3.1, Jev `typesafe/jev-1.14` via `fetch` to `/api/v1/systemone`, never the TypeSafe SDK) and the AI SDK v7 naming rule from 001 §2.
- **TypeScript:** no `any` and no type assertions with `as` (except `as const`) in `src/`; narrow with type guards or zod. Enforced by ESLint (`@typescript-eslint/no-explicit-any`, `@typescript-eslint/consistent-type-assertions` with `assertionStyle: never`).
- **Commands:** `npm run db:setup`, `npm run dev`, `npm test` (the only test command; real endpoints, needs `OPENROUTER_API_KEY`).
- **Boundaries:** `domain/` has no I/O; `components/` never import `server/`; only the case and audit repositories write.
- **Photos:** use only `../assets/example-images/` for uploads in tests and manual QA. Never generate images, rename the files, or tell the model what a photo shows.
- **Documentation:** fetch current docs with Context7 IDs from 000 §2 before using an API.

---

## 10. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Complaint without description | Unit (UI) | type Reklamacja, empty description | "Opis jest wymagany dla reklamacji", no request sent | Zwrot with empty description → valid |
| Image checks | Unit (UI) | 11 MB file; `.gif` | "Plik przekracza limit 10 MB"; "Dozwolone formaty: JPEG, PNG, WEBP" | `laptop-1.png` (JPEG content) accepted |
| Future purchase date | Unit (UI) | business date + 1 | "Data zakupu nie może być późniejsza niż data bieżąca" | Date equal to the business date is valid |
| Multi-item order | Unit (UI) + E2E | a real order with 2 items | select shown, nothing prefilled until chosen | One-item order auto-selected |
| Server compression | Integration | each file in `assets/example-images/` | stored baseline JPEG, longest side ≤ 1568, shortest side ≥ 280, no metadata, upright; phone-2 not upscaled; WEBP accepted | Renamed text file with `.jpg` → 415 |
| Decision bar states | Unit (UI) | view models for each status | buttons per PRD 9.3; confirm hidden for `needs_human` | Decided → all disabled |
| Panel labels | Unit (UI) | judgments below threshold / overridden / not applicable | "poniżej progu", "bez wpływu — decyduje reguła", "nie dotyczy" | — |
| Polish strings | Unit | render all components | no English UI strings outside the dictionary keys | — |
| Complaint and return journeys | E2E (real) | see 000 §10 | — | Reload shows the same state |

### Technical acceptance criteria

- TAC-004-01: `npm run build` passes with zero TypeScript errors and zero ESLint warnings on the scaffold + smoke checks before feature work starts.
- TAC-004-02: `app/AGENTS.md` exists, contains the rules in Section 9, and is under 60 lines.
- TAC-004-03: E2E screenshots of `/cases/new` and `/cases/[id]` are compared with `assets/homepage.png` during Manual QA: primary colour `#800000`, the Poppins font and the logo in the header.
- TAC-004-04: `next.config.ts` does not enable `cacheComponents` or `reactCompiler`, and `src/components/ai-elements/` contains the four registry components from Section 3, step 6.
