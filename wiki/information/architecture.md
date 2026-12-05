# Architecture

This repository is a Claude Code plugin made of markdown. Nothing is compiled, served or run.

## Layout

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json` | The plugin: name `lxagents-agentic`, version, description, author, licence |
| `.claude-plugin/marketplace.json` | A marketplace with one plugin, this repository (`source: "./"`) |
| `skills/{skill}/SKILL.md` | One skill each: `workspace`, `state-manager`, `decision-maker`, `self-corrector`, `auto-merger` |
| `scripts/validate.sh` | Checks the manifests, every skill's frontmatter, and the agent docs |
| `AGENTS.md`, `.agents/` | Docs for AI agents working on this repository |
| `wiki/` | These pages, and release notes in `wiki/logs/` |

## How a skill is chosen

A client lists every installed skill with its `description`. When the conversation matches a
description, the client loads that `SKILL.md`. That is why each description names its own
trigger, including the autonomy triggers (you are away, want autonomous work, or pre-approved
merges), and why there is no router or hub skill.

## One purpose per skill

Each skill states every fact it needs itself, so it works when loaded alone. The workspace path
rule appears in every skill that writes run state, on purpose; a change to it is made in all
of them together.

## The version

`version` in `.claude-plugin/plugin.json` is the only place it is written. Release notes go in
`wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`.
