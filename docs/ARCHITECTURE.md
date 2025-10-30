# Architecture Overview

This document captures the relationships between the application routes, data layer, AI integrations, and client-side experience that power the Next.js AI Chatbot template.

## High-Level Flow

1. **Authentication & middleware** – All requests pass through `middleware.ts`, which redirects anonymous users to the guest sign-in flow and prevents authenticated users from revisiting login/register screens. It also exposes a `/ping` heartbeat used by Playwright. 【F:middleware.ts†L1-L55】
2. **Client entry point** – The main chat route (`app/(chat)/page.tsx`) enforces authentication server-side, generates a new chat identifier, retrieves the persisted chat model from cookies, and renders the `<Chat />` client component within a `DataStreamHandler`. 【F:app/(chat)/page.tsx†L1-L47】
3. **Client runtime** – The `<Chat />` component orchestrates message state, transport, artifact visibility, and resumable streams via hooks from `@ai-sdk/react`, SWR, and local utilities. It wires the UI to the `/api/chat` endpoint through a `DefaultChatTransport`. 【F:components/chat.tsx†L1-L214】
4. **Server action & API** – Server actions in `app/(chat)/actions.ts` persist user preferences such as the selected chat model. The `/api/chat` handler validates requests, enforces entitlement limits, persists chat metadata, then streams responses from the AI provider. 【F:app/(chat)/actions.ts†L1-L56】【F:app/(chat)/api/chat/route.ts†L1-L224】
5. **Streaming & artifacts** – Streaming data from the AI SDK is funneled through `DataStreamProvider`/`DataStreamHandler`, which update the shared artifact state. Artifact definitions transform deltas into on-screen editors and drive auto-save flows. 【F:components/data-stream-provider.tsx†L1-L33】【F:components/data-stream-handler.tsx†L1-L62】【F:components/artifact.tsx†L1-L188】
6. **Persistence** – Queries in `lib/db/queries.ts` wrap Drizzle ORM models defined in `lib/db/schema.ts`. They capture chat history, documents, votes, artifact versions, and resumable stream metadata. 【F:lib/db/queries.ts†L1-L305】【F:lib/db/queries.ts†L305-L609】【F:lib/db/schema.ts†L1-L153】

## Directory Structure Highlights

| Area | Purpose |
| ---- | ------- |
| `app/` | Next.js App Router segments. `(auth)` hosts NextAuth configuration and credential providers, while `(chat)` contains the chat UI, streaming APIs, and debugging/health endpoints. 【F:app/(auth)/auth.ts†L1-L120】【F:app/(chat)/api/chat/route.ts†L1-L224】 |
| `components/` | Client UI composed of chat surfaces, artifact editors (text, code, image, sheet), streaming helpers, and shadcn/ui primitives. The `artifact` module coordinates artifact lifecycle and integrates with tool calls. 【F:components/chat.tsx†L1-L214】【F:components/artifact.tsx†L1-L188】 |
| `hooks/` | Client hooks for artifact state, auto-resume, chat visibility, local storage, scrolling, and keyboard handling. They encapsulate behavior shared across components. 【F:hooks/use-auto-resume.ts†L1-L40】 |
| `lib/ai/` | AI provider configuration, prompt templates, entitlement rules, and tool implementations that can be invoked by the model (`createDocument`, `updateDocument`, `requestSuggestions`, `getWeather`). 【F:lib/ai/providers.ts†L1-L44】【F:lib/ai/prompts.ts†L1-L120】【F:lib/ai/entitlements.ts†L1-L24】 |
| `lib/db/` | Drizzle schema, migrations, and typed query helpers for chats, messages, votes, documents, suggestions, and streaming metadata. 【F:lib/db/schema.ts†L1-L200】【F:lib/db/queries.ts†L1-L609】 |
| `lib/` | Cross-cutting utilities: environment detection, error translation, telemetry, UUID generation, and fetch wrappers with resilience logic. 【F:lib/constants.ts†L1-L25】【F:lib/errors.ts†L1-L96】【F:lib/utils.ts†L1-L120】 |
| `tests/` | Prompt fixtures and helpers used by the AI SDK mock models to validate streaming behavior, artifact tool invocation, and reasoning deltas. 【F:tests/prompts/utils.ts†L1-L120】【F:lib/ai/models.test.ts†L1-L44】 |

## Authentication & Session Model

- **Credentials providers** – NextAuth is configured with both email/password and guest credential providers. Guest accounts are provisioned on-demand using `createGuestUser`, while regular sign-in verifies hashed passwords generated via `bcrypt-ts`. 【F:app/(auth)/auth.ts†L1-L96】【F:lib/db/queries.ts†L40-L103】
- **Session shape** – The session and JWT callbacks augment the token with the user’s `id` and `type` (`guest` or `regular`). This metadata drives entitlement checks and UI branching. 【F:app/(auth)/auth.ts†L24-L96】
- **Middleware enforcement** – Requests without a session token are redirected to `/api/auth/guest`, ensuring the chat surface always operates with a user context. 【F:middleware.ts†L1-L43】

## AI Provider & Tooling

