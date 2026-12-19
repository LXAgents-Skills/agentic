---
name: Skill Set
description: The five skills and the `auto` index under skills/, the order an autonomous run reaches them, and the state-placement invariants they share.
tags:
  - agents/domain
  - area/plugin
related:
  - "[[plugin-layout]]"
  - "[[0004-split-run-state-from-durable-state]]"
source-paths:
  - skills/
updated: 2026-12-04
---

# Skill Set

The plugin's five skills cover one autonomous run, each with one purpose and one failsafe. `skills/auto/` is the index of all of them, printed at session start; it is the only skill that lists others, and its Standing rules hold the run order. This file describes them by structure; their text lives only in `skills/`.

## Structure

| Folder | Purpose | Failsafe |
|--------|---------|----------|
| `skills/workspace/` | Resolve the workspace outside every git work tree for run state | Stops if no candidate is outside git |
| `skills/state-manager/` | Write and read the handover between steps | Handover checked against `HEAD` |
| `skills/decision-maker/` | Decide instead of asking; log first | Decision Audit Trail; irreversible options escalate |
| `skills/self-corrector/` | Prove a task done with commands | Measurable Done Criteria; Circuit Breaker of 3 retries |
| `skills/auto-merger/` | Rebase-merge the run's own stack without review | Hard limits; Conflict Resolution Protocol |

## Flow

```mermaid
flowchart TD
  W[workspace] --> S1[state-manager: read handover]
  S1 --> Work[work, with decision-maker when unclear]
  Work --> SC[self-corrector]
  SC --> S2[state-manager: write handover]
  S2 --> AM[auto-merger, only when merges are pre-approved]
```

The run reaches them in this order: workspace, state-manager (read), the work with decision-maker as needed, self-corrector, state-manager (write), auto-merger.

## Rules and Invariants

- Run state (decision log, handover, escalation notes) goes only to `{workspace}/agentic/{org}/{repo}/`, outside every git work tree. ^run-state-rule
- Durable repository state (`AGENTS.md`, `.agents/state/`, `.agents/history/`, `.agents/decisions/`) is written in the target repository as the repository's agent docs require; significant autonomous decisions also get a decision record there. See [[0004-split-run-state-from-durable-state]].
- No skill tells an agent to copy MCP, plugin, or skill content into a repository.
- No skill other than `auto` names another skill; `scripts/validate.sh` fails when one does.
- No skill names the old task-memory folder; keep every skill free of it.
- Each skill states the facts it needs itself; the workspace path rule is repeated in `decision-maker`, `state-manager`, `self-corrector`, and `auto-merger` on purpose, so a change to it touches all five.

> [!warning] Changing the state rule
> A change to where state goes must be made in all five `SKILL.md` files in one task, and checked with `grep -rn 'workspace\|\.agents/' skills/`.
