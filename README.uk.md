# vector-cache-redis

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/vector-cache-redis/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/vector-cache-redis/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory семантичний векторний кеш на **FastAPI** (`src/main.py`) із детермінованим feature hashing (уніграми слів і триграми символів), витісненням LRU через `OrderedDict`, монотонним TTL та просторами імен.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `8` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /lookup`
- `POST /store`
- `POST /pipeline/store`
- `POST /pipeline/lookup`
- `GET /stats`
- `POST /api/v1/lookup`
- `POST /api/v1/store`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
