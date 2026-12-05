---
name: Known Issues
description: Known bugs, limitations, and technical debt currently present in the repository.
tags:
  - agents/state
updated: 2026-12-04
---

# Known Issues

## Plugin Has No Icon ^no-icon

- **Where:** `.claude-plugin/`
- **Symptom:** `claude plugin validate .` passes with an `ICON_MISSING` warning.
- **Workaround:** none needed; the warning does not change the result.
- **Evidence:** [[2026-12-04-skill-repo-conversion]]
