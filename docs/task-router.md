# Task router — go straight to the right context (save tokens)

**Goal:** when someone asks Claude to do a task for a project, Claude should **not** read the whole repo. It reads this router + one project README, fetches only the inputs the task needs, does the work, and logs it.

## The flow (always)
1. **Identify the project** from the request (code or brand name) → find its folder in [`../projects/_INDEX.md`](../projects/_INDEX.md).
2. **Open only** `projects/<CODE>-<slug>/README.md` → it gives tier, PIC, links (Drive, Masterfile, Slack, delivery repo) and **Key inputs**.
3. **Match the task to a skill** (table below) → fetch **only** that skill's inputs (e.g. the brand guideline + the keyword — not the whole Drive).
4. **Do the work** as drafts / pending review. **Never send to the client** (gate: PIC → SEN/Tín → AM/PM → client).
5. **Log it** in `projects/<CODE>-<slug>/logs/` (see [`team-workflow.md`](./team-workflow.md)).

> Don't ingest every project folder or every doc. One router + one project README is enough to start.

**Installed now** (in [`../.claude/skills/`](../.claude/skills/), auto-available when this repo is attached in Claude Code):
- **`seo-outline`** — keyword research (SERP API) → search-intent → structured outline. Does *not* write the article.
- **`seo-article-writer`** — turns an outline + the brand guideline into a finished, SEO/GEO-optimized article (`.md` with SEO frontmatter).
- Brand guideline per project: `projects/<CODE>-<slug>/brand/brand-guidelines.md` (both skills read it first). More skills (GTM, audit, UI/UX…) to come.

## Task → skill → inputs

| If the request is… | Skill (from the `seo-<slug>` repo / pipeline) | Fetch only these |
|---|---|---|
| Write / outline SEO content | `/research` → `/outline` → `/write` → `/translate` → `/html` | Brand guideline, Content Plan tab, target keyword, format from `core/formats` |
| On-page a URL | `/onpage <url>` | the URL, brand guideline, target keyword |
| Technical audit / fix | `/tech-audit`, `/tech-fix` | website/CMS access, Technical Baseline tab |
| GTM / tracking tags | `/gtm-plan`, `/gtm-build`, `/gtm-verify` | GA4 + GTM access, Tracking Plan |
| UI/UX audit | `/uiux-audit` | site URL / Figma |
| Off-page / local / GBP | `/offpage-plan`, `/gbp-posts` | GBP access, prospect list |
| Monthly / exec report | `/report monthly`, `/report executive` | analytics, Masterfile |
| GEO visibility / gaps | `/geo-visibility`, `/geo-gap`, `/geo-fix-mentions` | competitor set, prompts |
| Health check (weekly) | `/health-check` | analytics, GSC |
| Task planning → Asana | `/task-plan weekly|monthly` | Masterfile, Asana |

Stages & where each skill sits in the pipeline: [`seo-geo-pipeline.md`](./seo-geo-pipeline.md).

## Worked example
**Request:** "Write December content for WeWine."
1. WeWine = **AD113** → `projects/AD113-wewine/README.md`.
2. From its **Key inputs**: WeWine brand guideline + Content Plan + Masterfile links.
3. Skill: `/outline` then `/write` (SEO), market = the project's market, format from `core/formats`.
4. Save drafts to the WeWine Drive; put links in the Masterfile Sheet. **Do not publish / send to client.**
5. Log → `projects/AD113-wewine/logs/2026-12-10-dec-content.md` (what, how many, links) → open a `log(AD113)` PR.

_Last updated: 2026-12-10._
