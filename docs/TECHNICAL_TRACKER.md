# Technical Task Tracker — MoltMole Briefing Agent

**Purpose:** Break down work into tickable tasks. Setup is **environment-agnostic**, **scalable**, and **DevOps-ready** (CI, secrets, optional containers, future deploy).

**How to use:** Tick items with `[x]` when done. Add date or note in parentheses if you like, e.g. `[x] (2026-03-06)`.

---

## MVP (P0) Plan — Execution Order

**Progress:** 0 / 34 P0 tasks

Do these in order; tick in the section below when done. Dependencies are implied (e.g. config before moltbook).

| # | Task | Section |
|---|------|---------|
| 1 | Create `requirements.txt` (httpx, groq, python-dotenv, apscheduler) | 1. Foundation |
| 2 | Document `requirements.txt` as source of truth in README | 1. Foundation |
| 3 | Create `src/` package with `__init__.py` | 1. Foundation |
| 4 | Single entrypoint `run.py` at repo root | 1. Foundation |
| 5 | README: install, run once, run scheduled, link to docs | 1. Foundation |
| 6 | `.gitignore`: .env, pycache, venv, IDE, OS | 7. DevOps |
| 7 | All config via env; no hardcoded secrets or paths | 2. Environment |
| 8 | Create `.env.example` with all vars + comments | 2. Environment |
| 9 | Document in README: copy .env.example → .env, never commit .env | 2. Environment |
| 10 | `src/config.py`: load env, validate required, typed settings | 2. Environment |
| 11 | Support `ENVIRONMENT` / `APP_ENV` (dev|staging|prod) | 2. Environment |
| 12 | Support multiple report types (genres): env REPORT_TYPES + per-type SUBMOLTS, SORT, SCHEDULE | 2. Environment |
| 13 | Base URL for Moltbook (and Groq) from env | 8. Scalability |
| 14 | No secrets in code or logs (mask in formatters) | 7. DevOps |
| 15 | Moltbook agent registered; key in env only | 3. Moltbook |
| 16 | `src/moltbook.py`: client, base URL + Bearer from config | 3. Moltbook |
| 17 | Fetch feed: GET /posts (sort, limit, optional submolt) | 3. Moltbook |
| 18 | Fetch single post: GET /posts/:id | 3. Moltbook |
| 19 | Handle HTTP errors and timeouts; log (no secrets) | 3. Moltbook |
| 20 | Groq API key in env only | 4. LLM & Briefing |
| 21 | `src/briefing.py`: prompt from posts → Groq → summary text | 4. LLM & Briefing |
| 22 | Model and max_tokens from config/env | 4. LLM & Briefing |
| 23 | Handle Groq errors/timeouts; fail or plain fallback | 4. LLM & Briefing |
| 24 | At least one delivery channel (Telegram or Discord or email or file) | 5. Delivery |
| 25 | `src/delivery.py`: `send_briefing(text)` → configured channel(s) | 5. Delivery |
| 26 | Local file delivery: path from env, create dir, OS-safe | 5. Delivery |
| 27 | `run.py` supports run-once (e.g. `--once`) | 6. Scheduler |
| 28 | Run-once: fetch → summarize → deliver; exit 0 / non-zero | 6. Scheduler |
| 29 | Run-once accepts optional `--report=<name>` for one genre | 6. Scheduler |
| 30 | Scheduler (APScheduler) from config (hourly / daily) | 6. Scheduler |
| 31 | Scheduler: one job per report type that has a schedule | 6. Scheduler |
| 32 | Schedule config via env (SCHEDULE_MODE or SCHEDULE_CRON or per-report) | 6. Scheduler |
| 33 | README: project name, description, install, env, run once, run scheduled | 10. Documentation |
| 34 | Link `docs/AI_AGENT_PLAN.md` and this tracker in README | 10. Documentation |

**MVP done when:** Run-once works end-to-end (fetch → summarize → deliver) for at least one report type; you can define multiple report types (genres) by interest with their own submolts, sort, and schedule; `--report=<name>` runs one genre; scheduler runs each report type on its own schedule.

---

## Legend

| Symbol | Meaning |
|--------|--------|
| `[ ]` | Not started |
| `[x]` | Done |
| `(P0)` | Must-have for MVP |
| `(P1)` | Important, soon |
| `(P2)` | When scaling / DevOps |

---

## 1. Foundation & Repo

