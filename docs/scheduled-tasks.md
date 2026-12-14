# Scheduled task prompts

Create these two scheduled tasks in your Claude project. Adjust times from profile.yaml.

## Weekly scan (e.g. Monday 7:42 AM local)
Run the job-scan skill: search LinkedIn (built-in browser) and the web/job portals for openings posted in the last 7 days that match my/profile.yaml. Apply the gates, score fit, rate the company, skip anything already in the tracker, add qualifying rows as Wishlist, re-sort by fit, and reply with a short summary (top 3 and why).

## Daily check (e.g. 10:46 AM local)
Run the daily-check skill: (1) check every Wishlist/Applied posting and move closed ones to the Closed sheet; (2) build a connection shortlist for open rows at or above outreach.min_fit_for_outreach that have no requests sent yet, within the daily and weekly caps, and post it for approval. Send only after the user replies "send". Post only when something changed or needs approval.
