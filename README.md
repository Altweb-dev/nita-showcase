# NITA — WhatsApp AI Nutrition Assistant

[![Status](https://img.shields.io/badge/status-production-success)]()
[![Active clients](https://img.shields.io/badge/active%20clients-176%2B-blue)]()
[![Migration](https://img.shields.io/badge/python%20migration-active-orange)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

Production-grade WhatsApp AI agent that delivers personalized nutrition guidance, meal photo analysis and adaptive meal plans — currently serving 176+ paying subscribers.

## Demo

![NITA conversation demo](assets/demo.gif)

## Overview

NITA is a multi-agent AI system that runs a complete nutrition coaching loop over WhatsApp: onboarding, plan generation, daily check-ins, meal photo analysis, long-term memory and re-engagement. It was deployed in production for Weburn, a Brazilian wellness brand, and has been operating continuously since 2025.

The system was originally prototyped on a low-code orchestrator and is currently being migrated to a typed Python codebase to gain test coverage, observability and maintainability without service interruption. The migration runs in **shadow mode** — both stacks consume the same inbound stream and outputs are diffed offline before traffic is gradually shifted.

This repository is a **public showcase** of architecture, engineering decisions and production metrics. The implementation source code is private (client-owned IP).

## Architecture

```
                   Meta WhatsApp Cloud API
                            │
                            ▼
                   ┌─────────────────┐
                   │  FastAPI ingest │  HMAC verify · webhook ack
                   └────────┬────────┘
                            │ publish
                            ▼
                  ┌──────────────────┐
                  │ NATS JetStream   │  durable streams · outbox pattern
                  └────────┬─────────┘
                           │ pull subscribe
                           ▼
                  ┌──────────────────┐
                  │ Worker (asyncio) │  advisory lock per user
                  └────────┬─────────┘
                           ▼
              ┌─────────────────────────┐
              │  LangGraph supervisor   │
              └────┬───────────────┬────┘
                   │               │
                   ▼               ▼
            ┌────────────┐  ┌────────────┐
            │ onboarding │  │   main     │
            │   agent    │  │   agent    │── tools ──┐
            └────────────┘  └────────────┘           │
                                                     ▼
                              ┌────────────────────────────────┐
                              │  vision · RAG · memory · plan  │
                              │  generator · profile · search  │
                              └────────────────────────────────┘
                                          │
                                          ▼
                                ┌──────────────────┐
                                │  Supabase + pgvector  │
                                └──────────────────┘
```

Detail in [`docs/architecture.md`](docs/architecture.md).

## Tech stack

| Layer | Choice |
|-------|--------|
| Agent framework | Pydantic AI 1.28+ |
| Orchestration | LangGraph (supervisor pattern) |
| API | FastAPI · uvicorn · asyncpg |
| Queue | NATS JetStream (streams + KV) |
| Database | Supabase Postgres 17 · pgvector |
| LLM | OpenAI (GPT-5.1 main · GPT-4o vision · Whisper transcription) |
| Observability | Langfuse · Sentry · structlog · Prometheus |
| Infra | Docker Swarm on Hetzner · Cloudflare Tunnel · Traefik |
| Tooling | uv · ruff · mypy strict · pytest · testcontainers |

Rationale per choice in [`docs/stack.md`](docs/stack.md).

## Production metrics

Numbers below reflect the production deployment as of April 2026.

| Metric | Value |
|--------|-------|
| Active paying subscribers | 176+ |
| Personalized meal plans generated | 460 |
| Conversations processed | 98,670+ |
| Long-term memories stored | 405 |
| Plan generation latency | 40 min (manual) → < 2 min (automated) |
| Inbound message types handled | text · audio · image · document · interactive |

## AI Agent Mastery (Cole Medin) — compliance

The architecture has been iterated four times against Cole Medin's *AI Agent Mastery* curriculum. Each iteration produced a measurable change in the system:

1. **Iteration 1** — single-prompt monolith → tool-augmented agent. Introduced typed tool calls and a structured profile object.
2. **Iteration 2** — explicit supervisor/router separating onboarding from main. Eliminated implicit branching inside the prompt.
3. **Iteration 3** — long-term memory pipeline (extract · dedup · insert) on top of pgvector, replacing ad-hoc context stuffing.
4. **Iteration 4** — multi-agent coordination (specialist sub-agents for plan generation and vision) with usage limits and fail-safe routing.

## Python migration status

Migration from a low-code prototype to a typed Python service is in active development. Current state:

- Inbound webhook (FastAPI) — done
- Outbound delivery (NATS outbox + sender worker) — done
- Main agent + 10 tools — done
- Onboarding agent + Guru subscription webhook — done
- Vision pipeline (image analysis) — done
- Audio (Whisper) · document (PDF text extraction) · message buffering — in progress
- Shadow mode + cutover — pending

Full execution plan tracked privately. Public visibility limited to architecture and outcomes.

## About

NITA is deployed in production for a Brazilian wellness brand,
implementing a proprietary clinical nutrition methodology.

Built and operated by [Altweb.ai](https://altweb.ai), a Brazilian
AI agency focused on production AI agents for vertical SaaS.

## License

MIT — see [`LICENSE`](LICENSE).
