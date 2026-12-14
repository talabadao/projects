# Pod D — Projects Hub (Artemis Digital × Heads On Pillows)

> Central source of truth for all projects run by **Tin Le Hoang (Tín)** and **Pod D**.
> Built to be read by humans *and* by AI tools (Claude Code, etc.) — connect this repo to any tool and it gets the full working context of every project.

---

## 1. What this repo is

This repository is the **context + log hub** for the projects that Tín and the Pod D team deliver at two companies:

- **Artemis Digital (AD)** — digital/SEO agency work. Project codes start with `AD`.
- **Heads On Pillows (HOP)** — hospitality/hotel marketing. Project codes start with `HOP`.

It exists so that:
1. **Any tool can understand the full picture instantly** — the structure, the people, the projects, and what's been done.
2. **Every request/prompt for any project is logged** — nothing is lost; the history of decisions and AI work lives in Git.
3. **Context is pulled from the real sources** — Google Drive, Google Docs/Sheets, Asana and Slack — and distilled into each project's folder.

> See [`CLAUDE.md`](./CLAUDE.md) for the operating rules any AI tool must follow when working in this repo, and [`docs/conventions.md`](./docs/conventions.md) for naming, branching, scoring and logging conventions.

---

## 2. The team — Pod D ("Tín's team")

**Pod D · 19 projects (18 + AD126 new) · score 42** — Client-tier spread: **Diamond 1 · Platinum 5 · Gold 7 · Silver 3** (internal AD0/HOP0 + new AD126/HOP173/HOP175 not counted)

| Person | Role | Projects | Score |
|---|---|---:|---:|
| **Tín** (Tin Le Hoang) | Senior · Solutions Lead · Pod lead | 6 | 19 |
| **Phương** | SEO intern | 4 | 10 |
| **Mable** | Consultant | 8 | 13 |

Other collaborators referenced across projects: **Linh** (content, AD91), **Vân** (previous PIC of AD23), **Daisy** (support, HOP139), **Mahony Group** (owner of incoming hostel projects).

---

## 3. Project roster

Scores are per-project weights; `–` = no score yet (internal or incoming). The Status letter is the **client tier**: **D**iamond · **P**latinum · **G**old · **S**ilver (see §5). The **AM** in each project README is the Asana *AM* field (not the project "owner").