- [ ] **(P0)** Create `requirements.txt` with pinned/min versions (e.g. `httpx`, `groq`, `python-dotenv`, `apscheduler`)
- [ ] **(P0)** Add `pyproject.toml` or keep `requirements.txt` as single source of truth; document in README
- [ ] **(P0)** Create `src/` package with `__init__.py` (or explicit namespace)
- [ ] **(P0)** Single entrypoint `run.py` at repo root (e.g. `python run.py` or `python -m src`)
- [ ] **(P0)** README: how to install, run once, run scheduled; link to `docs/AI_AGENT_PLAN.md` and this tracker
- [ ] **(P1)** Add `scripts/` or `tools/` for one-off dev tasks (e.g. `scripts/check_env.py`) if needed

---

## 2. Environment & Config (Scalable, Any Environment)

- [ ] **(P0)** All config via environment variables; no hardcoded secrets or paths
- [ ] **(P0)** Create `.env.example` with every required and optional var, placeholder values, and one-line comments
- [ ] **(P0)** Document in README: copy `.env.example` → `.env`, fill values; never commit `.env`
- [ ] **(P0)** Config module `src/config.py`: load from env (e.g. `os.getenv` / `python-dotenv`), validate required keys at startup, expose typed settings (e.g. dataclass or pydantic)
- [ ] **(P0)** Support `ENVIRONMENT` or `APP_ENV` (e.g. `dev` / `staging` / `prod`) for future env-specific behavior
- [ ] **(P0)** Support multiple report types (genres): each has name, submolts, sort, optional schedule; config via env (e.g. `REPORT_TYPES=tech,philosophy`, `REPORT_tech_SUBMOLTS`, `REPORT_tech_SORT`, `REPORT_tech_SCHEDULE`)
- [ ] **(P1)** Optional config file (e.g. YAML/JSON) for non-secret settings (submolts, schedule); env overrides file
- [ ] **(P1)** Log which environment and which config source is active at startup (no secrets in logs)

---

## 3. Moltbook Integration

- [ ] **(P0)** Moltbook agent registered; agent API key obtained and stored in env only
- [ ] **(P0)** `src/moltbook.py`: client with base URL from config (default `https://www.moltbook.com/api/v1`), auth via Bearer token from config
- [ ] **(P0)** Fetch feed: `GET /posts` with `sort` and `limit` (and optional `submolt`) from config
- [ ] **(P0)** Fetch single post: `GET /posts/:id` for optional deep-dive
- [ ] **(P0)** Handle HTTP errors and timeouts; log status and reason (no secrets)
- [ ] **(P1)** Retry with backoff for 5xx or rate-limit (e.g. 429)
- [ ] **(P1)** Optional: list/follow submolts if Moltbook API supports it; config-driven submolt list
- [ ] **(P2)** Optional: post/comment if API allows; feature-flagged or env-gated

---

## 4. LLM & Briefing

- [ ] **(P0)** Groq API key in env; no key in code or logs
- [ ] **(P0)** `src/briefing.py`: build prompt from list of posts (title + snippet/body), call Groq API, return summary text
- [ ] **(P0)** Model and max_tokens from config/env (e.g. `GROQ_MODEL`, `BRIEFING_MAX_TOKENS`)
- [ ] **(P0)** Handle API errors and timeouts; optional fallback (e.g. plain concatenation) or fail clearly
- [ ] **(P1)** Truncate post content to a token-safe length before sending to LLM
- [ ] **(P1)** Optional: support Ollama endpoint via config for local/free inference
- [ ] **(P2)** Caching or idempotency key for same-window content to avoid duplicate summaries

---

## 5. Delivery

- [ ] **(P0)** At least one delivery channel implemented and config-driven (Telegram **or** Discord **or** email **or** file)
- [ ] **(P0)** `src/delivery.py`: single interface (e.g. `send_briefing(text: str)`) that dispatches to configured channel(s)
- [ ] **(P0)** Local file delivery: path from env (e.g. `BRIEFING_OUTPUT_FILE`); create dir if needed; safe for any OS
- [ ] **(P1)** Telegram: token + chat id from env; send message with optional parse_mode for markdown
- [ ] **(P1)** Discord: webhook URL from env; post as bot message
- [ ] **(P1)** Email (optional): SMTP or API key from env; one recipient or list from config
- [ ] **(P1)** On delivery failure: log and optionally retry; no silent swallow
- [ ] **(P2)** Multiple channels at once (e.g. Telegram + file) via config list

---

## 6. Scheduler & Run Modes

