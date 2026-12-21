---
name: thai-translate
description: "Translates English hospitality/marketing content into natural, publish-ready Thai for Artemis/HOP clients (hotels, resorts, F&B). Use this skill whenever a user asks to translate, localize, or produce a Thai version of an article, blog post, landing page, GBP post, FAQ, or meta title/description — e.g. 'translate this to Thai', 'dịch bài này sang tiếng Thái', 'làm bản Thai cho bài X', 'localize for the Thai site'. It runs a fixed workflow (prep → translate by meaning → lint → check-source → optional compare), applies each client's brand guidelines and the shared Thai style learnings, and reads/writes the GitHub repo talabadao/thai-translate where brand context and finished translations live. Claude produces DRAFTS pending review — it never sends to a client."
---

# Thai Translation Skill (thai-translate)

## Overview

Produces natural, **publish-ready Thai** from English source copy for Artemis Digital / Heads On Pillows hospitality clients. The goal is Thai that reads like it was written by a Thai marketer — **not** literal, translationese Thai. Claude outputs **drafts pending review** (native Thai reviewer → SEN/Tín → AM → client). Claude never sends to a client directly.

Always run the four core steps in order, add a fifth for long/external pieces:

1. **prep** — gather context (source + client brand guidelines + style learnings + term policy).
2. **translate by meaning** — render the *idea* in natural Thai, not the words.
3. **lint** — self-check against the style rules below.
4. **check-source** — verify every number, date, price, name, link and disclaimer against the English source (0 errors / 0 warnings target).
5. **compare** *(long or externally-facing pieces only)* — one refinement pass diffing draft vs source for tone + omissions.

---

## GitHub repo — context in, translations out

All translation context and finished Thai files live in a dedicated GitHub repo, **separate** from `talabadao/projects`:

- **Repo:** `talabadao/thai-translate` — https://github.com/talabadao/thai-translate

Structure:

```
projects/
  README.md                         # client index + how-to
  <client-slug>/
    brand-guidelines.md             # voice, tone-by-type, off-limits, official Thai names, disclaimers
    <client>-...source.pdf          # source brand doc, where provided (verify Thai spelling against it)
    translations/
      README.md                     # per-client translation index + term policy applied
      STYLE-LEARNINGS.md            # native-proofreader learnings — READ THIS FIRST
      <article-slug>.th.md          # finished Thai translation (one file per piece)
```

How to use the repo in this skill:

1. **Before translating**, read, from the client's folder in that repo:
   - `translations/STYLE-LEARNINGS.md` — the native Thai proofreader's distilled rules (glossary, anti-translationese, heading/FAQ patterns). Apply as the default.
   - `brand-guidelines.md` — voice, **tone calibration by content type**, language/style rules, off-limit topics, required disclaimers, and (for The Sukosol) the **Official Names (English / Thai)** table.
2. **Write** each finished translation to `projects/<client-slug>/translations/<article-slug>.th.md` and update that folder's `README.md` index.
3. **Verified facts and official names in the repo override** the translator's own wording. For The Sukosol, Official Names Thai spelling must be used exactly and must not be re-translated — verify spacing/spelling against the included source PDF before publishing.
4. Clients currently in the repo: **Ad Lib Hotels** (`ad-lib-hotels/`), **The Sukosol** (`the-sukosol/`). For a new client, create a matching folder with its `brand-guidelines.md` first.

> Access note: this repo is separate from `talabadao/projects`. To read it in a session, attach it (`add_repo talabadao/thai-translate`); to commit translations back, it must be attached **with push access**. Translations are drafts pending a Thai reviewer — commit to a working branch / open for review per the normal governance gate, never straight to the client.

---

## Term policy (default)

**Keep in English:**
- Client brand + its own venues/programmes (e.g. Ad Lib Bangkok, Ad Lib Khon Kaen, Living Room, Kaen Ground, Food by Fire, Seasons 27; Ad Lib Member Rate, etc.).
- Major mall / landmark brands that Thai readers see in English (ICONSIAM, CentralWorld, Central Embassy, Gaysorn Village, One Bangkok, Siam Paragon, EM District).
- URL slugs (translate the content, keep slugs English unless the SEO team says otherwise).

**Translate to Thai:**
- Thai places, roads, stations, parks, landmarks (เพลินจิต, ราชประสงค์, ชิดลม, สุขุมวิท, อุทยานธรณีขอนแก่น …).
- Institutions (UNESCO → ยูเนสโก, MICHELIN Guide → มิชลินไกด์).

**Keep faithful to source:** numbers, dates, prices, booking/availability disclaimers, T&Cs. Mark internal links as `[ลิงก์ภายใน: …]`.

**Register:** warm, calm marketing Thai. Use **คุณ** for warmth in reader-facing lines; **no ครับ/ค่ะ** sentence particles in editorial body. Times in **24-hour Thai format** (e.g. 08.00 น.). Spell out months (พฤศจิกายน, ธันวาคม), don't abbreviate (พ.ย./ธ.ค.).

---

## Style rules (from STYLE-LEARNINGS — apply during translate + lint)

**Glossary (use the reader's real word, not the literal one):**
- countdown (event) → **เคานต์ดาวน์** in headings/FAQ/meta (นับถอยหลัง fine in running text)
- guide/this article → **บทความ** (not ไกด์ = a person)
- specialty coffee → **กาแฟสเปเชียลตี้**
- pet-friendly → **โรงแรมที่ให้นำสัตว์เลี้ยงเข้าพักได้**
- best rate → **ราคาที่ดีที่สุด** (keep ที่); nearest → **ใกล้ที่สุด** (don't clip ที่)
- terms & conditions apply → **เป็นไปตามข้อกำหนดและเงื่อนไข**
- subject to availability → **ขึ้นอยู่กับจำนวนห้องว่าง**; book direct → **จองโดยตรงกับโรงแรม**

**Kill translationese (biggest lesson):** translate the idea, not the metaphor. Don't personify "the city"; use people. Avoid absolute claims (เกือบหมด); prefer ลด over ตัด. If a literal rendering sounds odd in Thai, rewrite the meaning.

**Headings:** time-cue subheadings take a **colon + active verb** — `ช่วงบ่าย: จิบกาแฟ…`, `เที่ยงคืน: เลือกจุด…ที่ใช่`. Drop casual/argumentative tags.

**FAQ answers:** never open with a bare ใช่/เยอะ/แทบทุกอย่าง — **restate the question's subject first** (better for readers and AI-search snippets). Reword FAQ questions into natural search phrasing.

**Hedging:** add มัก to soft predictions (เต็มเร็ว → มักเต็มเร็ว); add เดือน/month to bare dates ("24 และ 25" → "24 และ 25 ธันวาคม"); put internal-link/section titles in quotes.

---

## Output format (per file)

Each `<slug>.th.md` should contain: Thai meta title + meta description, the translated body with Thai headings, Thai FAQ, disclaimers (faithful to source), and a short **reviewer notes / open items** block (anything a Thai native or the client must confirm — e.g. a brand's Thai name, royal titles/ราชาศัพท์, an organiser's official Thai theme wording, keyword/slug confirmation).

## Governance

- Draft-first. Nothing goes to the client from this skill; route through a Thai native reviewer → Tín (SEN) → AM → client.
- Never invent facts, Thai names, prices or dates. If unknown, flag in reviewer notes rather than guessing.
- Extend `STYLE-LEARNINGS.md` as more native proofreads come in.
