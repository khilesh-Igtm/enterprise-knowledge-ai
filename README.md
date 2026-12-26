# Enterprise Knowledge AI

A multi-tenant document intelligence platform using Retrieval-Augmented Generation (RAG). Upload documents, organize them into knowledge bases, and ask questions with source citations.

## Features

- User registration, login and JWT authentication.
- Knowledge base management and user-level data isolation.
- PDF, DOCX and TXT uploads with asynchronous Celery processing.
- Document extraction, chunking and Gemini embeddings.
- Qdrant vector search and Groq-powered RAG conversations.
- Source citations, page references and conversation history.

**Current status:** The backend exposes these workflows through its API. The Next.js frontend currently provides registration and login; the dashboard and document/chat UI are not implemented yet. Use Swagger UI to try the full backend workflow.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy, Alembic |
| Background jobs | Celery, Redis |
| Database and vector search | PostgreSQL, Qdrant |
| AI | Gemini embeddings, Groq LLM |

## Getting started (Windows CMD)

### 1. Prerequisites

- Git
- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Node.js 22 LTS and npm
- Docker Desktop with Docker Compose v2, running in Linux container mode
- Gemini and Groq API keys for document processing and chat

### 2. Clone and configure

Open Command Prompt:

```cmd
git clone https://github.com/khilesh-Igtm/enterprise-knowledge-ai.git
cd enterprise-knowledge-ai
if not exist apps\api\.env copy .env.example apps\api\.env
python -c "import secrets; print(secrets.token_hex(32))"
notepad apps\api\.env
```

Set the following values in `apps/api/.env`:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
JWT_SECRET_KEY=your_generated_secret
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
```

Create keys at [Google AI Studio](https://aistudio.google.com/api-keys) and [Groq Console](https://console.groq.com/keys). Replace `your_generated_secret` with the random value printed by the command above. Keep the other example settings for local development. Gemini and Groq keys are required for the AI features, not for registration or login.

Local Qdrant does not require an API key. To use Qdrant Cloud instead, replace `QDRANT_URL` and `QDRANT_API_KEY` with your cluster credentials. Never commit `.env` files or upload sensitive documents to external AI providers without appropriate permission.

### 3. Start PostgreSQL, Redis and Qdrant

From the repository root:

```cmd
docker compose --env-file apps/api/.env -f infrastructure/docker-compose.yml up -d --wait
docker compose --env-file apps/api/.env -f infrastructure/docker-compose.yml ps
```

### 4. Start the FastAPI backend

In the same terminal:

```cmd
cd apps\api
uv sync --locked --python 3.12
uv run --locked alembic upgrade head
uv run --locked uvicorn app.main:app --reload --port 8000
```

Keep this terminal open.

### 5. Start the Celery worker

Open a second CMD terminal in the repository root:

```cmd
cd apps\api
uv run --locked celery -A app.worker.celery_app:celery_app worker --loglevel=info --pool=solo
```

The worker handles document extraction, embeddings and indexing. On Windows, use the `solo` pool for local development. Keep this terminal open; otherwise uploaded documents will not be processed.

### 6. Start the Next.js frontend

Open a third CMD terminal in the repository root:

```cmd
cd apps\web
npm ci
npm run dev -- --port 3000
```

The frontend already defaults to `http://localhost:8000`. If you change the backend origin, set `NEXT_PUBLIC_API_URL` in `apps/web/.env.local` without the `/api/v1` suffix. Open the frontend using `localhost` to match the default API CORS configuration.

## Local URLs

| Service | Address |
| --- | --- |
| Frontend | http://localhost:3000 |
| Swagger API docs | http://localhost:8000/docs |
| API health | http://localhost:8000/api/v1/health |
| PostgreSQL | localhost:5433 |
| Redis | localhost:6379 |
| Qdrant dashboard | http://localhost:6333/dashboard |

## Try the RAG workflow

Open Swagger at [http://localhost:8000/docs](http://localhost:8000/docs).

1. Register with `POST /api/v1/auth/register`, then log in with `POST /api/v1/auth/login`.
2. Copy the returned `access_token` into Swagger's **Authorize** dialog.
3. Create a knowledge base using `POST /api/v1/knowledge-bases` and copy its ID.
4. Upload a document through `POST /api/v1/knowledge-bases/{knowledge_base_id}/documents`.
5. Check `GET /api/v1/documents/{document_id}` until its status is `processed`.
6. Create a conversation with `POST /api/v1/conversations` using the knowledge base ID.
7. Send a question through `POST /api/v1/conversations/{conversation_id}/messages` to get an answer with citations.

## Running again and stopping

On subsequent runs, start the Docker services (step 3), API (the uvicorn command in step 4), worker (step 5) and frontend (the dev command in step 6). Reapply migrations and sync dependencies when they change.

To stop, press `Ctrl+C` in each application terminal, then run this from the root:

```cmd
docker compose --env-file apps/api/.env -f infrastructure/docker-compose.yml down
```

Database, Redis and Qdrant volumes are preserved.

## Troubleshooting

- API fails to start: ensure all Docker services are running and the connection URLs in `apps/api/.env` match them. PostgreSQL is exposed on port **5433**, not 5432.
- Documents stay uploaded: check that Celery is running from `apps/api` with the same `.env` and storage directory as FastAPI.
- Document processing or chat fails: verify the Gemini and Groq keys, model availability, Qdrant connection and worker/API logs.
- Login redirects to a missing dashboard: the dashboard is not yet implemented; use Swagger to continue testing.

## Tests

The backend uses pytest and Ruff. API integration fixtures require a dedicated PostgreSQL database named `enterprise_knowledge_ai_test` and `TEST_DATABASE_URL`; never point tests at the development database.

Run these commands from the repository root (using the default local PostgreSQL credentials):

```cmd
docker compose --env-file apps/api/.env -f infrastructure/docker-compose.yml exec postgres createdb -U postgres enterprise_knowledge_ai_test
cd apps\api
set TEST_DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5433/enterprise_knowledge_ai_test
uv run --locked pytest
uv run --locked ruff check .
```

Create the test database only once. The fixtures drop and recreate its tables.

## Project structure

```text
apps/
  api/                         FastAPI, services, Celery, tests, migrations
  web/                         Next.js frontend
infrastructure/
  docker-compose.yml           PostgreSQL, Redis and Qdrant
docs/                          Development notes
.env.example                   Backend configuration template
```
