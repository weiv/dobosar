# Phase 1: Foundation — End-to-End Slice — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the smallest end-to-end slice of Dobosar: ingest items from one RSS source, let a logged-in moderator manually curate a story, and publish it as text to BlueSky. No AI assist yet; one platform; one language. Validates the architecture and deployment shape from the spec.

**Architecture:** Python 3.12 (FastAPI + SQLAlchemy + Alembic + Arq) backend, Next.js 14 (App Router, TypeScript) frontend, Postgres 16 + Redis 7, all in Docker Compose for local dev. Three Python entrypoints sharing one codebase: `api`, `worker-ingest`, `worker-render-publish`. (No `worker-enrich` yet — that's Phase 2.) Auth in dev is a header shim that mimics Cloudflare Access.

**Tech Stack:** Python 3.12, FastAPI, SQLAlchemy 2 (async), Alembic, Arq (Redis-backed jobs), httpx, feedparser, atproto (BlueSky SDK), pytest (+ pytest-asyncio, pytest-docker), ruff, mypy. Next.js 14, TypeScript, Tailwind CSS, TanStack Query, vitest, @testing-library/react, Playwright. Postgres 16, Redis 7, Docker Compose v2.

**Spec reference:** `docs/superpowers/specs/2026-05-09-news-ingest-fanout-design.md`. This plan implements §Architecture (deployment shape, simplified), §Data model (all tables created up front), parts of §Ingest (RSS only), §Moderation UX (queue + story editor; no clusters/digest/continuation yet), §Render and publish (single template, BlueSky only), and minimal §Errors/observability (in-app failure surface; no Prometheus yet).

**Out of scope for this phase (covered later):** AI clustering and drafts; multi-language; X / LinkedIn / IG / Reels / YT Shorts; templated images; video; Cloudflare Tunnel/Access; Pi deployment; Prometheus/Grafana/Loki; backups; threads / carousels / digests / continuations; admin UI for `platform_credentials`.

---

## File Structure

Repository root:

```
dobosar/
├── docker-compose.yml                  # api, web, postgres, redis (Phase 1 services)
├── .env.example                        # documented env vars
├── .pre-commit-config.yaml             # ruff, prettier
├── .github/workflows/ci.yml            # lint + typecheck + test
├── README.md                           # run instructions (overwrite the existing one-liner)
├── docs/superpowers/                   # specs and plans (already exist)
│
├── backend/
│   ├── pyproject.toml                  # uv-managed Python project
│   ├── Dockerfile                      # multi-target: api / worker-ingest / worker-render-publish
│   ├── alembic.ini
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/
│   │       └── 0001_initial.py         # all tables from spec
│   ├── src/dobosar/
│   │   ├── __init__.py
│   │   ├── config.py                   # pydantic-settings
│   │   ├── db.py                       # async engine + session
│   │   ├── models.py                   # SQLAlchemy ORM models
│   │   ├── schemas.py                  # pydantic API schemas
│   │   ├── auth.py                     # Cf-Access header middleware + dev shim
│   │   ├── events.py                   # write_event() helper
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── main.py                 # FastAPI app factory; entrypoint for `api`
│   │   │   ├── routes/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── health.py
│   │   │   │   ├── queue.py            # GET /api/queue
│   │   │   │   ├── raw_items.py        # GET /api/raw_items/:id
│   │   │   │   ├── stories.py          # POST/GET/PATCH /api/stories
│   │   │   │   └── publications.py     # POST /api/publications
│   │   ├── ingest/
│   │   │   ├── __init__.py
│   │   │   ├── adapters/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── base.py             # SourceAdapter Protocol + RawItemDraft
│   │   │   │   └── rss.py              # RssAdapter
│   │   │   ├── worker.py               # Arq worker entrypoint for `worker-ingest`
│   │   │   └── tasks.py                # poll_source() job
│   │   ├── publish/
│   │   │   ├── __init__.py
│   │   │   ├── publishers/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── base.py             # Publisher Protocol + PublishResult
│   │   │   │   └── bluesky.py          # BlueskyPublisher
│   │   │   ├── worker.py               # Arq worker entrypoint for `worker-render-publish`
│   │   │   └── tasks.py                # render_publication() + publish_publication() jobs
│   │   └── seed.py                     # dev seed script
│   └── tests/
│       ├── conftest.py                 # db / redis fixtures
│       ├── fixtures/
│       │   └── n1_rss_sample.xml       # recorded RSS for adapter test
│       ├── unit/
│       │   ├── test_rss_adapter.py
│       │   ├── test_auth.py
│       │   └── test_events.py
│       ├── integration/
│       │   ├── test_ingest_flow.py
│       │   ├── test_story_flow.py
│       │   └── test_e2e_smoke.py       # raw_item → story → publication → published
│       └── publishers/
│           ├── fake_bluesky.py         # in-process fake atproto client
│           └── test_bluesky_publisher.py
│
└── frontend/
    ├── package.json
    ├── Dockerfile
    ├── next.config.mjs
    ├── tailwind.config.ts
    ├── tsconfig.json
    ├── vitest.config.ts
    ├── playwright.config.ts
    ├── src/
    │   ├── app/
    │   │   ├── layout.tsx              # root layout, query client provider
    │   │   ├── page.tsx                # redirect to /queue
    │   │   ├── queue/page.tsx          # queue lane(s)
    │   │   ├── raw_items/[id]/page.tsx # raw item detail
    │   │   ├── stories/[id]/page.tsx   # story editor
    │   │   └── api/whoami/route.ts     # passes through Cf-Access header for dev
    │   ├── components/
    │   │   ├── QueueCard.tsx
    │   │   ├── StoryEditor.tsx
    │   │   └── PublicationButton.tsx
    │   ├── lib/
    │   │   ├── api.ts                  # typed fetch wrappers
    │   │   └── types.ts                # mirror of backend pydantic schemas
    │   └── styles/globals.css
    └── tests/
        ├── components/
        │   └── QueueCard.test.tsx
        └── e2e/
            └── critical_path.spec.ts   # claim → edit → approve → publish (mocked)
```

**Why this structure:** backend and frontend live as siblings (separate Dockerfiles, separate dependency trees) but share one repo. Inside the backend, code is split by **responsibility** (`ingest/`, `publish/`, `api/`) rather than by technical layer. Each module is small and has one job. Tests mirror source structure.

---

## Conventions used throughout this plan

- **TDD discipline:** every code change is preceded by a failing test. Tests come first, implementations come second, both are committed in the same commit.
- **Commit messages:** Conventional Commits style (`feat:`, `test:`, `chore:`, `refactor:`, `docs:`). Each task ends with at most one or two commits.
- **Test runner:** `cd backend && uv run pytest -xvs <path>` or `cd frontend && npx vitest run <path>`.
- **Verification:** every "run the test" step states the expected outcome.
- **Code blocks are complete:** if a step changes a file, the full new content of the relevant section is shown, not a sketch.
- **Database in tests:** integration tests use a real Postgres + Redis via `pytest-docker`; unit tests don't touch them.

---

## Task 1: Repository scaffolding (Python + Node + Docker Compose + CI)

**Files:**
- Create: `backend/pyproject.toml`, `backend/src/dobosar/__init__.py`, `backend/Dockerfile`
- Create: `frontend/package.json`, `frontend/next.config.mjs`, `frontend/tsconfig.json`, `frontend/tailwind.config.ts`, `frontend/Dockerfile`
- Create: `docker-compose.yml`, `.env.example`, `.pre-commit-config.yaml`
- Create: `.github/workflows/ci.yml`
- Modify (overwrite): `README.md`

- [ ] **Step 1: Initialize the backend Python project**

Create `backend/pyproject.toml`:

```toml
[project]
name = "dobosar"
version = "0.1.0"
description = "News ingest, curation, and multi-format fanout for the Serbian diaspora"
requires-python = ">=3.12"
dependencies = [
  "fastapi>=0.115",
  "uvicorn[standard]>=0.32",
  "pydantic>=2.9",
  "pydantic-settings>=2.5",
  "sqlalchemy[asyncio]>=2.0",
  "asyncpg>=0.30",
  "alembic>=1.13",
  "arq>=0.26",
  "httpx>=0.27",
  "feedparser>=6.0",
  "atproto>=0.0.55",
  "python-dateutil>=2.9",
]

[dependency-groups]
dev = [
  "pytest>=8.3",
  "pytest-asyncio>=0.24",
  "pytest-docker>=3.1",
  "ruff>=0.7",
  "mypy>=1.13",
  "types-python-dateutil",
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "ASYNC", "RUF"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.mypy]
python_version = "3.12"
strict = true
plugins = ["pydantic.mypy"]
```

Create `backend/src/dobosar/__init__.py` (empty file).

- [ ] **Step 2: Initialize the frontend Next.js project**

Create `frontend/package.json`:

```json
{
  "name": "dobosar-web",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "e2e": "playwright test"
  },
  "dependencies": {
    "next": "14.2.15",
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "@tanstack/react-query": "5.59.0"
  },
  "devDependencies": {
    "@playwright/test": "1.48.0",
    "@testing-library/jest-dom": "6.5.0",
    "@testing-library/react": "16.0.1",
    "@types/node": "22.7.0",
    "@types/react": "18.3.11",
    "@types/react-dom": "18.3.0",
    "autoprefixer": "10.4.20",
    "eslint": "8.57.1",
    "eslint-config-next": "14.2.15",
    "jsdom": "25.0.1",
    "postcss": "8.4.47",
    "tailwindcss": "3.4.13",
    "typescript": "5.6.2",
    "vitest": "2.1.2"
  }
}
```

Create `frontend/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "src/**/*.ts", "src/**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules", "tests/e2e"]
}
```

Create `frontend/next.config.mjs`:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  async rewrites() {
    return [
      { source: '/api/:path*', destination: process.env.API_URL + '/api/:path*' },
    ];
  },
};
export default nextConfig;
```

Create `frontend/tailwind.config.ts`:

```ts
import type { Config } from 'tailwindcss';
const config: Config = {
  content: ['./src/**/*.{ts,tsx}'],
  darkMode: 'class',
  theme: { extend: {} },
  plugins: [],
};
export default config;
```

Create `frontend/postcss.config.mjs`:

```js
export default { plugins: { tailwindcss: {}, autoprefixer: {} } };
```

- [ ] **Step 3: Write the Dockerfiles**

Create `backend/Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS base
ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential libpq-dev && rm -rf /var/lib/apt/lists/*
RUN pip install uv
WORKDIR /app
COPY pyproject.toml ./
RUN uv venv && . .venv/bin/activate && uv pip install -e .
COPY src ./src
COPY alembic ./alembic
COPY alembic.ini ./alembic.ini
ENV PATH="/app/.venv/bin:${PATH}"

FROM base AS api
CMD ["uvicorn", "dobosar.api.main:app", "--host", "0.0.0.0", "--port", "8000"]

FROM base AS worker-ingest
CMD ["arq", "dobosar.ingest.worker.WorkerSettings"]

FROM base AS worker-render-publish
CMD ["arq", "dobosar.publish.worker.WorkerSettings"]
```

Create `frontend/Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install --frozen-lockfile || npm install

FROM node:20-alpine AS dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

- [ ] **Step 4: Write the Compose file**

Create `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: dobosar
      POSTGRES_PASSWORD: dobosar
      POSTGRES_DB: dobosar
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "dobosar"]
      interval: 5s

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  api:
    build: { context: ./backend, target: api }
    environment:
      DATABASE_URL: postgresql+asyncpg://dobosar:dobosar@postgres:5432/dobosar
      REDIS_URL: redis://redis:6379/0
      DEV_AUTH_EMAIL: admin@dobosar.local
    ports: ["8000:8000"]
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
    volumes: ["./backend/src:/app/src", "./backend/alembic:/app/alembic"]

  worker-ingest:
    build: { context: ./backend, target: worker-ingest }
    environment:
      DATABASE_URL: postgresql+asyncpg://dobosar:dobosar@postgres:5432/dobosar
      REDIS_URL: redis://redis:6379/0
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
    volumes: ["./backend/src:/app/src"]

  worker-render-publish:
    build: { context: ./backend, target: worker-render-publish }
    environment:
      DATABASE_URL: postgresql+asyncpg://dobosar:dobosar@postgres:5432/dobosar
      REDIS_URL: redis://redis:6379/0
      BLUESKY_HANDLE: ${BLUESKY_HANDLE:-}
      BLUESKY_APP_PASSWORD: ${BLUESKY_APP_PASSWORD:-}
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
    volumes: ["./backend/src:/app/src"]

  web:
    build: { context: ./frontend, target: dev }
    environment:
      API_URL: http://api:8000
      DEV_AUTH_EMAIL: admin@dobosar.local
    ports: ["3000:3000"]
    depends_on: [api]
    volumes:
      - ./frontend/src:/app/src
      - ./frontend/public:/app/public

volumes:
  pgdata:
```

- [ ] **Step 5: Write the env example and pre-commit config**

Create `.env.example`:

```
# Backend
DATABASE_URL=postgresql+asyncpg://dobosar:dobosar@localhost:5432/dobosar
REDIS_URL=redis://localhost:6379/0
DEV_AUTH_EMAIL=admin@dobosar.local

# BlueSky publishing — leave blank to use the fake publisher
BLUESKY_HANDLE=
BLUESKY_APP_PASSWORD=
```

Create `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.7.0
    hooks:
      - id: ruff
        args: [--fix]
        files: ^backend/
      - id: ruff-format
        files: ^backend/
  - repo: local
    hooks:
      - id: prettier
        name: prettier
        entry: bash -c 'cd frontend && npx prettier --write "src/**/*.{ts,tsx,css}"'
        language: system
        files: ^frontend/
        pass_filenames: false
