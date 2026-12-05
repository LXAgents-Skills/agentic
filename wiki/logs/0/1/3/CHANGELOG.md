# 0.1.3

**Released 2026-12-04.** `LXAgents-Skills/agentic` is no longer an MCP server. It is the Claude
Code plugin `lxagents-agentic`, its own marketplace, with one Agent Skill per former tool. The
skills now keep durable repository state in the repository's `.agents/`, while in-flight run
state stays in the workspace outside it.

## Added

- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- `skills/workspace/`, `skills/state-manager/`, `skills/decision-maker/`,
  `skills/self-corrector/`, `skills/auto-merger/`: the five former tools as skills. Each
  description carries its own trigger, and all of them fire when the user is away, wants
  autonomous work, or has pre-approved merges.
- `scripts/validate.sh`: checks the manifests, every skill, and the agent docs.
- `decision-maker`: a significant technical decision taken autonomously is also recorded in the
  repository's `.agents/decisions/`.

## Changed

- **Where state goes.** Run state (decision log, handover, escalation notes) still goes to
  `{workspace}/agentic/{org}/{repo}/`, outside every repository. Durable repository state
  (`AGENTS.md`, `.agents/state/`, `.agents/history/`, `.agents/decisions/`) is written in the
  repository, as the `agents-memory` skill requires. `self-corrector` counts those updates as a
  done criterion, and `auto-merger` expects each branch to carry its own.
- `workspace` forbids copying MCP, plugin, or skill content into a repository.
- `AGENTS.md` and `.agents/` follow the agents-memory layout: domain docs, skills, state,
  history, and decisions.
- `README.md` and `wiki/` describe the plugin, its install, and the skills.

## Removed

- The Rust server: `src/`, `build.rs`, `Cargo.toml`, `Cargo.lock`, `tests/`, `rustfmt.toml`.
- `Dockerfile`, `.dockerignore`, `wiki/environments/docker.md`, `wiki/environments/env.md`.
- The hub `content/automation.md` and the `lxagents_skills_agentic_*` tool IDs.
- The old `.agents/` indexes, rules, agent wiki, and task memory.

**What a reader has to do:**

1. Remove the `lxagents-agentic` MCP server from the client.
2. Install the plugin: `/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic`,
   or clone and run `claude --plugin-dir <clone>`.
3. Refer to the skills as `lxagents-agentic:{skill}` instead of the old tool IDs.
