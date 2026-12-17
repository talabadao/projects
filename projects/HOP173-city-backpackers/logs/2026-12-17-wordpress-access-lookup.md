# Prompt Log — City Backpackers — WordPress CMS access lookup

- **Date:** 2026-12-17
- **Project:** HOP173 — City Backpackers
- **Who asked:** Tín (tin@artemisdigital.com)

## Request (VI)
"mày có thể kiếm xem thông tin đăng nhập CMS Wordpress của dự án City Backpacker và Muma Hostel ở đâu không?"

## What I did / found
Searched project README, Drive folder, and the Onboarding Questions sheet for WordPress/CMS login.

**No stored username/password exists** in the repo, the project Drive folder, or the onboarding sheet. HOP's access model is **admin-invite**, not credential-sharing.

- CMS = **WordPress**. Site: https://www.citybackpackershq.com (login at `/wp-admin`).
- Onboarding sheet (SEO/GEO tab → "ACCESS TO ONLINE ANALYTICS → Which CMS") states access = add HOP's shared ops account as a WordPress **admin** (admin-invite model). Password for that shared account is held in HOP's own account/password store, NOT in project files.
- Onboarding "Access Check" tab: CMS row unconfirmed (FALSE); but Slack context (2026-12-10) notes "CMS ok" — likely already granted.
- Client technical/approver contact for access: Emir Soydemir.

## Sources read
- `projects/HOP173-city-backpackers/README.md`
- Drive folder `1HdaWUJt6rhn5upk5-0aqLLQU4lniTUZB` (no access/login file present)
- Onboarding sheet `1NIYmRVlv7ugoQcsi1b_xGBGI7gVBgHc2dZhNqhRuk3A` (tabs: SEO/GEO, Access Check)

## Open question for Tín
If the team keeps real per-site WP user/pass somewhere (password manager), it's outside this repo/Drive scope — confirm where that lives. No secrets were written to the repo.
