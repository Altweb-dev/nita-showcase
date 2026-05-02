# Stack rationale

Why each major dependency was chosen, and what was rejected.

## Pydantic AI (over LangChain bare)

Chosen because the agent layer needs typed tools with Pydantic-validated inputs and outputs, and a model-agnostic abstraction that does not leak provider concepts. LangChain bare imposes too much surface area and conflates orchestration with the agent loop. Pydantic AI keeps the agent loop minimal and pushes orchestration up into LangGraph, which is the right separation for this system.

## LangGraph (over Temporal, Inngest, hand-rolled state machine)

Chosen because the conversation graph is small (3-5 nodes), the state is fully in-memory per turn, and persistence is handled at the database layer. Temporal and Inngest add a durable execution model that this system does not need — every turn is short-lived and its persistence is the conversation history table, not workflow state. A hand-rolled state machine was rejected because LangGraph's conditional edges and compiled graph give us testability and a stable mental model without code we have to maintain.

## NATS JetStream (over Redis Streams, SQS, RabbitMQ)

Chosen for three reasons. First, native deduplication via `Nats-Msg-Id` matches the at-least-once contract with Meta, which retries aggressively. Second, durable pull consumers with explicit ack and configurable max-deliver give us a clean retry/DLQ story without external coordination. Third, the operational footprint is one binary with simple clustering — Redis Streams adds consumer-group complexity, SQS introduces vendor lock-in and per-message cost, and RabbitMQ requires more ops attention than the team can spend.

## pgvector on Supabase Postgres (over Pinecone, Qdrant, Weaviate)

Chosen because the volume is moderate (hundreds of memories per user, low thousands of users) and keeping vectors in the same database as the rest of the application removes an entire class of consistency problems. Memory writes happen in the same transaction as the conversation turn that produced them. Pinecone and Qdrant are excellent at scale; at this scale they are an unnecessary system to operate. The migration cost from pgvector to a dedicated store, if it ever becomes necessary, is a one-time job — there is no architectural lock-in.

## FastAPI + asyncpg (over Django, Flask, Starlette bare)

FastAPI for the typed request/response model and dependency injection that is genuinely useful (pool acquisition, settings, auth scopes). asyncpg directly because the workers do hot-path SQL with per-request explicit pool acquisition and advisory locks — an ORM hides the things we need to control. The API layer is small enough that an ORM would add more friction than it saves.

## Supabase (over self-hosted Postgres)

Chosen because Postgres + Auth + Realtime + Storage in one provider eliminates four ops surfaces for a small team. Direct connections via Supavisor in transaction mode give acceptable latency; the read-replica trade-off is acceptable for this workload. Self-hosting was rejected because the team's time is better spent on the agent layer.

## Docker Swarm on Hetzner (over Kubernetes, Fly.io, Render)

Swarm is sufficient for a single-region, single-manager deployment with four services. Kubernetes adds a control plane that the team does not have time to run well. Fly.io and Render are excellent for stateless apps but add cost and lock-in for what is fundamentally a queue-driven worker fleet. Hetzner gives predictable bare-metal performance at a price that matches the project's economics.

## testcontainers for integration tests (over fixtures with mocks)

Chosen because the most expensive bugs in this system involve real database semantics — advisory locks, transaction isolation, JSON column behaviour, FK cascades. Mocks pass and production fails. testcontainers spins up real Postgres and real NATS per test session, runs migrations, and exercises the actual queries. Test latency is a known cost we accept.

## Langfuse (over LangSmith, OpenTelemetry-only)

Chosen because the observability surface that matters most is LLM-shaped — turn traces, tool calls, token usage, model cost — and Langfuse models that natively. LangSmith is the closest peer; Langfuse was preferred for self-host option and pricing. Plain OpenTelemetry was rejected because we still need an LLM-aware UI on top to debug bad turns, and building that ourselves is not on the critical path.

## structlog + JSON logs (over plain logging, loguru)

structlog gives us bound contexts (correlation ID, user ID, turn ID) that travel with the log line through async boundaries. JSON output is a hard requirement for the log pipeline downstream. loguru is friendlier for small scripts but does not compose well with the dependency-injected logger pattern we use across workers and API.

## uv (over poetry, pip + requirements.txt)

Chosen for resolution speed and a reproducible lockfile. The team's iteration cadence on dependencies is high; poetry's resolver was the bottleneck on every dependency change. pip + pinned requirements has no resolution pass and silently allows incompatible upgrades. uv solves both without a workflow change.

## ruff + mypy strict (over flake8/black/isort + mypy default)

ruff replaces three tools with one fast binary and matches their behaviour closely enough that the migration was a no-op. mypy in strict mode catches enough bugs to justify the friction; the typed-tools contract on the agent depends on it.