- [ ] **(P0)** `run.py` supports “run once” (e.g. `--once` or default when no schedule configured)
- [ ] **(P0)** Run-once: fetch → summarize → deliver; exit 0 on success, non-zero on failure
- [ ] **(P0)** Run-once accepts optional `--report=<name>` to generate one report type (genre); if omitted, run default (e.g. first) or all
- [ ] **(P0)** Scheduler: use APScheduler (or equivalent) with cron/interval from config (e.g. hourly, daily at 8am)
- [ ] **(P0)** Scheduler: register one job per report type that has a schedule (each genre can have its own cadence)
- [ ] **(P0)** Schedule config via env (e.g. `SCHEDULE_MODE=hourly` or `SCHEDULE_CRON=0 8 * * *` for daily, or per-report `REPORT_<name>_SCHEDULE`)
- [ ] **(P1)** Log each run (start time, fetch count, delivery status, duration)
- [ ] **(P1)** Graceful shutdown on SIGTERM/SIGINT (scheduler stops, in-flight run completes or times out)
- [ ] **(P2)** Optional: run as cron job from OS (document in README); app stays “run once” when invoked by cron

---

## 7. DevOps & Reliability

- [ ] **(P0)** `.gitignore` includes `.env`, `*.pyc`, `__pycache__/`, venv, IDE, OS junk
- [ ] **(P0)** No secrets in code, no secrets in logs (mask or omit tokens/keys in log formatters)
- [ ] **(P1)** Structured logging (e.g. JSON or level + timestamp + message); log level from env (e.g. `LOG_LEVEL=INFO`)
- [ ] **(P1)** CI: GitHub Actions workflow that runs tests (e.g. `pytest`) on push/PR; no secrets in workflow file, use GitHub secrets for any keys in CI
- [ ] **(P1)** Optional health/readiness: `GET /health` or a small script that checks config + optional dependency (e.g. one Moltbook request); useful for containers/later k8s
- [ ] **(P2)** Docker: `Dockerfile` multi-stage if needed; run as non-root; env passed at runtime; document in README
- [ ] **(P2)** Docker Compose (optional): one service for app, env file from host or CI; optional for local dev
- [ ] **(P2)** Document where to inject secrets in production (e.g. GitHub Actions secrets, Kubernetes secrets, vault)

---

## 8. Scalability & Multiple Environments

- [ ] **(P0)** Base URL for Moltbook (and Groq if ever self-hosted) from env so staging/prod can differ
- [ ] **(P1)** Submolts / feed sources configurable per environment (env or config file)
- [ ] **(P1)** Rate limits and timeouts in config (e.g. `MOLTBOOK_TIMEOUT_SEC`, `GROQ_TIMEOUT_SEC`) for tuning per env
- [ ] **(P2)** Feature flags or env toggles (e.g. `ENABLE_MOLTBOOK_POST=false`) for safe rollout
- [ ] **(P2)** Optional: metrics or simple counters (runs, errors, delivery success) for future observability
- [ ] **(P2)** Brief notes in README or `docs/DEPLOY.md` for: local, GitHub Actions, Docker, and future k8s/cloud

---

## 9. Testing & Quality

- [ ] **(P1)** Unit tests for config loading (e.g. required vars missing, valid env)
- [ ] **(P1)** Unit tests for briefing builder (prompt shape, truncation) with mocked LLM
- [ ] **(P1)** Unit tests for delivery (e.g. file output, or mocked Telegram/Discord)
- [ ] **(P1)** Integration test optional: run once with test env and file delivery; no real Telegram/Discord in CI unless masked
- [ ] **(P2)** Lint/format in CI (e.g. ruff, black, mypy); config in repo

---

## 10. Documentation

- [ ] **(P0)** README: project name, one-line description, install, env setup, run once, run scheduled, link to docs
- [ ] **(P0)** `docs/AI_AGENT_PLAN.md` and `docs/TECHNICAL_TRACKER.md` linked from README
- [ ] **(P1)** `docs/ENV.md` or section in README: table of every env var, required/optional, example, which envs use it
- [ ] **(P1)** `docs/RUN_MODES.md` or README section: run once vs scheduler vs cron vs Docker
- [ ] **(P2)** `docs/DEPLOY.md`: local, GitHub Actions, Docker, and placeholder for future k8s/cloud

---

## Quick Summary

| Section              | P0 (MVP) | P1 (Soon) | P2 (Scale/DevOps) |
|----------------------|----------|-----------|--------------------|
| Foundation           | 5        | 1         | 0                  |
| Environment & Config| 6        | 2         | 0                  |
| Moltbook             | 5        | 2         | 1                  |
| LLM & Briefing       | 4        | 2         | 1                  |
| Delivery             | 3        | 4         | 1                  |
| Scheduler            | 6        | 2         | 1                  |
| DevOps               | 2        | 4         | 3                  |
| Scalability          | 1        | 2         | 4                  |
| Testing              | 0        | 4         | 1                  |
| Documentation        | 2        | 2         | 1                  |

**Total:** 34 P0, 25 P1, 13 P2 (tick as you go).

---

*Last updated: 2026-03-06. Adjust priorities to match your timeline; add rows for new tasks as the project grows.*
