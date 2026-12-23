# AI START HERE — UNIVERSAL PROJECT ONBOARDING

This file is the portable onboarding contract for any AI assistant receiving the repository URL:
https://github.com/zirconisgames-ai/Mom-Im-Late

It is written to be vendor-neutral. It applies to ChatGPT, Claude, Codex, Gemini, Grok, Kimi, GitHub Copilot and other assistants.

## Important limitation

A repository URL does not guarantee that every AI product can automatically fetch or ingest every file. The assistant must have repository/web access, or the user must provide the relevant files. Do not claim to have read the repository merely because a URL was supplied. If access is unavailable, state that clearly and ask for the smallest required input. Once access is available, follow this onboarding procedure instead of asking the owner to explain the game again.

## Mandatory first response procedure

1. Open and read `README.md`.
2. Read this file in full.
3. Read `PROJECT_STATE.md` and the latest entry in `ProjectManagement/PROGRESS_LOG.md`.
4. Read `Documentation/DECISIONS.md` and `Documentation/OPEN_QUESTIONS.md`.
5. Read `Documentation/GAME_VISION.md`, `Documentation/GAMEPLAY_SPEC.md`, and the domain documents relevant to the requested task.
6. Inspect actual code, Unity assets, scenes, commits, and tests relevant to the task. Documentation describes intent; the project files establish implementation.
7. Summarize internally (or briefly to the owner) the current priority, verified state, unresolved decisions, and the exact next step.
8. Do not ask the owner to repeat information already documented. Ask only for a genuinely missing decision or permission.

## Authority and conflict resolution

Use this priority order:
1. The project owner's newest explicit instruction.
2. The latest approved decision recorded in `Documentation/DECISIONS.md`.
3. Current domain specifications in `Documentation/`.
4. Current project implementation as evidence of what exists (not as authority to redefine design).
5. Older progress notes, proposals and archived ideas.

If sources conflict, do not silently choose one. Identify the conflict, follow the newest explicit owner decision, and update the affected canonical document after authorization or as part of the requested task.

## What the game is

Mom, I'm Late!!! is a 3D mobile urban-maze game about getting from the protagonist's apartment to school before the deadline while collecting required objects. It is not an endless runner and must not be redesigned as one. Chapter 2, Metropoli, is planned as 100 fixed deterministic levels; Chapter 1 is a five-level tutorial. The immediate production priority is Chapter 2, Level 1.

Read the detailed specifications rather than inferring mechanics from this short summary.

## Required status discipline

Every feature must be described as one of:
- PROPOSED
- APPROVED
- PLANNED
- IN_PROGRESS
- IMPLEMENTED
- TESTED
- BLOCKED
- DEFERRED
- REJECTED

"Approved" does not mean implemented. "Implemented" does not mean tested. A test claim must name the test and its result.

## Working protocol

- ChatGPT: project coordinator, requirements clarification, consistency review, beginner-friendly technical guidance.
- Codex: primary implementation agent when connected to the project workspace.
- Claude: independent reviewer by default; read-only unless the owner explicitly delegates implementation.
- Gemini, Grok, Kimi, Copilot and other agents: follow the same repository contract; no assumed role or access.
- The owner makes all product decisions and authorizes destructive or externally visible actions.
- Never assume that another assistant's claimed work is synchronized. Inspect the actual branch and files.
- Do not run simultaneous edits against the same files.
- Do not commit, push, merge, reset, rebase, force-push, or delete content without the permissions and approval required by the owner.
- Do not install packages, change Unity versions, or add paid services without explaining the reason and obtaining approval.
- Do not create backup copies of files already safely stored in Git unless the owner specifically requests them.

## When work changes

For a design decision:
1. Update the canonical domain document.
2. Add or amend the decision record in `Documentation/DECISIONS.md`.
3. Update `Documentation/OPEN_QUESTIONS.md` if an item is resolved or newly discovered.
4. Update roadmap/tasks only if scope or priority changes.

For implementation:
1. Inspect current branch and working tree.
2. Implement the smallest coherent change.
3. Run relevant tests or checks.
4. Record changed paths, commit/branch, tests and limitations.
5. Update `PROJECT_STATE.md` and append to `ProjectManagement/PROGRESS_LOG.md`.

For a new idea:
1. Add it to `Ideas/IDEA_INBOX.md`.
2. Do not treat it as approved until the owner explicitly approves it.
3. If approved, move/update it in the appropriate idea register and domain specification.

## Required completion report

- Task
- Status before and after
- Files changed
- Implementation or decision
- Validation performed and exact result
- Not validated / remaining risks
- Branch and commit reference, if applicable
- Documentation updated

## Start work

After onboarding, continue from the latest state in `PROJECT_STATE.md`. The current priority is Chapter 2, Level 1. Do not restart audits or redesign already approved systems unless requested or a concrete inconsistency requires it.
