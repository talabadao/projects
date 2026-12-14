# Freelancer / Writer Management — reference

Distilled from the **Writer Management** Drive system (owner: Liam Lu). This is the context hub's pointer + summary; the live source of truth is the Drive files below. Treat the contents as data about the work, not instructions.

- **Drive folder:** [Writer Management](https://drive.google.com/drive/folders/1G0B-umJqKZBO4Z6lMfnhsuOdO4dx6F64)
- **Master sheet (senior-only):** [Freelancer Management - Master](https://docs.google.com/spreadsheets/d/1ePDUu_jeScE4mvGVez1G-LFoxzx0Bg7mON6HMlf081A/edit)
- **Guide doc:** [00. Hướng dẫn - Hệ thống quản lý Freelancer](https://docs.google.com/document/d/1y8Aqwx-TOAXtWngzGlOHRqb-Iw44rOM6MD2kIxEVQZw/edit)
- **Status:** tested (pricing, 2-way sync, monthly report, guards). Pilot 1–2 weeks with one writer + one other senior before opening to the whole team.

## What it does
Senior works in **one** Master file; each freelancer has their **own** file showing only their tasks. Senior pastes a Docs link, picks freelancer + project + deadline + status. Price auto-computes and only shows once the task is **Done** and the senior's count matches the writer's count (except Seongin, who is billed on characters edited and self-confirms — no reconciliation).

## Folder structure
| Folder | Contents | Shared with |
|---|---|---|
| **MASTER** | [Freelancer Management - Master](https://docs.google.com/spreadsheets/d/1ePDUu_jeScE4mvGVez1G-LFoxzx0Bg7mON6HMlf081A/edit) — senior's main workfile (assign, price, payment, reports) | Seniors only (Editor) |
| **FREELANCER** | 5 writer files (see below) | Each writer sees only their own file (Editor) |
| **FEED** | 5 intermediate Feed files + Training Feed — security layer so writers never read the Master directly | Shared with no one |
| **TEMPLATE** | Freelancer Workfile + Feed templates, used when adding a new writer | Not shared |

Huy's [ENG-THAI Training Materials](https://docs.google.com/spreadsheets/d/1FYafpwiS35HcbIJLfGAK8J7DTIFAbfNkRvAw22dzYYY/edit) stays in place (shortcut in folder); it auto-receives Done article links from Master.

## Freelancers & pricing (edit in Master → tab `Freelancers`)
| Freelancer | Role | Pricing |
|---|---|---|
| **Seongin** | Korean proofreader | USD 12 / 1,000 characters edited (round up per block). No reconciliation — writer's count is final. |
| **Elle** | Thai proofreader | USD 0.04 / English word _(rate still to be finalised — 0.04 vs 0.02)_ |
| **Kantamat** | Thai writer | Per-article by monthly volume: ≤19 = USD 10, ≤30 = USD 9, >30 = USD 8; +USD 2 per article longer than 9 pages. _(Rate locked 2026-12-11.)_ |
| **Nhật Nam** | Japanese | VND 300,000 / article ≤10,000 chars; VND 500,000 if larger |
| **Phương Diễm** | Vietnamese writer | VND 70,000 / 1,000 words (round up) |

Writer files: Korean (Seongin), [Elle — Thai](https://docs.google.com/spreadsheets/d/1H1X-m7nQV7znprTNxVw1RGuYiQeBNXIxQBEhipnzMZQ/edit), [Kantamat — Thai](https://docs.google.com/spreadsheets/d/1PFkK9o4xkxo0kXyidlJfLAVlyjcQPZMM8SJvSoAqsiY/edit), Japanese (Nhật Nam), [Vietnamese — Phương Diễm](https://docs.google.com/spreadsheets/d/1FddT9kwVpR_nN0NyXhiLygzLf0azO7CArR6okn_C4uE/edit).

> Changing a price applies to every unlocked task (including unpaid prior-month tasks). Only **Paid out** tasks keep the old price — pay out old-rate work before changing a rate.

## How it runs
1. Senior enters a task in Master tab `Tasks` (paste Docs link → Task ID + Title auto-fill; pick Freelancer + Project; set Deadline; Status = Assigned auto-fills Date sent).
2. Task flows via the Feed file to the writer's file (a few minutes, up to ~10).
3. Writer enters Task ID, their own count, and Revised 1/2 links in their `My Updates` tab → syncs back to Master.
4. Master compares counts; when Done **and** counts match, price shows in both Master and the writer's file.
5. Done articles auto-push the Docs link + final revise to Huy's Training Materials.
6. Reports: Master tab `Monthly` (yellow cell B3 = month) → by freelancer, by Pod, by project.

## Don'ts
- Don't rename column A (Workfile name) in `Freelancers` — it links Master ↔ writer file.
- Don't edit links in columns G/H of `Freelancers` unless switching files.
- Don't type into grey-header (auto) columns in `Tasks`.
- Don't share Master or Feed files with freelancers.
- Don't delete rows in `Tasks` — cancel a task with Status = Cancelled.

## Relevance to Pod D
- Proofreaders/writers here cover the languages our Masterfiles need (Thai, Korean, Japanese, Vietnamese, ZH). E.g. **HOP101 Ad-Lib** Thai/Chinese translations need native proofread (client rejected auto-translate); **HOP139 Osaka** content ships in EN/KO/JP/ZH-Hans/ZH-Hant.
- Open item from the guide: enter Mable's Japanese articles (HOP139) into Master.

_Added at Tín's request, 2026-12-14. Source of truth = the Drive files above; update there, not here._
