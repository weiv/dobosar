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
