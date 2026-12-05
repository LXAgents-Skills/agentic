---
name: 0004 Split Run State From Durable State
description: In-flight run state stays in the agentic workspace outside the repository; durable repository state and significant autonomous decisions are written in the repository's .agents/ as agents-memory requires.
tags:
  - agents/decision
date: 2026-12-04
status: accepted
related:
  - "[[skill-set]]"
---

# 0004 Split Run State From Durable State

## Context

[[0001-work-state-outside-repository]] kept all work state out of the repository. The agents-memory skill, the organization's authority for agent docs, requires every task that changes a repository to update `AGENTS.md`, `.agents/state/`, `.agents/history/`, and `.agents/decisions/`. Memory wins conflicts.

## Decision

Run state (the decision log, the handover between steps, escalation notes) stays in `{workspace}/agentic/{org}/{repo}/`. Durable repository state is written in the repository, on the branch with the work. A significant technical decision taken autonomously is also recorded as a decision record there. Supersedes [[0001-work-state-outside-repository]].

## Consequences

- `skills/workspace/`, `skills/state-manager/`, `skills/decision-maker/`, `skills/self-corrector/`, and `skills/auto-merger/` state the split.
- An autonomous task is not done until its branch carries its agent-doc updates.

## Evidence

- `skills/workspace/SKILL.md`
- [[2026-12-04-skill-repo-conversion]]
