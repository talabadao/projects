# Team workflow & access control

How the team shares this hub safely: **members can log their work, but cannot change the important files.** Tín stays in control of structure and context; progress is tracked automatically through logs.

## Roles

| Role | Who | Can do |
|---|---|---|
| **Owner / Admin / SEN** | Tín | Everything: change structure, approve PRs, manage settings. Reviews & approves client-facing work. |
| **Member** | Phương, Mable, + others | Run task-skills in Claude Code, **write logs**, open PRs. Cannot change core files or repo settings. |

## The two guarantees & how they're enforced (5 layers)

### Layer 1 — Claude Code pushes to a per-member branch (automatic, no setup)
When a member opens this repo in Claude Code (cloud), the harness gives their session its **own branch** and Claude can only push *there*, never to `main`. So a member's Claude can't overwrite `main` by default. Their work + logs land on their branch.

### Layer 2 — `main` is protected (Tín sets once — see checklist below)
A branch-protection rule / ruleset on `main`: require a Pull Request to merge, require Code-Owner review, block force-push & deletion. Nothing reaches `main` except via PR.

### Layer 3 — CODEOWNERS gates important paths to Tín
[`.github/CODEOWNERS`](../.github/CODEOWNERS) makes **Tín the required reviewer** for `README.md`, `CLAUDE.md`, `docs/`, `templates/`, `.github/`, `projects/_INDEX.md`, and every `projects/**/README.md`. **Logs have no owner**, so a PR that touches only `logs/` merges **without** review — logging stays frictionless, structure stays locked.

### Layer 4 — Repo roles
Give members the **Write** role (push branches, open PRs) — never Maintain/Admin. Only Tín is Admin, so only Tín can change settings or protection.

### Layer 5 — CLAUDE.md rules (soft guardrail every member's Claude obeys)
[`../CLAUDE.md`](../CLAUDE.md) instructs every session: only write to `logs/` (and allowed status lines); never edit core files unless Tín asks; **always log**; never send anything to a client.

> Layers 1–4 are the *hard* lock (GitHub-enforced). Layer 5 keeps Claude on-rails even before a PR.

## Logging flow — how Tín tracks progress

When a member's Claude finishes a task, it:
1. **Appends a log** to `projects/<CODE>-<slug>/logs/YYYY-MM-DD-<slug>.md` (template: [`../templates/prompt-log.md`](../templates/prompt-log.md)) — recording what was done + links to the Drive draft and the Masterfile/Sheet row.
2. Optionally updates the project's **Current status** line.
3. Commits to the member's branch and opens a **log PR** to `main` titled e.g. `log(AD120): Dec content`.
4. Because it only touches `logs/`, it **auto-merges** (or Tín merges in one click). Tín watches `main` and sees every project's progress in one place.

**What Tín sees on `main`, for example:**
- `AD120 / Bonjour Thailand — Phương`: Dec content done (6 articles), drafts in Drive, links in Masterfile rows 12–17.
- `HOP0 / Heads On Pillows — Mable`: posted 5 articles this month, links updated in the Masterfile Sheet.

## Setup checklist for Tín (one-time, in the GitHub UI)

> These are repo **settings** — they can't be set through the Claude connector, so Tín does them once.

1. **Default branch → `main`**: Settings → General → Default branch → switch to `main`.
2. **Fill CODEOWNERS**: edit `.github/CODEOWNERS`, replace `@TIN-GITHUB-USERNAME` with Tín's GitHub handle (or a `@talabadao/leads` team).
3. **Add members**: Settings → Collaborators and teams → add Phương, Mable, … with the **Write** role.
4. **Protect `main`**: Settings → Rules → **Rulesets** → New branch ruleset (or Settings → Branches → Add rule):
   - Target branch: `main`
   - ✅ Require a pull request before merging → ✅ Require review from Code Owners (Required approvals: 1)
   - ✅ Block force pushes · ✅ Restrict deletions
   - Bypass list: **Tín only**
5. **Enable auto-merge** (Settings → General → Pull Requests → Allow auto-merge) so log-only PRs merge themselves once checks pass.
6. Keep every member at **Write** (never Admin) so none can change these protections.

### Optional — stricter "logs-only" lock for members
If you want members to be *unable* to even propose changes to core files (not just blocked at merge), add a **ruleset** on `main` with a **"Restrict file paths"** rule that blocks paths like `README.md`, `CLAUDE.md`, `docs/**`, `templates/**`, `projects/**/README.md`, `projects/_INDEX.md` for everyone except Tín (bypass). Members then can only ever touch `**/logs/**`.

_Last updated: 2026-12-10._
