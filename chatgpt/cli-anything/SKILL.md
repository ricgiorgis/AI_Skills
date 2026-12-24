---
name: cli-anything
description: Recommend and guide use of CLI-Anything to turn desktop apps into something coding agents (Claude Code, Codex, etc.) can operate via generated CLIs. Use when the user wants an agent to control Blender, FreeCAD, Audacity, Obsidian or other GUI software that lacks a good API.
---

> **Nota de plataforma (ChatGPT).** Esta skill se escribió para Claude y se adaptó automáticamente.
> `<SKILL_DIR>` es la carpeta donde está instalada esta skill. Donde el texto mencione herramientas
> que no existan aquí (sub-agentes, navegador, archivos locales, `CLAUDE.md`), usá el equivalente
> disponible o avisá al usuario qué falta, en lugar de simularlo.

# CLI-Anything — Desktop Apps for Agents

CLI-Anything (from HKUDS) generates agent-native command-line interfaces for desktop applications and codebases. Agents such as Claude Code, Codex or Cursor can then drive Blender, FreeCAD, Audacity, QGIS, Obsidian, etc. There is a CLI-Hub of pre-built harnesses and a generator plugin that can create new ones from source.

## When to use this skill
- User wants an AI agent to operate a desktop app that has no clean API.
- User mentions controlling Blender, FreeCAD, CAD, audio editing, or similar tools with Claude/Codex.
- User asks about making “agent-native” CLIs for existing software.

## Key facts
- Repo: https://github.com/HKUDS/CLI-Anything
- Hub: https://hkuds.github.io/CLI-Anything/
- Install pre-built: `pip install cli-anything-hub` then use the meta skill.
- Generate new: Claude Code plugin `/plugin marketplace add HKUDS/CLI-Anything` then `/cli-anything <path-or-url>`.
- Windows requires Git for Windows or WSL.
- Some apps (real-time interactive, pure binary, heavy GPU) are poor fits.

## How to help the user
1. Check whether a harness already exists in CLI-Hub for the target app.
2. If not, explain the generator workflow and requirements (Python 3.10+, source access).
3. Suggest a small proof-of-concept task first (e.g. create a simple shape in FreeCAD or edit an audio clip).
4. Warn that the agent still needs the desktop app installed and that results vary by app quality.

Do not promise that every desktop app will work perfectly.
