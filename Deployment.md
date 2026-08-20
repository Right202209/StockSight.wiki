# Deployment

The repository includes `render.yaml`, which defines a FastAPI web service and a Vite static site.

## Supabase

1. Create a Supabase project.
2. Apply `supabase/migrations/0001_init.sql` in the SQL editor.
3. Keep Row Level Security enabled.
4. Configure `SUPABASE_URL` and the backend-only `SUPABASE_SERVICE_KEY`.

## Render

1. Push the repository to GitHub.
2. Create a new Render Blueprint from the repository.
3. Provide `OPENAI_API_KEY`, `SUPABASE_URL`, and `SUPABASE_SERVICE_KEY`.
4. Set the actual frontend origin in backend `CORS_ORIGINS`.
5. Set the actual backend origin in frontend `VITE_API_BASE`.
6. Verify `/api/health`, then open the frontend service.

The Blueprint pins Python 3.12.3 and Node 20.18.0. Render free instances may sleep when idle. Default `*.onrender.com` names are predictions until deployment is verified.

## Wiki Publishing

The Markdown pages in this directory can be copied to the repository Wiki. The Wiki repository is normally available at `git@github.com:Right202209/StockSight.wiki.git` when Wiki is enabled:

```bash
git clone git@github.com:Right202209/StockSight.wiki.git /tmp/stocksight-wiki
cp docs/wiki/*.md /tmp/stocksight-wiki/
cd /tmp/stocksight-wiki
git add .
git commit -m "docs: publish StockSight wiki"
git push origin master
```

Use `main` instead of `master` if that is the Wiki repository's default branch.
