# Conventions

How this repo is named, branched, scored, and logged. Keep this file in sync with reality.

## 1. Project codes & folders

- **Prefix** = company: `AD` = Artemis Digital, `HOP` = Heads On Pillows.
- **Number** = the project's ID (as used in Asana / internal tracking). `AD0` and `HOP0` are the internal company projects.
- **Folder** = `projects/<CODE>-<slug>/`, where `<slug>` is the project name lowercased, spaces → hyphens, punctuation removed.
  - Example: `HOP111` "Pullman Phu Quoc Beach Resort" → `projects/HOP111-pullman-phu-quoc-beach-resort/`.
- **Incoming / unassigned code:** use the slug alone (e.g. `projects/city-backpackers/`) and set code `TBD` until an official code is issued.

## 2. People (PIC = Person In Charge)

| Name | Role |
|---|---|
| Tín (Tin Le Hoang) | Senior · Solutions Lead · Pod D lead |
| Phương | SEO intern |
| Mable | Consultant |

Other names seen in projects: Linh (content), Vân (former PIC), Daisy (support), Mahony Group (client group for incoming hostels).

## 3. Scoring (verified)

- Each active project has a **score** (observed values: 2, 3, 4) — a weight/effort number.
- **Person score** = sum of that person's project scores.
- **Pod score** = sum of all project scores.
- Internal (`AD0`, `HOP0`) and incoming projects carry **no score** (`–`) until assigned.
- Verified at setup: Tín 19, Phương 10, Mable 13, Pod 42.

> If a project's score changes, update: the project README, `projects/_INDEX.md`, the person's total and the pod total in the root `README.md`.

## 4. Client tiers (the Status letter)

The Status letter on each project = the **client tier**. Pod counts at setup: **D 1 · P 5 · G 7 · S 3**.

| Code | Tier |
|:---:|---|
| D | Diamond |
| P | Platinum |
| G | Gold |
| S | Silver |

Internal projects (`AD0`, `HOP0`) have no tier. Higher tier = higher-value client (Diamond > Platinum > Gold > Silver).

## 4b. Roles & approval gate

- **PIC (SEO delivery):** runs the pipeline work (Tín, Phương, Mable). Different from the Asana **owner**, which is the **Account Manager / PM** (e.g. Lan Anh, Jenn, Huy/Shaun) who owns the client relationship.
- **SEN (Senior / Solutions Lead):** reviews/approves — **Tín**.
- **Approval gate on every deliverable:** `PIC runs → SEN reviews → AM/PM sends to client`. Claude never sends to the client directly. See [`seo-geo-pipeline.md`](./seo-geo-pipeline.md).

## 4c. Per-client delivery repos

Actual delivery work for a client lives in its own private repo `talabadao/seo-<slug>` (from the pipeline template). This hub links to those repos per project; it holds roster, context and prompt-logs, not the full delivery output.

## 5. Branching & workflow

| Branch | Purpose |
|---|---|
| `main` | Canonical source of truth. Complete and current at all times. |
| `project/<CODE>-<slug>` | Focused work on one project — logs, drafts, deliverables. Merge back to `main` when ready. |
| `claude/<topic>-<id>` | Ad-hoc AI working branches created by the harness; merged or discarded. |

Rules:
- Keep `main` buildable/readable — it's what external tools read for context.
- Merge project branches back to `main` once the work **and its log** are committed.
- No force-push on shared branches. No PRs unless Tín asks.

## 6. Logging format

- Location: `projects/<CODE>-<slug>/logs/YYYY-MM-DD-<short-slug>.md` (project work) or root `logs/` (repo-wide work).
- Use [`../templates/prompt-log.md`](../templates/prompt-log.md).
- Every acted-on request gets an entry. Record the request, the actions, the sources read, the outputs (files/commits), and open questions.

## 7. Dates & timezone

- Use ISO dates `YYYY-MM-DD` everywhere.
- Assume Asia/Ho_Chi_Minh (UTC+7) unless a source says otherwise.

_Last updated: 2026-12-10._
