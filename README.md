<div align="center">

# Podvalchik Bot

**A Telegram bot where table-tennis fans predict tournament podiums, earn points and climb a club leaderboard.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.22-2CA5E0?logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0_async-D71F00)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

---

## What it does

Users pick who they think will take the top places in a table-tennis tournament. Admins publish tournaments and enter the real results. The bot scores every prediction and keeps the standings.

**For players**
- Register with `/start` and use the reply-keyboard menu.
- Browse current tournaments and make a prediction: an ordered list of top places (the number of slots is set per tournament). A prediction can be edited while the tournament is open.
- Scoring (RTTF-style rules, see `app/core/scoring.py`):
  - +1 point for naming a podium player in the wrong place;
  - +5 points for naming a player and their exact place;
  - +15 bonus for getting every player and every place right (a "perfect tournament").
- Personal stats: total points, exact hits, perfect tournaments, current and max tournament streak, and a rank title (from "Novice" to "Oracle").
- Club leaderboard and weekly season standings (one season is one Monday-to-Sunday week).
- Archive of your finished predictions.
- `/bug` to send a bug report to the admins.

**For admins** (Telegram IDs listed in `ADMIN_IDS`)
- `/admin`, `/manage_tournaments` and `/players`: create and publish tournaments, manage participants and the global player catalog, enter results.
- After results are entered, points and user stats are recalculated and players are notified.
- A scheduler rotates seasons every Monday at 00:00 (Asia/Tbilisi time).

## Tech stack

| Area | Tools |
| --- | --- |
| Bot framework | aiogram 3 (polling, FSM, routers, middleware) |
| Database | PostgreSQL 15 via SQLAlchemy 2.0 async + asyncpg |
| Migrations | Alembic |
| FSM storage | Redis 7 (falls back to in-memory storage if Redis is unavailable) |
| Scheduling | APScheduler |
| Config | pydantic-settings (`.env`) |
| Tests | pytest |
| Deploy | Docker / docker compose, GitHub Actions (SSH deploy on push to `main`) |

## Project structure

```
.
├── main.py                  # entry point: bot, Redis FSM, routers, scheduler, polling
├── app/
│   ├── config.py            # settings read from environment / .env
│   ├── core/                # scoring rules, seasons, scheduled tasks
│   ├── db/                  # SQLAlchemy models, CRUD, session, legacy migration scripts
│   ├── handlers/            # admin, prediction, stats, tournaments, players, feedback
│   ├── keyboards/           # inline and reply keyboards
│   ├── filters/             # admin filter
│   ├── middlewares/         # auth middleware (registered users only)
│   ├── states/              # FSM states
│   ├── lexicon/             # user-facing texts (Russian)
│   ├── scripts/             # season backfill, SQLite -> PostgreSQL migration
│   └── utils/               # formatting, leaderboard data, stats calculator, broadcaster
├── alembic/                 # schema migrations
├── tests/                   # pytest suite
├── docs/module-map.md       # detailed module map (Russian)
├── Dockerfile
├── docker-compose.yml       # bot + PostgreSQL + Redis
└── .github/workflows/       # deploy workflow
```

## Quick start

You need a bot token from [@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/nikito4kv/podvalchik_bot.git
cd podvalchik_bot
```

Create a `.env` file in the repo root (all values are placeholders):

```env
BOT_TOKEN=123456:replace-me
ADMIN_IDS=111111111,222222222

# used by docker-compose to build DATABASE_URL and start the services
POSTGRES_USER=podvalchik
POSTGRES_PASSWORD=change-me
POSTGRES_DB=podvalchik
REDIS_PASSWORD=change-me

# optional: chat that receives /bug reports
BUG_REPORT_CHAT_ID=-1000000000000
```

**With Docker (recommended)**

```bash
docker compose up -d --build
docker compose exec -T bot alembic upgrade head
```

`docker-compose.yml` sets `DATABASE_URL` and `REDIS_HOST` for the bot container.

**Without Docker**

Run PostgreSQL and Redis yourself and add these to `.env`:

```env
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/podvalchik
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=change-me
```

```bash
pip install -r requirements.txt
alembic upgrade head
python main.py
```

Other optional settings live in `app/config.py`: `TG_API_SERVER` (custom Telegram Bot API server) and the `TG_MEDIA_*` / `TEMP_MEDIA_*` options for temporary media upload.

## Tests

The suite has 35 test functions in `tests/`. The settings object needs two variables to be importable, so set dummy values:

```bash
pip install -r requirements.txt pytest
BOT_TOKEN=123:test DATABASE_URL=sqlite+aiosqlite:///:memory: python -m pytest -q
```

A run in a clean Python 3.12 virtualenv passed all 35 tests. They cover stats calculation and formatting, leaderboard data, keyboards, render helpers, media helpers and the download script config. The scoring module itself has no dedicated tests yet.

## Documentation

Additional docs are in Russian:

- [`Podvalchik_Bot_Documentation.md`](Podvalchik_Bot_Documentation.md): user and admin guide
- [`docs/module-map.md`](docs/module-map.md): module map
- [`MANUAL_TESTING_GUIDE.md`](MANUAL_TESTING_GUIDE.md) and [`TEST_CASES.md`](TEST_CASES.md): manual testing notes

## Status

A personal project, built for a real table-tennis club audience. The bot interface and most docs are in Russian. It is not packaged as a library and has no stable public API. Known rough edges: `requirements.txt` is a full environment freeze that includes packages the bot does not appear to import, and a few legacy one-off migration scripts are still in `app/db/` and `app/scripts/`.

## License

MIT, see [LICENSE](LICENSE).

---

Built by [Nikita Lapa](https://github.com/nikito4kv) · built with an AI-assisted workflow