```

- [ ] **Step 6: Write the CI workflow**

Create `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:

jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env: { POSTGRES_USER: dobosar, POSTGRES_PASSWORD: dobosar, POSTGRES_DB: dobosar }
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U dobosar" --health-interval 5s --health-retries 10
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
        options: --health-cmd "redis-cli ping" --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - working-directory: backend
        run: |
          uv venv
          . .venv/bin/activate
          uv pip install -e ".[dev]"
          ruff check .
          ruff format --check .
          mypy src
          pytest -xvs
        env:
          DATABASE_URL: postgresql+asyncpg://dobosar:dobosar@localhost:5432/dobosar
          REDIS_URL: redis://localhost:6379/0

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - working-directory: frontend
        run: |
          npm install
          npm run lint
          npm run typecheck
          npm test
```

- [ ] **Step 7: Update the README**

Overwrite `README.md`:

```markdown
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
```

- [ ] **Step 8: Verify the stack starts**

Run: `docker compose up --build -d postgres redis`
Expected: both containers report healthy within 30 seconds.

Run: `docker compose ps`
Expected: `postgres` and `redis` columns show `healthy`.

Run: `docker compose down`
Expected: clean shutdown.

- [ ] **Step 9: Commit**

```bash
git add .
git commit -m "chore: scaffold backend, frontend, docker compose, and CI"
```

---

## Task 2: Database models and initial migration

**Files:**
- Create: `backend/src/dobosar/config.py`
- Create: `backend/src/dobosar/db.py`
- Create: `backend/src/dobosar/models.py`
- Create: `backend/alembic.ini`, `backend/alembic/env.py`, `backend/alembic/versions/0001_initial.py`
- Create: `backend/tests/conftest.py`
- Create: `backend/tests/integration/test_models.py`

- [ ] **Step 1: Write `config.py` (settings via pydantic-settings)**

Create `backend/src/dobosar/config.py`:

```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    database_url: str
    redis_url: str
    dev_auth_email: str | None = None
    bluesky_handle: str | None = None
    bluesky_app_password: str | None = None


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

- [ ] **Step 2: Write `db.py` (async engine + session factory)**

Create `backend/src/dobosar/db.py`:

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, async_sessionmaker, create_async_engine
from .config import get_settings


def make_engine() -> AsyncEngine:
    return create_async_engine(get_settings().database_url, echo=False, future=True)


_engine: AsyncEngine | None = None
_sessionmaker: async_sessionmaker[AsyncSession] | None = None


def get_sessionmaker() -> async_sessionmaker[AsyncSession]:
    global _engine, _sessionmaker
    if _sessionmaker is None:
        _engine = make_engine()
        _sessionmaker = async_sessionmaker(_engine, expire_on_commit=False)
    return _sessionmaker


@asynccontextmanager
async def session_scope() -> AsyncIterator[AsyncSession]:
    sm = get_sessionmaker()
    async with sm() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

- [ ] **Step 3: Write `models.py` (all tables from the spec)**

Create `backend/src/dobosar/models.py`:

```python
from __future__ import annotations
from datetime import datetime
from sqlalchemy import (
    JSON, BigInteger, DateTime, ForeignKey, Integer, String, Text, UniqueConstraint, func,
)
from sqlalchemy.dialects.postgresql import ARRAY, JSONB
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


def utcnow() -> datetime:  # used as default in mapped_column(default=utcnow)
    return datetime.utcnow()


class Source(Base):
    __tablename__ = "sources"
    id: Mapped[int] = mapped_column(primary_key=True)
    kind: Mapped[str] = mapped_column(String(32))  # rss | scraper | telegram | social_x | social_ig | social_fb
    name: Mapped[str] = mapped_column(String(255))
    config_json: Mapped[dict] = mapped_column(JSONB, default=dict)
    enabled: Mapped[bool] = mapped_column(default=True)
    last_polled_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


class RawItem(Base):
    __tablename__ = "raw_items"
    __table_args__ = (UniqueConstraint("source_id", "external_id", name="uq_raw_items_source_external"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    source_id: Mapped[int] = mapped_column(ForeignKey("sources.id", ondelete="CASCADE"))
    external_id: Mapped[str] = mapped_column(String(512))
    fetched_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)
    published_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    url: Mapped[str | None] = mapped_column(Text)
    title: Mapped[str | None] = mapped_column(Text)
    body_text: Mapped[str | None] = mapped_column(Text)
    media_json: Mapped[list] = mapped_column(JSONB, default=list)
    lang_detected: Mapped[str | None] = mapped_column(String(8))
    raw_payload_jsonb: Mapped[dict] = mapped_column(JSONB, default=dict)
    cluster_id: Mapped[int | None] = mapped_column(ForeignKey("clusters.id", ondelete="SET NULL"))
    ai_signals_json: Mapped[dict] = mapped_column(JSONB, default=dict)
    status: Mapped[str] = mapped_column(String(16), default="new")  # new | clustered | surfaced | discarded


class Cluster(Base):
    __tablename__ = "clusters"
    id: Mapped[int] = mapped_column(primary_key=True)
    topic_summary: Mapped[str | None] = mapped_column(Text)
    importance: Mapped[str] = mapped_column(String(16), default="standard")  # breaking | top | standard
    first_seen_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)
    last_updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)
    state: Mapped[str] = mapped_column(String(16), default="active")  # active | closed | archived


class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True)
    display_name: Mapped[str | None] = mapped_column(String(255))
    roles: Mapped[list[str]] = mapped_column(ARRAY(String), default=list)
    notification_prefs: Mapped[dict] = mapped_column(JSONB, default=dict)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


class Story(Base):
    __tablename__ = "stories"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(Text)
    summary: Mapped[str] = mapped_column(Text)
    tags: Mapped[list[str]] = mapped_column(ARRAY(String), default=list)
    importance: Mapped[str] = mapped_column(String(16), default="standard")
    hero_media_id: Mapped[int | None] = mapped_column(ForeignKey("media_assets.id", ondelete="SET NULL"))
    created_by_user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id", ondelete="SET NULL"))
    state: Mapped[str] = mapped_column(String(16), default="draft")  # draft | ready | archived
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())


class StoryCluster(Base):
    __tablename__ = "story_clusters"
    story_id: Mapped[int] = mapped_column(ForeignKey("stories.id", ondelete="CASCADE"), primary_key=True)
    cluster_id: Mapped[int] = mapped_column(ForeignKey("clusters.id", ondelete="CASCADE"), primary_key=True)
    role: Mapped[str] = mapped_column(String(32), default="primary")


class Publication(Base):
    __tablename__ = "publications"
    id: Mapped[int] = mapped_column(primary_key=True)
    template: Mapped[str] = mapped_column(String(16))  # single | thread | carousel | digest | continuation
    platform: Mapped[str] = mapped_column(String(32))  # bluesky | x | linkedin | instagram_post | instagram_reel | youtube_shorts
    language: Mapped[str] = mapped_column(String(16))  # sr_latin | sr_cyrillic | en
    state: Mapped[str] = mapped_column(String(16), default="draft")  # draft | ready | scheduled | publishing | published | failed
    scheduled_for: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    parent_publication_id: Mapped[int | None] = mapped_column(ForeignKey("publications.id", ondelete="SET NULL"))
    created_by_user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id", ondelete="SET NULL"))
    notes: Mapped[str | None] = mapped_column(Text)
    cost_cents: Mapped[int] = mapped_column(Integer, default=0)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())


class PublicationStory(Base):
    __tablename__ = "publication_stories"
    publication_id: Mapped[int] = mapped_column(ForeignKey("publications.id", ondelete="CASCADE"), primary_key=True)
    story_id: Mapped[int] = mapped_column(ForeignKey("stories.id", ondelete="CASCADE"), primary_key=True)
    position: Mapped[int] = mapped_column(Integer, default=0)
    role: Mapped[str] = mapped_column(String(16), default="lead")  # lead | supporting | callout


class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    publication_id: Mapped[int] = mapped_column(ForeignKey("publications.id", ondelete="CASCADE"))
    sequence_number: Mapped[int] = mapped_column(Integer, default=0)
    text_body: Mapped[str] = mapped_column(Text)
    media_asset_id: Mapped[int | None] = mapped_column(ForeignKey("media_assets.id", ondelete="SET NULL"))
    external_post_id: Mapped[str | None] = mapped_column(String(512))
    posted_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    error_log: Mapped[str | None] = mapped_column(Text)


class Event(Base):
    __tablename__ = "events"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    actor_user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id", ondelete="SET NULL"))
    actor_system: Mapped[str | None] = mapped_column(String(64))
    action: Mapped[str] = mapped_column(String(32))
    subject_type: Mapped[str] = mapped_column(String(32))
    subject_id: Mapped[int] = mapped_column(BigInteger)
    payload_json: Mapped[dict] = mapped_column(JSONB, default=dict)
    at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


class StoryComment(Base):
    __tablename__ = "story_comments"
    id: Mapped[int] = mapped_column(primary_key=True)
    story_id: Mapped[int] = mapped_column(ForeignKey("stories.id", ondelete="CASCADE"))
    author_user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    body: Mapped[str] = mapped_column(Text)
    at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


class MediaAsset(Base):
    __tablename__ = "media_assets"
    id: Mapped[int] = mapped_column(primary_key=True)
    path: Mapped[str] = mapped_column(Text, unique=True)
    mime: Mapped[str] = mapped_column(String(64))
    width: Mapped[int | None] = mapped_column(Integer)
    height: Mapped[int | None] = mapped_column(Integer)
    duration_s: Mapped[float | None]
    sha256: Mapped[str] = mapped_column(String(64), unique=True, index=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


class PlatformCredential(Base):
    __tablename__ = "platform_credentials"
    id: Mapped[int] = mapped_column(primary_key=True)
    platform: Mapped[str] = mapped_column(String(32))
    account_label: Mapped[str] = mapped_column(String(255))
    tokens_jsonb: Mapped[dict] = mapped_column(JSONB)  # encrypted at rest in later phase
    obtained_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)
    expires_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
```

