# Product Requirements

## Product Goal

StockSight AI compresses “look up a stock, then interpret the quote” into a simple web workflow for investors who want a quick, readable market summary.

## User Stories

- Enter a ticker such as `AAPL` and view price, change, range, volume, timestamp, and source.
- Request a concise AI summary with sentiment and risk information.
- Revisit successful analyses in a recent-history archive.

## Current Scope

| Area | Behavior |
|---|---|
| Quote lookup | `yfinance` with deterministic mock fallback |
| AI analysis | OpenAI-compatible Chat Completions with JSON validation |
| Persistence | SQLite locally, Supabase in production |
| Presentation | Responsive React dashboard with source labels |
| Deployment | Render Blueprint |

## Non-goals

The MVP is not a brokerage integration, execution system, guaranteed real-time feed, personalized financial adviser, or multi-user account system.

## Risks

Quotes may be delayed or replaced with demo data. Model output can be incomplete or hallucinated. History is currently shared and unauthenticated. These limitations must remain visible until corresponding hardening work is complete.
