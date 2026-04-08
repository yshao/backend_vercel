# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run local dev server
python manage.py runserver

# Collect static files (required before deployment)
python manage.py collectstatic

# Run tests
python manage.py test

# Deploy to Vercel
vercel
```

## Architecture — Vercel App Deployment

This is a **Django app deployed as a Vercel serverless function**, not a static site. Vercel's `@vercel/python` runtime executes Django via WSGI on each request.

**How it works:**
- `vercel.json` defines two builds: `@vercel/python` for the Django WSGI app, and `@vercel/static-build` for static assets
- Entry point is `versel_deploymet/wsgi.py` — Vercel's Python builder looks for the exported `app` variable
- `wsgi.py` creates two WSGI instances: `application` (standard Django convention) and `app` (what Vercel picks up)
- All routes except `/static/*` are routed to the WSGI app
- Static files: `static/` directory → `collectstatic` → `staticfiles_build/static` (served by Vercel's CDN)
- `build_files.sh` handles the build step: installs pip dependencies and runs `collectstatic`

## Project Structure

- **Django project package**: `versel_deploymet/` (contains `settings.py`, `urls.py`, `wsgi.py`, `asgi.py`)
- **Single Django app**: `example/` — two views (`index` at `/`, `home` at `/home`)
- **Templates**: `templates/index.html` (Medilife healthcare theme)
- **Static assets**: `static/` (CSS, JS, fonts, images, SCSS)
- **No database** — `DATABASES = {}` in settings. Serverless environments don't support Django's database modules natively. Use an external database accessed over HTTP if persistence is needed.

## Key Quirks

- **Package name is misspelled**: `versel_deploymet` (not "vercel_deployment"). This is used consistently across `settings.py`, `wsgi.py`, `urls.py`, and `vercel.json`. Renaming it would break Vercel routes, settings module resolution, and the WSGI import path.
- **Python 3.9 runtime** specified in `vercel.json`.
- **`SECRET_KEY` is hardcoded** and `DEBUG=True` — fine for a demo, must use environment variables before any production use.
- **Chat endpoint missing**: The frontend `index.html` includes JavaScript that calls a `chatbot_res` endpoint, but no backend view or URL pattern handles it yet.