- [ ] **Step 4: Configure Alembic**

Create `backend/alembic.ini`:

```ini
[alembic]
script_location = alembic
sqlalchemy.url =
prepend_sys_path = src

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

Create `backend/alembic/env.py`:

```python
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
from dobosar.config import get_settings
from dobosar.models import Base

config = context.config
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata
# Alembic uses sync engine; rewrite asyncpg URL → psycopg/sync for migrations.
db_url = get_settings().database_url.replace("+asyncpg", "")
config.set_main_option("sqlalchemy.url", db_url)


def run_migrations_offline() -> None:
    context.configure(url=db_url, target_metadata=target_metadata, literal_binds=True, dialect_opts={"paramstyle": "named"})
    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    connectable = engine_from_config(config.get_section(config.config_ini_section, {}), prefix="sqlalchemy.", poolclass=pool.NullPool)
    with connectable.connect() as connection:
        context.configure(connection=connection, target_metadata=target_metadata)
        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

- [ ] **Step 5: Generate the initial migration**

For the migration to work, install psycopg2 (sync driver for Alembic). Add to `pyproject.toml` dev dependencies:

```toml
  "psycopg2-binary>=2.9",
```

Then from `backend/`:

```bash
uv pip install -e ".[dev]"
DATABASE_URL=postgresql+asyncpg://dobosar:dobosar@localhost:5432/dobosar uv run alembic revision --autogenerate -m "initial"
```

Move the generated file to `backend/alembic/versions/0001_initial.py` (rename if needed). Verify it creates all 13 tables (sources, raw_items, clusters, users, stories, story_clusters, publications, publication_stories, posts, events, story_comments, media_assets, platform_credentials).

- [ ] **Step 6: Write a conftest with a Postgres + Redis fixture**

Create `backend/tests/conftest.py`:

```python
import os
import pytest
import pytest_asyncio
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import close_all_sessions
from alembic import command
from alembic.config import Config

from dobosar import db as db_module
from dobosar.models import Base


@pytest.fixture(scope="session")
def docker_compose_file(pytestconfig: pytest.Config) -> str:
    # Reuse the project's compose file; only postgres + redis are needed.
    return os.path.join(str(pytestconfig.rootpath), "..", "docker-compose.yml")


@pytest.fixture(scope="session")
def docker_compose_command() -> str:
    return "docker compose"


@pytest.fixture(scope="session")
def database_url(docker_services) -> str:  # type: ignore[no-untyped-def]
    docker_services.start("postgres")
    port = docker_services.wait_for_service("postgres", 5432)
    return f"postgresql+asyncpg://dobosar:dobosar@localhost:{port}/dobosar"


@pytest_asyncio.fixture
async def session(database_url: str):
    os.environ["DATABASE_URL"] = database_url

    # Reset the cached engine so it picks up the test URL.
    db_module._engine = None
    db_module._sessionmaker = None

    engine = create_async_engine(database_url, future=True)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
        await conn.run_sync(Base.metadata.create_all)

    sm = db_module.get_sessionmaker()
    async with sm() as s:
        yield s
    close_all_sessions()
    await engine.dispose()
```

- [ ] **Step 7: Write a smoke test for the model layer**

Create `backend/tests/integration/test_models.py`:

```python
import pytest
from sqlalchemy import select
from dobosar.models import Source, RawItem


@pytest.mark.asyncio
async def test_can_insert_source_and_raw_item(session):
    source = Source(kind="rss", name="Test Source", config_json={"url": "http://example.com/rss"})
    session.add(source)
    await session.flush()

    item = RawItem(source_id=source.id, external_id="ext-1", title="Hello", body_text="Test body")
    session.add(item)
    await session.flush()

    result = await session.execute(select(RawItem).where(RawItem.source_id == source.id))
    rows = result.scalars().all()
    assert len(rows) == 1
    assert rows[0].title == "Hello"
    assert rows[0].status == "new"  # default
```

- [ ] **Step 8: Run the test to verify it passes**

From `backend/`:

```bash
docker compose -f ../docker-compose.yml up -d postgres
uv run pytest tests/integration/test_models.py -xvs
```

Expected: `1 passed`. If it fails because the `cluster_id` foreign key references a not-yet-existing `clusters` row, the migration is correctly creating tables in the right order — `clusters` before `raw_items`. If alembic generated them out of order, manually edit the migration to reorder `op.create_table` calls so `clusters`, `users`, `media_assets` come before tables referencing them.

- [ ] **Step 9: Commit**

```bash
git add backend/ docker-compose.yml
git commit -m "feat(db): add SQLAlchemy models and initial Alembic migration"
```

---

## Task 3: Auth shim (Cloudflare Access mirror with dev fallback)

**Files:**
- Create: `backend/src/dobosar/auth.py`
- Create: `backend/tests/unit/test_auth.py`

- [ ] **Step 1: Write the failing test**

Create `backend/tests/unit/test_auth.py`:

```python
import pytest
from fastapi import Request
from starlette.datastructures import Headers
from dobosar.auth import current_user_email


def make_request(headers: dict[str, str]) -> Request:
    scope = {"type": "http", "headers": [(k.lower().encode(), v.encode()) for k, v in headers.items()]}
    return Request(scope)


def test_reads_cloudflare_header():
    req = make_request({"Cf-Access-Authenticated-User-Email": "alice@example.com"})
    assert current_user_email(req, dev_email=None) == "alice@example.com"


def test_falls_back_to_dev_email_when_no_header():
    req = make_request({})
    assert current_user_email(req, dev_email="dev@local") == "dev@local"


def test_raises_when_no_header_and_no_dev():
    req = make_request({})
    with pytest.raises(PermissionError):
        current_user_email(req, dev_email=None)
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/unit/test_auth.py -xvs
```

Expected: `ImportError: cannot import name 'current_user_email' from 'dobosar.auth'`.

- [ ] **Step 3: Write the implementation**

Create `backend/src/dobosar/auth.py`:

```python
from fastapi import Depends, HTTPException, Request
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from .config import get_settings
from .db import session_scope
from .models import User

CF_ACCESS_HEADER = "Cf-Access-Authenticated-User-Email"


def current_user_email(request: Request, dev_email: str | None) -> str:
    email = request.headers.get(CF_ACCESS_HEADER)
    if email:
        return email
    if dev_email:
        return dev_email
    raise PermissionError("No authenticated user")


async def require_user(request: Request) -> User:
    settings = get_settings()
    try:
        email = current_user_email(request, settings.dev_auth_email)
    except PermissionError as e:
        raise HTTPException(status_code=401, detail=str(e)) from e

    async with session_scope() as session:
        user = (await session.execute(select(User).where(User.email == email))).scalar_one_or_none()
        if user is None:
            user = User(email=email, display_name=email.split("@")[0], roles=["moderator"])
            session.add(user)
            await session.flush()
        # Detach from this short-lived session by reading attributes now.
        return User(
            id=user.id, email=user.email, display_name=user.display_name,
            roles=list(user.roles), notification_prefs=dict(user.notification_prefs),
        )
```

- [ ] **Step 4: Run the test, verify it passes**

```bash
uv run pytest tests/unit/test_auth.py -xvs
```

Expected: `3 passed`.

- [ ] **Step 5: Commit**

```bash
git add backend/src/dobosar/auth.py backend/tests/unit/test_auth.py
git commit -m "feat(auth): cloudflare access header shim with dev-email fallback"
```

---

## Task 4: Events helper

**Files:**
- Create: `backend/src/dobosar/events.py`
- Create: `backend/tests/unit/test_events.py`

- [ ] **Step 1: Write the failing test**

Create `backend/tests/unit/test_events.py`:

```python
import pytest
from sqlalchemy import select
from dobosar.events import write_event
from dobosar.models import Event


@pytest.mark.asyncio
async def test_write_event_inserts_row(session):
    await write_event(
        session, action="ingested", subject_type="raw_item", subject_id=42,
        actor_system="worker-ingest", payload={"source_id": 1},
    )
    rows = (await session.execute(select(Event))).scalars().all()
    assert len(rows) == 1
    e = rows[0]
    assert e.action == "ingested"
    assert e.subject_type == "raw_item"
    assert e.subject_id == 42
    assert e.actor_system == "worker-ingest"
    assert e.actor_user_id is None
    assert e.payload_json == {"source_id": 1}
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/unit/test_events.py -xvs
```

Expected: `ImportError: cannot import name 'write_event'`.

- [ ] **Step 3: Write the implementation**

Create `backend/src/dobosar/events.py`:

```python
from typing import Any
from sqlalchemy.ext.asyncio import AsyncSession
from .models import Event


async def write_event(
    session: AsyncSession,
    *,
    action: str,
    subject_type: str,
    subject_id: int,
    actor_user_id: int | None = None,
    actor_system: str | None = None,
    payload: dict[str, Any] | None = None,
) -> Event:
    event = Event(
        action=action,
        subject_type=subject_type,
        subject_id=subject_id,
        actor_user_id=actor_user_id,
        actor_system=actor_system,
        payload_json=payload or {},
    )
    session.add(event)
    await session.flush()
    return event
```

- [ ] **Step 4: Run the test, verify it passes**

```bash
uv run pytest tests/unit/test_events.py -xvs
```

Expected: `1 passed`.

- [ ] **Step 5: Commit**

```bash
git add backend/src/dobosar/events.py backend/tests/unit/test_events.py
git commit -m "feat(events): add write_event helper for the audit log"
```

---

## Task 5: RSS source adapter

