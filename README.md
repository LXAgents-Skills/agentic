# LXAgents-Skills/agentic

A Claude Code plugin of Agent Skills for **fully autonomous, agentic workflows**. With it, an
agent can decide, verify, merge and hand over work without waiting for a human, and the
failsafes keep that safe.

- **Plugin:** `lxagents-agentic` (also its own marketplace)
- **Skills:** `workspace`, `state-manager`, `decision-maker`, `self-corrector`, `auto-merger`,
  namespaced as `lxagents-agentic:{skill}`

## Install

From the marketplace:

```text
/plugin install lxagents-agentic --marketplace LXAgents-Skills/agentic
```

Or clone it and load the folder:

```bash
git clone https://github.com/LXAgents-Skills/agentic
claude --plugin-dir ./agentic
```

There is nothing to build. Pull the clone to update it. Details:
[Install](wiki/guides/install-by-git-clone.md).

## When the skills fire

Each skill's description carries its own trigger, so there is no hub to read first. They all
fire when you say you are away, ask for autonomous or unattended work, or pre-approve merges.

| Skill | Fires when | Purpose |
|---|---|---|
| `workspace` | An autonomous run is about to write its first decision, handover or escalation | Find where run state goes, outside every repository |
| `state-manager` | A run starts or resumes, a step ends, work passes on, or the run stops | Hand over between steps |
| `decision-maker` | You would otherwise ask the user and wait | Decide, log, then act |
| `self-corrector` | A task is built and about to be called done or merged | Verify with commands, retry at most 3 times |
| `auto-merger` | Merges without review are pre-approved and every branch passed | Rebase and merge the run's own stack |

## The pipeline

```text
workspace ─ find where run state goes (outside every repository)
    │
state-manager ─ read the last handover
    │
  work ── decision-maker (whenever the way forward is unclear)
    │
self-corrector ─ prove it with commands; at most 3 retries
    │
state-manager ─ write the handover
    │
auto-merger ─ rebase and merge the stack in order
```

## The failsafes

| Failsafe | Skill | What it guarantees |
|---|---|---|
| **Decision Audit Trail** | `decision-maker` | Every autonomous choice is logged (question, options, choice, reasoning, how to undo) **before** it is executed. No entry, no action. Irreversible options are escalated, never chosen. |
| **Measurable Done Criteria** | `self-corrector` | "Done" means a test, lint, type or build command exited 0 and exercised the change, and the repository's agent docs were updated. Judgment is not a criterion. |
| **Circuit Breaker** | `self-corrector` | At most 3 retries per task. Then the agent stops and escalates. Skipping a test or loosening a check to get a pass trips it. |
| **Conflict Resolution Protocol** | `auto-merger` | Only simple, non-overlapping conflicts are resolved alone. Structural ones, or any doubt, abort the rebase and escalate. |
| **Hard limits** | `auto-merger` | It overrides the ask-before-pull-request and ask-before-merge gates, so human review is bypassed. It still never merges on red checks, bypasses branch protection, or force-pushes the default branch. |
| **Handover Artifacts** | `state-manager` | Each step writes the current state, completed work with evidence, and executable next steps. The next step reads them first and checks them against `HEAD`. |

### Where state goes

- **Run state** (the decision log, the handover, escalation notes) describes a run in flight.
  It is written to `{workspace}/agentic/{org}/{repo}/`, a folder outside every git work tree,
  and never into a repository. The workspace is the first of these that is outside git:
  `AGENTIC_WORKSPACE`; a shared folder the user, the project or the host declares; the folder
  that holds the repository clone. If none qualifies, the agent stops and asks.
- **Durable repository state** (`AGENTS.md`, `.agents/state/`, `.agents/history/`,
  `.agents/decisions/`) is written in the repository, with the work, as the repository's
  agent docs require. Significant decisions taken autonomously also get a
  decision record there.

## Documentation

- [The agentic pipeline](wiki/information/agentic-pipeline.md)
- [Install](wiki/guides/install-by-git-clone.md)
- [Add a skill](wiki/guides/add-a-skill.md)
- [Architecture](wiki/information/architecture.md)
- Agents: [`AGENTS.md`](AGENTS.md)

## Licence

MIT — see [`LICENSE`](LICENSE).

## Always On

The plugin ships a SessionStart hook (`hooks/`) that prints `skills/auto/SKILL.md`, the index of every skill with its trigger and untrigger, so every session reads it without invoking a skill.
