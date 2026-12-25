# AI Collaboration and Repository Working Policy

## Owner authority

The human owner makes final decisions about game design, priorities, scope, approvals and externally visible or destructive actions.

## Repository write authority

**ChatGPT is the only AI authorized to write to this GitHub repository.** Claude, Codex, Gemini, Grok, Kimi, Copilot and every other AI assistant are read-only. They may inspect files, research, analyze, review code and propose patches, but must not create, edit, upload, commit or push repository content. This current owner instruction supersedes the older D-027 policy that allowed all connected agents to write when instructed.

## Coordination and safety

- ChatGPT must inspect the current repository version before making an authorized change.
- Avoid concurrent conflicting edits, duplicate assets/documents and unnecessary backups.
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
