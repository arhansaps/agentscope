# AgentScope

An AI agent observability platform built from scratch. Traces, stores, and visualizes LLM agent execution so you can see exactly which step was slow, failed, or misbehaved.

## What it does

LLM agents are hard to debug — a single run might call an LLM, invoke tools, hit external APIs, and spawn sub-agents. When something goes wrong you have no visibility into where. AgentScope gives you that visibility through structured distributed tracing.

- **Collector** — FastAPI service that receives OpenTelemetry spans from your agent over OTLP/HTTP
- **Storage** — PostgreSQL + TimescaleDB: spans stored individually, reconstructed into parent-child trees at query time
- **Query API** — Filter traces by status, duration, time range; p50/p95/p99 latency per span type
- **Dashboard** — React waterfall UI (Chrome DevTools Network tab style); live mode polls every 2s
- **Alerting** — Statistical anomaly detection on span latency; Slack webhook on recurring error patterns

## Stack

| Layer | Technology |
|---|---|
| Agent (test subject) | LangChain + Python |
| Tracing SDK | OpenTelemetry Python |
| Collector + Query API | FastAPI |
| Storage | PostgreSQL + TimescaleDB |
| Dashboard | React |
| Alerting | Slack Webhooks |
| Local infra | Docker Compose |

## Running locally

```bash
docker compose up
```

Starts Postgres+TimescaleDB, the collector, the query API, and the React dashboard.

## Project structure

```
agentscope/
├── agent/          # LangChain test agent + OTel instrumentation
├── collector/      # FastAPI: receives OTLP spans, writes to DB
├── api/            # FastAPI: query API over spans
├── dashboard/      # React waterfall UI
├── db/             # schema.sql — spans table, indexes, TimescaleDB hypertable
├── alerting/       # rolling baseline anomaly detection + Slack webhook
└── docker-compose.yml
```

## Architecture

```
  LangChain Agent
       │ OTLP/HTTP
       ▼
  Collector API  →  PostgreSQL + TimescaleDB
                          │
                     Query API
                          │
                   React Dashboard
                          │
                      Alerting
```
