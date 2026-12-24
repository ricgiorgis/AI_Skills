---
name: sherlock
description: Guide ethical use of Sherlock to search for a username across 400+ websites and social networks. Use when the user wants to check their own digital footprint, do authorized OSINT, or verify whether a handle is taken on many platforms.
---

# Sherlock — Username Search

Sherlock is a classic open-source (MIT) OSINT tool that checks whether a given username exists on 400+ websites. It constructs the expected profile URL for each site and inspects the HTTP response according to a maintained rule set. It does not log in or scrape private data.

## When to use this skill
- User wants to see where a specific username is registered (their own, a public figure’s, or an authorized investigation).
- User asks for a free alternative to paid username-search services.
- User mentions Sherlock or “find all accounts for this handle”.

## Key facts
- Repo: https://github.com/sherlock-project/sherlock
- Install: `pipx install sherlock-project` or via package managers.
- Usage: `sherlock username` (optional `--site`, `--timeout`, output to file/CSV).
- Results can contain false positives; always verify manually.
- Respect site terms of service and rate limits. Do not use for harassment or unauthorized surveillance.

## How to help the user
1. Confirm the use case is legitimate (own accounts, public research, authorized investigation).
2. Point to the official install method and basic usage.
3. Explain that “found” means the HTTP check matched the site’s rule, not that the profile is definitely real or active.
4. Recommend limiting the site list or using timeouts for faster runs.
5. Suggest exporting results and manually confirming the important hits.

Refuse to help with doxxing, stalking or any unauthorized personal data collection.