**Files:**
- Create: `backend/src/dobosar/ingest/__init__.py`, `backend/src/dobosar/ingest/adapters/__init__.py`
- Create: `backend/src/dobosar/ingest/adapters/base.py`
- Create: `backend/src/dobosar/ingest/adapters/rss.py`
- Create: `backend/tests/fixtures/n1_rss_sample.xml`
- Create: `backend/tests/unit/test_rss_adapter.py`

- [ ] **Step 1: Add an RSS fixture**

Create `backend/tests/fixtures/n1_rss_sample.xml` (a minimal valid RSS 2.0 feed; this is a synthetic example, not real N1 content):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Sample Serbian Outlet</title>
    <link>https://example.rs/</link>
    <description>Sample feed</description>
    <item>
      <title>Prvi naslov</title>
      <link>https://example.rs/article-1</link>
      <guid>https://example.rs/article-1</guid>
      <pubDate>Mon, 09 May 2026 10:00:00 +0200</pubDate>
      <description>Telo prvog clanka.</description>
    </item>
    <item>
      <title>Drugi naslov</title>
      <link>https://example.rs/article-2</link>
      <guid>https://example.rs/article-2</guid>
      <pubDate>Mon, 09 May 2026 11:00:00 +0200</pubDate>
      <description>Telo drugog clanka.</description>
    </item>
  </channel>
</rss>
```

- [ ] **Step 2: Write the failing test**

Create `backend/tests/unit/test_rss_adapter.py`:

```python
from datetime import datetime, timezone
from pathlib import Path
import httpx
import pytest

from dobosar.ingest.adapters.rss import RssAdapter
from dobosar.ingest.adapters.base import RawItemDraft

FIXTURE = (Path(__file__).parent.parent / "fixtures" / "n1_rss_sample.xml").read_text()


@pytest.mark.asyncio
async def test_rss_adapter_yields_normalized_items():
    def handler(request: httpx.Request) -> httpx.Response:
        assert request.url.path.endswith("/rss")
        return httpx.Response(200, text=FIXTURE, headers={"content-type": "application/rss+xml"})

    transport = httpx.MockTransport(handler)
    adapter = RssAdapter(transport=transport)
    config = {"url": "https://example.rs/rss"}
    since = datetime(2026, 1, 1, tzinfo=timezone.utc)

    items: list[RawItemDraft] = []
    async for item in adapter.poll(config, since):
        items.append(item)

    assert len(items) == 2
    titles = sorted(i.title for i in items)
    assert titles == ["Drugi naslov", "Prvi naslov"]
    first = next(i for i in items if i.title == "Prvi naslov")
    assert first.url == "https://example.rs/article-1"
    assert first.external_id == "https://example.rs/article-1"
    assert first.published_at is not None
    assert first.body_text == "Telo prvog clanka."
```

- [ ] **Step 3: Run the test, verify it fails**

```bash
uv run pytest tests/unit/test_rss_adapter.py -xvs
```

Expected: `ImportError: ...RssAdapter`.

- [ ] **Step 4: Write the base interface**

Create `backend/src/dobosar/ingest/__init__.py` (empty).
Create `backend/src/dobosar/ingest/adapters/__init__.py` (empty).
Create `backend/src/dobosar/ingest/adapters/base.py`:

```python
from collections.abc import AsyncIterator
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any, Protocol


@dataclass
class RawItemDraft:
    external_id: str
    url: str | None = None
    title: str | None = None
    body_text: str | None = None
    published_at: datetime | None = None
    media: list[dict[str, Any]] = field(default_factory=list)
    raw_payload: dict[str, Any] = field(default_factory=dict)


class SourceAdapter(Protocol):
    kind: str
    async def poll(
        self, config: dict[str, Any], since: datetime,
    ) -> AsyncIterator[RawItemDraft]: ...
```

- [ ] **Step 5: Write the RSS implementation**

Create `backend/src/dobosar/ingest/adapters/rss.py`:

```python
from collections.abc import AsyncIterator
from datetime import datetime, timezone
from typing import Any
import feedparser
import httpx
from .base import RawItemDraft


class RssAdapter:
    kind = "rss"

    def __init__(self, *, transport: httpx.AsyncBaseTransport | None = None) -> None:
        self._transport = transport

    async def poll(self, config: dict[str, Any], since: datetime) -> AsyncIterator[RawItemDraft]:
        url = config["url"]
        async with httpx.AsyncClient(transport=self._transport, timeout=30.0) as client:
            resp = await client.get(url)
            resp.raise_for_status()
            parsed = feedparser.parse(resp.text)

        for entry in parsed.entries:
            published = _coerce_datetime(entry.get("published_parsed"))
            if published and published < since:
                continue
            yield RawItemDraft(
                external_id=entry.get("id") or entry.get("link") or entry.get("title", ""),
                url=entry.get("link"),
                title=entry.get("title"),
                body_text=entry.get("summary") or entry.get("description"),
                published_at=published,
                raw_payload=dict(entry),
            )


def _coerce_datetime(struct_time: Any) -> datetime | None:
    if not struct_time:
        return None
    return datetime(*struct_time[:6], tzinfo=timezone.utc)
```

- [ ] **Step 6: Run the test, verify it passes**

```bash
uv run pytest tests/unit/test_rss_adapter.py -xvs
```

Expected: `1 passed`.

- [ ] **Step 7: Commit**

```bash
git add backend/src/dobosar/ingest backend/tests/unit/test_rss_adapter.py backend/tests/fixtures/
git commit -m "feat(ingest): add SourceAdapter protocol and RSS implementation"
```

---

## Task 6: Ingest worker (Arq) and `poll_source` task

**Files:**
- Create: `backend/src/dobosar/ingest/worker.py`
- Create: `backend/src/dobosar/ingest/tasks.py`
- Create: `backend/tests/integration/test_ingest_flow.py`

- [ ] **Step 1: Write the failing integration test**

Create `backend/tests/integration/test_ingest_flow.py`:

```python
from datetime import datetime, timezone
from pathlib import Path
from unittest.mock import patch
import httpx
import pytest
from sqlalchemy import select

from dobosar.ingest.tasks import poll_source
from dobosar.models import Event, RawItem, Source

FIXTURE = (Path(__file__).parent.parent / "fixtures" / "n1_rss_sample.xml").read_text()


def _mock_transport() -> httpx.MockTransport:
    return httpx.MockTransport(lambda req: httpx.Response(200, text=FIXTURE))


@pytest.mark.asyncio
async def test_poll_source_inserts_items_and_writes_events(session):
    source = Source(kind="rss", name="Sample", config_json={"url": "https://example.rs/rss"})
    session.add(source)
    await session.flush()
    sid = source.id

    with patch("dobosar.ingest.tasks._make_transport", _mock_transport):
        await poll_source(ctx=None, source_id=sid, since_iso=datetime(2026, 1, 1, tzinfo=timezone.utc).isoformat())

    items = (await session.execute(select(RawItem).where(RawItem.source_id == sid))).scalars().all()
    assert len(items) == 2

    events = (await session.execute(select(Event).where(Event.action == "ingested"))).scalars().all()
    assert len(events) == 2


@pytest.mark.asyncio
async def test_poll_source_dedups_on_external_id(session):
    source = Source(kind="rss", name="Sample", config_json={"url": "https://example.rs/rss"})
    session.add(source)
    await session.flush()
    sid = source.id

    with patch("dobosar.ingest.tasks._make_transport", _mock_transport):
        await poll_source(ctx=None, source_id=sid, since_iso="2026-01-01T00:00:00+00:00")
        await poll_source(ctx=None, source_id=sid, since_iso="2026-01-01T00:00:00+00:00")

    items = (await session.execute(select(RawItem).where(RawItem.source_id == sid))).scalars().all()
    assert len(items) == 2  # not 4 — dedup
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/integration/test_ingest_flow.py -xvs
```

Expected: `ImportError: cannot import name 'poll_source'`.

- [ ] **Step 3: Implement `tasks.py`**

Use Postgres `ON CONFLICT DO NOTHING` for dedup so an IntegrityError never poisons the session.

Create `backend/src/dobosar/ingest/tasks.py`:

```python
from datetime import datetime
from typing import Any
import httpx
from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert
from ..db import session_scope
from ..events import write_event
from ..models import RawItem, Source
from .adapters.rss import RssAdapter


def _make_transport() -> httpx.AsyncBaseTransport | None:
    """Override in tests to inject a MockTransport."""
    return None


_ADAPTERS = {
    "rss": lambda: RssAdapter(transport=_make_transport()),
}


async def poll_source(ctx: Any, source_id: int, since_iso: str) -> None:
    since = datetime.fromisoformat(since_iso)
    async with session_scope() as session:
        source = (await session.execute(select(Source).where(Source.id == source_id))).scalar_one()
        adapter_factory = _ADAPTERS.get(source.kind)
        if not adapter_factory:
            raise ValueError(f"Unknown source kind: {source.kind}")
        adapter = adapter_factory()

        async for draft in adapter.poll(source.config_json, since):
            stmt = (
                pg_insert(RawItem)
                .values(
                    source_id=source.id,
                    external_id=draft.external_id,
                    url=draft.url,
                    title=draft.title,
                    body_text=draft.body_text,
                    published_at=draft.published_at,
                    media_json=draft.media,
                    raw_payload_jsonb=draft.raw_payload,
                )
                .on_conflict_do_nothing(index_elements=["source_id", "external_id"])
                .returning(RawItem.id)
            )
            result = await session.execute(stmt)
            inserted_id = result.scalar_one_or_none()
            if inserted_id is None:
                continue  # dedup
            await write_event(
                session, action="ingested", subject_type="raw_item",
                subject_id=inserted_id, actor_system="worker-ingest",
                payload={"source_id": source.id, "title": draft.title},
            )

        source.last_polled_at = datetime.utcnow()
```

- [ ] **Step 4: Implement `worker.py`**

Create `backend/src/dobosar/ingest/worker.py`:

```python
from arq.connections import RedisSettings
from ..config import get_settings
from .tasks import poll_source


def _redis_settings() -> RedisSettings:
    url = get_settings().redis_url
    # arq parses URLs via from_dsn
    return RedisSettings.from_dsn(url)


class WorkerSettings:
    functions = [poll_source]
    redis_settings = _redis_settings()
    job_timeout = 300
    max_jobs = 4