- **Provider selection** – `lib/ai/providers.ts` chooses between mocked models (Playwright/testing) and the Vercel AI Gateway backed by xAI models. Missing API keys emit debug logs and bubble up as `unauthorized:chat` errors. 【F:lib/ai/providers.ts†L1-L44】【F:app/(chat)/api/chat/route.ts†L136-L197】
- **Prompting** – `systemPrompt` composes geo hints, reasoning guidance, and artifact directives depending on the selected model. Specialized prompts support code and spreadsheet generation. 【F:lib/ai/prompts.ts†L1-L120】
- **Tool calls** – Tool handlers implement artifact creation/update, content suggestions, and weather lookups. They stream metadata (`data-id`, `data-title`, etc.) consumed by `DataStreamHandler` for live artifact updates. 【F:app/(chat)/api/chat/route.ts†L136-L197】【F:components/data-stream-handler.tsx†L17-L60】
- **Entitlements** – `entitlementsByUserType` caps daily message counts and exposes model availability by account tier. These limits are enforced per-request in the chat API before invoking the provider. 【F:lib/ai/entitlements.ts†L1-L24】【F:app/(chat)/api/chat/route.ts†L58-L121】

## Streaming Lifecycle

1. **Client submission** – `useChat` sends the latest user message via `DefaultChatTransport`, which enriches payloads with the active chat ID, visibility, and model choice. 【F:components/chat.tsx†L33-L112】
2. **Server persistence** – The chat API stores the user message immediately, records a resumable stream ID, and begins streaming AI output using `streamText`. Usage telemetry is persisted back to the chat record. 【F:app/(chat)/api/chat/route.ts†L86-L197】【F:lib/db/queries.ts†L196-L244】
3. **Resumable delivery** – Responses are wrapped in `createUIMessageStream` and optionally persisted via `resumable-stream` when Redis is configured. The client resumes partially completed conversations through `useAutoResume`. 【F:app/(chat)/api/chat/route.ts†L137-L224】【F:hooks/use-auto-resume.ts†L1-L40】
4. **Artifact synchronization** – Streaming deltas trigger artifact-specific `onStreamPart` handlers and update the local artifact cache. The artifact sidebar performs optimistic updates and delayed persistence to `/api/document`. 【F:components/data-stream-handler.tsx†L17-L60】【F:components/artifact.tsx†L66-L188】

## Data Model

The Drizzle schema models:

- **Users** – Basic credential store with generated UUIDs and optional hashed passwords. Guest identifiers follow the `guest-<timestamp>` pattern. 【F:lib/db/schema.ts†L16-L32】【F:lib/db/queries.ts†L63-L103】
- **Chats & messages** – `Chat` captures ownership, visibility, and last usage snapshot. `Message_v2` stores structured `parts` arrays compatible with the AI SDK’s multimodal format. 【F:lib/db/schema.ts†L34-L83】
- **Votes** – `Vote_v2` relates chat/message pairs for feedback. Helpers update or insert votes in a single call. 【F:lib/db/schema.ts†L85-L113】【F:lib/db/queries.ts†L248-L307】
- **Documents & suggestions** – Artifact history is append-only; each edit creates a new `Document` row keyed by `(id, createdAt)`. Suggestions reference specific document versions via composite foreign keys. 【F:lib/db/schema.ts†L115-L168】【F:lib/db/queries.ts†L307-L457】
- **Streams** – Optional tracking of resumable stream IDs associated with chats. 【F:lib/db/schema.ts†L170-L188】【F:lib/db/queries.ts†L457-L609】

## Error Handling & Observability

- **Centralized errors** – `ChatSDKError` pairs error surfaces with HTTP status codes and controls response visibility. Database errors are redacted to generic messages, while chat errors surface actionable guidance (e.g., API key problems). 【F:lib/errors.ts†L1-L96】
- **Client resilience** – `fetchWithErrorHandlers` adds timeouts, offline detection, and tailored messaging for gateway auth failures and rate limits. The chat component surfaces these via toasts and auto-retry logic for network outages. 【F:lib/utils.ts†L18-L120】【F:components/chat.tsx†L94-L188】
- **Debug logging** – `lib/constants.ts` and `lib/debug.ts` gate verbose logging to development/test environments, helping diagnose missing environment variables like `POSTGRES_URL` or `AI_GATEWAY_API_KEY`. 【F:lib/constants.ts†L1-L25】【F:lib/db/queries.ts†L23-L55】
- **Telemetry** – When running in production, `streamText` emits traces under the `stream-text` function ID and `instrumentation.ts` registers OpenTelemetry with Vercel. 【F:app/(chat)/api/chat/route.ts†L171-L197】【F:instrumentation.ts†L1-L5】

## Local Development Checklist

1. Copy `.env.example` to `.env.local` and populate AI Gateway, Vercel Blob, Postgres, and optional Redis credentials. 【F:.env.example†L1-L18】
2. Run database migrations with `pnpm drizzle-kit` (see `drizzle.config.ts`) before starting the dev server to ensure tables align with the schema. 【F:drizzle.config.ts†L1-L26】【F:lib/db/migrations/0007_flowery_ben_parker.sql†L1-L1】
3. Start the app with `pnpm dev`; middleware will auto-provision a guest session if you visit `/chat`. Resumable streaming requires `REDIS_URL` in addition to the chat stack. 【F:middleware.ts†L1-L55】【F:.env.example†L15-L18】

## Testing & Debugging Aids

- **Mock providers** – When `PLAYWRIGHT` env vars are set, `lib/ai/providers.ts` swaps to mocked models defined in `lib/ai/models.test.ts`, producing deterministic tool calls and reasoning traces. 【F:lib/ai/providers.ts†L1-L44】【F:lib/ai/models.test.ts†L1-L44】
- **Debug console** – `/chat/debug` exposes a development console (see `app/(chat)/debug/page.tsx`) which is useful when inspecting streaming data during local work. 【F:app/(chat)/debug/page.tsx†L1-L49】
- **Health endpoints** – `/api/health` and `/api/debug` routes can be queried by external monitors to verify environment and configuration at runtime. 【F:app/(chat)/api/health/route.ts†L1-L11】【F:app/(chat)/api/debug/route.ts†L1-L24】

