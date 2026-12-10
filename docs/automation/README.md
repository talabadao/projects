# Automation playbooks

Two self-contained processes another Claude session (connector-enabled) can run. Both are **draft-first** and respect the repo governance gate (**Claude never sends to a client — PIC drafts → Tín reviews → AM/PM sends**).

| Playbook | What it does | Schedule | Status |
|---|---|---|---|
| [`daily-context-bot.md`](./daily-context-bot.md) | Each morning: crawl a project's Slack/Asana/Drive context, update the repo, extract urgent tasks (today + this week), **propose** Asana tasks, DM Tín a brief. | 07:24 Asia/Ho_Chi_Minh daily | Documented, not live |
| [`content-pipeline.md`](./content-pipeline.md) | Monthly: Content Plan → outline → review → write → review → Google Doc → Drive/Sheet → draft Slack to AM → client revision → custom HTML. | On demand / monthly | Documented, not live |

**Pilot for both:** HOP101 Ad-Lib Hotels.
**Reviewer of outline + content:** this repo's Claude / Tín.
**Why not live yet:** connectors are limited in automated sessions — Tín will wire these up (or run them in a connector-enabled session). The runbook prompt in `daily-context-bot.md` is paste-ready.
