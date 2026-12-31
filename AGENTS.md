# Dead Vibe Matcher

A minimal app that turns a "vibe" description into Grateful Dead live-show recommendations.

- `app.py` — FastAPI backend (Claude-powered `/recommend`, `/history/today`, plus `/feedback`, `/subscribe`, `/health`). Runs on port 8000.
- `shows.db` — SQLite catalog of every Grateful Dead show date (~2,000+ rows). Built by `scripts/build_shows_db.py`; `/recommend` reads this at startup.
- `shows_catalog.py` — smaller curated overlay (depth/tags for gateway/classic/deep). Used by the build script and as a fallback if `shows.db` is missing.
- `scripts/build_shows_db.py` — downloads Deadgraph + archive.org metadata and writes `shows.db`.
- `index.html` — static single-page frontend, hosted on Netlify at `https://dead-vibe.netlify.app`. Calls the backend at `API_BASE`: `http://localhost:8000` when served locally, otherwise the Railway backend `https://web-production-310d6.up.railway.app`.
- `requirements.txt` — Python dependencies.
- `Procfile` — production start command (`uvicorn app:app`), used by hosts like Railway.
- `netlify.toml` — Netlify build for the frontend: copies `index.html` into `public/` and publishes only that folder.

## Cursor Cloud specific instructions

### Services

| Service  | Command | Port | Notes |
|----------|---------|------|-------|
| Backend  | `python3 app.py` | 8000 | Runs uvicorn with `reload=True` (hot reload). |
| Frontend | `python3 -m http.server 8080` | 8080 | Static file server; open `http://localhost:8080/index.html`. |

### Required environment
- `ANTHROPIC_API_KEY` is **required at import time** — `app.py` reads it via `os.environ["ANTHROPIC_API_KEY"]` at import, so the process crashes with `KeyError` before serving anything if it is unset. It must be a valid key for `/recommend` (core functionality) to work.
- `/recommend` is catalog-grounded: Haiku (`RECOMMEND_MODEL`, default `claude-haiku-4-5`) picks only from `shows.db` (full 1965–1995 date list), so it cannot invent dates. Typical latency ~8–15s. `/history/today` takes the shows for the requested month and day from `shows.db`. The page sends the viewer's local date. `HISTORY_MODEL` (default `claude-haiku-4-5`) only ranks those shows and writes the copy, and off-date picks are dropped. Bump `HISTORY_CACHE_VERSION` in `app.py` when the history payload changes so old cached rows are not served.
- `SHOWS_DB_PATH` (optional) overrides the shows SQLite path (default `shows.db`). Rebuild with `python3 scripts/build_shows_db.py`.
- `SETLIST_FM_API_KEY` (optional) attaches real setlists (lookups cached in SQLite for 30 days). Catalog membership is the source of truth for date validity. When `shows.db` includes an `archive_org_id`, Listen links use it directly.
- Deep-catalog quiz answers bias the candidate pool toward curated `depth=deep` shows. `/recommend` ranks a shortlist from the prompt (era, year, tags, depth) instead of sampling the catalog at random. Personal Favorites sends `mode=owner` and returns the full `owner_picks.py` list with no model call. Those dates are left out of mood shortlists.
- The mood quiz is two steps for newcomers and three for everyone else. Experience and era advance on the tap. The vibe screen has the optional note and the Find button.
- `ALLOWED_ORIGINS` (optional) restricts CORS; defaults to `*`.

### Gotchas
- The Netlify site is deployed separately from this repo; Railway redeploys only the backend. The live page is an older copy that sends Today in Dead History as a `/recommend` prompt, so `/recommend` routes prompts that ask for shows "performed on <Month> <Day>" to the exact-date history path. A page served from localhost uses `http://localhost:8000`; override with `?api=` or `window.DEADVIBE_API`.
- `shows.db` also lists studio sessions, rehearsals, TV tapings and "Various" rows. `CONCERTS` in `app.py` leaves them out of mood searches and history.
- `/recommend` is rate-limited (10/min per IP) and caches identical requests for 6 hours in SQLite (`response_cache` table), so repeated identical prompts return cached results rather than re-calling Claude — and the cache survives restarts/hot reloads.
- The frontend supports shareable links: `index.html?vibe=<prompt>[&era=...][&n=3..5]` auto-runs that search on load. The last results are also persisted to `localStorage` for 24h and can be reopened from the home screen.
- Heard shows and favorites live in `localStorage` (`deadvibe_library`) and are sent on `/recommend` as `exclude_dates` and `favorite_dates`. Personal Favorites skips that filter and always returns the full `owner_picks.py` list. Share links do not include the tape box.
- Feedback votes (👍/👎 on each result card) and newsletter signups persist to a local `feedback.db` SQLite file (auto-created on startup).
- The tip-jar box in the frontend is hidden unless `TIP_JAR_URL` (a const near the top of the script in `index.html`) is set to a payment link.
- There is no lint config or automated test suite in this repo.
