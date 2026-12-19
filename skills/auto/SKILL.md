---
name: auto
description: The index of every skill in the lxagents-agentic plugin - title, id, description, trigger and untrigger - read at the start of every session so each skill is read only when its trigger is true and its untrigger is false. Use this skill at the start of every session, before choosing which skill to read, and whenever a skill in this plugin is added, renamed, redescribed or removed.
---

# Auto

This plugin runs autonomous, unattended work: the user is often away and cannot answer. It is active in every task in every repository.

Every skill in this plugin stands alone and never names another. This index is the one place
that lists them together. Read a skill from where it is installed when its trigger is true
and its untrigger is false, and never copy its content anywhere.

## Standing rules

- Before starting work, find the workspace and resume from any handover in it.
- When a question comes up, decide without waiting: list the options, pick the recommended one, log it, and keep going. Wait for the user only for a step that cannot be undone and was not approved.
- Before reporting a step done, prove it with commands.
- Merge a run's own branches without review only when merges were pre-approved.
- Keep in-flight run state in the workspace outside the repository; durable state goes in the repository's `.agents/`.
- Run order: workspace, state-manager (read), the work with decision-maker as needed, self-corrector, state-manager (write), auto-merger when merges are pre-approved.

## Skills

### Auto Merger

- **Id:** `lxagents-agentic:auto-merger`
- **Description:** Rebase and merge an autonomous run's own stacked branches in order with no human review, overriding the ask-before-pull-request and ask-before-merge gates, under hard limits and a Conflict Resolution Protocol that aborts and escalates on structural conflicts. Use this skill when the user or the project's standing instructions direct the run to merge its own branches without review (for example the user pre-approved merges, said to merge everything, or is away and wants the work landed) and every branch has passed its done criteria.
- **Trigger:** The user or the project's standing instructions direct the run to merge its own branches without review, and every branch has passed its done criteria.
- **Untrigger:** Merges were not pre-approved, a branch has not passed its done criteria, or the branches are not the run's own.

### Decision Maker

- **Id:** `lxagents-agentic:decision-maker`
- **Description:** Resolve a question, ambiguity or blocker without waiting for a human: list the options, pick the recommended one, log a Decision Audit Trail entry, then execute it; escalate only irreversible choices. Use this skill every time you would otherwise ask the user a question and wait, especially when the user says they are away, asks you to decide on your own, work autonomously, or not to stop for questions.
- **Trigger:** You would otherwise ask the user a question and wait: a question, ambiguity or blocker in an autonomous run, or the user says they are away or asks you to decide on your own.
- **Untrigger:** The step cannot be undone and was not approved, or the question is only about merging the run's own branches.

### Self Corrector

- **Id:** `lxagents-agentic:self-corrector`
- **Description:** Prove a finished task works with commands, not judgment: write Measurable Done Criteria, run them, fix and re-verify under a Circuit Breaker of at most 3 retries, then escalate. Use this skill whenever a task is built and you are about to call it done, commit it as done, or hand it to a merge, and always in autonomous or unattended runs where no human reviews the result.
- **Trigger:** A task is built and you are about to call it done, commit it as done, or hand it to a merge, and always in unattended runs.
- **Untrigger:** The task is not built yet, or nothing was changed that a command could check.

### State Manager

- **Id:** `lxagents-agentic:state-manager`
- **Description:** Write and read the Handover Artifact so the next agent, step or session continues an autonomous run exactly where the last one stopped: current state, completed work with evidence, executable next steps, retry counters. Use this skill whenever an autonomous run starts or resumes, a step ends, work passes to another agent, the context is about to be compacted, or the run stops or escalates, and in any session where the user is away, wants unattended work, or has pre-approved merges.
- **Trigger:** An autonomous run starts or resumes, a step ends, work passes to another agent, the context is about to be compacted, or the run stops or escalates.
- **Untrigger:** The session is attended and one-shot, with no run to resume or hand over.

### Workspace

- **Id:** `lxagents-agentic:workspace`
- **Description:** Find the agentic workspace, the folder outside every git repository where an autonomous run writes its in-flight run state (the decision log, the handover between steps, escalation notes). Use this skill once at the start of every autonomous or unattended run, before the first decision, handover or escalation is written, and whenever the user says they are away, asks you to work autonomously or without check-ins, or has pre-approved merges. Durable repository state (AGENTS.md, .agents/state, .agents/history, .agents/decisions) still goes in the repository.
- **Trigger:** Once at the start of every autonomous or unattended run, before the first decision, handover or escalation is written.
- **Untrigger:** The workspace is already resolved for this run, or the work is attended and writes no run state.
