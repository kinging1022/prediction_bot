# PredictionBot — Football + NBA Accumulator Prediction Bot

An AI-powered prediction bot that fetches live football and NBA data, scores
fixtures using a multi-signal confidence model, validates picks with Claude,
builds accumulators across 4 products, and delivers them to Telegram daily.

---

## 1. Project Overview

**Four output products:**
| Product | Target Odds | Legs | Window |
|---------|-------------|------|--------|
| 10 Daily Accas | 4.50–5.50 each | 3–5 | Today |
| Best Acca | ~5.00 | 3–5 | Today |
| 10K Monster | 8,000–12,000 | up to 20 | 7 days |
| 100K Monster | 80,000–120,000 | up to 50 | 7 days |

**Data sources:**
- [API-Football](https://www.api-sports.io/) — fixtures, predictions, odds, H2H, stats, injuries
- [The Odds API](https://the-odds-api.com/) — NBA Over/Under odds + bookmaker data
- [stats.nba.com](https://stats.nba.com/) — NBA team stats, game logs, pace, schedule (free)
- [Anthropic Claude](https://console.anthropic.com/) — AI validation of every pick

---

## 2. Prerequisites

- Python 3.11+
- Redis (running locally or remotely)
- API keys for: API-Football, The Odds API, Telegram, Anthropic

---

## 3. Setup

```bash
# 1. Clone / download the project
cd prediction-bot

# 2. Create and activate a virtual environment
python3.11 -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables
cp .env.example .env
# Edit .env and fill in all your credentials
```

---

## 4. API Key Setup

### API-Football (RapidAPI)
1. Go to [rapidapi.com/api-sports/api/api-football](https://rapidapi.com/api-sports/api/api-football)
2. Sign up and subscribe (free tier works; paid plans unlock predictions + odds)
3. Copy your **X-RapidAPI-Key** from the dashboard
4. Set `API_FOOTBALL_KEY=your_key` in `.env`

### The Odds API
1. Go to [the-odds-api.com](https://the-odds-api.com)
2. Sign up for a free API key
3. Set `ODDS_API_KEY=your_key` in `.env`

### Telegram Bot Token
1. Open Telegram and message [@BotFather](https://t.me/BotFather)
2. Send `/newbot`, choose a name and username
3. Copy the token (format: `123456789:ABCdef...`)
4. Set `TELEGRAM_BOT_TOKEN=your_token` in `.env`

### Telegram Chat ID
1. Add your bot to the target chat/group, or start a DM with it
2. Send any message
3. Visit: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
4. Find `"chat": {"id": -100123456789}` in the response
5. Set `TELEGRAM_CHAT_ID=your_chat_id` in `.env`

### Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an API key
3. Set `ANTHROPIC_API_KEY=your_key` in `.env`

---

## 5. Running the Bot

You need **three terminal windows** running simultaneously:

```bash
# Terminal 1 — Telegram command handler
source .venv/bin/activate
python main.py

# Terminal 2 — Celery worker (executes prediction tasks)
source .venv/bin/activate
celery -A tasks worker --loglevel=info -Q predictions

# Terminal 3 — Celery Beat (triggers daily schedule)
source .venv/bin/activate
celery -A tasks beat --loglevel=info
```

> **Production tip:** Use `supervisord`, `systemd`, or `tmux` to keep all three
> processes running persistently.

---

## 6. Telegram Commands

| Command | Description |
|---------|-------------|
| `/start` | Welcome message and introduction |
| `/predict` | Full pipeline: 10 daily accas + best pick |
| `/best` | Best single acca of the day only |
| `/big` | Monster accas: 10K and 100K targets |
| `/results` | Settle today's pending accas, show results |
| `/record` | Win/loss record per product |
| `/weekly` | Full weekly performance summary |
| `/status` | Bot status, schedule, next run time |
| `/auto on` | Enable daily scheduled auto-run |
| `/auto off` | Disable daily auto-run |
| `/help` | List all commands |

All commands trigger a **live API fetch** — no caching.
Output is sent directly to `TELEGRAM_CHAT_ID`.

---

## 7. Product Breakdown

### Daily Accas (×10)
- Sourced from today's fixtures across all non-blacklisted leagues
- 3–5 legs per acca, combined odds target 4.50–5.50
- Each leg must be from a different league
- No two accas share more than 1 leg
- Whitelisted (top-tier) leagues prioritised
- NBA Over picks eligible (max 2 NBA legs per acca)

### Best Acca
- Selected from the 10 daily accas
- Highest average leg confidence; tiebreak = closest to 5.00 combined odds

### 10K Monster Acca
- 7-day window, whitelisted leagues only
- Target: 8,000–12,000 combined odds
- Max 20 legs, max 3 from the same league, min 5 different leagues
- Prefers Over 2.5 and BTTS markets
- No Double Chance legs
- Football only (no NBA)

### 100K Monster Acca
- 7-day window, whitelisted leagues only
- Target: 80,000–120,000 combined odds
- Max 50 legs, min 8 different leagues
- All legs confidence ≥ 58
- No Double Chance legs
- Football only (no NBA)

---

## 8. Adjusting Thresholds

All key parameters live in `config.py` and can be overridden via `.env`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `DAILY_TRIGGER_HOUR` | 11 | UTC hour for daily auto-run |
| `DAILY_TRIGGER_MINUTE` | 0 | UTC minute for daily auto-run |
| `MIN_QUALIFYING_FIXTURES` | 15 | Minimum fixtures to build accas |
| `RESULTS_FILE` | results.json | Path to result history file |

To add/remove leagues from the whitelist, edit `LEAGUE_WHITELIST` in
`config.py`. League IDs are API-Football's numeric IDs.

---

## 9. Result Tracking and Compounding Signals

Results are stored in `results.json` (no database required).

**Settling results:** Run `/results` or wait for the 23:30 UTC daily check.
The bot fetches each fixture's final score from API-Football and marks legs
won/lost automatically.

**Compounding signals** are included in each daily run:
| Signal | Meaning |
|--------|---------|
| 🟢 SAFE TO COMPOUND | Win rate ≥ 80% over last 10 accas |
| 🟡 COMPOUND CAUTIOUSLY | Win rate 60–79% |
| 🟠 CAUTION | Win rate 40–59% |
| 🔴 DO NOT COMPOUND | Win rate < 40% |
| ⚪ NOT ENOUGH DATA | Fewer than 3 recorded results |

> ⚠️ **Never compound 10K or 100K accas regardless of record.**
> The compounding warning applies only to daily/best accas.

---

## 10. Architecture

```
prediction-bot/
├── main.py              Entry point — starts Telegram polling
├── scheduler.py         Entry point — starts Celery Beat
├── tasks.py             Celery tasks: full pipeline + on-demand + results
├── celeryconfig.py      Redis broker config + beat schedule
├── config.py            Env vars + league whitelist + blacklist countries
├── results.json         Persisted win/loss history (auto-created)
├── requirements.txt
├── .env.example
└── bot/
    ├── fetcher.py        API-Football HTTP calls (1.2s rate limit)
    ├── nba_fetcher.py    NBA stats + Odds API calls
    ├── engine.py         Football scoring + accumulator building
    ├── nba_engine.py     NBA Over/Under scoring
    ├── validator.py      Claude AI pick validation
    ├── formatter.py      Telegram message formatting
    ├── result_tracker.py Result storage + compounding signals
    └── telegram_bot.py   Async command handlers + polling loop
```
# prediction_bot
