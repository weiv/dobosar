# Dobosar

News ingest, curation, and multi-format fanout for the Serbian diaspora.

See `docs/superpowers/specs/2026-05-09-news-ingest-fanout-design.md` for the design.

## Run locally

```bash
cp .env.example .env
docker compose up --build
```

The web UI is at http://localhost:3000; the API at http://localhost:8000/docs.

## Develop

Backend lives in `backend/`, frontend in `frontend/`. Tests:

- Backend: `cd backend && uv run pytest -xvs`
- Frontend: `cd frontend && npm test`
