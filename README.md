# vector-cache-redis

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/vector-cache-redis/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/vector-cache-redis/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory semantic vector cache exposed via **FastAPI** (`src/main.py`) using deterministic feature hashing (word unigrams + character trigrams), `OrderedDict` LRU eviction, monotonic TTL, and namespaces.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `8` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
docker-compose.yml
pyproject.toml
requirements.txt
src/ (__init__.py, api, core, main.py...)
tests/ (__init__.py, conftest.py, test_cache.py, test_service.py...)
vcache/ (__init__.py, api.py, cache.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /lookup`
- `POST /store`
- `POST /pipeline/store`
- `POST /pipeline/lookup`
- `GET /stats`
- `POST /api/v1/lookup`
- `POST /api/v1/store`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
