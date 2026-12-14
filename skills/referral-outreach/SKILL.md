---
name: referral-outreach
description: Use to find referral contacts at a company, send plain LinkedIn connection requests after approval, and draft or send the referral message from the user's template.
---

# Referral outreach

## Find existing connections (POCs)
LinkedIn people search: current company = target, network = 1st. Add a practice keyword (e.g. "ServiceNow") for big firms. Check recent activity on each profile's activity page; skip anyone inactive for 12+ months. Pick up to `outreach.pocs_per_company`, most senior and relevant first. Write them into Referral POCs with title and last-active note; Referral status = Not asked.

## Shortlist new connections
Same search with network = 2nd/3rd. Order: hiring-manager level in the matching practice, then likely teammates, then an in-country recruiter. Prefer people in the user's country and recently active. Post the list (name, title, location, link) and wait for approval.

## Send (only after the user approves in chat)
- Caps: `outreach.caps.per_day` and `per_rolling_week`, counted from the tracker. Space sends 20-40 s. Stop on any LinkedIn limit or restriction warning and tell the user.
- Profile > Connect (or More > Connect) > "Send without a note". Confirm "Pending". Skip anyone who requires an email address.
- Log in Referral POCs: "Connection requests sent <date> (no note), pending:" plus the names.

## Referral message (only when the user asks for a specific person)
Fill `my/referral-message.md` ([First Name], [Company Name], [Role Name]), attach the tailored resume for that opening, show the final text, and send only after the user's OK. Then set Referral status = Asked; update to Referred / Declined / No reply as the user reports.
