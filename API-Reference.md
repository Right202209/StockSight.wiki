# API Reference

The local API runs at `http://localhost:8000`. FastAPI exposes `/docs` and `/openapi.json`.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Shallow process health |
| `GET` | `/api/quote?symbol=AAPL` | Latest available quote |
| `POST` | `/api/analyze` | Structured AI analysis and persistence |
| `GET` | `/api/history?symbol=AAPL&limit=20` | Recent saved analyses |

Symbols match `^[A-Z]{1,5}(\\.[A-Z]{1,2})?$` and are normalized to uppercase.

## Health

```json
{"status":"ok"}
```

## Quote

```bash
curl 'http://localhost:8000/api/quote?symbol=AAPL'
```

Example response:

```json
{
  "symbol": "AAPL",
  "price": 190.5,
  "change": 1.2,
  "change_percent": 0.63,
  "high": 191.0,
  "low": 188.0,
  "volume": 50000000,
  "previous_close": 189.3,
  "market_state": "REGULAR",
  "fetched_at": "2026-08-21T00:00:00+00:00",
  "provider": "yfinance"
}
```

`yfinance` failures fall back to deterministic mock data and return `provider: "mock"`. Invalid symbols return `400`; unrecoverable quote failures return `502`.

## Analyze

The request contains a symbol and the quote response:

```json
{
  "symbol": "AAPL",
  "quote_data": { "symbol": "AAPL", "price": 190.5, "...": "..." }
}
```

The symbols must match case-insensitively. A successful response is:

```json
{
  "id": "<uuid>",
  "summary": "AAPL is up modestly on the session.",
  "sentiment": "Bullish",
  "risk_level": "Medium"
}
```

`400` means invalid input or a symbol mismatch, `422` means request validation failed, and `502` means the model failed or returned malformed output. Failed analyses are not persisted.

## History

```text
GET /api/history?symbol=AAPL&limit=20
```

The response contains an `items` array of newest-first records. `limit` is clamped to 1–100 and defaults to 20. The MVP endpoint is unauthenticated and history is shared.
