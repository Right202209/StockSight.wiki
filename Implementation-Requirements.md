# Implementation Requirements

## Runtime Baseline

- Python 3.12
- Node.js 20 and npm 10+
- Exact backend dependency pins in `backend/requirements.txt`
- Reproducible frontend installs with `npm ci`

## Shipped Behavior

- Validate ticker-like symbols with `^[A-Z]{1,5}(\\.[A-Z]{1,2})?$`.
- Normalize quote responses with price, change, range, volume, timestamp, and source.
- Cache quotes for a configurable TTL and fall back to deterministic mock data.
- Parse and validate AI JSON before persistence.
- Store successful analyses in SQLite or Supabase.
- List newest history records with optional symbol filtering.
- Keep provider and model secrets on the backend.

## Planned Hardening

- Authentication and user-scoped history
- Per-IP/user rate limiting and model spending controls
- Request-size, numeric, and text constraints
- Server-side quote re-fetching or signed quote identifiers
- Strict rejection of unknown model keys and a fixed risk enum
- Timeouts, bounded retries, concurrency controls, tests, lint, CI, and dependency scanning
- Structured log retention and redaction policy

Do not treat the MVP as a public multi-user service until these items are implemented or explicitly accepted by the operator.
