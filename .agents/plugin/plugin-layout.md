---
name: Plugin Layout
description: How this repository is laid out as the lxagents-agentic Claude Code plugin and marketplace, and the rules every skill folder and manifest follows.
tags:
  - agents/domain
  - area/plugin
related:
  - "[[skill-set]]"
  - "[Add a Skill](../skills/add-a-skill/SKILL.md)"
source-paths:
  - .claude-plugin/
  - skills/
  - scripts/validate.sh
updated: 2026-12-04
---

# Plugin Layout

The repository is the Claude Code plugin `lxagents-agentic` and its own one-plugin marketplace. It ships Agent Skills as markdown; nothing is compiled or served.

## Structure

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | `name` `lxagents-agentic`, `displayName`, `version`, `description`, `author`, `repository`, `license` `MIT`, `keywords` |
| `.claude-plugin/marketplace.json` | `name` `lxagents-agentic`, `owner`, one `plugins` entry with `source` `./` |
| `skills/{skill-name}/SKILL.md` | One skill; extra files for that skill sit beside it in the same folder |
| `scripts/validate.sh` | Checks JSON manifests, each `SKILL.md` frontmatter, and `.agents/` frontmatter and file-name uniqueness |

## Rules and Invariants

- The folder name equals the skill's frontmatter `name`: lowercase kebab-case, at most 64 characters. `scripts/validate.sh` fails otherwise.
- `SKILL.md` frontmatter has exactly `name` and `description`. The `description` is one line, at most 1024 characters, with no angle brackets.
- The `description` says what the skill does and when to use it, including the autonomy triggers (the user is away, wants autonomous or unattended work, or pre-approved merges). It is the only trigger; there is no hub or router skill.
- Inside a skill body, refer to another skill of this plugin by its skill name in inline code, for example `auto-merger`. Clients namespace them as `lxagents-agentic:{skill-name}`.
- The version is written only in `.claude-plugin/plugin.json`. See [Cut a Release](../skills/cut-a-release/SKILL.md).
- Install routes documented for people: `/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic`, or clone and run `claude --plugin-dir <clone>`.

## Related

- [[skill-set|Skill Set]]: what the five skills do together
- [Add a Skill](../skills/add-a-skill/SKILL.md): the procedure for changing `skills/`

## Always-On Hook

`hooks/hooks.json` registers a SessionStart command that prints `skills/auto/SKILL.md`, the index of every skill with its trigger and untrigger, so every session reads it without invoking a skill. `scripts/validate.sh` checks that `auto` lists every skill with its own id and description, and that no other skill names a skill.
