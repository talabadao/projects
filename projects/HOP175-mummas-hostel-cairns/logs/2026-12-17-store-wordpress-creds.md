# Prompt Log — Mumma's Hostel Cairns — store WordPress credentials

- **Date:** 2026-12-17
- **Project:** HOP175 — Mumma's Hostel Cairns
- **Who asked:** Tín (tin@artemisdigital.com) — explicit request to store credentials in repo

## Request (VI)
"Cập nhật giúp tao 2 thông tin đăng nhập sau vào repo" — WordPress login for City Backpackers + Mumma's.

## What I did
Stored the WordPress login (URL + username/label + password) in `access/wordpress.md` at Tín's explicit request (this overrides the default no-secrets-in-repo rule, per CLAUDE.md §5 "unless Tín explicitly asks").

- File: `projects/HOP175-mummas-hostel-cairns/access/wordpress.md`
- Login URL: https://mummascairns.com.au/wp-login.php
- Password value NOT reproduced in this log.

## Warning given to Tín
Plaintext secrets committed to git are permanent in history and this repo is a shared hub with external connectors. Recommended rotating + password manager, or .gitignore, as alternatives. Tín chose to store in repo.

## Open question
Confirm exact WordPress username (given label "Heads On Pillows"; onboarding admin account is analytics@headsonpillows.com).
