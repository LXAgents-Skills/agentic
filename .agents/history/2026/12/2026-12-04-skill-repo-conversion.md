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
| 1 | Record the plan and the minimal memory skeleton | `plan/skill-repo` | #15 |
| 2 | Remove the Rust server, Docker and tests; move `content/` to `skills/`; add `.claude-plugin/` and `scripts/validate.sh` | `refactor/skill-repo` | #16 |
| 3 | Split run state (workspace) from durable repository state (`.agents/`) in the five skills | `fix/memory-conflicts` | #17 |
| 4 | Convert `AGENTS.md` and `.agents/` to the memory layout; rewrite `README.md` and `wiki/` for a skill repository | `docs/agents-memory` | #18 |
| 5 | Release 0.1.3 | `release/0.1.3` | #19 |

## Decisions

- The task record is this history entry, not a file under the old task-memory folder, because the memory layout has no such folder. The in-flight item is listed in [[open-work]] until the release task closes it.
- Task 1 only adds the record, [[history-index]] and [[open-work]]. The old `.agents/` files stay until task 4 converts them.
- Version: patch bump from `0.1.2` to `0.1.3`, the owner's default.

## Task Entries

### Task 1 — plan/skill-repo

- Added this record, `.agents/history/history-index.md`, and `.agents/state/open-work.md`.
- Nothing else changed. Next: task 2 removes the server and adds the plugin.

### Task 2 — refactor/skill-repo

- Removed the Rust server and everything that only served it: `src/`, `build.rs`, `Cargo.toml`, `Cargo.lock`, `tests/`, `rustfmt.toml`, `Dockerfile`, `.dockerignore`, and `target/` from `.gitignore`.
- Moved the five files in `content/agentic/` to `skills/{name}/SKILL.md`: `workspace`, `state-manager`, `decision-maker`, `self-corrector`, `auto-merger`. Each skill name is the old tool ID without its prefix, underscores to hyphens.
- Deleted the hub `content/automation.md`. Its trigger for each tool is now in that skill's `description`, which also triggers when the user is away, wants autonomous work, or pre-approved merges.
- Bodies say "skill" where they said "tool"; the decision maker names `auto-merger` as the skill that owns merging.
- Added `.claude-plugin/plugin.json` (version `0.1.2`, carried over from `Cargo.toml`), `.claude-plugin/marketplace.json`, and `scripts/validate.sh`.
- `AGENTS.md` got its frontmatter and a corrected opening paragraph so `scripts/validate.sh` passes; task 4 rewrites the rest.
- Verification: `./scripts/validate.sh` and `claude plugin validate .` pass.
- Next: task 3 fixes the work-state rules that conflict with the memory layout.

### Task 3 — fix/memory-conflicts

- The skills used to say all work state stays outside the repository and never in the old task-memory folder. Memory wins: only in-flight run state (decision log, handover, escalation notes) stays in the agentic workspace; durable repository state (`AGENTS.md`, `.agents/state/`, `.agents/history/`, `.agents/decisions/`) is written in the repository as the `agents-memory` skill requires.
- `skills/workspace/SKILL.md`: a table of the two kinds of state, a rule for each, and a ban on copying MCP, plugin, or skill content into a repository. Its description names the durable-state exception.
- `skills/state-manager/SKILL.md`: the handover never replaces or copies durable state; an item is completed only when its branch carries its history entry and state updates.
- `skills/decision-maker/SKILL.md`: a significant technical decision taken autonomously is also recorded in `.agents/decisions/`; run-only choices stay in the log.
- `skills/self-corrector/SKILL.md`: the done criteria cover the durable agent-doc updates, as a command.
- `skills/auto-merger/SKILL.md`: each branch carries its own durable state; agent-doc index rows are simple conflicts.
- Every reference to the old task-memory folder is gone from `skills/`.
- Verification: `./scripts/validate.sh` passes.

### Task 4 — docs/agents-memory

- `AGENTS.md` rewritten in the memory format: summary, repository map, boundaries, links, and Working Rules. The shared-instruction tool tables and session-start calls are gone.
- Converted the old agent docs and deleted their folders (index, rules, wiki, and task memory):
  - The three task records became [[2026-11-11-agentic-repository-bootstrap]], [[2026-11-11-typescript-migration]], and [[2026-11-15-rust-migration]], dated from their own content and commits.
  - Their decisions became [[0001-work-state-outside-repository]] (superseded), [[0002-rust-mcp-server]] (superseded), and [[0005-auto-merger-keeps-hard-limits]]; this conversion added [[0003-ship-as-skill-plugin]] and [[0004-split-run-state-from-durable-state]].
  - The repository rules and repository map became [[plugin-layout]] and [[skill-set]]; the version rule became [Cut a Release](../../../skills/cut-a-release/SKILL.md); the tool-authoring rule became [Add a Skill](../../../skills/add-a-skill/SKILL.md).
  - Dropped as server-only: the tool-ID rule, the HTTP-auth rule, the automation-hub rule, the cargo commands, the stdout ban, and the source-file map.
  - The routing indexes were deleted; `AGENTS.md`, [[history-index]], and [[decisions-index]] are the only indexes.
- Added [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md), [[project-status]], and [[known-issues]].
- `README.md` describes the plugin, both install routes, the skill triggers, the failsafes, and the run-state versus durable-state split.
- `wiki/`: deleted `environments/docker.md` and `environments/env.md`; renamed `guides/add-a-tool.md` to `guides/add-a-skill.md`; rewrote `guides/install-by-git-clone.md`, `information/architecture.md`, and `information/overview.md`; updated `information/agentic-pipeline.md` for skill names and durable state. The released changelogs are unchanged.
- Verification: `./scripts/validate.sh` and `claude plugin validate .` pass; the Section 11 checks print nothing.

### Task 5 — release/0.1.3

- `.claude-plugin/plugin.json` `version` is `0.1.3`, a patch bump, the owner's default.
- Added `wiki/logs/0/1/3/CHANGELOG.md`.
- Filled the PR column (#15 to #19), removed the item from [[open-work]], and updated [[project-status]]. No git tag.
- Verification: `./scripts/validate.sh` and `claude plugin validate .` pass.
