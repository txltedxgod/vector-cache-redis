# vector-cache-redis

[English](README.md) · [Українська](README.uk.md)

In-memory semantic vector cache exposed via **FastAPI** (`src/main.py`) using deterministic feature hashing (word unigrams + character trigrams), `OrderedDict` LRU eviction, monotonic TTL, and namespaces.

> **Note**: Despite the repository name, the current implementation stores vectors in memory (`OrderedDict`) without an external Redis server.

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
