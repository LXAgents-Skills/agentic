---
name: 0001 Work State Outside the Repository
description: All work state from the agentic tools (decision log, handover, escalations) is written to a workspace outside every git work tree, never into a repository.
tags:
  - agents/decision
date: 2026-11-11
status: superseded
related:
  - "[[0004-split-run-state-from-durable-state]]"
---

# 0001 Work State Outside the Repository

> [!note] Superseded
> Replaced by [[0004-split-run-state-from-durable-state]], which keeps run state outside the repository but writes durable repository state in `.agents/`.

## Context

The owner's original spec put the decision log and handover inside the repository's agent-doc folder. The owner corrected it: work state is not the product.

## Decision

Work state goes to `{workspace}/agentic/{org}/{repo}/`, a folder outside every git work tree, resolved by the workspace tool.

## Consequences

- Runs leave no work state in any repository.
- Durable facts a repository's agent docs need were left without a home in the tools' text.

## Evidence

- [[2026-11-11-agentic-repository-bootstrap]]
