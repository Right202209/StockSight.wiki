# Architecture

```text
React/Vite browser
       |
       | GET /api/quote
       v
FastAPI -> yfinance -> normalized QuoteData
              \-> deterministic mock fallback
       |
       | POST /api/analyze
       v
OpenAI-compatible Chat API -> JSON/Pydantic validation
       |
       v
SQLite locally or Supabase in production
       ^
       |
       +-- GET /api/history
```

## Backend Modules

- `main.py`: FastAPI app, routes, CORS, security headers, and startup lifecycle.
- `config.py`: environment-backed settings and SQLite path parsing.
- `schemas.py`: symbol normalization and request/response models.
- `quote.py`: provider access, TTL cache, and mock fallback.
- `analyze.py`: prompt construction, model call, JSON parsing, and result validation.
- `db.py`: SQLite/Supabase storage adapters and history queries.

## Request Lifecycle

1. The frontend validates a ticker before calling `/api/quote`.
2. The backend validates it again, checks the process-local cache, and fetches quote data.
3. The frontend sends the returned quote to `/api/analyze`.
4. The backend calls the model, validates the structured result, and persists only valid analyses.
5. The frontend refreshes history and can restore a saved quote/analysis pair.

## Tradeoffs

The cache is process-local, not shared across instances. The analysis endpoint currently accepts client-supplied quote data after shape validation, and history is not user-scoped. These are known MVP limitations.
