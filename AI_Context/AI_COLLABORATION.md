# AI Collaboration and Repository Working Policy

## Owner authority

The human owner makes final decisions about game design, priorities, scope, approvals and externally visible or destructive actions.

## Authorized AI access

- **ChatGPT is the only AI authorized to write** to the canonical GitHub repository. ChatGPT may edit files and create commits when the owner requests or the task explicitly authorizes the update.
- **Claude, Codex and every other AI assistant are read-only.** They may inspect repository content, analyze it and propose changes, but must not edit files, upload content, create commits or push changes.
- This rule reflects the owner's latest explicit instruction (2026-12-27) and is recorded as D-042. It supersedes the broader contributor permissions in D-041.

## Coordination and safety

- Inspect the latest branch and relevant files before editing.
- Assign one active writer per file/task to prevent conflicting concurrent changes.
- Communicate exact files being changed when multiple agents are involved.
- Do not overwrite newer owner decisions or another agent's changes.
- Only ChatGPT may create/edit repository files and commit/push changes, within the owner's authorization.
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