> ✅ **PIC resolved:** for **AD108, AD111, HOP149, HOP173, HOP175**, **Mable is the delivery PIC** and **Tín is the Supervisor** (Asana's *Service PIC = Tin* reflects that supervisory role). Confirmed by Tín.

### Tín — Senior · Solutions Lead — 7 projects · score 19 _(AD126 new, unscored)_
| Code | Project | Company | Score | Tier | Notes |
|---|---|---|---:|:---:|---|
| AD91 | [Capital World Group](./projects/AD91-capital-world-group/) | AD | 4 | D | content: Linh · cross-pod |
| AD113 | [WeWine](./projects/AD113-wewine/) | AD | 4 | P | |
| HOP145 | [Jackalope Hotel](./projects/HOP145-jackalope-hotel/) | HOP | 3 | S | |
| HOP111 | [Pullman Phu Quoc Beach Resort](./projects/HOP111-pullman-phu-quoc-beach-resort/) | HOP | 3 | P | |
| HOP101 | [Ad-Lib Hotels](./projects/HOP101-ad-lib-hotels/) | HOP | 3 | P | |
| HOP98 | [Alpine Country Holidays](./projects/HOP98-alpine-country-holidays/) | HOP | 2 | S | |
| AD126 | [Port Royal](./projects/AD126-port-royal/) | AD | – | S | **new** · started 1 Dec · AM Mint Pham |

### Phương — SEO intern — 4 projects · score 10
| Code | Project | Company | Score | Status | Notes |
|---|---|---|---:|:---:|---|
| AD120 | [Bonjour Thailand](./projects/AD120-bonjour-thailand/) | AD | 3 | G | co-PIC: Phương |
| HOP167 | [The Sukosol](./projects/HOP167-the-sukosol/) | HOP | 3 | G | |
| HOP117 | [I'Msignia Beachfront Resort](./projects/HOP117-imsignia-beachfront-resort/) | HOP | 2 | S | |
| AD23 | [K Partners](./projects/AD23-k-partners/) | AD | 2 | G | moved from Vân |

### Mable — Consultant — 8 projects · score 13
| Code | Project | Company | Score | Status | Notes |
|---|---|---|---:|:---:|---|
| AD108 | [APS Cambodia](./projects/AD108-aps-cambodia/) | AD | 3 | G | |
| AD0 | [Artemis Digital (internal)](./projects/AD0-artemis-digital-internal/) | AD | – | internal | |
| HOP0 | [Heads On Pillows (internal)](./projects/HOP0-heads-on-pillows-internal/) | HOP | – | internal | |
| HOP139 | [InterContinental Osaka](./projects/HOP139-intercontinental-osaka/) | HOP | 3 | P | support: Daisy |
| AD111 | [AllyOps](./projects/AD111-allyops/) | AD | 3 | G | |
| HOP149 | [Holiday Inn Resort Bali Nusa Dua](./projects/HOP149-holiday-inn-resort-bali-nusa-dua/) | HOP | 4 | P | |
| HOP173 | [City Backpackers](./projects/HOP173-city-backpackers/) | HOP | – | G | Mahony Group · SEO/GEO Plan done → execution |
| HOP175 | [Mumma's Hostel Cairns](./projects/HOP175-mummas-hostel-cairns/) | HOP | – | G | Mahony Group · SEO/GEO Plan done → execution |

> Full machine-readable index: [`projects/_INDEX.md`](./projects/_INDEX.md)

---

## 4. Scoring system (verified)

The **number** on each project is its **score / weight**. A person's score is the sum of their project scores; the pod score is the sum of all. Verified against the roster:

```
Tín    4+4+3+3+3+2 = 19
Phương 3+3+2+2     = 10
Mable  3+3+3+4     = 13
Pod                 = 42
```

Internal projects (`AD0`, `HOP0`) and incoming projects (City Backpackers, Mumma's Hostel Cairns) carry no score yet.

## 5. Client tiers

The Status letter on each project = the **client tier**. Counts across the pod: **D 1 · P 5 · G 7 · S 3**.

| Code | Tier | Count |
|:---:|---|---:|
| D | Diamond | 1 |
| P | Platinum | 5 |
| G | Gold | 7 |
| S | Silver | 3 |

Internal projects (`AD0`, `HOP0`) have no tier.

---

## 6. Repo structure

```
.
├── README.md                 # This file — master context
├── CLAUDE.md                 # Operating rules for AI tools working in this repo
├── .github/
│   ├── CODEOWNERS            # Tín owns core files; logs are free for members
│   └── pull_request_template.md
├── docs/
│   ├── conventions.md        # Naming, branching, scoring, tier & logging conventions
│   ├── seo-geo-pipeline.md   # How Pod D runs a project (P01–P07 + approval gate)
│   ├── team-workflow.md      # Access control + logging mechanism (team setup)
│   └── task-router.md        # Task → skill → inputs (read this, not the whole repo)
├── templates/
│   ├── project-README.md     # Template for a new project folder
│   └── prompt-log.md         # Template for a prompt/work log entry
├── logs/                     # Repo-level session logs (not tied to one project)
└── projects/
    ├── _INDEX.md             # Machine-readable registry of all projects
    └── <CODE>-<slug>/        # One folder per project
        ├── README.md         # Project context, links, scope, status
        └── logs/             # Chronological prompt/work logs for that project
```

---

## 7. Data sources

The authoritative data lives outside this repo and is pulled in / distilled here as work happens.

| Source | Link |
|---|---|
| Google Drive — HOP master `3. CLIENTS` | https://drive.google.com/drive/folders/1MlVGpfwiva48gti68qQJZTITZj162qeO |
| Agency masterfile — **HOP `[All Clients]`** | https://docs.google.com/spreadsheets/d/11KsPH95zeYyMakONOXCLrjv6XAJzXNaZ9_wNwAViihQ/edit |
| Agency masterfile — **(AD) SEO/GEO Masterfile - Artemis Digital** | https://docs.google.com/spreadsheets/d/1w7uDjW9ZEnvH7KcRphYJNCMpezG1axkCMP0xtrl1AKw/edit |
| Asana (portfolio of all projects) | https://app.asana.com/1/1200720378024251/portfolio/1219968414922288 |
| Slack (workspace) | https://app.slack.com/client/T027KRHMLV6/ |
| **Writer / Freelancer Management** (Drive folder) | https://drive.google.com/drive/folders/1G0B-umJqKZBO4Z6lMfnhsuOdO4dx6F64 — distilled in [`docs/freelancer-management.md`](./docs/freelancer-management.md) |

Connectors available to AI tools in this workspace (as of setup): **Google Drive, Docs, Sheets, Slides, Asana, Slack, Gmail, Calendar, Meetings** (plus Canva, Figma, Vercel).

Per-project links (specific Drive folder, Asana project, Slack channel) live in each project's `README.md`.

> **Note on Drive access (resolved ✅ 2026-12-10):** After reconnecting a new Google account, the Drive connector now reaches both the HOP master folder `3. CLIENTS` (`1MlVGpfwiva48gti68qQJZTITZj162qeO`) and all AD project folders (Capital World, WeWine, K Partners, APS Cambodia, AllyOps, Port Royal) — each project README now links its real folder. The agency masterfile sheet **`[All Clients]`** lives in the CLIENTS folder: `11KsPH95zeYyMakONOXCLrjv6XAJzXNaZ9_wNwAViihQ`. Only the stale Round-1 link `1ZFdR9M...` remains *not found* (obsolete — ignore). Brand guidelines are also stored **in-repo** per project (see below).

## 7b. How projects are run (pipeline)

Each client is delivered via the **SEO/GEO pipeline** (stages P01→P07, pivotal **P04f Quick Win**, approval gate **PIC → SEN → AM/PM → client**). Each client also gets its own private repo `talabadao/seo-<slug>`. See **[`docs/seo-geo-pipeline.md`](./docs/seo-geo-pipeline.md)** (source: [artemisconsole/seo-geo-pipeline](https://github.com/artemisconsole/seo-geo-pipeline)).

---

## 8. How to use this repo

- **Humans:** start here, drill into a project folder for its context and log history.
- **AI tools:** read [`CLAUDE.md`](./CLAUDE.md) first, then the relevant project folder. **Every prompt/request you act on must be logged** per the rules there.

## 9. Team & access control

This hub is shared with the team. **Members can log their work but cannot change the important files.** The lock has 5 layers (Claude Code per-member branch → protected `main` → CODEOWNERS → Write-only roles → CLAUDE.md rules), and progress is tracked automatically through logs that flow to `main` as small PRs.

→ Full mechanism + **Tín's one-time setup checklist** (default branch, members, branch protection, CODEOWNERS): **[`docs/team-workflow.md`](./docs/team-workflow.md)**.

## 10. Working with Claude Code (don't re-read everything)

To keep token use low, Claude follows a **router** instead of reading the whole repo: identify the project → open only its `README.md` → fetch only the inputs the task needs → do the work as drafts → log it.

→ **[`docs/task-router.md`](./docs/task-router.md)** (task → skill → inputs). Example: *"write Dec content for WeWine"* → open `AD113-wewine/README.md` → grab WeWine brand guideline + Content Plan → `/outline` + `/write` → log.

**Where the pieces live:**
- **Skills** (auto-available when this repo is attached in Claude Code): [`.claude/skills/`](./.claude/skills/) — currently `seo-outline` (research + outline) and `seo-article-writer` (draft the article). More will be added over time.
- **Brand guidelines**: `projects/<CODE>-<slug>/brand/brand-guidelines.md` (added so far: AD91, HOP98, HOP111). The content skills read this for voice, audience, linking & off-limit rules.

_Last updated: 2026-12-10 · v2 (enrichment + team mechanism)._
