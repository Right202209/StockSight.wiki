# Troubleshooting

## Backend Does Not Start

Run the server from `backend/` so `.env` is loaded from the expected directory:

```bash
cd backend
.venv/bin/uvicorn main:app --reload --port 8000
```

If packages are missing, install `backend/requirements.txt` in a Python 3.12 virtual environment.

## Frontend Cannot Reach API

Confirm the backend is listening on port 8000 and `frontend/.env.local` contains `VITE_API_BASE=http://localhost:8000`. Add any custom frontend origin to `CORS_ORIGINS` and restart the backend.

## Yahoo Returns Errors or 429

The quote provider falls back to deterministic mock data and returns `provider: "mock"`; the UI displays **Demo Data**. Set `STOCK_DATA_PROVIDER=mock` for offline quote development.

## AI Analysis Fails

Verify `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`, network access, and support for Chat Completions plus JSON mode. Invalid model output returns `502` and is not stored.

## Supabase Startup Failure

Confirm the migration is applied and `SUPABASE_SERVICE_KEY` is the service-role key, not the anonymous key. Startup performs a connectivity check when `STORAGE_BACKEND=supabase`.

## Render Deployment

The frontend must use the actual backend service URL in `VITE_API_BASE`; the backend must allow the actual frontend URL in `CORS_ORIGINS`. Renaming either Render service requires updating both values.
