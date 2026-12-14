---
name: daily-check
description: Use for the daily scheduled run - move closed postings to the Closed tab and post a connection shortlist for approval.
---

# Daily check

## Part 1: closed postings
For each Applications row with Status Wishlist or Applied, open the Job link (LinkedIn via built-in browser, a few at a time, paced; others via web fetch). Closed = "No longer accepting applications", "position filled", "no longer available", "expired", or removed. Copy closed rows to the Closed sheet (Closed on in column C), then delete them from Applications. Rows at Recruiter screen, Interviewing or Offer stay. Unreachable links: leave and count as unchecked.

## Part 2: connection shortlist
Run `referral-outreach` in shortlist mode for open rows at or above `outreach.min_fit_for_outreach` that have no "Connection requests sent" entry, highest fit first, within the daily and rolling-week caps. Post ONE message with the shortlist and wait for the user's "send".

## Reply rules
Post only if rows moved, a row was unchecked 3 days running, a shortlist needs approval, or LinkedIn showed a limit warning. Otherwise end quietly.
