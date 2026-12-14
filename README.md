# JobHunter

A Claude-powered job hunt. You describe who you are and what you want once; Claude then:

1. **Scans** job portals and the web for fresh openings that match your rules.
2. **Scores** each opening for fit (skills, experience, career alignment) and applies your gates (location, exclusions, company quality).
3. **Tailors** your resume per job description in your exact format, grounded in facts you have confirmed.
4. **Tracks** every opening, application, follow-up and referral in one sheet.
5. **Checks daily** for closed postings and moves them to a Closed tab.
6. **Builds referral outreach**: finds the right people at each company, sends plain connection requests (after your OK) within safe LinkedIn limits, and fills your referral template when you ask.

Nothing is submitted or sent without your approval.

## Quick start (no setup): the web page

**Not technical? Use the page: https://kushagrasingh772.github.io/jobhunter/**

1. **Answer 4 short steps**: about you, the roles and cities you want, what to skip, and your pasted resume (about 5 minutes).
2. **The page writes your "Setup" brief**: your profile, your resume, and the rules Claude should follow (score each job out of 100, never invent experience, keep a tracker, never send anything for you).
3. **Copy it, click "Open Claude" and paste it**, either into a Claude Project's instructions (best, so every chat remembers you) or as the first message of a new chat.
4. **Then just chat.** Send the ready-made messages from the page ("Find jobs", "Check a job", "Tailor resume", "Ask for a referral", "Weekly check-in") or paste any job link. Claude searches, scores, tailors your resume and keeps your tracker table.

Good to know:
- Nothing you type on the page is uploaded. There is no server; answers stay in your browser so you can come back and edit them.
- You need a Claude account. Turn on **web search** in Claude so it can find new openings; without it, Claude can still check jobs you paste in.
- The page version doesn't run on its own: there are no scheduled daily checks, weekly scans or LinkedIn automation. Send the "Weekly check-in" message yourself. For the automated version, use the full setup below.

Source: [`docs/index.html`](docs/index.html).

---

## Full version (automated)

Everything below sets up the automated version: scheduled scans, daily checks, LaTeX resume tailoring and LinkedIn outreach.

## Prerequisites

| Need | Why | Notes |
|---|---|---|
| Claude (Claude app projects or Claude Code) | Runs the skills and scheduled tasks | Scheduled tasks need an account that supports them |
| Claude desktop app with the built-in browser, signed in to LinkedIn | Job search, people search, connection requests | LinkedIn rate-limits bulk fetches; the skills pace themselves |
| TeX Live (`texlive-latex-base`, `-recommended`, `-extra`, `texlive-fonts-recommended`, `lmodern`) | Building LaTeX resumes | Only if your resume is LaTeX |
| A tracker | Where everything is logged | Claude Sheet (default), Google Sheet, or the CSV in `tracker/` |
| Optional: GitHub | Versioning this setup | Keep personal data in `my/` (git-ignored) |

## Inputs you provide

Copy `config/profile.example.yaml` to `my/profile.yaml` and fill it in. Put your private files in `my/`:

| Input | File | Used for |
|---|---|---|
| Profile and search rules | `my/profile.yaml` | Every skill |
| Resume source (LaTeX or DOCX) | `my/resume.tex` | Tailoring; formatting is never changed |
| Candidate facts | `my/candidate-profile.md` (from `templates/candidate-profile.example.md`) | Grounding: what you can and cannot claim |
| Referral message | `my/referral-message.md` (from `templates/referral-message.md`) | Outreach |

What `profile.yaml` covers:
1. **Targets**: role tracks, experience band, minimum fit score, salary floor (optional).
2. **Locations**: preferred cities, remote OK, and an exception rule (e.g. other cities only if highly relevant or highly paid).
3. **Company filters**: must-include groups (Fortune 500, Big 4, GCCs), exclusions (staffing agencies, early startups, role types you avoid), minimum company rating.
4. **Tailoring latitude**: `strict` (reorder and reword only) or `essence` (rewrite, add or drop bullets close to real experience; never change employers, titles, dates, certs or metrics; only tools you have touched).
5. **Outreach**: connections per company, minimum fit for outreach, daily and weekly caps, approve-before-send.
6. **Schedule**: time zone, daily check time, weekly search day and time.
7. **Tracker**: type and link.

## Setup

1. Fill `my/profile.yaml`, `my/candidate-profile.md`, `my/resume.tex`, `my/referral-message.md`.
2. Create the tracker with the columns in `tracker/columns.md` (or import `tracker/tracker.example.csv`).
3. Install the skills in `skills/` into Claude (each folder is one skill).
4. Create two scheduled tasks using the prompts in `docs/scheduled-tasks.md`: the **weekly scan** and the **daily check**.
5. Send Claude a job link or JD any time to run `job-apply`.

## Daily flow

| When | What happens | You do |
|---|---|---|
| Weekly (default Mon morning) | `job-scan` adds scored Wishlist rows | Skim the summary |
| Daily (default ~11 AM) | `daily-check` moves closed postings, posts a connection shortlist | Reply "send" or edit the list |
| Any time | Send a job link: fit score, tailored resume, tracker row | Review, apply, say "applied" |
| After applying | Status = Applied, follow-up in 7 days | Ask for a referral message when a connection accepts |

## Safety rules built in

- Resume claims must trace to `candidate-profile.md`; gaps are asked, not guessed.
- No application, message or connection request is sent without your explicit OK.
- LinkedIn caps: default 20 requests/day, 80 per rolling 7 days, stop on any warning.
- Personal data stays in `my/`, which git ignores.

## Repo layout

```
config/profile.example.yaml     all user inputs, documented
skills/job-apply/               score a job, tailor resume, review, log
skills/job-scan/                find and score new openings
skills/daily-check/             closed postings + connection shortlist
skills/referral-outreach/       find POCs, send requests, fill referral template
templates/                      resume skeleton, candidate profile, referral message
tracker/                        column schema and example CSV
docs/                           scoring rubric, scheduled-task prompts
my/                             YOUR private data (git-ignored)
```

Credits: the fit-scoring and drafter/reviewer pattern is adapted from the MIT-licensed [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) project.
