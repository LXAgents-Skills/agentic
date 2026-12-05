# Add a Skill

Every folder in `skills/` is one skill. Adding one takes a folder and a `SKILL.md`.

## 1. Name it

The folder name is the skill name: lowercase, words joined by `-`, at most 64 characters, for
example `skills/decision-maker/`. Users see it as `lxagents-agentic:decision-maker`.

## 2. Write it

```markdown
---
name: decision-maker
description: Resolve a question without waiting for a human ... Use this skill every time you would otherwise ask the user a question and wait, especially when the user says they are away.
---

# Decision Maker

…
```

The `description` is the only thing that decides when the skill is used, so say what it does
and exactly when to use it, on one line. There is no hub to update.

## 3. Check it

```bash
./scripts/validate.sh
claude plugin validate .
```

The validator fails if the folder and `name` differ, the name is not kebab-case, or the
description is missing or too long.
