# vector-cache-redis

[English](README.md) · [Українська](README.uk.md)

In-memory семантичний векторний кеш на **FastAPI** (`src/main.py`) із детермінованим feature hashing (уніграми слів і триграми символів), витісненням LRU через `OrderedDict`, монотонним TTL та просторами імен.

> **Примітка**: Попри назву репозиторію, поточна реалізація зберігає вектори в пам’яті (`OrderedDict`) без зовнішнього сервера Redis.

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
