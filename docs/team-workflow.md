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

> These are repo **settings** — they can't be set through the Claude connector, so Tín does them once. All paths below start at **github.com/talabadao/projects**.

### ✅ Step 1 — Default branch → `main` *(done)*
Settings → General → *Default branch* → pencil/switch icon → choose **`main`** → Update.

### Step 2 — Put Tín's handle in CODEOWNERS
Edit [`.github/CODEOWNERS`](../.github/CODEOWNERS) (pencil icon on GitHub) → replace every **`@TIN-GITHUB-USERNAME`** with your real GitHub username (e.g. `@tinlehoang`) or a team (`@talabadao/leads`). Commit to `main`. Check the handle is exact — a wrong handle silently disables the review requirement.

### Step 3 — Add team members with the **Write** role
Settings → **Collaborators and teams** → *Add people* → add Phương, Mable, … → role **Write**.
- **Write** = can push to their own branches + open PRs, but **cannot** push to a protected branch or change settings.
- Never give a member **Maintain** or **Admin** (those can edit/disable the protection).

### Step 4 — Protect `main` (the core lock)
Settings → **Rules → Rulesets** → *New ruleset* → *New branch ruleset*:
1. **Ruleset name:** `protect-main` · **Enforcement status:** **Active**.
2. **Target branches:** *Add target* → *Include default branch* (that's `main`).
3. Tick these rules:
   - ✅ **Restrict deletions**
   - ✅ **Block force pushes**
   - ✅ **Require a pull request before merging**
     - *Required approvals:* **1**
     - ✅ **Require review from Code Owners** ← this is what makes core-file PRs need Tín.
     - ✅ *Dismiss stale approvals when new commits are pushed* (recommended)
4. **Bypass list:** *Add bypass* → add **Tín** (your user, or the `leads` team) → so you can merge/hotfix directly.
5. **Create**.

> Result: nobody can push to `main` directly. A PR that changes a **core file** needs Tín's approval (CODEOWNERS). A PR that changes **only `logs/`** needs no approval → it can auto-merge (Step 5).

### Step 5 — Let log PRs merge themselves
Settings → **General → Pull Requests** → ✅ **Allow auto-merge**.
Then a member's log PR (touching only `logs/`) can be set to auto-merge and lands on `main` once checks pass — you just watch `main`.

### Step 6 — Double-check the lock
- Members at **Write** only (Step 3). · Ruleset **Active** (Step 4). · CODEOWNERS handle correct (Step 2).
- Test: on a member account, try to edit `README.md` on `main` → GitHub should block it and require a PR + your review.

### Optional — hardest lock (members can touch *only* logs)
If you want members to be unable even to **propose** core-file changes, add a second ruleset on `main` with the **"Restrict file paths"** rule (Rulesets support this): restricted paths `README.md`, `CLAUDE.md`, `docs/**`, `templates/**`, `.claude/**`, `projects/**/README.md`, `projects/**/brand/**`, `projects/_INDEX.md`; **Bypass:** Tín only. Members can then commit only under `**/logs/**`.

_Last updated: 2026-12-10._
