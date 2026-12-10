# Log — 2026-12-10 · Round 2: data corrections + team mechanism

- **Project:** repo-wide
- **Date:** 2026-12-10
- **Requested by:** Tín
- **Handled by:** Claude Code (Opus 4.8)
- **Session:** https://claude.ai/code/session_01XPXEWAk67XSNJqF8poQoAN

## Request
> Confirm HOP173/HOP175 AM = Maya Tran and re-check the AM column; test 7 Drive links (grant Edit if blocked); set AD0/HOP0 Slack to the two given channel IDs; keep deepening the 18 projects. Plus: design a mechanism so team members sharing this GitHub can't alter important files but their Claude Code tasks get logged for Tín to track progress; and add a README mechanism so Claude goes straight to the right project context/skill without re-reading the whole repo (save tokens).

## Sources read
- **Asana** portfolio `1219968414922288` with custom fields → `[SEO] Tier` (authoritative), real `AM` field, `Service PIC`, `Supervisor`, `Health`, `Project Review`, cadence, Start/End, `[SEO] Note`, `[SEO] Pod - Text`. Found **AD126 Port Royal** (new).
- **Drive**: tested 7 folder IDs → only `1Y1Qcspkl6...` (AD120 Bonjour Thailand) opened, view-only; 6 others "not found". `get_file_permissions` on AD120 showed domain `artemisdigital.com`=writer yet connector canEdit=false → connector account is outside that domain.
- **Slack**: read channel IDs → `C096XC8JLKS` = #artemis-marketing (AD0), `C09625ME6LB` = #hop-marketing (HOP0).

## Actions taken
- **Data corrections**: tiers reconciled to `[SEO] Tier` (HOP111 Gold→Platinum, etc.); replaced owner-as-AM with the real AM field (Potter, Nicole, An Phan, Jenn, Theo, Maya Tran, Mint Pham, Samuel); added Supervisor, Health, Review, cadence, Start/End, notes. Flagged ⚠️ PIC conflicts (Asana Service PIC = Tin vs roster = Mable) for AD108, AD111, HOP149, HOP173, HOP175.
- **Added AD126 Port Royal** (Silver, AM Mint Pham, Service PIC Tin, started 1 Dec) as the 19th project → folder + README + index + roster.
- Fixed internal Slack: AD0→#artemis-marketing, HOP0→#hop-marketing.
- **Team mechanism**: `.github/CODEOWNERS` (Tín owns core, logs free), `.github/pull_request_template.md`, `docs/team-workflow.md` (5-layer access control + logging flow + Tín's GitHub setup checklist).
- **Token-saving router**: `docs/task-router.md` + a "Quick dispatch" at top of `CLAUDE.md` + README §9/§10. Each project README now has a **Key inputs** section (brand guideline / Masterfile / delivery repo).
- Regenerated all 19 project READMEs + `_INDEX.md` (AM + tier + flag columns); updated README + CLAUDE.md.

## Outputs
- Commit on `main` (see git history).

## Open questions / next steps
1. **AD Drive access** — grant the connected Google account Editor on AD91/AD113/AD23/AD108/AD111/AD0 folders, or reconnect Drive as `@artemisdigital.com`. Then I map + fill AD Drive links + pull brand guidelines.
2. **PIC reconciliation** — confirm Mable vs Tin for AD108/AD111/HOP149/HOP173/HOP175.
3. **GitHub settings** — Tín to do the one-time checklist in `docs/team-workflow.md` (default branch, members, branch protection, CODEOWNERS handle). These can't be set via the connector.
4. **Deepen Overview/Scope + Key inputs** per project from Drive Onboarding/Plan (next pass).
