# DOU Laws and Provisional Measures

A bot that monitors Section 1 of Brazil's federal gazette (Diário Oficial da União, DOU), identifies new **Laws** and **Provisional Measures**, stores the results in PostgreSQL, and publishes each new item to a Telegram group or channel.

## What the application does

1. Queries the official DOU portal for a given date.
2. Finds publications whose title contains `Lei` or `Medida Provisória`.
3. Normalizes items and removes duplicates using a content fingerprint.
4. Stores the title, type, number, date, and official link in the database.
5. Sends only publications that have not yet been delivered to Telegram.
6. Records every delivery so the same law is never published twice.

The Telegram message contains the publication title and a **Clique para ler** ("Click to read") link pointing to the official source. The system does not reproduce the full text of the act.

## Architecture

```text
Cloudflare Cron (09:50 and 09:57) → wakes Render
                                         |
                                         v
                             FastAPI + APScheduler (10:00)
                                         ^
                                         |
GitHub Actions (10:17 and 10:47) → backup scrape
                             (includes network fallback)

FastAPI → PostgreSQL (publications and deliveries) → Telegram Bot API
       └→ GET /api/laws (authenticated query)
```

The Worker wakes Render before the internal schedule; GitHub Actions provides backup attempts if the primary time fails. The workflow also confirms that the bot still has permission to publish, even on days with no new laws.

## Web interface

The landing page is available at:

```text
https://dou-leis-mps.onrender.com/
```

It shows:

- service status;
- the configured daily time and time zone;
- a Telegram connection indicator;
- a countdown to the next estimated check;
- manual execution by date;
- the list of stored publications.

The countdown is a visual estimate based on the configured daily time. The actual run is performed by the internal scheduler and the daily workflow.

## Run locally

Requirements: Python 3.11+ and, optionally, PostgreSQL. For development, SQLite is used automatically when `DATABASE_URL` is not set.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/`. The interactive API documentation is at `http://127.0.0.1:8000/docs`.

The interactive documentation is disabled by default. To enable it locally, set `ENABLE_DOCS=true` in `.env` and restart the server. Do not enable this option in production unless necessary.

To run a local scrape:

```bash
python -m app.cli scrape --date 2026-09-20
```

To run the tests:

```bash
PYTHONPATH=. .venv/bin/pytest -q
```

## Environment variables

Copy `.env.example` and fill in the values in your local environment or on Render. Never put secrets in GitHub, HTML, or commits.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Production | PostgreSQL URL. SQLite works for development. |
| `ALLOWED_HOSTS` | No | Hosts accepted by the server. Include the public domain and local hosts, separated by commas. |
| `READ_API_KEY` | Yes | Authorizes queries to `/api/laws` and `/api/runs`. |
| `SCRAPE_API_KEY` | Yes | Authorizes runs via `/api/scrape`. Must differ from the read key. |
| `TELEGRAM_BOT_TOKEN` | For publishing | Token created by @BotFather. |
| `TELEGRAM_CHAT_ID` | For publishing | Channel/group ID, for example `-100...`, or `@username` for a public channel. |
| `TELEGRAM_PUBLIC_URL` | No | Public link or invite `https://t.me/...` used by the landing-page button. If empty, the system tries to obtain the link via the Bot API. |
| `SCRAPE_INTERVAL_MINUTES` | Compatibility | Kept as `1440` to indicate a daily cycle. The fixed time is defined by the two variables below. |
| `SCRAPE_HOUR` | No | Scrape hour in the configured time zone. Default: `8`. |
| `SCRAPE_MINUTE` | No | Scrape minute. Default: `0`. |
| `ENABLE_DOCS` | No | Enables `/docs`, `/redoc`, and `/openapi.json`. Default: `false`. |
| `TIMEZONE` | No | Time zone. Default: `America/Sao_Paulo`. |
| `DOU_BASE_URL` | No | DOU reading endpoint. |
| `REQUEST_TIMEOUT` | No | Timeout for external requests. |

