# Pulse Core API

Async REST API built with FastAPI, PostgreSQL (`pgvector`), Redis, and Google Gemini.

I built this project to practice backend topics that come up in real services: async SQLAlchemy, database-level concurrency control, refresh token rotation, semantic search with `pgvector`, and Redis caching.

## What's Inside

- **Concurrency control:** Uses `SELECT ... FOR UPDATE` (`with_for_update()`) and a composite primary key (`post_id`, `user_id`) so concurrent vote updates and deletes don't corrupt counts or create duplicates.
- **Auth & token rotation:** Short-lived access tokens (15m) + single-use refresh tokens (7d) tracked by JTI in Redis. Reusing an already rotated refresh token revokes the user's active sessions. Includes role-based access control (`admin`, `user`).
- **Semantic search (RAG) + caching:** Generates 768-dim embeddings with `gemini-embedding-001`, queries PostgreSQL `pgvector` (HNSW cosine index), and caches repeated queries in Redis.
- **Rate limiting & background tasks:** IP rate limiting with `slowapi` + Redis, and welcome emails sent via FastAPI `BackgroundTasks` (tested locally with Mailpit).
- **Layered structure:** Routers, services, and repositories separated cleanly, with 42 pytest unit/integration tests running against an isolated test database and mocked Gemini calls.

## Tech Stack

- Python 3.13, FastAPI, Pydantic v2
- PostgreSQL 17 + `pgvector`, SQLAlchemy 2.0 (async), Alembic
- Redis 7, `slowapi`
- Google Gemini API (`gemini-embedding-001`, `gemini-2.5-flash-lite`)
- Pytest, `pytest-asyncio`, Mailpit, Docker Compose

## Architecture

```mermaid
flowchart TD
    Client([Client]) --> Routers["Routers (auth, posts, vote, ai)"]
    Routers --> Services["Services (Auth, Post, Vote, RAG, Email)"]
    Services --> Repos["Repositories (User, Post, Vote)"]
    Repos --> Postgres[("PostgreSQL 17 + pgvector")]
    Services --> Redis[("Redis 7")]
    Services --> Gemini["Google Gemini API"]
    Services -.-> Mailpit["Mailpit (Local SMTP)"]
```

## Project Structure

```text
app/
├── routers/        # FastAPI endpoints (auth, post, user, vote, ai)
├── services/       # Business logic
├── repositories/   # SQLAlchemy queries
├── models.py       # ORM models & pgvector index
├── schemas.py      # Pydantic v2 schemas
├── oauth2.py       # JWT creation, validation, and RBAC dependencies
├── errors.py       # Custom exception types
└── config.py       # Environment settings
tests/              # 42 unit & integration tests
```

## Running Locally

Prerequisites: Docker, Docker Compose, and a Google Gemini API key.

```bash
git clone https://github.com/serhatkiyar/pulse-core-api.git
cd pulse-core-api
cp .env.example .env
# Add your GEMINI_API_KEY and DB settings to .env

docker compose -f docker-compose-dev.yml up --build
```

- API docs: `http://localhost:8000/docs`
- Mailpit UI: `http://localhost:8025`

## Running Tests

```bash
docker compose -f docker-compose-dev.yml exec api pytest
```

All 42 tests cover concurrent voting (`tests/test_votes.py`), token rotation and theft detection (`tests/test_users.py`), post CRUD (`tests/test_posts.py`), and mocked RAG/cache behavior (`tests/test_ai.py`).

## License

MIT