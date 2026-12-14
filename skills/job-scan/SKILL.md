---
name: job-scan
description: Use for the weekly (or on-demand) search for new openings that match the user's profile, scoring and adding them to the tracker.
---

# Job scan

1. Read `my/profile.yaml` and the current tracker (to skip duplicates and closed ones).
2. Search, last 7 days:
   - LinkedIn job search in the built-in browser: one query per role track, India/region geo. Read result pages as text; open promising postings one at a time (pace 2-3 s) to read the JD.
   - The web and job portals (company career sites, Naukri, foundit, Indeed, Wellfound) via web search. Prefer the employer's own page.
3. For each candidate posting: apply the gates, score fit (`docs/scoring.md`), rate the company (grade + one line).
4. Add rows at or above `targets.min_fit_score` as Wishlist with every tracker column filled; note location exceptions and gaps in Notes.
5. Re-sort by Fit score. Reply with a short summary: count added, top 3 and why, notable skips.

Never use LinkedIn's guest API or scrape in bulk; read pages the way a signed-in user would.
