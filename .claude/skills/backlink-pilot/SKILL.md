---
name: backlink-pilot
description: "Directory and resource-list listings for convenexevents.com (Callum): find, check, prepare and log submissions. Nathan approves before anything is submitted."
---

# Backlink Pilot (Convene X)

Adapted from [s87343472/backlink-pilot](https://github.com/s87343472/backlink-pilot) v3
(commit 699d7a5, MIT, see `LICENSE`). The original is written for indie software products
and lets the agent submit on its own. This version does not.

Owner: Callum. Freya reviews, then Nathan signs off.

## Rules that override the original

1. **Nothing is submitted without Nathan's sign-off.** That covers forms, sign-ups, account
   creation, email verification links, resubmissions and pull requests to GitHub lists.
2. **No paid listings, reciprocal links, required or optional badges, or upvote-for-credits.**
   Skip the site and record why. No `/links` swap page.
3. **Relevant sites only:** UK business directories, B2B event listings, industry association
   and venue resource lists. Skip AI and software tool directories.
4. **At most 4 submissions a day**, and no bulk runs.
5. **No ranking or traffic promises.**
6. No passwords, cookies, verify tokens or filled ledgers in git.

## Before you start

- Read `brand-brief.md`. All listing copy follows it: no event counts, never
  "Convene X has delivered", proof belongs to the team "in previous roles".
- Ask Nathan to confirm the listing name, address, contact email, categories and logo.
  They must match the site's Terms and Privacy pages. Never guess them.

## Steps

1. **Research.** Find candidate sites. Check each is alive, relevant, free, and what it asks
   for in return. Deduplicate by domain.
2. **Log.** One row per site in the ledger, using the columns in `library.schema.csv`.
   Keep the filled ledger in a Google Sheet, not in this repo.
3. **Prepare.** For the best 2 to 4, write the exact field-by-field copy and list the images used.
4. **Review.** Felix checks the copy, Freya signs off, Nathan approves.
5. **Submit** only the approved entries, unchanged. Stop at any captcha or 2FA and hand over.
6. **Follow up.** Report verification emails, rejections and DNS or meta-tag requests to Nathan.
   Update the ledger: submitted, pending, live, rejected or skipped, with the reason.
7. **Report** counts and skip reasons, and add a row to the Convene X Agent Jobs sheet.
