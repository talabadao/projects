# Log — 2026-12-10 · Round 3: skills, brand guidelines, PIC resolved

- **Project:** repo-wide (+ AD91, HOP98, HOP111)
- **Date:** 2026-12-10
- **Requested by:** Tín
- **Handled by:** Claude Code (Opus 4.8)
- **Session:** https://claude.ai/code/session_01XPXEWAk67XSNJqF8poQoAN

## Request
> (1) Re-check Drive after reconnecting a new Google account. (2) PIC conflict answer: Mable = delivery PIC, Tín = Supervisor. (3) Step 1 (default branch) done — guide steps 2→6 in detail. (4) Brand guidelines aren't in Drive; pasted into chat for AD91 / HOP98 / HOP111 + 2 content skills. Will add more skills/process over time.

## Sources read
- 2 skill files (zips): `seo-article-writer`, `seo-outline` → extracted SKILL.md each.
- 3 brand guidelines (chat uploads): Capital World Group (AD91), Alpine Country Holidays (HOP98), Pullman Phu Quoc (HOP111).
- Drive re-check: 6 AD folder IDs still *not found* with the new account; name search for AD folders still empty.

## Actions taken
- **Skills installed** → `.claude/skills/seo-outline/SKILL.md`, `.claude/skills/seo-article-writer/SKILL.md` (auto-available when the repo is attached in Claude Code).
- **Brand guidelines stored in-repo** → `projects/AD91-.../brand/brand-guidelines.md`, `projects/HOP98-.../brand/...`, `projects/HOP111-.../brand/...`; project READMEs now link them in **Key inputs** and have a real **Overview**.
- **PIC resolved** for AD108, AD111, HOP149, HOP173, HOP175 → PIC = **Mable** (delivery), Supervisor = **Tín**; ⚠️ flags removed; note added explaining Asana's *Service PIC = Tin* = supervisory role.
- **CODEOWNERS** extended to own `.claude/` and `projects/**/brand/`.
- **team-workflow.md** setup checklist expanded into detailed steps 2–6 (CODEOWNERS handle, add members as Write, `protect-main` ruleset with Code-Owner review + bypass, allow auto-merge, verification, optional file-path lock).
- Updated README (PIC resolved, Drive note, skills/brand locations) + task-router (installed skills).

## Outputs
- Commit on `main`.

## Open questions / next steps
1. **AD Drive** still blocked — share the AD folders with the connected Google account, or send fresh links (not blocking content now that brand guidelines are in-repo).
2. Tín to run **GitHub steps 2–6** (`docs/team-workflow.md`).
3. Brand guidelines + content skills ready for **AD91, HOP98, HOP111** — can run `/seo-outline` → `/seo-article-writer` on these. More brand guidelines to come for other projects.

---

## Follow-up (same day) — Drive access re-check ✅

**Asked by:** Tín — "kiểm tra lại thử đã vô được các file drive chưa".

**Result:** After the new Google account was reconnected in the connector, Drive access is now **working**:
- Master HOP folder `3. CLIENTS` = `1MlVGpfwiva48gti68qQJZTITZj162qeO` ✅
- Agency masterfile sheet `[All Clients]` = `11KsPH95zeYyMakONOXCLrjv6XAJzXNaZ9_wNwAViihQ` (inside CLIENTS)
- All AD project folders reachable (shared 2026-12-10):
  - AD91 Capital World Group = `1UghA07oDdnUyctWklfHMkFYc8E30zfpz`
  - AD113 WeWine = `1rsFHyVfF3hSPsE8f4EjPD0i8YiLnAnLL`
  - AD23 K Partners = `1DJ1T2NmLqqkaSaTMK6JUR_o3yKwFWISk`
  - AD108 APS Cambodia = `1inTOQFCkG_DhLP_eViRXbmzcwT94YT5r`
  - AD111 AllyOps = `1_7rs78IVxcrc4uEBAMNii5Xq02AZp4AF`
  - AD126 Port Royal = `1167bHhjf1ljwuePFcCh3zR-3r4VQVy1Q`
  - AD/HOP0 Internal = `1uM7I9bS10tD0WzGtL584zkr0KelhGidj`
- Only the stale Round-1 link `1ZFdR9MOLN8OzqpElo1t46GcfeK8sqBB9` still returns *not found* (obsolete — ignore).

**Done:** Filled the real Drive folder links into the 6 AD project READMEs + AD0; updated README §7 Drive note to "resolved"; embedded the IDs into the generator (`enrich3.py`).

**Open:** per-project Masterfile sheet IDs still `_TBD_` (need to open each folder) — pull on next pass if wanted.
