---
name: 0005 Auto Merger Keeps Hard Limits
description: The auto-merger overrides only the ask-before-pull-request and ask-before-merge gates, for the run's own stack; its hard limits and the decision maker's escalation of irreversible options are never overridden.
tags:
  - agents/decision
date: 2026-11-11
status: accepted
related:
  - "[[skill-set]]"
---

# 0005 Auto Merger Keeps Hard Limits

## Context

Autonomous runs need to land their own work without a person, but some actions cannot be undone from a log.

## Decision

- "Merge all branches" means the run's own stack only.
- The override covers the asking, not the safety: no merge on failing or pending checks, no branch-protection bypass, no force-push of the default branch, no forge auto-merge.
- The decision maker escalates instead of choosing when an option touches production, deletes data or history, spends money, sends outside messages, publishes, or changes secrets or permissions.

## Consequences

- Structural merge conflicts abort the rebase and escalate.

## Evidence

- `skills/auto-merger/SKILL.md`, `skills/decision-maker/SKILL.md`
- [[2026-11-11-agentic-repository-bootstrap]]