### How API keys are used

The read and scrape keys are **application** keys, not Telegram keys:

```bash
curl -H "X-API-Key: $READ_API_KEY" \
  "https://dou-leis-mps.onrender.com/api/laws?date=2026-09-20"

curl -X POST -H "X-API-Key: $SCRAPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date":"2026-09-20"}' \
  "https://dou-leis-mps.onrender.com/api/scrape"
```

In the web interface, provide `READ_API_KEY` to query publications and `SCRAPE_API_KEY` to run a manual scrape. The Telegram token must never be entered in these fields.

## Configure Telegram

1. Open `@BotFather` and create a bot with `/newbot`.
2. Store the token in `TELEGRAM_BOT_TOKEN`.
3. Add the bot to the group or channel.
4. Promote it to administrator with permission to send messages.
5. Set the destination ID in `TELEGRAM_CHAT_ID`.

For a private group, the ID usually starts with `-100`. To obtain the ID, send a message in the group and query `getUpdates` using the bot token. In production, prefer storing the value directly in Render secrets rather than local files.

The landing page tries to discover the group address using `getChat`, without exposing the bot token to the browser. The current deployment uses `TELEGRAM_PUBLIC_URL=https://t.me/+81PSoHU2iPcwZWRh` to ensure the **Entrar no grupo do Telegram** ("Join the Telegram group") button always appears.

To let new members see older messages, open the group information in Telegram and go to **Edit > Group type > Chat history for new members > Visible**. This option belongs to the group and cannot be changed via the Bot API. In channels, history is usually available to new subscribers by default.

## API

Protected routes receive the key in the `X-API-Key` header. The key must never be sent in the URL, because URLs can appear in history, logs, and monitoring tools.

### `GET /api/health`

Public health and non-sensitive configuration endpoint:

```json
{
  "status": "ok",
  "scrape_interval_minutes": 1440,
  "schedule_hour": 10,
  "schedule_minute": 0,
  "schedule_label": "diariamente às 10:00 (America/Sao_Paulo)",
  "timezone": "America/Sao_Paulo",
  "auth_configured": true,
  "telegram_configured": true,
  "recent_checks": [{"date": "2026-09-24", "at": "2026-09-24T13:00:05", "status": "success", "found": 0}]
}
```

`telegram_configured: true` only confirms that the token and chat ID have been set; it does not guarantee permission to send messages in the group. The endpoint returns HTTP 503 if the database is unreachable, so warm-up and monitoring routines can detect the outage.
`recent_checks` shows up to five recent checks (date, timestamp, status, and total found), without exposing keys or error messages. A check with `found: 0` may simply mean there was no Law or Provisional Measure in the queried edition; `delivery_error` indicates a failure to send to Telegram. The landing page shows the result of the last check.

### `GET /api/laws`

Lists stored publications. Requires `X-API-Key: READ_API_KEY`.

Parameters:

- `date=YYYY-MM-DD` filters by date;
- `limit=100` limits the result, between 1 and 500.

### `POST /api/scrape`

Runs an immediate scrape. Requires `X-API-Key: SCRAPE_API_KEY`.

Optional body:

```json
{"date":"2026-09-20"}
```

The response reports how many items were found, how many were new, and how many were sent to Telegram:

```json
{"date":"2026-09-20","found":2,"new":2,"telegram_sent":2,"items":[]}
```

### `GET /api/runs`

Lists the latest scraper runs. Requires `X-API-Key: READ_API_KEY`. The `limit` parameter accepts values between 1 and 100.

### `GET /api/telegram-diagnostics`

Requires `X-API-Key: SCRAPE_API_KEY`. Checks the configured chat type, the bot's status (`member`, `restricted`, or `administrator`), and send permissions, without returning the token, ID, or group title. Use it when Telegram reports that the bot is not allowed to publish.

API responses use `Cache-Control: no-store` to prevent protected data from being stored by intermediate caches.

## Production scheduling

