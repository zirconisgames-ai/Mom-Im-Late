# AI Collaboration and Repository Working Policy

## Owner authority

The human owner makes final decisions about game design, priorities, scope, approvals and externally visible or destructive actions.

## Authorized contributors

The owner explicitly authorizes **Claude, Codex and ChatGPT** to contribute to the canonical GitHub repository and to perform implementation work when assigned.

- Claude may perform repository/documentation work previously coordinated by ChatGPT as well as implementation work previously assigned to Codex.
- Codex remains an authorized implementation agent.
- ChatGPT may coordinate, review, specify and implement.
- These roles are capabilities, not a requirement that every agent work on every task. The owner or coordinating agent should assign a clear task and active writer.

## Coordination and safety

- Inspect the latest branch and relevant files before editing.
- Assign one active writer per file/task to prevent conflicting concurrent changes.
- Communicate exact files being changed when multiple agents are involved.
- Do not overwrite newer owner decisions or another agent's changes.
- Claude and Codex may create/edit files and commit/push changes for assigned work.
- Do not perform destructive history operations (reset, force-push, history rewrite) or delete substantial project content without explicit owner approval.
- Avoid redundant backups, duplicate assets and unnecessary copies.
- Never store credentials, tokens, private keys or secrets.

## Owner-controlled work

The owner personally assembles Chapter 2, Level 1. AI agents must not choose or place its buildings, streets, school, spawn or route layout. Agents may create reusable assets and tools for the owner to use.

Follow the current art-quality gate: prove quality with one Apartment 01 prototype before mass-producing buildings. Respect all approved design references and dimensions.

## Source of truth

1. Owner's newest explicit decision.
2. Current approved decision register.
3. Current canonical specifications.
4. Actual project files and reproducible test evidence.
5. Historical notes and unapproved proposals.

## Evidence and reporting

Distinguish proposed, approved, created, imported, implemented and tested work. A render is not a source model; a Blender model is not proof of Unity import; code inspection is not proof of compilation; a successful compile is not proof of device performance.

Every handoff must identify changed files, branch/commit when relevant, validation actually performed, remaining limitations and the next useful step.
