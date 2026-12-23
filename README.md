# MOM, I'M LATE!!!

> **Canonical project memory and development entry point.**
> This repository is the source of truth for the game's approved design, open ideas, technical implementation, decisions, and latest verified progress.

**Repository:** https://github.com/zirconisgames-ai/Mom-Im-Late  
**Project status:** Pre-production foundation; clean Unity project exists locally, but this repository currently documents the project and does not claim that game systems are implemented.  
**Current priority:** Complete Chapter 2 — Metropoli, Level 1. Chapter 1's five tutorial levels follow afterwards.

## Start here (for every human or AI assistant)

1. Read this file completely.
2. Read [AI_START_HERE.md](AI_START_HERE.md). It contains the mandatory onboarding procedure and links to the authoritative documents.
3. Read [PROJECT_STATE.md](PROJECT_STATE.md) for the latest verified state and the last work item.
4. Read [DECISIONS.md](Documentation/DECISIONS.md) and the domain documents relevant to your task.
5. Inspect the actual Unity project/repository state before claiming anything is implemented.

Do not rely on an old conversation, an assumed memory, or this README alone when a task requires more detail. If a newer explicit decision from the project owner conflicts with older documentation, the owner's newer decision wins and the documentation must be reconciled.

## What this repository contains

- **Project memory:** vision, gameplay, world, characters, progression, visual and audio direction.
- **Production planning:** chapters, level briefs, asset catalogue, roadmap, tasks, issues and progress log.
- **AI interoperability:** portable instructions for ChatGPT, Claude, Codex, Gemini, Grok, Kimi, GitHub Copilot and other assistants.
- **Unity project:** the actual Unity project will be stored under `UnityProject/` when it is intentionally added. Documentation is not proof of implementation.

## Project at a glance

Mom, I'm Late!!! is a 3D mobile game built around navigating a structured urban maze to reach school on time while collecting required items. It is not an endless runner. Chapter 2, **Metropoli**, is planned as 100 fixed, deterministic levels. Chapter 1 contains five tutorial levels.

The protagonist leaves home at 06:35. The school deadline is 07:55; arriving by 07:50 earns full time credit. The player must reach the school gate and collect required items. The current visual target is a colorful, stylized 3D mobile-game presentation viewed from a high, close third-person camera.

See [Documentation/GAME_VISION.md](Documentation/GAME_VISION.md) and [Documentation/GAMEPLAY_SPEC.md](Documentation/GAMEPLAY_SPEC.md) for the full approved scope and unresolved items.

## Status vocabulary

- **PROPOSED:** discussed, not approved.
- **APPROVED:** explicitly accepted by the owner.
- **PLANNED:** scheduled or specified, not yet implemented.
- **IN_PROGRESS:** implementation has started.
- **IMPLEMENTED:** present in the project; not necessarily validated.
- **TESTED:** passed a named, reproducible test.
- **BLOCKED:** cannot proceed until a dependency or decision is resolved.
- **REJECTED / DEFERRED:** not part of the current implementation scope.

Never upgrade a status without evidence. A design document does not prove that a feature exists in Unity.

## Repository map

- `AI_START_HERE.md` — universal AI onboarding.
- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `GROK.md`, `KIMI.md` — assistant-specific entry instructions.
- `PROJECT_STATE.md` — latest known state and last-work record.
- `Documentation/` — authoritative design and technical specifications.
- `Ideas/` — ideas and their decision states.
- `GameContent/` — chapter, level, asset and content records.
- `ProjectManagement/` — roadmap, tasks, progress and known issues.
- `AI_Context/` — collaboration roles and handoff protocol.
- `References/` — approved visual references and their provenance.
- `UnityProject/` — reserved for the actual Unity project.

## Contribution rules

1. Preserve the owner's latest explicit decisions.
2. Update the relevant source document when a decision changes; avoid conflicting duplicate specifications.
3. Record new ideas in `Ideas/IDEA_INBOX.md` until explicitly approved.
4. Update `PROJECT_STATE.md` and `ProjectManagement/PROGRESS_LOG.md` when meaningful work is completed.
5. Record what changed, where, and how it was validated.
6. Do not claim tests were run if they were not.
7. Do not delete, overwrite, force-push, rewrite history, or change branches destructively without explicit owner authorization.
8. Do not add paid dependencies or services without approval.
9. Do not store credentials, tokens, private keys or personal secrets.
10. Prefer small, reviewable commits and avoid redundant copies/backups.

## Language

The canonical documentation is written in clear technical English so that AI assistants from different vendors can parse it consistently. The project owner communicates primarily in Italian. Assistants should respond to the owner in Italian unless asked otherwise, while preserving canonical technical terms and file paths.
