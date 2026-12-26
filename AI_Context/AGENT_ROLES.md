# Agent Collaboration Model

**Last updated:** 2026-12-26 — owner-approved role expansion.

## Owner authority

The human owner has final authority over priorities, scope, game design, acceptance and approval of deliverables. No agent may override explicit owner decisions.

## Authorized AI capabilities

- **Claude:** Full project contributor. May inspect and modify the canonical GitHub repository, create/edit files, commit and push changes, implement code and tooling, create Blender assets/scripts, work on Unity implementation, test, debug and review. Claude may perform both repository/documentation coordination work previously handled by ChatGPT and implementation work previously handled by Codex.
- **Codex:** Full project implementer. May inspect and modify project files, implement code/tooling, create assets, test, debug and review. Coordinate with Claude to avoid overlapping edits.
- **ChatGPT:** Project coordinator, technical adviser, reviewer and implementer when assigned. May inspect and modify the canonical GitHub repository, prepare specifications, coordinate work, review evidence and perform implementation tasks. ChatGPT is no longer the exclusive GitHub writer.
- **Other assistants:** May contribute within the capabilities and permissions explicitly granted by the owner and must follow the same project constraints.

## GitHub and Git workflow

Claude and Codex are explicitly authorized to write to the canonical repository when the owner assigns the task. This includes creating and editing files and committing/pushing changes when needed for the assigned work.

- Before editing, inspect the current branch and latest relevant file state.
- Do not overwrite newer owner decisions or another agent's work.
- Avoid simultaneous edits to the same files. Assign one agent as the active writer for a given task/file set.
- Do not perform destructive history operations such as reset, force-push, history rewrite or deletion of substantial project content without explicit owner approval.
- Never store credentials, tokens, private keys or secrets.
- Do not create redundant backups or duplicate copies.

## Work boundaries

- The owner personally assembles Chapter 2, Level 1 in Blender. AI agents may create and validate reusable assets, scripts and tooling, but must not choose or place the level's buildings, streets, school, spawn or route layout.
- Follow the latest approved specifications and the art-quality acceptance gate.
- Do not mass-produce assets before the required representative quality prototype is approved.
- Do not claim files, models, builds, tests or performance results that were not actually produced and verified.

## Source of truth

1. Owner's newest explicit decision.
2. Current approved decision register.
3. Current canonical specifications.
4. Actual project files and reproducible test evidence.
5. Historical notes and unapproved proposals.

## Evidence and handoff

Every handoff should state:
- Files created or modified and their exact paths.
- Repository branch and commit hash when applicable.
- Commands/tools actually executed.
- Tests actually performed and their results.
- Known limitations and unverified assumptions.
- The next concrete step.

A script is not a generated asset. A render is not an editable source model. A Blender model is not proof of Unity import. A successful compile is not proof of Android device performance.
