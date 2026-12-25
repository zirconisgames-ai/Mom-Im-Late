# AI Collaboration and Repository Working Policy

## Owner authority

The human owner makes final decisions about game design, priorities, scope, approvals and externally visible or destructive actions.

## No permanent agent roles

There are no fixed or exclusive roles for ChatGPT, Claude, Codex or other connected AI assistants. Any agent may research, plan, design, model, program, review, test, document or modify repository files when the owner asks it to do so.

The owner may assign a task to one or multiple agents. Task-specific assignments do not create permanent role restrictions.

## Coordination rules

- Before editing a file, check whether another agent or the owner is currently changing it.
- Do not make concurrent conflicting edits to the same file or asset.
- Agree the file/task scope when multiple agents contribute to one feature.
- Inspect the current repository version before applying a proposed patch.
- Do not overwrite newer owner decisions or work from another agent.
- Avoid duplicate assets, duplicate documents and unnecessary backups.
- Keep generated source assets editable and record where exports are used.
- Do not perform destructive history operations or Git commit/push/pull/reset/merge operations without the owner's explicit authorization.
- Never store credentials, tokens, private keys or secrets.

## Source of truth

1. Owner's newest explicit decision.
2. Current approved decision register.
3. Current canonical specifications.
4. Actual project files and reproducible test evidence.
5. Historical notes and unapproved proposals.

## Evidence and reporting

Distinguish clearly between proposed, approved, created, imported, implemented and tested work. A render is not a source model; a Blender model is not proof of a Unity import; code inspection is not proof of compilation; a successful compile is not proof of device performance.

Every handoff should state changed files, validation actually performed, remaining limitations and the next useful step.
