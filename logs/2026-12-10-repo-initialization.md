# Log — 2026-12-10 · Repo initialization

- **Project:** repo-wide (not a single project)
- **Date:** 2026-12-10
- **Requested by:** Tín (Tin Le Hoang)
- **Handled by:** Claude Code (Opus 4.8)
- **Session:** https://claude.ai/code/session_01XPXEWAk67XSNJqF8poQoAN

## Request
> Set up `talabadao/projects` as the central hub for all of Tín / Pod D's projects at Artemis Digital and Heads On Pillows. First step: a README so any tool connected to this GitHub understands the project context and what has been / is being done. All prompts/requests for any project must be logged in this repo, with branches split per project. Provided: a roster of 18 projects (2 screenshots), master Drive links, the Asana portfolio, and the Slack workspace.

## Sources read
- Two screenshots of the Pod D roster (team, projects, scores, status badges).
- Links provided (not yet crawled): Google Drive (2 master folders), Asana portfolio, Slack workspace — see `README.md` §7.
- `ListConnectors`: confirmed Asana, Google Drive/Docs/Sheets/Slides, Slack, Gmail, Calendar, Meetings connected at org level.

## Actions taken
- Decoded the roster scoring from the screenshots and **verified** it: number badge = per-project score; person score = sum of projects; pod score = sum of all (Tín 19, Phương 10, Mable 13, Pod 42). Letter badges D/P/G/S = status (counts D1·P5·G7·S3) — meaning not yet defined.
- Created the repo skeleton:
  - `README.md` — master context (team, roster, scoring, status, structure, sources).
  - `CLAUDE.md` — operating rules for AI tools (read order, logging rule, branching, honesty, privacy).
  - `docs/conventions.md` — naming, people, scoring, status, branching, logging, dates.
  - `templates/project-README.md`, `templates/prompt-log.md`.
  - `projects/_INDEX.md` — machine-readable registry.
  - 18 project folders `projects/<CODE>-<slug>/` each with a stub `README.md` + `logs/`.
  - This repo-level log.

## Outputs
- Initial commit on branch `claude/nice-davinci-e68h5c` (see git history).

## Open questions / next steps
1. **Status codes:** what do **D / P / G / S** mean? (Needed to finish `README.md` §5 and `docs/conventions.md` §4.)
2. **Branch model:** confirm `main` as canonical + `project/<CODE>-<slug>` working branches, and whether to establish `main` now.
3. **Live data:** approve pulling real context from Asana / Drive / Slack to fill each project's README (Overview, Links, Scope, Status).
4. **Incoming projects:** official codes for City Backpackers and Mumma's Hostel Cairns.
