# StockSight AI

StockSight AI is an editorial dashboard for the latest available US equity quotes and concise, structured AI commentary.

## Start Here

- [[Getting Started]]
- [[Configuration]]
- [[API Reference]]
- [[Architecture]]
- [[Prompt Contract]]
- [[Deployment]]
- [[Security and Limitations]]
- [[Troubleshooting]]
- [[Product Requirements]]
- [[Implementation Requirements]]

## Product Scope

Enter a ticker such as `AAPL`, inspect the latest available quote, and request an AI summary with sentiment and risk information. Successful analyses are stored and displayed in recent history.

This is an MVP information tool, not a trading system or investment adviser. Quote data may be delayed or replaced with deterministic demo data, and model output may be wrong.

## Technology

React 18 and Vite power the frontend. FastAPI provides the Python backend. Quotes come from `yfinance` with a mock fallback, AI uses an OpenAI-compatible Chat Completions API, and persistence uses SQLite locally or Supabase in production.

## Source Repository

The versioned documentation lives in the [StockSight repository](https://github.com/Right202209/StockSight). Detailed implementation documents are under [`docs/`](https://github.com/Right202209/StockSight/tree/main/docs).
