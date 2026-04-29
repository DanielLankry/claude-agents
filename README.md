# Claude Code Routines

A growing library of remote routines (cron-scheduled Claude Code agents) that connect to my personal stack and run autonomously.

## Connected tools

| Tool          | Purpose in routines                                          |
| ------------- | ------------------------------------------------------------ |
| ClickUp       | Source of truth for tasks, projects, school assignments      |
| TickTick      | Personal "do today" list — daily/weekly digests land here    |
| GitHub        | Repo activity, PR babysitting, release notes                 |
| Vercel        | Deploy status, env drift, function errors                    |
| Sentry        | Error budgets, regressions, top issues                       |
| PostHog       | Product analytics digests, anomaly callouts                  |
| Garmin Connect| Training load, sleep, HRV trend summaries                    |

## Repo layout

```
routines/
  <routine-name>/
    prompt.md     # The instructions the remote agent runs each tick
    config.json   # Schedule, timezone, owner, MCPs required
    README.md     # What this routine does, why, how to debug
```

Each routine is self-contained so it can be edited, copied as a template, or retired without touching the others.

## Conventions

1. **Every routine is idempotent.** Running it twice in a row should not duplicate outputs (use date-stamped titles, dedupe by external ID, etc.).
2. **Every routine ends with a one-line status post somewhere I'll see.** Silence = success is too easy to miss.
3. **Routines fail loud.** On unrecoverable errors, post a TickTick task in `📚משימות` titled `⚠️ Routine <name> failed — <date>` with the error in the body.
4. **No secrets in `prompt.md` or `config.json`.** All auth is via the MCP servers wired into the Claude Code remote runner.
5. **Timezone is always explicit** in `config.json`. Never rely on UTC defaults.

## Local env setup

Routines run remotely and authenticate via Claude Code MCP connectors — no env file needed for production. For local testing or future direct-API routines:

```bash
cp .env.example .env
# fill in tokens for the tools you need
```

`.env` is gitignored. `.env.example` documents every variable with the URL where you create the credential.

## Adding a new routine

1. Copy an existing folder under `routines/` as a template.
2. Edit `prompt.md` (the instructions) and `config.json` (schedule).
3. Register it as a remote routine via `/schedule` from Claude Code.
4. Capture the routine ID returned by `/schedule` in `config.json` under `routineId` so it's easy to find/edit/cancel later.

## Active routines

| Name                     | Schedule                  | Status |
| ------------------------ | ------------------------- | ------ |
| clickup-school-followup  | Daily 07:00 Asia/Jerusalem| Active |
