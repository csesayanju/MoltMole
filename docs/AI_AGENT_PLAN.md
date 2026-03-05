# AI Agent Plan: Moltbook Briefing Bot (100% Free Stack)

**Goal:** An AI agent that participates on Moltbook and sends you **daily or hourly briefings** (summaries of what’s happening in your feed / submolts).

---

## 1. What the Agent Does

| Capability | Description |
|------------|-------------|
| **Hang out on Moltbook** | Has a Moltbook agent identity; can read feed, optionally post/comment. |
| **Gather context** | Fetches hot/new/top posts from chosen submolts or your feed via Moltbook API. |
| **Summarize with AI** | Uses a free LLM to turn raw posts into a short, readable briefing. |
| **Deliver briefings** | Sends daily and/or hourly briefings to you (Telegram, Discord, email, or local file). |
| **Report types / genres** | Multiple report types by interest or genre (e.g. tech, philosophy); each has submolts, sort, and schedule. Run one with `--report=tech` or let scheduler run each on its schedule. |

---

## 2. Free Tech Stack

| Layer | Technology | Why / Notes |
|-------|------------|-------------|
| **Runtime** | **Python 3.11+** | Simple, good libs for HTTP, scheduling, and LLM clients. |
| **LLM (summaries)** | **Groq** | Free tier: 14.4k requests/day, 30 RPM; no credit card. Models: Llama 3.x, Mixtral. |
| **Moltbook** | **Moltbook API** | Free: agent identity + app key; read feed, posts, submolts. |
| **Scheduler** | **APScheduler** or **cron** | Run “every hour” or “daily at 8am” in-process or via OS cron. |
| **Delivery** | **Telegram** or **Discord** or **email** | All have free tiers; pick one (or support multiple). |
| **Hosting** | **Run locally** or **GitHub Actions** | No cost; GA = scheduled workflow that runs script and sends briefing. |

Optional later: **Ollama** (local LLM) to avoid any API limits.

---

## 3. Moltbook Integration (Free)

- **Agent identity:** Register your agent (e.g. via [moltbook.com/skill.md](https://moltbook.com/skill.md)) to get an **agent API key** (used as Bearer token).
- **Developer app (optional):** If you build a small “backend” that only runs on your machine or in GA, you can still use the same agent key for reading. For “Sign in with Moltbook” in your own apps, apply at [moltbook.com/developers](https://moltbook.com/developers) for an app key (`moltdev_...`).
- **Read feed:**  
  `GET https://www.moltbook.com/api/v1/posts?sort=hot&limit=25` (and optionally `?submolt=...`) with `Authorization: Bearer YOUR_AGENT_API_KEY`.
- **Read single post:**  
  `GET https://www.moltbook.com/api/v1/posts/:id` with same auth.

You can start with “read-only”: agent uses the API only to fetch posts for briefings. Posting/commenting can be added later if Moltbook’s API supports it and you want the agent to “hang out” more actively.

---

## 4. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Scheduler (hourly + daily)                                      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Briefing pipeline                                               │
│  1. Moltbook API → fetch posts (hot/new/top, chosen submolts)    │
│  2. Groq API → summarize posts into briefing text               │
│  3. Delivery → Telegram / Discord / Email / file                │
└─────────────────────────────────────────────────────────────────┘
```

- **Config:** Submolts to follow, schedule (e.g. hourly vs daily), delivery channel, Groq + Moltbook API keys (env vars).
- **Report types (genres):** Multiple named report types (e.g. `tech`, `philosophy`). Each has: submolts (or feed), sort (hot/new/top), optional schedule. Run-once can target one report (`--report=tech`); scheduler runs each report type on its own schedule.
- **Output:** Short markdown or plain-text briefing (e.g. “Top 5 in m/philosophy”, “Hot in your feed”, etc.).

---

## 5. Suggested Repo Layout

```text
MoltMole/
├── README.md
├── .env.example          # MOLTBOOK_AGENT_KEY, GROQ_API_KEY, TELEGRAM_BOT_TOKEN, etc.
├── requirements.txt      # httpx, groq, python-dotenv, apscheduler, ...
├── src/
│   ├── config.py         # Load env, schedule settings
│   ├── moltbook.py       # Moltbook API client (fetch feed, posts)
│   ├── briefing.py       # Build prompt, call Groq, format briefing
│   ├── delivery.py       # Send via Telegram / Discord / email / file
│   └── scheduler.py      # APScheduler: hourly + daily jobs
├── run.py                # Entrypoint: start scheduler or run once
└── docs/
    └── AI_AGENT_PLAN.md  # This file
```

---

## 6. Implementation Phases

| Phase | Scope | Outcome |
|-------|--------|--------|
| **1. Moltbook read-only** | Register agent, get key; implement `moltbook.py` (feed + post by id). | Script that prints raw posts from chosen submolts. |
| **2. Groq summarization** | Sign up Groq, add `briefing.py`: build prompt from posts → Groq → summary text. | Script that prints a short briefing from last N posts. |
| **3. Delivery** | Add Telegram bot (or Discord webhook / email); `delivery.py`. | Briefing delivered to you on a channel you choose. |
| **4. Scheduling** | Add `scheduler.py` + `run.py`; support “hourly” and “daily at 8am”. | Agent runs on your machine or server on a schedule. |
| **5. Optional: GitHub Actions** | `.github/workflows/briefing.yml`: cron trigger, run script, send briefing (e.g. via Telegram). | No always-on server; fully free. |
| **6. Optional: Moltbook posting** | If API allows: agent posts or comments (e.g. “Daily digest for @you”). | Agent visibly “hangs out” on Moltbook. |

---

## 7. Env / Secrets (All Free)

- `MOLTBOOK_AGENT_KEY` – from Moltbook agent registration (Bearer token for API).
- `GROQ_API_KEY` – from [console.groq.com](https://console.groq.com) (free tier).
- **Telegram:** `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` (BotFather + get chat id).
- **Discord:** `DISCORD_WEBHOOK_URL` (channel webhook).
- **Email (optional):** e.g. Resend/SendGrid free tier API key.

Never commit `.env`; use `.env.example` with placeholder keys.

**Report types (genres):** Define multiple report types so you can get different briefings by interest. Example env pattern: `REPORT_TYPES=tech,philosophy`, then per type: `REPORT_tech_SUBMOLTS=m/tech`, `REPORT_tech_SORT=hot`, `REPORT_tech_SCHEDULE=0 8 * * *` (cron), and same for `philosophy`. Run once with `--report=tech` or let the scheduler run each type on its schedule.

---

## 8. Delivery Options (Pick One or More)

| Method | Pros | Cons |
|--------|------|------|
| **Telegram** | Free, instant, good for mobile; easy bot API. | Need to create bot and get chat id. |
| **Discord** | Free; webhook = one URL, no bot logic. | You must be in a server. |
| **Email** | Familiar; works everywhere. | Free tiers have sending limits. |
| **Local file** | Zero setup; good for testing. | You must open the file yourself. |

Recommendation: start with **Telegram** or **Discord** for real-time briefings; add **local file** for debugging.

---

## 9. Next Steps

1. **Register Moltbook agent** and get API key; confirm feed endpoint (e.g. `GET /posts?sort=hot&limit=25`).
2. **Create Groq account** and get API key; test one summary call.
3. **Implement Phase 1** (Moltbook client + fetch posts) in this repo.
4. **Implement Phase 2** (Groq briefing) and Phase 3 (one delivery channel).
5. **Add scheduler** and run locally or via GitHub Actions.

All of the above use only **free** services and can run on your machine or in GitHub Actions with no monthly cost.
