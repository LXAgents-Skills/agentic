---
name: 2026-12-04 Skill Repository Conversion
description: Task record for converting this repository from a Rust Skill MCP server to the lxagents-agentic skill plugin, resolving its conflicts with the agents-memory layout, and releasing 0.1.3.
tags:
  - agents/history
  - area/plugin
date: 2026-12-04
related:
  - "[[open-work]]"
---

# 2026-12-04 Skill Repository Conversion

## Summary

Converts `LXAgents-Skills/agentic` from a Rust Skill MCP server (one tool per file in `content/`) to the Claude Code plugin `lxagents-agentic`, which is also its own marketplace and ships one Agent Skill per former tool under `skills/`. Agent docs move to the agents-memory layout, which is the organization's authority for `AGENTS.md` and `.agents/**`. This entry is the task record: task 1 creates it, and each later task appends its own section in the same commit as its work.

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Record the plan and the minimal memory skeleton | `plan/skill-repo` | |
| 2 | Remove the Rust server, Docker and tests; move `content/` to `skills/`; add `.claude-plugin/` and `scripts/validate.sh` | `refactor/skill-repo` | |
| 3 | Split run state (workspace) from durable repository state (`.agents/`) in the five skills | `fix/memory-conflicts` | |
| 4 | Convert `AGENTS.md` and `.agents/` to the memory layout; rewrite `README.md` and `wiki/` for a skill repository | `docs/agents-memory` | |
| 5 | Release 0.1.3 | `release/0.1.3` | |

## Decisions

- The task record is this history entry, not a file under the old task-memory folder, because the memory layout has no such folder. The in-flight item is listed in [[open-work]] until the release task closes it.
- Task 1 only adds the record, [[history-index]] and [[open-work]]. The old `.agents/` files stay until task 4 converts them.
- Version: patch bump from `0.1.2` to `0.1.3`, the owner's default.

## Task Entries

### Task 1 — plan/skill-repo

- Added this record, `.agents/history/history-index.md`, and `.agents/state/open-work.md`.
- Nothing else changed. Next: task 2 removes the server and adds the plugin.
