# clickup-school-followup

Daily 07:00 Asia/Jerusalem scan of the **BS.C Computer-Science HIT** ClickUp space.

## What it does

1. Lists all course lists under the school space (auto-discovers new courses).
2. Pulls every open task and subtask per course.
3. Filters to "needs attention" — overdue, due in the next 72h, or stale high-priority.
4. Creates / updates a single TickTick parent task in `📚משימות` titled `📚 School follow-up — YYYY-MM-DD` with one subtask per qualifying ClickUp item.
5. Posts a daily summary message to the ClickUp `School Follow-up` chat channel (falls back to `General` with a marker if missing).

## Inputs

- ClickUp workspace `90182652995`, space `901810783479`
- TickTick project `66ae007ec71c710000000256` (`📚משימות`)
- ClickUp channel resolved by name `School Follow-up`

## Outputs (every run)

- One TickTick parent task per day (idempotent — updates if already exists).
- One ClickUp chat message per day in `School Follow-up`.
- One stdout summary line for logs.

## Idempotency

Re-running on the same day updates the existing TickTick task instead of creating a duplicate. The chat post is not idempotent today — running twice posts twice. Don't trigger manual re-runs unless you want a re-post.

## Debugging

- **No School Follow-up channel resolved:** check ClickUp channels list — the routine matches case-insensitively on the name `School Follow-up`. Rename a channel to that string and the routine will pick it up on the next run.
- **Subtasks not appearing in digest:** confirm `clickup_filter_tasks` is being called with `subtasks: true`. The MCP defaults to false.
- **Wrong timezone in due-soon math:** `config.json.schedule.timezone` AND the prompt's "Timezone for date math" must agree (Asia/Jerusalem).
- **Routine silently failed:** look for `⚠️ Routine clickup-school-followup failed — <date>` in TickTick `📚משימות`. The routine writes its own incident report.

## Editing

Change instructions in `prompt.md`. Change schedule in `config.json` and re-register via `/schedule`. Update `routineId` and `lastRegisteredAt` after registering so the binding is traceable.

## Owner

lankrydaniel7@gmail.com
