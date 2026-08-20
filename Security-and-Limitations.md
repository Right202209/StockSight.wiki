# Security and Limitations

## Implemented Controls

- Provider, model, and Supabase credentials remain server-side.
- CORS uses an exact origin allowlist.
- Responses include basic security headers.
- Symbols and analysis requests are validated with Pydantic.
- Model output is parsed and validated before persistence.
- Quote caching reduces repeated upstream requests.
- Supabase RLS and a database sentiment check protect storage.
- Mock data is labeled and the UI includes a not-financial-advice disclaimer.

## Not Yet Implemented

- Authentication and user-scoped history
- Per-IP/user rate limiting and model spending caps
- Request-size and stricter numeric/text constraints
- Server-side quote re-fetching or signed quote payloads
- Strict rejection of unknown model keys
- Timeouts, bounded retries, and concurrency controls
- Automated tests, lint, CI, dependency scans, and secret scans

## Data Trust

`POST /api/analyze` currently accepts client-supplied quote data after shape validation. An unauthenticated caller can submit fabricated values or trigger model spend. `/api/history` is also unauthenticated, so stored analyses should be treated as shared public MVP data.

Do not use the service as a source of trading advice.
