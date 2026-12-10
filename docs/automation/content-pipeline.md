# Monthly Content Pipeline — playbook

**Purpose:** turn a month's Content Plan into publish-ready articles, one project at a time, with a human-gated review loop. Research → outline → **review** → write → **review** → final Google Doc → Drive + Sheet + draft Slack to AM → client revision → custom HTML.

- **Pilot scope:** HOP101 Ad-Lib Hotels (the hardest case — Gavin rejected earlier drafts as "too AI-generated"). Generalizable to any project with a Brand Guideline + Content Plan.
- **Reviewer of outline + content:** **this repo's Claude / Tín.** The executing Claude is a *separate* session; it commits drafts to GitHub and waits for review feedback before moving on.
- **Research tooling:** built-in **WebSearch** + web-fetch agent (SERP connectors not attached). If SERPAPI is later connected, the `seo-outline` skill uses it automatically.
- **Status:** _not yet live._ Documented so another Claude session can execute it.

---

## Governance (must hold every stage)

- Approval gate: **PIC drafts → SEN (Tín) reviews → AM/PM sends to client. Claude never sends to a client directly.**
- Draft-first for every external action (Slack to AM, Sheet edits, Drive uploads are drafts/pending until Tín approves the batch).
- Never invent facts; `_TBD_` / `_(pending — pull from <source>)_` for anything unknown.
- Apply the project's **Brand Guideline** (`projects/<CODE>/brand/brand-guidelines.md`) as the voice/rules source of truth. For Ad-Lib: calm/design-conscious/locally-rooted/playful/experience-led; International English; "Isan" not "Esan"; Oxford comma; "XX sqm"; never name competitors in published content; avoid clichés ("hidden gem", "stunning"); honor required disclaimers + off-limit topics.
- Log every stage in the project's `logs/`.

---

## Inputs per article

| Input | Source |
|---|---|
| Keyword / topic | Masterfile **Content Plan** tab |
| Brand Guideline | `projects/<CODE>/brand/brand-guidelines.md` |
| Target month folder | project README → Drive links |
| Tracking Sheet | the Masterfile (status column) |
| AM/PM to notify | project README header (Asana owner) |

---

## The 6 stages

### Stage 1 — Outline (research + brief)
- Run the **`seo-outline`** skill for the keyword: SERP/competitor research (WebSearch + web-fetch fallback), search-intent analysis, section-by-section outline. Skill does **not** write the article.
- Output: `projects/<CODE>/drafts/<month>/<keyword-slug>.outline.md`.
- Commit to GitHub (branch `claude/<CODE>-content-<month>`): `outline: <keyword> (Ad-Lib <month>)`.
- **STOP → review gate 1.** Tín/this repo's Claude reviews the outline (angle, intent match, E-E-A-T coverage, brand fit, no off-limit topics). Feedback goes in the commit/PR thread or the draft file. Executing Claude revises until approved.

### Stage 2 — Write
- Run **`seo-article-writer`** against the approved outline + Brand Guideline. Writes finished prose, brand voice applied, internal links per brand conventions, disclaimers inserted, no competitor names.
- Output: `projects/<CODE>/drafts/<month>/<keyword-slug>.md`.
- Commit: `draft: <keyword> (Ad-Lib <month>)`.
- **STOP → review gate 2.** Reviewer checks for "too AI-generated" tells (cliché density, generic openers, filler), factual claims, brand voice, SEO/GEO (title, meta, H-structure, FAQ for AI Overview citation). Revise until approved.

### Stage 3 — Final doc
- Create a Google Doc from the approved markdown (via Google Docs connector), formatted for the client.
- Place it in the project's **Drive month folder** (copy/move with the Drive connector).
- Record the Doc link in the Masterfile **Content Plan** tracking Sheet (status → ready for review).

### Stage 4 — Draft Slack to AM (never client)
- Draft an internal Slack message to the AM/PM (project channel or DM) with the Doc link and a one-line summary, for them to forward to the client.
- **Draft only** — `slack_send_message_draft` or hand the text to Tín. Do not post to the client; do not post to the channel without Tín's go.

### Stage 5 — Client revision
- After the client returns comments (relayed by AM), apply edits to the Google Doc + the repo markdown. Keep both in sync. Log the revision.
- Re-run review gate 2 if the changes are substantial.

### Stage 6 — Custom HTML for publishing
- Produce a per-project HTML file for easy website publishing: `projects/<CODE>/drafts/<month>/<keyword-slug>.html`.
- Use a **per-project HTML template** (Ad-Lib first — build the template once from the site's article structure: heading hierarchy, image placeholders, FAQ schema block, internal-link slots). Keep it clean/minimal so the client's CMS ingests it.
- Commit: `html: <keyword> (Ad-Lib <month>)`.

---

## Review handoff (how the loop works without live connectors)

1. Executing Claude (separate session, connector-enabled) does Stages 1–2, commits drafts to GitHub.
2. **This repo's Claude / Tín** reviews on GitHub — reads the committed outline/draft, leaves feedback in the file or commit thread.
3. Executing Claude pulls feedback, revises, re-commits. Repeat until Tín approves.
4. Only after approval does the executing Claude do Stages 3–4 (Drive/Sheet/Slack draft).

> This keeps the human-in-the-loop even when the executing session has connectors this review session doesn't, and vice-versa. GitHub is the shared surface.

---

## Open items before first live run

- [ ] Build the **Ad-Lib HTML template** (Stage 6) from the live site's article pages.
- [ ] Confirm the Drive **month folder** path + tracking Sheet columns for Ad-Lib (from README).
- [ ] Decide outline/draft folder convention: `projects/<CODE>/drafts/<YYYY-MM>/`.
- [ ] Confirm whether SERPAPI gets connected (upgrades Stage 1 research) or stay on WebSearch.
- [ ] Gavin's December topic list (Tín is finalizing) feeds Stage 1 keywords.
