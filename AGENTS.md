---
name: Agent Entry File
description: Entry point for AI agents working in LXAgents-Skills/agentic. Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-04
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`.

This repository is `LXAgents-Skills/agentic`. Its product is the Claude Code plugin `lxagents-agentic`, which is also its own one-plugin marketplace. The plugin ships five Agent Skills for fully autonomous, agentic runs, plus the `auto` index skill, one folder each under `skills/`. There is no server and no build step.

## Tech Stack

- Markdown skills (`skills/*/SKILL.md`) with YAML frontmatter, read by Claude Code and other Agent Skills clients.
- JSON plugin manifests in `.claude-plugin/`.
- Bash validator `scripts/validate.sh` (uses `python3` or `node` to parse JSON).

## Repository Map

| Path | Purpose |
|------|---------|
| `skills/{skill-name}/SKILL.md` | The product: one skill per folder (`workspace`, `state-manager`, `decision-maker`, `self-corrector`, `auto-merger`), plus `auto`, the index of every skill printed at session start |
| `.claude-plugin/plugin.json` | Plugin manifest; the only place the version is written |
| `.claude-plugin/marketplace.json` | One-plugin marketplace, source `./` |
| `scripts/validate.sh` | Validates manifests, every `SKILL.md`, and agent-doc frontmatter |
| `README.md`, `wiki/` | Human-facing docs; release notes in `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` |
| `.claude/CLAUDE.md` | Imports this file for Claude Code; holds no rules of its own |

## Key Boundaries

- Each skill has one purpose, its `description` carries its own trigger, and it never names another skill. Only `skills/auto/SKILL.md` lists them together. See [Plugin Layout](.agents/plugin/plugin-layout.md).
- The skills send in-flight run state to a workspace outside the repository, and durable repository state to `.agents/`. See [Skill Set](.agents/plugin/skill-set.md).

## Documentation

- [Plugin Layout](.agents/plugin/plugin-layout.md): manifests, skill folders, naming and description rules
- [Skill Set](.agents/plugin/skill-set.md): the five skills, their order in a run, and the invariants they share

## Skills

- [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md): how this repository's agent docs are organized and kept current
- [Add a Skill](.agents/skills/add-a-skill/SKILL.md): add, rename, change, or remove a skill under `skills/`
- [Cut a Release](.agents/skills/cut-a-release/SKILL.md): bump the plugin version and write the changelog

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions

## Working Rules

- Before starting a task, read Project Status and Open Work.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md).
- Never write the content of MCP servers, plugins, or external skills into this repository. This repository's own `skills/` is the only exception, because it is the product.
- Never change the version without the owner's approval; see [Cut a Release](.agents/skills/cut-a-release/SKILL.md).
- Never write a link or identifier for an assistant or tool session into a file, commit, branch, tag, or pull request.
