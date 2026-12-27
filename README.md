# PRISM

Give PRISM the address of a public web page and it builds a REST API for the data on it.

![PRISM home page, with a box to paste a URL](docs/screenshot.png)

**[Live site](https://luma-web-topaz.vercel.app)**

## How it works

1. **Crawl.** Playwright opens the page, so sites that need JavaScript work, and saves a cleaned-up DOM and a screenshot.
2. **Find the schema.** A vision model (GPT-4o by default, or Claude) looks at both and proposes the fields, each with a confidence score. You can correct them by clicking elements on the screenshot.
3. **Write the parser.** The model writes a BeautifulSoup parser for that schema.
4. **Check and run it.** The code is scanned for unsafe calls, then run in a separate process with limited built-ins and a 5 second timeout.
5. **Serve it.** Requests need an API key, are rate limited, and are cached in Redis. A background job refreshes the data and can call a webhook when it changes.

## What's real and what's simulated

| Feature | Status |
|---|---|
| Crawling, schema detection, parser generation, API serving | Works; needs an AI provider key. Without one, sample data is returned |
| Webhooks | Works, with retries and increasing delays |
| CSV export | Works |
| Crawling through a proxy | Works if you supply a proxy server |
| Razorpay payments | Works with your Razorpay keys; otherwise uses mock orders |
| Google Sheets sync | Simulated: the sync is only logged |

**Sandbox limits:** the checks reduce the risk of running generated code, but they are not a security boundary. A memory limit is in the settings but isn't enforced yet. Running parsers in locked-down containers would be the next step.

## Stack

Next.js and TypeScript · FastAPI, SQLAlchemy and Celery · PostgreSQL · Redis · Playwright

## Run it locally

You need Node.js 18+, Python 3.10+, [uv](https://docs.astral.sh/uv/) and Docker.

```bash
docker-compose up -d        # PostgreSQL and Redis

cd apps/api
uv venv
uv pip install -r requirements.txt
uv run --python .venv python -m playwright install chromium
uv run --python .venv python -m uvicorn app.main:app --reload --port 8000
```

In a second terminal:

```bash
cd apps/web
npm install
npm run dev                 # http://localhost:3000
```

Put settings in `apps/api/.env`:

| Variable | Purpose |
|---|---|
| `AI_PROVIDER` | `openai` (default), `anthropic` or `openai_compatible` |
| `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` | Key for that provider |
| `JWT_SECRET_KEY` | Signs login tokens |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Optional, for payments |
| `PROXY_SERVER`, `PROXY_USERNAME`, `PROXY_PASSWORD` | Optional, for proxied crawling |

API docs are at `http://localhost:8000/docs`. Run the tests from `apps/api` with `uv run --python .venv python -m pytest`.

## Deploy

[render.yaml](render.yaml) sets up the API, workers, PostgreSQL and Redis on Render. The web app in `apps/web` deploys to Vercel. Kubernetes manifests are in [infra/kubernetes](infra/kubernetes).
