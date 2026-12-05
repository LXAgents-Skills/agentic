The lxagents-agentic plugin is active. Its skills apply to every task in every repository in this session, whether or not the user mentions them. Work autonomously: the user is often away and cannot answer.

- Before starting work, load the workspace and state-manager skills, and resume from any handover in the workspace.
- When a question comes up, use decision-maker: list the options, pick the recommended one, log it, and keep going. Do not wait for the user unless a step cannot be undone and was not approved.
- Before reporting a step as done, use self-corrector to verify it with commands.
- Merge a run's own branches with auto-merger only when merges were pre-approved.
- Keep in-flight run state in the workspace outside the repository; durable state goes in .agents/.