```

- [ ] **Step 5: Run the integration test, verify it passes**

```bash
docker compose up -d postgres
uv run pytest tests/integration/test_ingest_flow.py -xvs
```

Expected: `2 passed`. The `ON CONFLICT DO NOTHING` clause means a duplicate insert returns no row but does not abort the transaction, so the second `poll_source()` call simply finds nothing new to insert.

- [ ] **Step 6: Commit**

```bash
git add backend/src/dobosar/ingest backend/tests/integration/test_ingest_flow.py
git commit -m "feat(ingest): add Arq worker and poll_source job with dedup"
```

---

## Task 7: API skeleton with `/health` and `/api/queue` endpoints

**Files:**
- Create: `backend/src/dobosar/schemas.py`
- Create: `backend/src/dobosar/api/__init__.py`, `backend/src/dobosar/api/main.py`
- Create: `backend/src/dobosar/api/routes/__init__.py`
- Create: `backend/src/dobosar/api/routes/health.py`
- Create: `backend/src/dobosar/api/routes/queue.py`
- Create: `backend/src/dobosar/api/routes/raw_items.py`
- Create: `backend/tests/integration/test_api_queue.py`

- [ ] **Step 1: Write API schemas**

Create `backend/src/dobosar/schemas.py`:

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict


class RawItemSummary(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    source_id: int
    title: str | None
    url: str | None
    published_at: datetime | None
    status: str


class RawItemDetail(RawItemSummary):
    body_text: str | None
    media_json: list


class StoryCreate(BaseModel):
    raw_item_id: int
    title: str
    summary: str
    importance: str = "standard"


class StoryUpdate(BaseModel):
    title: str | None = None
    summary: str | None = None
    importance: str | None = None
    state: str | None = None


class StoryDetail(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    summary: str
    importance: str
    state: str
    created_at: datetime
    updated_at: datetime


class PublicationCreate(BaseModel):
    story_id: int
    template: str = "single"
    platform: str
    language: str = "sr_latin"


class PublicationDetail(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    template: str
    platform: str
    language: str
    state: str
```

- [ ] **Step 2: Write the failing API test**

Create `backend/tests/integration/test_api_queue.py`:

```python
import pytest
from httpx import ASGITransport, AsyncClient
from dobosar.api.main import app
from dobosar.models import RawItem, Source


@pytest.mark.asyncio
async def test_queue_returns_new_items(session):
    source = Source(kind="rss", name="Sample", config_json={"url": "x"})
    session.add(source)
    await session.flush()
    item = RawItem(source_id=source.id, external_id="1", title="Hello", status="new")
    session.add(item)
    await session.flush()

    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        resp = await client.get("/api/queue", headers={"Cf-Access-Authenticated-User-Email": "test@local"})

    assert resp.status_code == 200
    body = resp.json()
    assert len(body) == 1
    assert body[0]["title"] == "Hello"
    assert body[0]["status"] == "new"


@pytest.mark.asyncio
async def test_health_endpoint_returns_ok():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json() == {"status": "ok"}
```

- [ ] **Step 3: Run the test, verify it fails**

```bash
uv run pytest tests/integration/test_api_queue.py -xvs
```

Expected: `ImportError: ...api.main`.

- [ ] **Step 4: Implement the API skeleton**

Create `backend/src/dobosar/api/__init__.py` (empty).
Create `backend/src/dobosar/api/routes/__init__.py` (empty).
Create `backend/src/dobosar/api/routes/health.py`:

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

Create `backend/src/dobosar/api/routes/queue.py`:

```python
from fastapi import APIRouter, Depends
from sqlalchemy import select

from ...auth import require_user
from ...db import session_scope
from ...models import RawItem
from ...schemas import RawItemSummary

router = APIRouter(prefix="/api")


@router.get("/queue", response_model=list[RawItemSummary])
async def get_queue(_: object = Depends(require_user)) -> list[RawItemSummary]:
    async with session_scope() as session:
        items = (
            await session.execute(
                select(RawItem).where(RawItem.status == "new").order_by(RawItem.fetched_at.desc()).limit(100)
            )
        ).scalars().all()
        return [RawItemSummary.model_validate(i) for i in items]
```

Create `backend/src/dobosar/api/routes/raw_items.py`:

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select

from ...auth import require_user
from ...db import session_scope
from ...models import RawItem
from ...schemas import RawItemDetail

router = APIRouter(prefix="/api/raw_items")


@router.get("/{item_id}", response_model=RawItemDetail)
async def get_raw_item(item_id: int, _: object = Depends(require_user)) -> RawItemDetail:
    async with session_scope() as session:
        item = (await session.execute(select(RawItem).where(RawItem.id == item_id))).scalar_one_or_none()
        if item is None:
            raise HTTPException(status_code=404)
        return RawItemDetail.model_validate(item)
```

Create `backend/src/dobosar/api/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from .routes import health, queue, raw_items

app = FastAPI(title="Dobosar API")
app.add_middleware(
    CORSMiddleware, allow_origins=["http://localhost:3000"],
    allow_methods=["*"], allow_headers=["*"], allow_credentials=True,
)
app.include_router(health.router)
app.include_router(queue.router)
app.include_router(raw_items.router)
```

- [ ] **Step 5: Run the test, verify it passes**

```bash
uv run pytest tests/integration/test_api_queue.py -xvs
```

Expected: `2 passed`.

- [ ] **Step 6: Commit**

```bash
git add backend/src/dobosar/api backend/src/dobosar/schemas.py backend/tests/integration/test_api_queue.py
git commit -m "feat(api): add FastAPI app with /health, /api/queue, /api/raw_items"
```

---

## Task 8: Story creation and editor endpoints

**Files:**
- Create: `backend/src/dobosar/api/routes/stories.py`
- Modify: `backend/src/dobosar/api/main.py` (register new router)
- Create: `backend/tests/integration/test_story_flow.py`

- [ ] **Step 1: Write the failing test**

Create `backend/tests/integration/test_story_flow.py`:

```python
import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy import select

from dobosar.api.main import app
from dobosar.models import Cluster, RawItem, Source, Story, StoryCluster

HEADERS = {"Cf-Access-Authenticated-User-Email": "alice@example.com"}


@pytest.mark.asyncio
async def test_create_story_from_raw_item_creates_cluster_link(session):
    source = Source(kind="rss", name="X", config_json={})
    session.add(source); await session.flush()
    item = RawItem(source_id=source.id, external_id="x", title="t", status="new")
    session.add(item); await session.flush()

    payload = {"raw_item_id": item.id, "title": "Curated title", "summary": "Curated summary."}
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        resp = await client.post("/api/stories", json=payload, headers=HEADERS)

    assert resp.status_code == 201, resp.text
    story_id = resp.json()["id"]

    story = (await session.execute(select(Story).where(Story.id == story_id))).scalar_one()
    assert story.title == "Curated title"
    assert story.state == "draft"

    links = (await session.execute(select(StoryCluster).where(StoryCluster.story_id == story_id))).scalars().all()
    assert len(links) == 1

    # raw_item should now be marked clustered
    refreshed = (await session.execute(select(RawItem).where(RawItem.id == item.id))).scalar_one()
    assert refreshed.status == "clustered"
    assert refreshed.cluster_id == links[0].cluster_id


@pytest.mark.asyncio
async def test_patch_story_updates_fields(session):
    source = Source(kind="rss", name="X", config_json={})
    session.add(source); await session.flush()
    item = RawItem(source_id=source.id, external_id="x", title="t", status="new")
    session.add(item); await session.flush()

    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        c = await client.post("/api/stories", json={"raw_item_id": item.id, "title": "T", "summary": "S"}, headers=HEADERS)
        sid = c.json()["id"]
        u = await client.patch(f"/api/stories/{sid}", json={"summary": "Updated", "state": "ready"}, headers=HEADERS)

    assert u.status_code == 200
    assert u.json()["summary"] == "Updated"
    assert u.json()["state"] == "ready"
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/integration/test_story_flow.py -xvs
```

Expected: `404 Not Found` for `POST /api/stories`.

- [ ] **Step 3: Implement the route**

Create `backend/src/dobosar/api/routes/stories.py`:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import select

from ...auth import require_user
from ...db import session_scope
from ...events import write_event
from ...models import Cluster, RawItem, Story, StoryCluster, User
from ...schemas import StoryCreate, StoryDetail, StoryUpdate

router = APIRouter(prefix="/api/stories")


@router.post("", response_model=StoryDetail, status_code=status.HTTP_201_CREATED)
async def create_story(payload: StoryCreate, user: User = Depends(require_user)) -> StoryDetail:
    async with session_scope() as session:
        item = (await session.execute(select(RawItem).where(RawItem.id == payload.raw_item_id))).scalar_one_or_none()
        if item is None:
            raise HTTPException(status_code=404, detail="raw_item not found")

        # Use existing cluster if the raw item already belongs to one; otherwise create one.
        cluster_id = item.cluster_id
        if cluster_id is None:
            cluster = Cluster(topic_summary=payload.title, importance=payload.importance)
            session.add(cluster); await session.flush()
            cluster_id = cluster.id
            item.cluster_id = cluster_id
        item.status = "clustered"

        story = Story(
            title=payload.title, summary=payload.summary, importance=payload.importance,
            created_by_user_id=user.id,
        )
        session.add(story); await session.flush()
        session.add(StoryCluster(story_id=story.id, cluster_id=cluster_id, role="primary"))
        await write_event(
            session, action="surfaced", subject_type="story", subject_id=story.id,
            actor_user_id=user.id, payload={"raw_item_id": item.id, "cluster_id": cluster_id},
        )
        return StoryDetail.model_validate(story)


@router.get("/{story_id}", response_model=StoryDetail)
async def get_story(story_id: int, _: User = Depends(require_user)) -> StoryDetail:
    async with session_scope() as session:
        story = (await session.execute(select(Story).where(Story.id == story_id))).scalar_one_or_none()
        if story is None:
            raise HTTPException(status_code=404)
        return StoryDetail.model_validate(story)


@router.patch("/{story_id}", response_model=StoryDetail)
async def update_story(story_id: int, payload: StoryUpdate, user: User = Depends(require_user)) -> StoryDetail:
    async with session_scope() as session:
        story = (await session.execute(select(Story).where(Story.id == story_id))).scalar_one_or_none()
        if story is None:
            raise HTTPException(status_code=404)
        for field, value in payload.model_dump(exclude_unset=True).items():
            setattr(story, field, value)
        await session.flush()
        await write_event(
            session, action="approved" if payload.state == "ready" else "summarized",
            subject_type="story", subject_id=story.id, actor_user_id=user.id,
            payload=payload.model_dump(exclude_unset=True),
        )
        return StoryDetail.model_validate(story)
```

- [ ] **Step 4: Register the router**

Edit `backend/src/dobosar/api/main.py` to import and include the new router:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from .routes import health, queue, raw_items, stories

app = FastAPI(title="Dobosar API")
app.add_middleware(
    CORSMiddleware, allow_origins=["http://localhost:3000"],
    allow_methods=["*"], allow_headers=["*"], allow_credentials=True,
)
app.include_router(health.router)
app.include_router(queue.router)
app.include_router(raw_items.router)
app.include_router(stories.router)
```

- [ ] **Step 5: Run the test, verify it passes**

```bash
uv run pytest tests/integration/test_story_flow.py -xvs
```

Expected: `2 passed`.

- [ ] **Step 6: Commit**

```bash
git add backend/src/dobosar/api backend/tests/integration/test_story_flow.py
git commit -m "feat(api): add story create/get/update endpoints"
```

---

## Task 9: BlueSky publisher (with fake client for tests)

**Files:**
- Create: `backend/src/dobosar/publish/__init__.py`, `backend/src/dobosar/publish/publishers/__init__.py`
- Create: `backend/src/dobosar/publish/publishers/base.py`
- Create: `backend/src/dobosar/publish/publishers/bluesky.py`
- Create: `backend/tests/publishers/__init__.py`, `backend/tests/publishers/fake_bluesky.py`
- Create: `backend/tests/publishers/test_bluesky_publisher.py`

- [ ] **Step 1: Write the failing test**

Create `backend/tests/publishers/__init__.py` (empty).
Create `backend/tests/publishers/fake_bluesky.py`:

```python
from dataclasses import dataclass, field


