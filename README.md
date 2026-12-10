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

**Pod D · 18 projects · score 42** — Tier spread: **Diamond 1 · Platinum 5 · Gold 7 · Silver 3**

| Person | Role | Projects | Score |
|---|---|---:|---:|
| **Tín** (Tin Le Hoang) | Senior · Solutions Lead · Pod lead | 6 | 19 |
| **Phương** | SEO intern | 4 | 10 |
| **Mable** | Consultant | 8 | 13 |

Other collaborators referenced across projects: **Linh** (content, AD91), **Vân** (previous PIC of AD23), **Daisy** (support, HOP139), **Mahony Group** (owner of incoming hostel projects).

---

## 3. Project roster

Scores are per-project weights; `–` = no score yet (internal or incoming). The Status letter is the **client tier**: **D**iamond · **P**latinum · **G**old · **S**ilver (see §5).

### Tín — Senior · Solutions Lead — 6 projects · score 19
| Code | Project | Company | Score | Status | Notes |
|---|---|---|---:|:---:|---|
| AD91 | [Capital World Group](./projects/AD91-capital-world-group/) | AD | 4 | D | content: Linh · cross-pod |
| AD113 | [WeWine](./projects/AD113-wewine/) | AD | 4 | P | |
| HOP145 | [Jackalope Hotel](./projects/HOP145-jackalope-hotel/) | HOP | 3 | S | |
| HOP111 | [Pullman Phu Quoc Beach Resort](./projects/HOP111-pullman-phu-quoc-beach-resort/) | HOP | 3 | P | |
| HOP101 | [Ad-Lib Hotels](./projects/HOP101-ad-lib-hotels/) | HOP | 3 | P | |
| HOP98 | [Alpine Country Holidays](./projects/HOP98-alpine-country-holidays/) | HOP | 2 | S | |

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
├── docs/
│   ├── conventions.md        # Naming, branching, scoring, tier & logging conventions
│   └── seo-geo-pipeline.md   # How Pod D runs a project (P01–P07 + approval gate)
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
| Google Drive (all projects, folder 1) | https://drive.google.com/drive/folders/1MlVGpfwiva48gti68qQJZTITZj162qeO |
| Google Drive (all projects, folder 2) | https://drive.google.com/drive/folders/1ZFdR9MOLN8OzqpElo1t46GcfeK8sqBB9 |
| Asana (portfolio of all projects) | https://app.asana.com/0/portfolio/1219968414922288/1220421584256440 |
| Slack (workspace) | https://app.slack.com/client/T027KRHMLV6/ |

Connectors available to AI tools in this workspace (as of setup): **Google Drive, Docs, Sheets, Slides, Asana, Slack, Gmail, Calendar, Meetings** (plus Canva, Figma, Vercel).

Per-project links (specific Drive folder, Asana project, Slack channel) live in each project's `README.md`.

> **Note on Drive access:** the HOP master folder (link 1) lists one subfolder per HOP project — those links are captured. The AD master folder (link 2, `…1ZFdR9M…`) returned *not found* through the Drive connector during setup, so AD projects' Drive links are marked `_TBD_` pending an access/ID check. The AD per-project Drive folders aren't discoverable by name either (likely restricted sharing).

## 7b. How projects are run (pipeline)

Each client is delivered via the **SEO/GEO pipeline** (stages P01→P07, pivotal **P04f Quick Win**, approval gate **PIC → SEN → AM/PM → client**). Each client also gets its own private repo `talabadao/seo-<slug>`. See **[`docs/seo-geo-pipeline.md`](./docs/seo-geo-pipeline.md)** (source: [artemisconsole/seo-geo-pipeline](https://github.com/artemisconsole/seo-geo-pipeline)).

---

## 8. How to use this repo

- **Humans:** start here, drill into a project folder for its context and log history.
- **AI tools:** read [`CLAUDE.md`](./CLAUDE.md) first, then the relevant project folder. **Every prompt/request you act on must be logged** per the rules there.

_Last updated: 2026-12-10 · Initial setup._
