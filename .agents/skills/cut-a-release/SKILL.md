---
name: cut-a-release
description: Bump the plugin version and write the release changelog. Use it only when the owner has approved a release.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-04"
---

# Cut a Release

Publishes a new plugin version with its changelog.

## When to Use

- The owner approved a release. Never change the version otherwise: `.claude-plugin/plugin.json`, a `release/{x.y.z}` branch, and a new `wiki/logs/` folder are all version claims.

## Steps

1. Pick the version: a patch bump unless the owner asks for more.
2. Set `version` in `.claude-plugin/plugin.json`. It is the only place the version is written.
3. Write `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` in the shape of the previous one: `# {x.y.z}`, a bold release line with the date, `## Added`, `## Changed`, `## Removed`, and what a reader has to do.
4. Update [[project-status]] and add a history entry ([Maintain Agent Docs](../maintain-agent-docs/SKILL.md)).
5. Work on branch `release/{x.y.z}`. No git tag.

## Verification

- `./scripts/validate.sh` passes and `claude plugin validate .` passes.