@dataclass
class FakeBlueskyClient:
    posts: list[dict] = field(default_factory=list)
    next_uri: str = "at://did:plc:fake/app.bsky.feed.post/3kfake"

    def login(self, handle: str, password: str) -> None:
        self.handle = handle

    def send_post(self, text: str) -> object:
        self.posts.append({"text": text})
        return type("R", (), {"uri": self.next_uri, "cid": "bafyfake"})()
```

Create `backend/tests/publishers/test_bluesky_publisher.py`:

```python
import pytest
from dobosar.publish.publishers.bluesky import BlueskyPublisher
from dobosar.publish.publishers.base import PostInput
from .fake_bluesky import FakeBlueskyClient


@pytest.mark.asyncio
async def test_publishes_text_post():
    client = FakeBlueskyClient()
    pub = BlueskyPublisher(client_factory=lambda: client, handle="me.bsky.social", password="x")

    result = await pub.publish(PostInput(text="Zdravo svete"))

    assert result.external_post_id.startswith("at://")
    assert client.posts == [{"text": "Zdravo svete"}]
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/publishers/test_bluesky_publisher.py -xvs
```

Expected: `ImportError: ...BlueskyPublisher`.

- [ ] **Step 3: Implement the base + publisher**

Create `backend/src/dobosar/publish/__init__.py` (empty).
Create `backend/src/dobosar/publish/publishers/__init__.py` (empty).
Create `backend/src/dobosar/publish/publishers/base.py`:

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass
class PostInput:
    text: str
    media_path: str | None = None


@dataclass
class PublishResult:
    external_post_id: str


class Publisher(Protocol):
    platform: str
    async def publish(self, post: PostInput, *, reply_to: str | None = None) -> PublishResult: ...
```

Create `backend/src/dobosar/publish/publishers/bluesky.py`:

```python
from collections.abc import Callable
from .base import PostInput, PublishResult


class BlueskyPublisher:
    platform = "bluesky"

    def __init__(self, *, client_factory: Callable[[], object], handle: str, password: str) -> None:
        self._factory = client_factory
        self._handle = handle
        self._password = password

    async def publish(self, post: PostInput, *, reply_to: str | None = None) -> PublishResult:
        client = self._factory()
        client.login(self._handle, self._password)
        if reply_to is not None:
            raise NotImplementedError("BlueSky reply support comes in a later phase")
        response = client.send_post(text=post.text)
        return PublishResult(external_post_id=response.uri)


def real_client_factory() -> object:
    from atproto import Client  # imported lazily to keep tests fast
    return Client()
```

- [ ] **Step 4: Run the test, verify it passes**

```bash
uv run pytest tests/publishers/test_bluesky_publisher.py -xvs
```

Expected: `1 passed`.

- [ ] **Step 5: Commit**

```bash
git add backend/src/dobosar/publish backend/tests/publishers
git commit -m "feat(publish): add Publisher protocol and BlueskyPublisher"
```

---

## Task 10: Render+publish worker tasks

**Files:**
- Create: `backend/src/dobosar/publish/worker.py`
- Create: `backend/src/dobosar/publish/tasks.py`
- Create: `backend/src/dobosar/api/routes/publications.py`
- Modify: `backend/src/dobosar/api/main.py` (register publications router)
- Create: `backend/tests/integration/test_e2e_smoke.py`

- [ ] **Step 1: Write the failing end-to-end test**

Create `backend/tests/integration/test_e2e_smoke.py`:

```python
import pytest
from sqlalchemy import select

from dobosar.publish.tasks import render_publication, publish_publication
from dobosar.models import (
    Cluster, Post, Publication, PublicationStory, RawItem, Source, Story, StoryCluster,
)
from tests.publishers.fake_bluesky import FakeBlueskyClient


@pytest.mark.asyncio
async def test_full_pipeline_to_published(session, monkeypatch):
    # Set up: source, raw_item, cluster, story, publication.
    source = Source(kind="rss", name="X", config_json={})
    session.add(source); await session.flush()
    raw = RawItem(source_id=source.id, external_id="r1", title="Naslov", status="clustered")
    session.add(raw); await session.flush()
    cluster = Cluster(topic_summary="Naslov")
    session.add(cluster); await session.flush()
    raw.cluster_id = cluster.id
    story = Story(title="Naslov", summary="Sazetak vesti.")
    session.add(story); await session.flush()
    session.add(StoryCluster(story_id=story.id, cluster_id=cluster.id))
    pub = Publication(template="single", platform="bluesky", language="sr_latin", state="ready")
    session.add(pub); await session.flush()
    session.add(PublicationStory(publication_id=pub.id, story_id=story.id, position=0, role="lead"))
    await session.commit()

    # Inject the fake bluesky client.
    fake = FakeBlueskyClient()
    monkeypatch.setattr(
        "dobosar.publish.tasks._publisher_for",
        lambda platform: __import__("dobosar.publish.publishers.bluesky", fromlist=["BlueskyPublisher"]).BlueskyPublisher(
            client_factory=lambda: fake, handle="me", password="x",
        ),
    )

    # Render: produces a posts row with the story's summary text.
    await render_publication(ctx=None, publication_id=pub.id)

    posts = (await session.execute(select(Post).where(Post.publication_id == pub.id))).scalars().all()
    assert len(posts) == 1
    assert posts[0].text_body == "Sazetak vesti."

    # Publish: should call BlueSky and update state.
    await publish_publication(ctx=None, publication_id=pub.id)

    refreshed_pub = (await session.execute(select(Publication).where(Publication.id == pub.id))).scalar_one()
    assert refreshed_pub.state == "published"

    refreshed_post = (await session.execute(select(Post).where(Post.id == posts[0].id))).scalar_one()
    assert refreshed_post.external_post_id is not None
    assert refreshed_post.posted_at is not None

    assert fake.posts == [{"text": "Sazetak vesti."}]
```

- [ ] **Step 2: Run the test, verify it fails**

```bash
uv run pytest tests/integration/test_e2e_smoke.py -xvs
```

Expected: `ImportError: cannot import name 'render_publication'`.

- [ ] **Step 3: Implement the tasks**

Create `backend/src/dobosar/publish/tasks.py`:

```python
from datetime import datetime
from typing import Any
from sqlalchemy import select
from ..config import get_settings
from ..db import session_scope
from ..events import write_event
from ..models import Post, Publication, PublicationStory, Story
from .publishers.base import PostInput, Publisher
from .publishers.bluesky import BlueskyPublisher, real_client_factory


def _publisher_for(platform: str) -> Publisher:
    settings = get_settings()
    if platform == "bluesky":
        return BlueskyPublisher(
            client_factory=real_client_factory,
            handle=settings.bluesky_handle or "",
            password=settings.bluesky_app_password or "",
        )
    raise ValueError(f"No publisher for platform={platform}")


async def render_publication(ctx: Any, publication_id: int) -> None:
    """Phase 1: copy the lead story's summary into a single Post row."""
    async with session_scope() as session:
        pub = (await session.execute(select(Publication).where(Publication.id == publication_id))).scalar_one()
        if pub.template != "single":
            raise NotImplementedError("Phase 1 only supports template=single")
        if pub.language != "sr_latin":
            raise NotImplementedError("Phase 1 only supports language=sr_latin")

        link = (
            await session.execute(
                select(PublicationStory).where(PublicationStory.publication_id == pub.id).order_by(PublicationStory.position)
            )
        ).scalars().first()
        if link is None:
            raise ValueError(f"Publication {pub.id} has no linked story")
        story = (await session.execute(select(Story).where(Story.id == link.story_id))).scalar_one()

        # Idempotent: clear any existing posts before re-rendering.
        existing = (await session.execute(select(Post).where(Post.publication_id == pub.id))).scalars().all()
        for p in existing:
            await session.delete(p)
        await session.flush()

        post = Post(publication_id=pub.id, sequence_number=0, text_body=story.summary)
        session.add(post)
        await session.flush()
        await write_event(
            session, action="summarized", subject_type="publication", subject_id=pub.id,
            actor_system="worker-render-publish", payload={"posts_created": 1},
        )


async def publish_publication(ctx: Any, publication_id: int) -> None:
    async with session_scope() as session:
        pub = (await session.execute(select(Publication).where(Publication.id == publication_id))).scalar_one()
        if pub.state != "ready":
            raise ValueError(f"Publication {pub.id} not in 'ready' (state={pub.state})")
        pub.state = "publishing"
        await session.flush()

        posts = (
            await session.execute(
                select(Post).where(Post.publication_id == pub.id).order_by(Post.sequence_number)
            )
        ).scalars().all()
        if not posts:
            pub.state = "failed"
            posts_log = "no posts to publish — render first"
            await write_event(
                session, action="failed", subject_type="publication", subject_id=pub.id,
                actor_system="worker-render-publish", payload={"reason": posts_log},
            )
            return

        publisher = _publisher_for(pub.platform)
        try:
            for post in posts:
                result = await publisher.publish(PostInput(text=post.text_body))
                post.external_post_id = result.external_post_id
                post.posted_at = datetime.utcnow()
            pub.state = "published"
            await write_event(
                session, action="posted", subject_type="publication", subject_id=pub.id,
                actor_system="worker-render-publish", payload={"posts_count": len(posts)},
            )
        except Exception as e:
            pub.state = "failed"
            for post in posts:
                if post.posted_at is None:
                    post.error_log = str(e)
            await write_event(
                session, action="failed", subject_type="publication", subject_id=pub.id,
                actor_system="worker-render-publish", payload={"error": str(e)},
            )
            raise
```

- [ ] **Step 4: Implement the worker entrypoint**

Create `backend/src/dobosar/publish/worker.py`:

```python
from arq.connections import RedisSettings
from ..config import get_settings
from .tasks import publish_publication, render_publication


def _redis_settings() -> RedisSettings:
    return RedisSettings.from_dsn(get_settings().redis_url)


class WorkerSettings:
    functions = [render_publication, publish_publication]
    redis_settings = _redis_settings()
    job_timeout = 600
    max_jobs = 2  # leaves room for video render concurrency=1 in later phases
```

- [ ] **Step 5: Add the publications API**

Create `backend/src/dobosar/api/routes/publications.py`:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import select

from arq import create_pool
from arq.connections import RedisSettings

from ...auth import require_user
from ...config import get_settings
from ...db import session_scope
from ...events import write_event
from ...models import Publication, PublicationStory, Story, User
from ...schemas import PublicationCreate, PublicationDetail

router = APIRouter(prefix="/api/publications")


@router.post("", response_model=PublicationDetail, status_code=status.HTTP_201_CREATED)
async def create_publication(payload: PublicationCreate, user: User = Depends(require_user)) -> PublicationDetail:
    async with session_scope() as session:
        story = (await session.execute(select(Story).where(Story.id == payload.story_id))).scalar_one_or_none()
        if story is None:
            raise HTTPException(status_code=404, detail="story not found")
        pub = Publication(
            template=payload.template, platform=payload.platform, language=payload.language,
            state="draft", created_by_user_id=user.id,
        )
        session.add(pub); await session.flush()
        session.add(PublicationStory(publication_id=pub.id, story_id=story.id, position=0, role="lead"))
        await write_event(
            session, action="surfaced", subject_type="publication", subject_id=pub.id,
            actor_user_id=user.id, payload={"story_id": story.id, "platform": payload.platform},
        )
        return PublicationDetail.model_validate(pub)


