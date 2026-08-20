# Getting Started

## Requirements

- Python 3.12
- Node.js 20 and npm 10+
- An OpenAI-compatible API key for AI analysis

## Run Locally

Start the backend from `backend/` so its `.env` file is loaded correctly:

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env
# Set OPENAI_API_KEY in backend/.env
.venv/bin/uvicorn main:app --reload --port 8000
```

In a second terminal, start the frontend:

```bash
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

Open the Vite URL, normally `http://localhost:5173`.

## Offline Quote Demo

Set this in `backend/.env` when Yahoo Finance is unavailable:

```dotenv
STOCK_DATA_PROVIDER=mock
```

Mocking quotes does not mock the LLM. AI analysis still requires a reachable compatible model endpoint and key.

## Verify the API

```bash
curl http://localhost:8000/api/health
curl 'http://localhost:8000/api/quote?symbol=AAPL'
curl 'http://localhost:8000/api/history?limit=20'
```

FastAPI also exposes interactive documentation at `http://localhost:8000/docs` and an OpenAPI schema at `http://localhost:8000/openapi.json`.
