# Configuration

Backend settings are loaded from `backend/.env`. Frontend `VITE_*` settings are embedded into the Vite build and must contain no backend secrets.

## Backend Variables

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | `sk-missing` | Server-side credential for AI analysis |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible API base URL |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model identifier |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated exact frontend origins |
| `STORAGE_BACKEND` | `sqlite` | `sqlite` locally or `supabase` in production |
| `DATABASE_URL` | `sqlite:///./stocksight.db` | SQLite URL when using SQLite |
| `SUPABASE_URL` | empty | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | empty | Backend-only Supabase `service_role` key |
| `QUOTE_CACHE_TTL` | `30` | Quote cache lifetime in seconds |
| `STOCK_DATA_PROVIDER` | `yfinance` | `yfinance` with mock fallback, or `mock` only |

## Frontend Variables

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE` | `http://localhost:8000` | Backend origin used by the browser |

## Local Files

```text
backend/.env        # secrets and backend provider settings
frontend/.env.local # public frontend build settings
```

Both files are ignored by git. Never put `OPENAI_API_KEY` or `SUPABASE_SERVICE_KEY` in a `VITE_*` variable.
