# Prompt Log — Add thai-translate skill (with GitHub repo reference)

- **Date:** 2026-12-21
- **Who asked:** Tín (tin@artemisdigital.com)
- **Scope:** repo-wide (skill in `.claude/skills/`) — core file edit, authorized by owner.

## Request (VI)
"Bổ sung GitHub sau vào Skill Translate Thai Language cho dự án https://github.com/talabadao/thai-translate/"
→ Clarified via AskUserQuestion: create the skill in the `talabadao/projects` repo (`.claude/skills/thai-translate/`), with a GitHub section pointing to the `talabadao/thai-translate` repo as the store for translations + brand guidelines + style learnings.

## What I did
- Investigated: `talabadao/thai-translate` repo contains only `projects/` (translations + brand-guidelines + STYLE-LEARNINGS for Ad Lib Hotels & The Sukosol). Its README referenced a `../skills/thai-translate/` folder that does NOT exist in the repo; the `projects` repo `.claude/skills/` had only `seo-outline` + `seo-article-writer`.
- Created `.claude/skills/thai-translate/SKILL.md` — EN→Thai translation skill matching the existing skill format. Includes:
  - Workflow: prep → translate by meaning → lint → check-source → (long/external) compare.
  - **GitHub section** linking `talabadao/thai-translate` as context-in / translations-out, with folder structure + output path convention (`projects/<client>/translations/<slug>.th.md`), and access note (attach with push to commit).
  - Term policy, anti-translationese + glossary + heading/FAQ rules distilled from the repo's STYLE-LEARNINGS.md.
  - Governance: draft-first, Thai native reviewer → Tín → AM → client; verify The Sukosol official Thai names against source PDF.

## Sources read
- `talabadao/thai-translate` (cloned read-only): `projects/README.md`, `ad-lib-hotels/translations/README.md`, `ad-lib-hotels/translations/STYLE-LEARNINGS.md`.
- `talabadao/projects` `.claude/skills/seo-outline/SKILL.md` (format reference).

## Files produced / commit
- `.claude/skills/thai-translate/SKILL.md` (new)

## Open items / offered next
- Optionally add a one-line entry for this skill to `docs/task-router.md` so it's discoverable in the dispatch flow (not done yet — awaiting Tín).
- The `talabadao/thai-translate` repo's own README still points to a `skills/thai-translate/` folder that doesn't exist there; if Tín also wants the skill mirrored into that repo, it needs push attach.
