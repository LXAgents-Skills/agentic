---
name: Add a Skill
description: Add, rename, change, or remove a skill under skills/ and write the description that triggers it. Use it for any change to skills/.
tags:
  - agents/skill
  - area/plugin
related:
  - "[[plugin-layout]]"
  - "[[skill-set]]"
updated: 2026-12-04
---

# Add a Skill

Adds or changes one skill in `skills/` so it validates and triggers reliably.

## When to Use

- Adding a skill folder, or renaming, changing, or removing one under `skills/`.

## Steps

1. Pick the name: lowercase kebab-case, at most 64 characters, unique in `skills/`. Create `skills/{skill-name}/SKILL.md`.
2. Write the frontmatter, each field on one line:
   ```yaml
   ---
   name: {skill-name}
   description: {what it does}. Use this skill when {trigger}, and whenever the user is away, wants autonomous work, or has pre-approved merges.
   ---
   ```
3. Write the body: one purpose, complete on its own. Name another skill of this plugin by its skill name in inline code. Keep run state in the workspace and durable state in `.agents/` ([[skill-set#^run-state-rule]]).
4. Update [[skill-set]] and the Repository Map in `AGENTS.md`, plus `README.md` and `wiki/information/agentic-pipeline.md`.
5. Add a history entry ([[maintain-agent-docs]]).

## Changing, Renaming, Removing

| Change | Also change in the same task |
|--------|------------------------------|
| Edit the body | Nothing else, unless a fact in [[skill-set]] changed |
| Edit the description | Nothing else, unless the trigger changed what `README.md` says |
| Rename or remove the folder | [[skill-set]], `AGENTS.md`, `README.md`, `wiki/`, and the next changelog, naming the old and new skill. A rename breaks every caller of `lxagents-agentic:{old-name}`, so it needs the owner's approval. |

## Verification

- `./scripts/validate.sh` prints `OK: {n} skill(s) valid`.
- `claude plugin validate .` passes.
