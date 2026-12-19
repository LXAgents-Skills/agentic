# Overview

`LXAgents-Skills/agentic` is the Claude Code plugin `lxagents-agentic`. It ships five Agent
Skills for **fully autonomous, agentic workflows**: a workspace resolver, a state manager, a
decision maker, a self corrector and an auto merger. Each carries a failsafe. See
[The agentic pipeline](agentic-pipeline.md).

Run state (decision log, handover, escalations) stays in a workspace outside the repository.
Durable repository state (`AGENTS.md` and `.agents/`) is written in the repository.

The `auto` skill lists every skill with its trigger and untrigger and is printed at session
start; each skill stands alone and names no other.

Install: `/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic`, or clone and
run `claude --plugin-dir <clone>`. See [Install](../guides/install-by-git-clone.md).