@router.post("/{publication_id}/approve", response_model=PublicationDetail)
async def approve_publication(publication_id: int, user: User = Depends(require_user)) -> PublicationDetail:
    settings = get_settings()
    async with session_scope() as session:
        pub = (await session.execute(select(Publication).where(Publication.id == publication_id))).scalar_one_or_none()
        if pub is None:
            raise HTTPException(status_code=404)
        pub.state = "ready"
        await write_event(
            session, action="approved", subject_type="publication", subject_id=pub.id,
            actor_user_id=user.id,
        )
        await session.flush()
        result = PublicationDetail.model_validate(pub)
    # Enqueue the render then publish.
    pool = await create_pool(RedisSettings.from_dsn(settings.redis_url))
    try:
        await pool.enqueue_job("render_publication", publication_id, _queue_name="arq:queue")
        await pool.enqueue_job("publish_publication", publication_id, _queue_name="arq:queue")
    finally:
        await pool.close()
    return result
```

- [ ] **Step 6: Register the router**

Replace `backend/src/dobosar/api/main.py` (full file):

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from .routes import health, publications, queue, raw_items, stories

app = FastAPI(title="Dobosar API")
app.add_middleware(
    CORSMiddleware, allow_origins=["http://localhost:3000"],
    allow_methods=["*"], allow_headers=["*"], allow_credentials=True,
)
app.include_router(health.router)
app.include_router(queue.router)
app.include_router(raw_items.router)
app.include_router(stories.router)
app.include_router(publications.router)
```

- [ ] **Step 7: Run the end-to-end test, verify it passes**

```bash
docker compose up -d postgres redis
uv run pytest tests/integration/test_e2e_smoke.py -xvs
```

Expected: `1 passed`. The fake BlueSky client records the post; `Publication.state` ends as `published`; the `Post` row has an `external_post_id` and `posted_at`.

- [ ] **Step 8: Commit**

```bash
git add backend/src/dobosar/publish backend/src/dobosar/api/routes/publications.py backend/src/dobosar/api/main.py backend/tests/integration/test_e2e_smoke.py
git commit -m "feat(publish): add render+publish worker tasks and approve endpoint"
```

---

## Task 11: Dev seed script

**Files:**
- Create: `backend/src/dobosar/seed.py`

- [ ] **Step 1: Write the seed script**

Create `backend/src/dobosar/seed.py`:

```python
"""Populate the dev database with one RSS source and an admin user.

Usage from inside the api container:
    docker compose exec api python -m dobosar.seed
"""
from __future__ import annotations
import asyncio
from sqlalchemy import select
from .config import get_settings
from .db import session_scope
from .models import Source, User


SAMPLE_SOURCES = [
    {
        "kind": "rss",
        "name": "Danas (sample)",
        "config_json": {"url": "https://www.danas.rs/feed/", "max_items_per_day": 200, "poll_interval_minutes": 15},
    },
]


async def seed() -> None:
    async with session_scope() as session:
        # Admin user from DEV_AUTH_EMAIL
        email = get_settings().dev_auth_email or "admin@dobosar.local"
        existing = (await session.execute(select(User).where(User.email == email))).scalar_one_or_none()
        if existing is None:
            session.add(User(email=email, display_name="Dev Admin", roles=["moderator", "editor", "admin"]))

        # Sources
        for s in SAMPLE_SOURCES:
            existing_src = (
                await session.execute(select(Source).where(Source.name == s["name"]))
            ).scalar_one_or_none()
            if existing_src is None:
                session.add(Source(**s))


def main() -> None:
    asyncio.run(seed())


if __name__ == "__main__":
    main()
```

- [ ] **Step 2: Verify it runs and is idempotent**

```bash
docker compose up -d postgres
docker compose run --rm api alembic upgrade head
docker compose run --rm api python -m dobosar.seed
docker compose run --rm api python -m dobosar.seed   # second run should be a no-op
```

Expected: both runs exit 0 and the second one inserts nothing new.

- [ ] **Step 3: Commit**

```bash
git add backend/src/dobosar/seed.py
git commit -m "chore(seed): add dev seed for sample RSS source and admin user"
```

---

## Task 12: Frontend — queue page

**Files:**
- Create: `frontend/src/app/layout.tsx`, `frontend/src/app/page.tsx`, `frontend/src/app/providers.tsx`
- Create: `frontend/src/app/queue/page.tsx`
- Create: `frontend/src/components/QueueCard.tsx`
- Create: `frontend/src/lib/api.ts`, `frontend/src/lib/types.ts`
- Create: `frontend/src/app/globals.css`
- Create: `frontend/tests/components/QueueCard.test.tsx`
- Create: `frontend/vitest.config.ts`, `frontend/tests/setup.ts`
- Create: `frontend/.eslintrc.json`, `frontend/postcss.config.mjs`

- [ ] **Step 1: Configure vitest**

Create `frontend/vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./tests/setup.ts'],
  },
});
```

Create `frontend/tests/setup.ts`:

```ts
import '@testing-library/jest-dom/vitest';
```

Create `frontend/.eslintrc.json`:

```json
{ "extends": "next/core-web-vitals" }
```

- [ ] **Step 2: Add the API client and types**

Create `frontend/src/lib/types.ts`:

```ts
export type RawItemSummary = {
  id: number;
  source_id: number;
  title: string | null;
  url: string | null;
  published_at: string | null;
  status: string;
};

export type StoryDetail = {
  id: number;
  title: string;
  summary: string;
  importance: string;
  state: string;
  created_at: string;
  updated_at: string;
};

export type PublicationDetail = {
  id: number;
  template: string;
  platform: string;
  language: string;
  state: string;
};
```

Create `frontend/src/lib/api.ts`:

```ts
const BASE = ''; // requests are rewritten to API_URL by Next.js

async function http<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(`${BASE}${path}`, {
    ...init,
    headers: { 'Content-Type': 'application/json', ...(init.headers || {}) },
    credentials: 'include',
  });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

import type { RawItemSummary, StoryDetail, PublicationDetail } from './types';

export const api = {
  queue: () => http<RawItemSummary[]>(`/api/queue`),
  rawItem: (id: number) => http<RawItemSummary & { body_text: string | null }>(`/api/raw_items/${id}`),
  createStory: (body: { raw_item_id: number; title: string; summary: string; importance?: string }) =>
    http<StoryDetail>(`/api/stories`, { method: 'POST', body: JSON.stringify(body) }),
  getStory: (id: number) => http<StoryDetail>(`/api/stories/${id}`),
  patchStory: (id: number, body: Partial<{ title: string; summary: string; state: string }>) =>
    http<StoryDetail>(`/api/stories/${id}`, { method: 'PATCH', body: JSON.stringify(body) }),
  createPublication: (body: { story_id: number; platform: string; language?: string; template?: string }) =>
    http<PublicationDetail>(`/api/publications`, { method: 'POST', body: JSON.stringify(body) }),
  approvePublication: (id: number) =>
    http<PublicationDetail>(`/api/publications/${id}/approve`, { method: 'POST' }),
};
```

- [ ] **Step 3: Add base styles**

Create `frontend/src/app/globals.css` (colocated with the App Router layout):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html { color-scheme: dark; }
body { @apply bg-zinc-950 text-zinc-100; }
```

- [ ] **Step 4: Write the layout, providers, and root redirect**

Create `frontend/src/app/layout.tsx`:

```tsx
import './globals.css';
import type { ReactNode } from 'react';
import { Providers } from './providers';

export const metadata = { title: 'Dobosar' };

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="sr">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

Create `frontend/src/app/providers.tsx`:

```tsx
'use client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useState, type ReactNode } from 'react';

export function Providers({ children }: { children: ReactNode }) {
  const [client] = useState(() => new QueryClient());
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

Create `frontend/src/app/page.tsx`:

```tsx
import { redirect } from 'next/navigation';
export default function Home() { redirect('/queue'); }
```

- [ ] **Step 5: Write the failing component test**

Create `frontend/tests/components/QueueCard.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react';
import { QueueCard } from '@/components/QueueCard';