The Cloudflare Worker receives Cron Triggers at 09:50 and 09:57 (Brasília time; `50,57 12 * * *` in UTC). It calls `/api/health` on Render to wake the free instance before 10:00. No API key is required: the scrape remains protected by the server.

The service schedules the scrape and the Telegram delivery daily at 10:00 using a `CronTrigger` in the `America/Sao_Paulo` time zone. The `.github/workflows/daily-scrape.yml` workflow makes two authenticated backup attempts at 10:17 and 10:47 (`17,47 13 * * *` in UTC). Publications and deliveries already recorded are not sent again. GitHub's scheduler may be delayed or may not fire, so it is no longer the only daily mechanism.

If Render cannot reach `in.gov.br` (for example, due to a timeout), the workflow fetches the official edition directly on the GitHub runner and sends it to the authenticated `/api/scrape-html?date=YYYY-MM-DD` endpoint. This endpoint accepts only HTML for the requested date and `jsonArray`, limited to 2 MB, and uses the same `SCRAPE_API_KEY`. Do not store the key in the Worker or on the landing page.

On GitHub, configure these secrets in the repository:

| Secret | Value |
| --- | --- |
| `API_URL` | `https://dou-leis-mps.onrender.com` |
| `SCRAPE_API_KEY` | The same key configured on Render |

You can also start the workflow manually from the **Actions** tab using **Run workflow**. Each run checks the bot's permission after the scrape; if the bot is restricted or removed, the job fails instead of logging a false success. GitHub Actions uses minimal repository read permissions and does not retain checkout credentials.

To diagnose failures, check the **Actions → Scrape DOU daily** results and the Render logs. A workflow that finishes with `found: 0` does not prove the edition had no laws; check the official source if you suspect an extraction failure.
The service logs the start and result of the 10:00 trigger, and the public health endpoint reports the latest checks without revealing sensitive details. GitHub Actions is a backup, and its scheduled triggers may be delayed or may not run; do not use the absence of a Telegram message, on its own, as an indication of failure.

## Deploy on Render

The `render.yaml` file describes the web service and the PostgreSQL database. The workflow used in this project is:

1. GitHub repository connected to Render.
2. Web Service created from `render.yaml`.
3. PostgreSQL created on Render.
4. `DATABASE_URL`, API keys, and Telegram variables set under **Environment**.
5. Automatic deploy after each push to the `main` branch.

The free plan may put the web service to sleep after inactivity. That is why the Cloudflare Cron Triggers must remain active, with GitHub Actions as a backup. **Render's free PostgreSQL expires after 30 days. The current database expires on October 20, 2026, and must be migrated or upgraded to a paid plan before that date.** The free service does not offer managed backups.

### Migrate the database before expiry

A free option is to create a PostgreSQL database on Neon. Render continues to host the API; only `DATABASE_URL` changes. The migration must preserve all three tables, including `telegram_deliveries`, to avoid republishing old messages.

1. Create an **empty** destination PostgreSQL database and obtain its direct SSL connection URL.
2. Obtain the **External Database URL** of the current database from the Render dashboard. Do not put either URL in commits, chats, or logs.
3. In a terminal with both URLs in the `SOURCE_DATABASE_URL` and `TARGET_DATABASE_URL` variables, run `PYTHONPATH=. .venv/bin/python scripts/migrate_database.py`.
4. Check the counts printed for `publications`, `scrape_runs`, and `telegram_deliveries`. The script verifies the copied records inside a transaction and **does not modify the source database**; it refuses a destination that already contains bot data.
5. Update `DATABASE_URL` on the Render service to the new database URL, wait for the deploy, and verify `/api/health` and a manual workflow run. Keep the old database intact until you confirm the new one works.

Do not run the script twice against the same destination. If the migration fails, investigate the cause before changing `DATABASE_URL` on Render. The script should not print passwords, but the URLs must be handled as secrets.

## Landing page on Cloudflare Workers

