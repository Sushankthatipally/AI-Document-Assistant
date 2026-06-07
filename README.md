# PDF Summary and RAG Chat

This project pairs a Flutter mobile client with a FastAPI backend. Users can upload PDFs, receive structured summaries, and chat with the uploaded document through retrieval-augmented generation.

Project areas:

| Path | Description |
|---|---|
| `app/` | Flutter application for Android and iOS |
| `backend/` | FastAPI service using Postgres, `pgvector`, S3, and OpenAI |

## Stack

| Area | Technology |
|---|---|
| Frontend | Flutter, Dart 3, Material 3 |
| Backend | FastAPI, SQLAlchemy 2, Pydantic v2 |
| Database | Postgres 16+ with `pgvector` |
| Object storage | AWS S3 |
| Embeddings | OpenAI `text-embedding-3-small`, 1536 dimensions |
| Generation | OpenAI `gpt-4o-mini` |
| Authentication | JWT access tokens, bcrypt password hashes, Google ID token checks |

## Requirements

Install or prepare the following before running the app:

- Postgres 16+ with the `vector` extension available
- Python 3.11+ and [`uv`](https://docs.astral.sh/uv/)
- Flutter 3.11+
- An AWS S3 bucket
- An IAM user with `GetObject`, `PutObject`, and `DeleteObject` permissions for that bucket
- An OpenAI API key

## Backend Configuration

Create `backend/.env` and add the backend settings there.

| Variable | Used for |
|---|---|
| `DATABASE_URL` | SQLAlchemy database URL, for example `postgresql+psycopg://user@localhost:5432/pdf_summary` |
| `JWT_SECRET` | Secret key used to sign access tokens |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `S3_BUCKET` | AWS S3 access and bucket configuration |
| `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_EMBED_MODEL`, `EMBED_DIM` | OpenAI API and model configuration |
| `GOOGLE_OAUTH_CLIENT_IDS` | Comma-separated audience values accepted by `/auth/google` |
| `MAX_UPLOAD_BYTES` | Maximum PDF upload size, defaulting to 50 MB |

## Database Setup

Create the database and enable vector search support:

```sh
psql -h localhost -d postgres -c "CREATE DATABASE pdf_summary;"
psql -h localhost -d pdf_summary -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

The backend creates its tables automatically at startup through SQLAlchemy `create_all`.

## Start the Backend

From the backend directory:

```sh
cd backend
uv sync
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Check that the service is running:

```sh
curl http://localhost:8000/health
```

## Start the Flutter App

From the Flutter app directory:

```sh
cd app
flutter pub get
flutter run
```

`Api.baseUrl` is defined in `app/lib/api.dart`. For emulator or simulator development, point it at the backend host your device can reach, such as `http://10.0.2.2:8000` for Android emulator or `http://localhost:8000` for iOS simulator and Web. Use a reachable host-machine address when testing from a physical device.

## Features

- Email and password authentication with JWT-protected API routes
- PDF upload validation using magic bytes and a 50 MB upload cap
- Async ingestion flow: extract text, split into 5-page sections, embed chunks, generate Markdown section summaries, and produce a TL;DR
- Per-user document library with processing states and cascade delete across Postgres, S3, and chat history
- Document detail screen with Markdown-enabled `Summary` and `Chat` tabs
- Markdown rendering for headings, lists, tables, code, and blockquotes
- Single-document RAG chat using pgvector cosine distance
- Assistant responses with page-range citation chips
- `/auth/google` backend endpoint that verifies Google ID tokens and links accounts by verified email

## Google Sign-In

The backend endpoint is already implemented. To wire up the Flutter Google sign-in button:

1. Create an Android OAuth client in Google Cloud Console for package `com.sushank.pdfsummary`, using the debug SHA-1 fingerprint from your build host.
2. Create a Web OAuth client in the same Google Cloud project.
3. Pass the Web client ID to `google_sign_in` as `serverClientId`.
4. Add the Web client ID to `GOOGLE_OAUTH_CLIENT_IDS` in `backend/.env`.
5. Send the generated ID token to `POST /auth/google`.

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/signup` | Create an account and return an access token |
| `POST` | `/auth/login` | Log in with email and password |
| `POST` | `/auth/google` | Exchange a Google ID token for an access token |
| `GET` | `/documents` | List documents belonging to the caller |
| `POST` | `/documents` | Upload a PDF with multipart form data |
| `GET` | `/documents/{id}` | Fetch a document with summaries and sections |
| `GET` | `/documents/{id}/pdf-url` | Return a pre-signed S3 URL valid for 15 minutes |
| `DELETE` | `/documents/{id}` | Delete the document and related records |
| `GET` | `/chat/{doc_id}/messages` | Fetch document chat history |
| `POST` | `/chat/{doc_id}` | Ask a question and receive an answer with citations |

## Important Files

| Area | File |
|---|---|
| FastAPI entry point | `backend/app/main.py` |
| Settings | `backend/app/config.py` |
| ORM models | `backend/app/models.py` |
| Authentication helpers | `backend/app/auth.py` |
| S3 storage wrapper | `backend/app/storage.py` |
| Document ingestion | `backend/app/routes/documents.py` |
| RAG chat | `backend/app/routes/chat.py` |
| OpenAI prompts and calls | `backend/app/llm.py` |
| Flutter theme | `app/lib/theme.dart` |
| HTTP API client | `app/lib/api.dart` |
| App screens | `app/lib/screens/{login,library,doc_detail}.dart` |
