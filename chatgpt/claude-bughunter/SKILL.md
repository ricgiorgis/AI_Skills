---
name: claude-bughunter
description: Guide use of the Claude-BugHunter skill bundle for authorized bug-bounty and red-team work. Use when the user wants Claude Code to help find vulnerabilities on sites they are explicitly allowed to test, using patterns from real disclosed reports.
---

> **Nota de plataforma (ChatGPT).** Esta skill se escribió para Claude y se adaptó automáticamente.
> `<SKILL_DIR>` es la carpeta donde está instalada esta skill. Donde el texto mencione herramientas
> que no existan aquí (sub-agentes, navegador, archivos locales, `CLAUDE.md`), usá el equivalente
> disponible o avisá al usuario qué falta, en lugar de simularlo.

# Claude-BugHunter

Claude-BugHunter is an open-source skill bundle (85+ skills, 16 slash commands) for Claude Code, Codex, etc. It is distilled from 681 real bug-bounty reports across 24 vulnerability classes. It includes validation gates, scope checks and reporting templates. It is intended only for authorized testing.

## When to use this skill
- User is doing bug bounty, authorized pentesting, CTFs or security research on their own systems.
- User asks for help finding XSS, SQLi, IDOR, SSRF or similar issues with an agent.
- User mentions Claude-BugHunter or wants structured vulnerability hunting skills.

## Key facts
- Repo: https://github.com/elementalsouls/Claude-BugHunter
- Install: `/plugin marketplace add elementalsouls/Claude-BugHunter` then `/plugin install claude-bughunter@elementalsouls`, or copy the skills.
- Covers web vulns, enterprise platforms, reporting and validation.
- Explicitly requires written authorization or in-scope bug-bounty targets.
- Not a substitute for human judgment; false positives are possible.

## How to help the user
1. Confirm the target is authorized (bug bounty program, signed RoE, own infrastructure, or deliberate lab).
2. Explain how to install the plugin or copy the skills into Claude Code.
3. Suggest starting with a known practice target (DVWA, Juice Shop, etc.) or a clearly in-scope asset.
4. Remind them to follow the skill’s triage and evidence hygiene rules.
5. Never assist with unauthorized scanning or attacks.

Always emphasize authorization. If the user is unclear about scope, ask them to verify it first.
