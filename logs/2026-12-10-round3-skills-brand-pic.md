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

---

## Follow-up 2 (same day) — AD deep-dig + Masterfiles mapped

**Asked by:** Tín — "đào tiếp" + GitHub username = `talabadao`.

**Done:**
1. **CODEOWNERS activated** — set owner to `@talabadao` (replaced the placeholder); rewrote the activation comment to point at team-workflow step 4.
2. **Masterfiles mapped** for 12 client projects + the agency AD masterfile (found via a single Drive name-search for `Masterfile` sheets):
   - AD91 Capital World · AD113 WeWine · AD108 APS Cambodia · AD111 AllyOps · AD120 Bonjour Thailand
   - HOP101 Ad-Lib · HOP111 Pullman PQ · HOP98 Alpine · HOP167 Sukosol · HOP117 I'Msignia · HOP139 IC Osaka · HOP149 HIR Bali Nusa Dua
   - AD0 internal → **(AD) SEO/GEO Masterfile - Artemis Digital** `1w7uDjW9ZEnvH7KcRphYJNCMpezG1axkCMP0xtrl1AKw`
   - Each project README `Key inputs → Masterfile` now links the real sheet.
3. **README §7** now lists the two agency masterfiles (HOP `[All Clients]`, AD Artemis Digital) and fixes the Asana portfolio + Drive source links.
4. **Port Royal** (AD126, new): added its SEO/GEO On-Boarding Questions sheet as a key input.

**Still TBD (no Masterfile found by name):** HOP145 Jackalope, AD23 K Partners, AD126 Port Royal, HOP173 City Backpackers, HOP175 Mumma's, HOP0 — new projects likely still on the SEO/GEO Plan sheet; their README Masterfile note was clarified accordingly.

**Key Drive IDs captured this pass:**
- (AD) agency masterfile: `1w7uDjW9ZEnvH7KcRphYJNCMpezG1axkCMP0xtrl1AKw`
- WeWine Content Playbook `1UiLj960vEnKa33eV3dPLqkItGd69qZQjC7yZpliJ4_g`; WeWine Onboarding `1vKQ4ZzO5m7Fv5EKQ11Y2__4THRnKQkqxk_KfS4Ot4W8`
- APS Cambodia SEO//GEO folder `1oDzo3nqKrTO7YzflNkTC59FR2RTshFp7`; AllyOps SEO//GEO 2026 folder `1DNkKCO58lIej3CZqtyHxy1E6eV3B2dW1`

---

## Follow-up 3 (same day) — AD Overviews, Slack context, cloned Masterfiles

Pulled real Overviews for AD113 WeWine, AD108 APS Cambodia, AD111 AllyOps, AD23 K Partners,
AD126 Port Royal, HOP173 City Backpackers, HOP175 Mumma's, HOP145 Jackalope (from Onboarding + Slack).

Slack read for context: #k-partners, #aps-cambodia, #port-royal.
- K Partners (AD23): branding + website rebuild; status flipped to On-hold (client rebrand elsewhere).
- APS Cambodia (AD108): Phnom Penh real estate; status flipped to At-risk (budget review); GTM drop-outs noted.
- Port Royal (AD126): new SEO/GEO client; status to onboarding/kickoff.

Cloned Masterfiles via copy_file from each project's SEO/GEO Plan:
- City Backpackers -> 1DI28mf6iH_CD7J-Jpyvwa6WzbvUYdXTX1cs4W7jTv4Y
- Mumma's Hostel Cairns -> 1BSfRMmYrcSBT1hxKXe6zP_08e-Qg0qUb4f0jMAYAytw
- Jackalope already had one (1vRje3gKLehLspr2NKvANFaPc8IWpfh5VFdit-7Vm1w8); Port Royal has no Plan yet.

Added SEO/GEO key-input links (excluded Creative/Ads/PPC). CODEOWNERS @talabadao confirmed (Tin's personal user).