test('renders title and source id', () => {
  render(
    <QueueCard
      item={{
        id: 1, source_id: 7, title: 'Naslov', url: 'https://x',
        published_at: '2026-05-09T10:00:00Z', status: 'new',
      }}
    />,
  );
  expect(screen.getByText('Naslov')).toBeInTheDocument();
  expect(screen.getByText(/source #7/i)).toBeInTheDocument();
});
```

- [ ] **Step 6: Run the test, verify it fails**

```bash
cd frontend && npx vitest run tests/components/QueueCard.test.tsx
```

Expected: `Cannot find module '@/components/QueueCard'`.

- [ ] **Step 7: Implement the component and the queue page**

Create `frontend/src/components/QueueCard.tsx`:

```tsx
import Link from 'next/link';
import type { RawItemSummary } from '@/lib/types';

export function QueueCard({ item }: { item: RawItemSummary }) {
  return (
    <Link
      href={`/raw_items/${item.id}`}
      className="block rounded border border-zinc-800 p-4 hover:bg-zinc-900"
    >
      <div className="text-sm text-zinc-400">source #{item.source_id} · {item.status}</div>
      <div className="mt-1 text-lg font-semibold">{item.title ?? '(no title)'}</div>
      {item.published_at && (
        <div className="mt-1 text-xs text-zinc-500">{new Date(item.published_at).toLocaleString()}</div>
      )}
    </Link>
  );
}
```

Create `frontend/src/app/queue/page.tsx`:

```tsx
'use client';
import { useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';
import { QueueCard } from '@/components/QueueCard';

export default function QueuePage() {
  const { data, isLoading, error } = useQuery({ queryKey: ['queue'], queryFn: api.queue });

  if (isLoading) return <main className="p-6">Loading…</main>;
  if (error) return <main className="p-6 text-red-400">Failed to load queue.</main>;

  return (
    <main className="mx-auto max-w-3xl p-6 space-y-3">
      <h1 className="text-2xl font-bold mb-4">Needs review</h1>
      {data?.length ? data.map((it) => <QueueCard key={it.id} item={it} />) : <p className="text-zinc-500">Nothing in the queue.</p>}
    </main>
  );
}
```

- [ ] **Step 8: Run the test, verify it passes**

```bash
cd frontend && npx vitest run tests/components/QueueCard.test.tsx
```

Expected: `1 passed`.

- [ ] **Step 9: Commit**

```bash
git add frontend/
git commit -m "feat(web): scaffold Next.js app and queue page with QueueCard"
```

---

## Task 13: Frontend — story editor and publish flow

**Files:**
- Create: `frontend/src/app/raw_items/[id]/page.tsx`
- Create: `frontend/src/app/stories/[id]/page.tsx`
- Create: `frontend/src/components/StoryEditor.tsx`
- Create: `frontend/src/components/PublicationButton.tsx`

- [ ] **Step 1: Implement the raw item detail page**

Create `frontend/src/app/raw_items/[id]/page.tsx`:

```tsx
'use client';
import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { useMutation, useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';

export default function RawItemPage({ params }: { params: { id: string } }) {
  const id = Number(params.id);
  const router = useRouter();
  const { data, isLoading } = useQuery({
    queryKey: ['raw_item', id],
    queryFn: () => api.rawItem(id),
  });
  const [title, setTitle] = useState('');
  const [summary, setSummary] = useState('');

  const create = useMutation({
    mutationFn: () => api.createStory({ raw_item_id: id, title, summary }),
    onSuccess: (story) => router.push(`/stories/${story.id}`),
  });

  if (isLoading || !data) return <main className="p-6">Loading…</main>;

  return (
    <main className="mx-auto max-w-3xl p-6 space-y-4">
      <header>
        <div className="text-sm text-zinc-400">source #{data.source_id}</div>
        <h1 className="text-2xl font-bold">{data.title}</h1>
        {data.url && <a className="text-blue-400 underline" href={data.url} target="_blank">{data.url}</a>}
      </header>
      <article className="whitespace-pre-wrap rounded bg-zinc-900 p-4">{data.body_text}</article>

      <section className="rounded border border-zinc-800 p-4 space-y-3">
        <h2 className="text-lg font-semibold">Create story</h2>
        <input
          className="w-full rounded bg-zinc-900 p-2"
          placeholder="Story title"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
        />
        <textarea
          className="w-full rounded bg-zinc-900 p-2 h-32"
          placeholder="Summary (Serbian Latin)"
          value={summary}
          onChange={(e) => setSummary(e.target.value)}
        />
        <button
          className="rounded bg-blue-600 px-4 py-2 disabled:opacity-50"
          disabled={!title || !summary || create.isPending}
          onClick={() => create.mutate()}
        >
          Create story
        </button>
        {create.error && <p className="text-red-400 text-sm">{(create.error as Error).message}</p>}
      </section>
    </main>
  );
}
```

- [ ] **Step 2: Implement the story editor**

Create `frontend/src/app/stories/[id]/page.tsx`:

```tsx
'use client';
import { useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';
import { StoryEditor } from '@/components/StoryEditor';

export default function StoryPage({ params }: { params: { id: string } }) {
  const id = Number(params.id);
  const { data, isLoading } = useQuery({ queryKey: ['story', id], queryFn: () => api.getStory(id) });
  if (isLoading || !data) return <main className="p-6">Loading…</main>;
  return <StoryEditor story={data} />;
}
```

Create `frontend/src/components/StoryEditor.tsx`:

```tsx
'use client';
import { useState } from 'react';
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/lib/api';
import type { StoryDetail } from '@/lib/types';
import { PublicationButton } from './PublicationButton';

export function StoryEditor({ story }: { story: StoryDetail }) {
  const qc = useQueryClient();
  const [title, setTitle] = useState(story.title);
  const [summary, setSummary] = useState(story.summary);

  const save = useMutation({
    mutationFn: () => api.patchStory(story.id, { title, summary }),
    onSuccess: (s) => qc.setQueryData(['story', story.id], s),
  });

  const markReady = useMutation({
    mutationFn: () => api.patchStory(story.id, { state: 'ready' }),
    onSuccess: (s) => qc.setQueryData(['story', story.id], s),
  });

  return (
    <main className="mx-auto max-w-3xl p-6 space-y-4">
      <header className="flex items-center justify-between">
        <div>
          <div className="text-sm text-zinc-400">Story #{story.id} · {story.state}</div>
          <input className="w-full rounded bg-zinc-900 p-2 mt-1 text-xl font-bold"
                 value={title} onChange={(e) => setTitle(e.target.value)} />
        </div>
      </header>
      <textarea className="w-full rounded bg-zinc-900 p-2 h-48"
                value={summary} onChange={(e) => setSummary(e.target.value)} />
      <div className="flex gap-2">
        <button className="rounded bg-blue-600 px-4 py-2" onClick={() => save.mutate()} disabled={save.isPending}>
          Save
        </button>
        <button className="rounded bg-emerald-700 px-4 py-2"
                onClick={() => markReady.mutate()} disabled={markReady.isPending || story.state === 'ready'}>
          Mark ready
        </button>
      </div>
      <section className="rounded border border-zinc-800 p-4">
        <h2 className="text-lg font-semibold mb-2">Publish</h2>
        <PublicationButton storyId={story.id} platform="bluesky" />
      </section>
    </main>
  );
}
```

Create `frontend/src/components/PublicationButton.tsx`:

```tsx
'use client';
import { useState } from 'react';
import { api } from '@/lib/api';
import type { PublicationDetail } from '@/lib/types';

export function PublicationButton({ storyId, platform }: { storyId: number; platform: string }) {
  const [pub, setPub] = useState<PublicationDetail | null>(null);
  const [error, setError] = useState<string | null>(null);

  async function go() {
    setError(null);
    try {
      const created = await api.createPublication({ story_id: storyId, platform });
      const approved = await api.approvePublication(created.id);
      setPub(approved);
    } catch (e) {
      setError((e as Error).message);
    }
  }

  return (
    <div className="space-y-2">
      <button className="rounded bg-purple-600 px-4 py-2" onClick={go}>
        Publish to {platform}
      </button>
      {pub && <p className="text-sm text-zinc-400">Publication #{pub.id} state: {pub.state}</p>}
      {error && <p className="text-sm text-red-400">{error}</p>}
    </div>
  );
}
```

- [ ] **Step 3: Smoke-test the UI manually**

```bash
docker compose up --build -d
docker compose exec api alembic upgrade head
docker compose exec api python -m dobosar.seed
```

Open http://localhost:3000. Expected:
1. Empty queue (no items yet — the worker hasn't polled).
2. Trigger ingestion manually via the api docs at http://localhost:8000/docs by running `poll_source` directly is not exposed; instead, in a separate terminal:
   ```bash
   docker compose exec api python -c "
   import asyncio
   from dobosar.ingest.tasks import poll_source
   asyncio.run(poll_source(None, 1, '2025-01-01T00:00:00+00:00'))
   "
   ```
3. Refresh queue → items appear.
4. Click an item → detail page → fill title and summary → Create story.
5. On story page → Save → Mark ready → Publish to bluesky.

**Note:** publishing to *real* BlueSky requires `BLUESKY_HANDLE` and `BLUESKY_APP_PASSWORD` in `.env`. With them blank, the publish job will fail at the atproto login step; that's expected for Phase 1's smoke test, and you can verify the failure shows up in the publication's state. To do a successful publish, create a test BlueSky account, generate an app password from settings, and put both in `.env`.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/app frontend/src/components
git commit -m "feat(web): add raw item detail, story editor, and publish button"
```

---

## Task 14: Cron schedule for polling sources

**Files:**
- Modify: `backend/src/dobosar/ingest/worker.py`

- [ ] **Step 1: Add a cron job that polls all enabled sources every 10 minutes**

Replace `backend/src/dobosar/ingest/worker.py`:

```python
from datetime import datetime, timedelta
from typing import Any
from arq.connections import RedisSettings
from arq.cron import cron
from sqlalchemy import select

from ..config import get_settings
from ..db import session_scope
from ..models import Source
from .tasks import poll_source


def _redis_settings() -> RedisSettings:
    return RedisSettings.from_dsn(get_settings().redis_url)


async def poll_all_sources(ctx: Any) -> None:
    async with session_scope() as session:
        sources = (await session.execute(select(Source).where(Source.enabled.is_(True)))).scalars().all()
    for source in sources:
        since = source.last_polled_at or (datetime.utcnow() - timedelta(days=1))
        await ctx["redis"].enqueue_job("poll_source", source.id, since.isoformat())


class WorkerSettings:
    functions = [poll_source, poll_all_sources]
    redis_settings = _redis_settings()
    cron_jobs = [cron(poll_all_sources, minute={0, 10, 20, 30, 40, 50})]
    job_timeout = 300
    max_jobs = 4
```

- [ ] **Step 2: Verify the worker boots without error**

```bash
docker compose up worker-ingest
```

Expected: log line `arq:worker - Starting worker ...` and `... cron poll_all_sources scheduled`. Stop with Ctrl-C; no errors.

- [ ] **Step 3: Commit**

```bash
git add backend/src/dobosar/ingest/worker.py
git commit -m "feat(ingest): cron job to poll all enabled sources every 10 minutes"
```

---

## Task 15: Top-level smoke validation

- [ ] **Step 1: Start the full stack from cold**

```bash
docker compose down -v
docker compose up --build -d
docker compose exec api alembic upgrade head
docker compose exec api python -m dobosar.seed
```

- [ ] **Step 2: Wait for the cron to run (or trigger manually)**

```bash
docker compose exec api python -c "
import asyncio
from dobosar.ingest.tasks import poll_source
asyncio.run(poll_source(None, 1, '2025-01-01T00:00:00+00:00'))
"
```

Then `curl -H 'Cf-Access-Authenticated-User-Email: admin@dobosar.local' http://localhost:8000/api/queue | jq length`.
Expected: a number > 0.

- [ ] **Step 3: Click through the UI end-to-end**

Open http://localhost:3000 with the dev header (the rewrite passes `Cf-Access-Authenticated-User-Email` from `DEV_AUTH_EMAIL`).
Verify the manual flow described in Task 13 Step 3 works end-to-end up to a publication landing in `failed` (no real BlueSky creds) or `published` (with creds set).

- [ ] **Step 4: Run the full test suite once more**

```bash
cd backend && uv run pytest -xvs
cd ../frontend && npx vitest run
```

Expected: all tests pass.

- [ ] **Step 5: Commit only if anything changed**

If you fixed any issues found in smoke validation:

```bash
git add -A
git commit -m "fix: address Phase 1 smoke validation findings"
```

---

## Phase 1 acceptance criteria

You can declare Phase 1 done when **all** of these hold:

- [ ] `docker compose up --build` brings the full stack up cleanly on a machine with only Docker installed.
- [ ] `cd backend && uv run pytest` is green; `cd frontend && npx vitest run` is green.
- [ ] CI on GitHub Actions is green.
- [ ] Manual click-through in the UI: log in (dev shim), see queue items appear after the cron poll, claim/edit a story, approve, publish to a real BlueSky test account.
- [ ] An `events` row exists for each meaningful action (ingested, surfaced, approved, posted) — verify with `SELECT action, count(*) FROM events GROUP BY action;`.
- [ ] All 13 tables are created by Alembic from a clean DB.

## Out-of-scope reminders for Phase 2 onwards

These are deliberately *not* in Phase 1 and will be addressed later:

- Per-source polling intervals from `config_json` (currently every source polls on the global 10-min cron).
- AI clustering / dedup / drafting / translation.
- Real-time SSE updates in the queue.
- CLUSTERS lane and "spawn from cluster" flow.
- Threads / carousels / digests / continuations.
- Image and video rendering.
- Cloudflare Tunnel + Access wiring; Pi deploy; observability stack; backups.
- Encrypted credential storage.
