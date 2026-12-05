# Install

`lxagents-agentic` is a Claude Code plugin, and this repository is also its marketplace.
There is nothing to build or run.

## From the marketplace

```text
/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic
```

## From a clone

```bash
git clone https://github.com/LXAgents-Skills/agentic
claude --plugin-dir ./agentic
```

PowerShell is the same two commands. To update, `git pull` in the clone and start a new
session. Claude Code loads plugins when a session starts, so a plugin added mid-session is
absent until the next one.

## Other Agent Skills clients

Each folder in `skills/` is a standard Agent Skill (`SKILL.md` with `name` and
`description`). A client that reads Agent Skills can load those folders directly.

## Optional: the workspace

Set `AGENTIC_WORKSPACE` to an absolute folder outside every git repository if the host gives
the agent no shared folder for run state. Without it, the agent uses the folder that holds the
repository clone.

## Coming from 0.1.2

Up to 0.1.2 this was an MCP server built with cargo and registered with `claude mcp add`.
Remove that server registration, install the plugin as above, and delete the old build output.
The tool names `lxagents_skills_agentic_*` are now the skills `lxagents-agentic:{skill}`.
