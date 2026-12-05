---
name: 2026-11-11 Agentic Repository Bootstrap
description: Built LXAgents-Skills/agentic from the template as a Skill MCP server with five single-purpose agentic tools and released 0.1.0.
tags:
  - agents/history
  - area/plugin
date: 2026-11-11
related:
  - "[[0001-work-state-outside-repository]]"
  - "[[0005-auto-merger-keeps-hard-limits]]"
---

# 2026-11-11 Agentic Repository Bootstrap

## Summary

The repository was created from `LXAgents-Skills/template` and renamed with the template's init script to server ID `lxagents-agentic`. The template's example tool was replaced by five tools in `content/agentic/` (workspace, decision-maker, self-corrector, auto-merger, state-manager) routed by a hub, and `0.1.0` was released. Converted from the former task-memory record during [[2026-12-04-skill-repo-conversion]].

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Task record | `plan/agentic-repo` | #1 |
| 2 | Refresh from the template and run init | `feat/init` | #2 |
| 3 | The five tools, the hub, the content test | `feat/agentic-tools` | #3 |
| 4 | README, wiki, agent map | `docs/agentic-pipeline` | #4 |
| 5 | Version 0.1.0, changelog | `release/0.1.0` | #5 |

## Changes

- `content/agentic/*.md`: the five tools; `content/automation.md` routed them, with the workspace first.
- A content test checked each tool's failsafe and that no tool wrote into the repository.
- `README.md` and `wiki/information/agentic-pipeline.md` described the pipeline and failsafes.
- `wiki/logs/0/1/0/CHANGELOG.md`.

## Decisions

- A fifth tool, `workspace`, owns the workspace location that two other tools need.
- Work state goes to a workspace outside the repository: [[0001-work-state-outside-repository]].
- "Merge all branches" means the run's own stack only; the decision maker escalates irreversible options; the auto merger's override keeps its hard limits: [[0005-auto-merger-keeps-hard-limits]].

## Verification

- 43 tests passed at task 4.
