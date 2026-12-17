# Prompt Log — Mumma's Hostel Cairns — WordPress CMS access lookup

- **Date:** 2026-12-17
- **Project:** HOP175 — Mumma's Hostel Cairns
- **Who asked:** Tín (tin@artemisdigital.com)

## Request (VI)
"mày có thể kiếm xem thông tin đăng nhập CMS Wordpress của dự án City Backpacker và Muma Hostel ở đâu không?"

## What I did / found
Searched project README, Drive folder, and the Onboarding Questions sheet for WordPress/CMS login.

**No stored username/password exists** in the repo, the project Drive folder, or the onboarding sheet. HOP's access model is **admin-invite**, not credential-sharing.

- CMS = **WordPress**. Site: https://www.mummascairns.com.au (login at `/wp-admin`).
- Onboarding sheet (SEO/GEO tab → "ACCESS TO ONLINE ANALYTICS → Which CMS") states access = add HOP's shared ops account as a WordPress **admin** (admin-invite model). Password for that shared account is held in HOP's own account/password store, NOT in project files.
- Slack context (2026-12-10): "website access received" — likely already granted.
- Client technical/approver contact for access: Max Gibson.

## Sources read
- `projects/HOP175-mummas-hostel-cairns/README.md`
- Drive folder `1buQNIHjobB2QdvdZTQZ8BB4IgjQeSOAd` (no access/login file present)
- Onboarding sheet `18Y7Fe5z2EjEuxOJ8awGbgv9O0DZfpeSi0hkUmOmIcB0` (tabs: SEO/GEO, Access Check)

## Open question for Tín
If the team keeps real per-site WP user/pass somewhere (password manager), it's outside this repo/Drive scope — confirm where that lives. No secrets were written to the repo.