The landing page is published as a static asset on Cloudflare Workers. The Worker forwards `/api/*` routes to FastAPI on Render and wakes the service via Cron Triggers. Render continues to run the scraper, PostgreSQL, and the daily schedule. The Telegram group address is configured in the page buttons.

Integration files: `wrangler.jsonc`, `cloudflare/worker.js`, `package.json`, and `package-lock.json`. The page and its JavaScript live in `app/static/`. To develop locally and publish:

```bash
npm install
npm run dev:worker
npm run deploy:worker
```

Wrangler will ask you to log in to Cloudflare on the first publish. The Worker uses `BACKEND_URL` defined in `wrangler.jsonc`; change this variable only if the API service moves to a different address. The deploy creates the hostname `radar-dou-leis-mps.<subdomain>.workers.dev`; afterwards, add a custom domain from the Cloudflare dashboard if desired.

## Historical test

To validate a historical window, run the API once for each desired date. Example for 14 days:

```bash
for day in $(seq 0 13); do
  target=$(date -v-${day}d +%F) # macOS
  curl --fail-with-body -sS -X POST \
    -H "X-API-Key: $SCRAPE_API_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"date\":\"$target\"}" \
    "https://dou-leis-mps.onrender.com/api/scrape"
done
```

Historical items that have not yet been sent can also be published to Telegram, because the application avoids duplicates using the `telegram_deliveries` table.

On September 20, 2026, the window from September 7 to September 20, 2026 was run in production: 14 queries were made, 4 publications were found in the DOU on 3 dates, none was inserted as new because it was already in the database, and 2 pending deliveries were completed on Telegram. This confirmed the application's authenticated flow without republishing duplicate items.

## Security

Implemented measures:

- `READ_API_KEY` and `SCRAPE_API_KEY` are distinct and compared with `secrets.compare_digest`.
- Manual scrapes (`POST /api/scrape`) and queries (`/api/laws` and `/api/runs`) require `X-API-Key`.
- FastAPI's automatic documentation is disabled by default in production.
- The server validates the `Host` header with `ALLOWED_HOSTS`.
- The application sends `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and HSTS when accessed over HTTPS.
- API data is not cached.
- Links collected and sent to Telegram are accepted only when they use HTTPS and belong to `in.gov.br` or `www.in.gov.br`.
- The frontend escapes text before inserting content returned by the API and re-validates the link domain.
- The application does not use authentication cookies; therefore, the header-based API flow does not depend on sessions or CSRF.

Operational best practices:

- Do not commit `.env`, tokens, API keys, or database URLs containing passwords.
- Use long, random, distinct keys for reading and scraping.
- Keep `TELEGRAM_BOT_TOKEN` only in the Render environment. GitHub Actions does not need this token; it only uses `SCRAPE_API_KEY` to call the API.
- If a key or token is shared, revoke it and generate a new one. The Telegram token that was shared during setup must be rotated in `@BotFather` before a public operation.
- Periodically review Render logs and GitHub Actions runs.
- The link published by the bot points to the DOU; the official source must be read before any legal use.

### Dependencies

`requirements.txt` contains only runtime dependencies. `requirements-dev.txt` adds testing and auditing tools. To check for known vulnerabilities:

```bash
pip install -r requirements-dev.txt
pip-audit -r requirements.txt
```

Update dependencies when the auditor reports a fixed version and run the full test suite before deploying.

## Project structure

```text
app/
  cli.py              # command-line execution
  config.py           # environment configuration
  db.py               # tables and persistence
  main.py             # FastAPI and scheduling
  models.py           # publication model
  scraper.py          # DOU fetching and parsing
  telegram.py         # Telegram delivery and deduplication
  static/index.html   # landing page
  static/app.js       # status, countdown, and operations area
cloudflare/worker.js  # assets and API proxy to Render
wrangler.jsonc        # Cloudflare Worker configuration
tests/                # automated tests
scripts/migrate_database.py # PostgreSQL migration without deleting the source
render.yaml           # Render configuration
```

## License

MIT — see [LICENSE](LICENSE).
