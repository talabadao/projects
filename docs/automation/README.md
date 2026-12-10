# Automation playbooks

Two self-contained processes another Claude session (connector-enabled) can run. Both are **draft-first** and respect the repo governance gate (**Claude never sends to a client — PIC drafts → Tín reviews → AM/PM sends**).

| Playbook | What it does | Schedule | Status |
|---|---|---|---|
| [`daily-context-bot.md`](./daily-context-bot.md) | Each morning: crawl **all active projects'** Slack/Asana/Drive context, update the repo, extract urgent tasks (today + this week), **propose** Asana tasks, post a brief in-chat + DM Tín. | 07:24 Asia/Ho_Chi_Minh daily | **LIVE** — `trig_01S7NTxk7qYnGSVhANFJtsGX` |
| [`content-pipeline.md`](./content-pipeline.md) | Monthly: Content Plan → outline → review → write → review → Google Doc → Drive/Sheet → draft Slack to AM → client revision → custom HTML. | On demand / monthly | Documented; test starts with Ad-Lib |

**Daily crawl scope:** all active projects. **Content pipeline test pilot:** HOP101 Ad-Lib Hotels first.
**Reviewer of outline + content:** this repo's Claude / Tín.
The daily bot runs live in Tín's working session (it has the connectors). The content pipeline is executed by a separate writing agent; Tín/this session reviews outline + draft via GitHub.
