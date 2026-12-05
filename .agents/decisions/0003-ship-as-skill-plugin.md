---
name: 0003 Ship as a Skill Plugin
description: The set ships as the Claude Code plugin lxagents-agentic, its own marketplace, with one Agent Skill per former tool and no server.
tags:
  - agents/decision
date: 2026-12-04
status: accepted
related:
  - "[[plugin-layout]]"
---

# 0003 Ship as a Skill Plugin

## Context

The organization moved its instruction sets from MCP servers to Agent Skills. A server added a build, a binary, transport security, and a hub tool only to serve markdown.

## Decision

Remove the Rust server, Docker, and tests. Each file of `content/agentic/` becomes `skills/{skill-name}/SKILL.md`; the hub is deleted and each trigger moves into that skill's `description`. The repository is a plugin and a one-plugin marketplace. Supersedes [[0002-rust-mcp-server]].

## Consequences

- No build step; a change to `skills/` reaches users on the next plugin update.
- Install: `/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic`, or `claude --plugin-dir` on a clone.
- Skill names are namespaced `lxagents-agentic:{skill-name}`; the `lxagents_skills_agentic_*` tool IDs no longer exist.

## Evidence

- `.claude-plugin/plugin.json`, `skills/`
- [[2026-12-04-skill-repo-conversion]]
