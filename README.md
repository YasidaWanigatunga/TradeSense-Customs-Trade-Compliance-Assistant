# TradeSense-Customs-Trade-Compliance-Assistant
# TradeSense — Customs & Trade Compliance Assistant

A production-grade RAG platform that answers customs classification and duty
questions with grounded citations to the source regulation.

**Stack:** FastAPI (async) · PostgreSQL + pgvector · Redis + ARQ · Docker Compose
· Prometheus/Grafana · Next.js

## Why this exists

Importers and freight forwarders classify goods under HS codes by manually
searching tariff schedules and gazette notifications. Misclassification carries
financial penalties. TradeSense retrieves the governing text, cites it, and
computes duty deterministically rather than letting a language model guess.

## Status

🚧 In development — see [Roadmap](#roadmap).

## Architecture

See [`docs/architecture.md`](docs/architecture.md).

## Quickstart

```bash
cp .env.example .env    # fill in GROQ_API_KEY and JWT_SECRET_KEY
docker compose up -d --build
curl localhost:8000/health
```

API docs: http://localhost:8000/docs

## Roadmap

- [ ] Project skeleton, Postgres + pgvector, Alembic, Compose
- [ ] Authentication: JWT + refresh rotation, RBAC, tenant isolation
- [ ] Async document ingestion (ARQ): parse → chunk → embed
- [ ] Hybrid retrieval (vector + BM25 + RRF + rerank), grounded answers
- [ ] Tool layer: HS lookup, deterministic duty calculation
- [ ] Evaluation harness (recall@k, faithfulness, citation accuracy)
- [ ] Observability: Prometheus metrics, Grafana dashboards
- [ ] Next.js frontend, CI/CD to GHCR

## License

MIT