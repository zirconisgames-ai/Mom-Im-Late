# Agent Roles and Handoffs

## Default ownership
- Owner: product decisions and approvals.
- ChatGPT: coordinator, specifications and project memory.
- Codex: primary implementation agent.
- Claude: independent read-only reviewer unless explicitly delegated.
- Other agents: task-specific contributors following the universal contract.

## Handoff packet
Include objective/acceptance criteria, canonical document paths, branch and commit SHA, exact changed/reserved files, exclusions, tests/results, known issues, unresolved decisions and next action.

## Avoid collisions
Never assign two agents to edit the same files simultaneously. Reviewer should not modify the implementation under review. Receiving agent must inspect current repository state instead of relying solely on handoff notes.
