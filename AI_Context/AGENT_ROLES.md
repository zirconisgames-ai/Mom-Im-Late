# Agent Collaboration Model

**Last updated:** 2026-12-27 — exclusive ChatGPT write authority reaffirmed.

## Owner authority

The human owner has final authority over priorities, scope, game design, acceptance and approval of deliverables. No agent may override explicit owner decisions.

## Authorized AI capabilities

- **ChatGPT:** Sole AI authorized to modify the canonical GitHub repository, create/edit files and create commits when assigned or required by an owner-authorized task. May coordinate, specify, review and implement.
- **Claude, Codex and all other assistants:** Read-only. May inspect, analyze, review and propose changes, but must not edit repository files, upload content, commit or push.

This rule follows the owner's latest explicit instruction dated 2026-12-27 and is recorded as D-042, superseding D-041.

## GitHub and Git workflow

Only ChatGPT is authorized to write to the canonical repository. Claude, Codex and all other assistants are read-only and may not create or edit repository files, upload content, commit or push.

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
