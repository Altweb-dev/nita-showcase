# Architecture

This document describes the production architecture of NITA. Implementation details, prompts and proprietary content are intentionally omitted.

## Goals

NITA must satisfy four non-negotiable properties:

1. **Per-user serializability** — concurrent messages from the same subscriber must be processed in arrival order. WhatsApp delivers events out-of-order under load, and replies built on stale state break trust.
2. **At-least-once delivery with idempotency** — neither inbound nor outbound messages may be lost. Duplicates must be detected and dropped without user-visible side effects.
3. **Bounded latency** — typing indicator must appear within 2 s of message receipt; final reply within p95 = 15 s for text, 25 s for image.
4. **Behavioural parity during migration** — the new Python stack must produce equivalent conversations to the legacy prototype before traffic is switched over.

The patterns below exist to satisfy these properties.

## High-level flow

```
WhatsApp → FastAPI → NATS → Worker → Supervisor → Agent → Tools → Outbox → Sender → WhatsApp
```

Each arrow is a queue boundary, a transactional boundary or both.

## Inbound webhook (FastAPI)

The HTTP layer does the minimum required for an at-least-once contract with Meta:

- HMAC SHA-256 signature verification before any parsing or logging.
- 200 OK returned within 5 s regardless of downstream state — Meta retries aggressively on slow webhooks.
- Parsed envelopes are published to NATS with a `Nats-Msg-Id` header derived from the upstream message ID, enabling JetStream native deduplication.

The API process never talks to the agent layer directly. This decouples webhook ack latency from LLM latency and lets workers be restarted without dropping inbound traffic.

## Queue (NATS JetStream)

Three durable streams:

- `nita_inbound` — incoming events from Meta and from the subscription provider.
- `nita_outbound` — messages to be delivered to users.
- `nita_dlq` — terminal failures for human inspection.

Consumers use **explicit ack with bounded redelivery**: retryable errors → `nak` with delay; permanent errors → `term`; unhandled exceptions → `nak` with longer delay. Max deliver count is small (3-5) and the final delivery routes to DLQ instead of being lost.

## Outbox pattern

Outbound replies are written to a Postgres `outbox_events` table inside the same transaction that records the user turn and the assistant turn. A dedicated worker polls the table and republishes to NATS. This guarantees that:

- A reply is enqueued **iff** the conversation state was committed.
- A crash between agent completion and queue publish is recoverable on restart.
- The sender worker can be rate-limited independently of the agent loop.

## Worker concurrency model

Workers pull batches from NATS and process each message under a Postgres advisory lock keyed on the user identifier:

```
SELECT pg_advisory_xact_lock(hashtextextended(user_key, 0));
```

The lock is held for the duration of the transaction that covers conversation persistence and outbox insert. A second message from the same user blocks until the first completes — preserving turn ordering — while messages from different users run fully in parallel.

## Agent graph (LangGraph)

The agent is a compiled `StateGraph` with explicit nodes:

```
START
  │
  ▼
supervisor ── conditional ── onboarding ─── END
                       │
                       └──── main ─── memory pipeline ─── END
```

The supervisor is a deterministic router (a database lookup, not an LLM call) — onboarding completion is a boolean column, not an inferred state. This eliminates the failure mode where a routing prompt sends a returning user back through onboarding.

Each node receives an `AgentState` TypedDict and returns a partial update. The graph is compiled once per process and reused.

## Tools

The main agent is wired to ten typed tools, grouped by purpose:

- **Profile** — read/write structured user data.
- **Plans** — fetch active plan, generate a new plan, mark as delivered.
- **Knowledge** — search a curated nutrition knowledge base via RAG.
- **Memory** — recall long-term semantic memories about the user.
- **Vision** — analyse an attached image and return structured nutritional content.
- **Recipes** — search a recipe corpus.
- **Document** — render a PDF plan and upload it to WhatsApp media.

Each tool has explicit input/output Pydantic models and a timeout. Tool calls are traced end-to-end via Langfuse.

## Long-term memory pipeline

After every assistant turn, a pipeline runs asynchronously:

1. **Extract** — a small LLM chain extracts candidate memories from the turn.
2. **Dedup** — each candidate is embedded and compared against existing memories using cosine similarity in pgvector. Near-duplicates are dropped or replace the older entry.
3. **Insert** — surviving candidates are inserted with metadata.

Recall happens on demand via a tool the main agent can call. This separation keeps the main turn fast and avoids embedding latency in the hot path.

## Multimodal (vision)

Image messages route through a dedicated sub-agent:

```
inbound (type=image) → media download → vision sub-agent → structured JSON → main agent
```

The vision sub-agent uses a vision-capable model with a strict JSON schema. The main agent never sees raw image bytes — it consumes the structured analysis as a tool result, which keeps prompts deterministic and lets the vision model be swapped independently.

## Shadow mode and migration parity

During migration, the Python stack consumes a mirrored copy of inbound events. Outputs are written to a `shadow_outputs` table instead of being delivered. A daily diff job compares Python output against legacy output for the same input and produces a paired-difference report.

Cutover is gated on:

- Output equivalence above a defined threshold over a sustained window.
- All P0 production-readiness items closed (rate limiting, DLQ alerting, PII-safe logging, correlation IDs).
- Manual approval after a soak period.

## Observability

- **Langfuse** captures every LLM call, tool call and graph traversal with cost and latency.
- **Sentry** captures unhandled exceptions with PII scrubbing.
- **structlog** emits JSON logs with correlation IDs that span webhook → queue → worker → agent → outbox.
- **Prometheus** scrapes the API and workers for queue depth, fetch latency and per-tool success rate.

## Failure modes considered

- LLM rate limit → exponential backoff with jitter; permanent 4xx → terminal.
- Tool timeout → tool returns a typed error string the LLM can react to; no silent retry.
- Database connection death (Supavisor transaction mode kills idle sessions) → pool configured with short `max_inactive_connection_lifetime` to recycle preventively.
- WhatsApp media URL expiry (5 min) → media is downloaded synchronously inside the same transaction that processes the message.
- User sends an unsupported message type → routed to a fixed reply path; the agent is not invoked.

## What is intentionally not in this repo

The implementation source code, prompts, evaluation datasets and client-specific content are private. This document describes the architecture; it does not reveal any of those.
