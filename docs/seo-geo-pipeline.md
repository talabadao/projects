# SEO/GEO Pipeline — how Pod D runs a project

Distilled from the team's pipeline template: **[artemisconsole/seo-geo-pipeline](https://github.com/artemisconsole/seo-geo-pipeline)** (see its `CLAUDE.md` + `docs/pipeline.md` for the authoritative version). This page is a summary so any tool connected to this hub understands the operating model.

## Operating model

- **Each client = its own private repo** `talabadao/seo-<slug>`, created from the pipeline template. Claude Code runs most of the analysis, planning, content, technical audit and reporting; a human reviews.
- This repo (`talabadao/projects`) is the **meta-hub**: the roster, context and prompt-logs across all projects. The per-client `seo-<slug>` repos hold the actual delivery work.
- **Masterfile** = a Google Sheet per client with 7 Plan tabs + a Masterfile tab. Deliverables live in Drive/Sheets/Docs; tasks in Asana; comms in Slack/Gmail.

## Approval gate (applies to every step)

> **PIC runs → SEN (Senior) reviews → AM/PM sends to client.**
> Claude **never** sends anything directly to the client. Claude writes to drafts or a Status pending review.

For Pod D: **Tín** is the Senior/Solutions Lead (SEN reviewer); **Phương/Mable** are PICs; **AM/PM** (e.g. Lan Anh, Jenn, Huy/Shaun) own the client relationship in Asana and send to client.

## Stages (P01 → P07)

| Stage | Name | Main output |
|---|---|---|
| Handover | Take over a project | Risk brief + catch-up questions |
| P01 | Onboarding | `config.yaml`, brand pack, missing-items list |
| P02 | Access & Tracking | SEO Assets tab; GA4 · GSC · GTM · GBP · CMS checks |
| P03 | Research & Strategy | Foundation tab + market/competitor report |
| P04a | Problem Patterns | Problem Pattern tab |
| P04b | Keywords & Prompts | Tracking tab (keywords 2 languages + AI prompts) |
| P04c | Content Plan | Content Plan tab (≥ 6 months) |
| P04d | Technical Baseline | Technical Baseline tab (5 layers) + Website Audit |
| P04e | Complete Plan | Offsite + Measurement tabs → **Plan complete** (SEN review) |
| **P04f** | **★ Quick Win & Win Strategy** | Quick wins ranked by **ICE** + strategy pillars + 30/60/90 order (SEN review) |
| P04→P05 | To Masterfile | Sync Plan → Masterfile |
| P05 | Execution | Technical · Content · On-page · Off-page/Local · Analytics/GEO |
| P06 | Monitor & Report | Health check (weekly), task planning → Asana, monthly/exec reports, diagnose, GEO visibility |
| P07 | Convert & Grow | CRO (booking/lead) · AI Conversion / GEO expand |

**Cross-cutting:** *Context Sync* (weekly, pulls Slack + Gmail + Calendar into project memory) and *UI/UX audit* support.

**P04f is the pivotal step:** the Plan says *what* to do; P04f says *what to do first for fast results* and *which strategy wins the project* (hit KPI, drive bookings/leads/revenue).

## How this maps to our hub

- A project's **pipeline stage** (where it is on P01→P07) is tracked in its `projects/<CODE>-<slug>/README.md`.
- Clients onboarded but with the plan just finished (e.g. HOP173, HOP175) sit at **end of P04f → entering P05 execution**.
- Clients with recurring monthly Asana status updates are in **P05–P06** (ongoing execution + monitoring).

_Last updated: 2026-12-10._
