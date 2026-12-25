# MOM, I'M LATE!!!

> Canonical project memory and development record for approved design, open ideas, decisions, references and verified implementation progress.

**Current production priority:** Build and validate the first Blender asset-library workflow, reach at least 11 urban building types, create a modular road kit, then let the owner manually assemble Chapter 2 — Metropoli, Level 1.

## Current content-size and quality target

The owner's current preference is for the **complete planned game** — all planned chapters, buildings, characters/skins, audio and other required content together — to require ideally **less than 1.0 GB of total download**. Approximately 1.1–1.2 GB may be tolerable if justified by the content; above approximately 1.2 GB triggers an optimization/re-scope review. The earlier 2 GB figure is a provisional outer ceiling, not the target. These are current owner preferences and can be revised; no Android build has yet been measured against them.

The game should look detailed, clean and colorful, not pixelated or unnecessarily simplified, while remaining very fluid on Android. The initial release is offline; multiplayer/networking is out of scope.

The building catalogue must use a modular shared-component system: create canonical reusable windows, doors, balconies, railings, cornices, roofs, awnings, shopfronts, materials and textures, then compose different building Prefabs that reference the same assets. Reuse must exist in the actual Blender-to-Unity asset references; visually similar, independently imported meshes are not automatically deduplicated.

Documentation is split by responsibility. Start at [Documentation/README.md](Documentation/README.md). The main specialist indexes are:
- [Asset Pipeline](Documentation/ASSET_PIPELINE.md) and [Asset Library](Documentation/Assets/README.md).
- [Unity Documentation](Documentation/Unity/README.md).
- [Technical Documentation](Documentation/Technical/README.md).
- [Decision Register](Documentation/DECISIONS.md).
- [Current Project State](PROJECT_STATE.md).

## Repository authority and AI collaboration

The human owner has final authority over game design, priorities, scope and repository changes.

**Current repository write authority (D-034, 2026-12-25): ChatGPT is the only AI authorized to modify repository content.** Claude, Codex, Gemini, Grok, Kimi, Copilot and other assistants are read-only for this repository: they may inspect, analyze, review, write proposals and generate deliverables outside the repository when asked, but they must not edit repository files or commit/push changes. A newer explicit owner decision is required to change this rule.

Agents must coordinate before editing shared files. Avoid simultaneous conflicting changes, duplicate work and overwriting newer work. Do not perform destructive history operations or Git commit/push/pull/reset/merge operations without the owner's explicit authorization. Never store credentials or secrets.

## How to use this repository

1. Read this README and PROJECT_STATE.md.
2. Read Documentation/DECISIONS.md and the specifications relevant to the task.
3. Inspect the actual files and implementation before claiming anything exists or works.
4. Confirm which agent or person is currently editing a shared file before making conflicting changes.
5. Distinguish proposals, approved designs, created files and tested implementation.
6. If access or a test is unavailable, state the limitation.

## Game summary

Mom, I'm Late!!! is a 3D mobile game about navigating a structured urban maze to reach school on time while collecting required school-day items. It is not an endless runner. Chapter 2, Metropoli, is planned as 100 fixed deterministic levels. Chapter 1 contains five tutorial levels. The protagonist leaves home at 06:35; arrival by 07:50 earns full time credit and 07:55 is the deadline/failure time.

## Current production workflow

- **Blender 5.3.1** is the primary environment for creating and organizing 3D assets and manually assembling level maps.
- **Unity 6 (6000.6.5f1, URP)** remains the runtime/game engine for gameplay, physics, collisions, UI, scene management and Android builds.
- The assembled Blender map is exported/imported into Unity; Blender does not replace the mobile runtime engine.
- The owner will manually build Chapter 2, Level 1 in Blender. AI agents must not decide or assemble that first map on the owner's behalf.
- The initial asset target is at least 11 distinct urban building types. The school is a separate special building and does not count among the 11.
- A modular road kit follows the building set. Road dimensions are proposed by the asset designer and reviewed by the owner; provisional examples are not fixed specifications.
- The Blender Asset Browser is the chosen asset-library workflow.

## Official visual direction

The approved apartment/building reference establishes the mandatory visual family: warm peach/orange and cream architecture, blue windows, dark railings, balconies/planters, rounded stylized geometry and colorful 3D cartoon rendering. The approved gameplay reference establishes the elevated third-person camera language. See Documentation/VISUAL_DIRECTION.md. The [Chapter 2 Level 1 Gameplay Reference — Attempt 01](References/Gameplay/Chapter_2_Level_1/README.md) records the current five-page first attempt; its maze topology is accepted as the baseline, while camera behavior, landscape framing, character scale, buildings, roads, signage and HUD require improvement. The reference metadata is documented here, but the original PDF/JPG binaries are not yet stored in this repository. The four additional building concepts in the five-page PDF supplied on 2026-12-24 are approved as the initial visual direction, not yet as completed Blender models or Unity prefabs.

## Repository map

- PROJECT_STATE.md — current status and latest effective work.
- Documentation/ — focused topic-specific specifications; begin at Documentation/README.md.
  - Assets/ — Buildings, Roads, Environment props, Characters and Audio.
  - Unity/ — Unity baseline, Blender-to-Unity import and Android player settings.
  - Technical/ — Android size/compression/profiling, Rendering, Memory, Delivery and Offline.
- References/ — owner-approved visual references.
- Ideas/ — proposed, approved and deferred ideas.
- GameContent/ — chapters, levels and asset catalogues.
- ProjectManagement/ — roadmap, tasks and progress log.
- AI_Context/ — collaboration and evidence rules.
- UnityProject/ — reserved for the actual Unity project; the local project must be inspected before synchronization.
- Blender project files — planned deliverables; do not claim they are stored here until actual .blend files are committed.

## Status vocabulary

PROPOSED; APPROVED; PLANNED; IN_PROGRESS; IMPLEMENTED; TESTED; BLOCKED; DEFERRED; REJECTED. Never upgrade status without evidence. A concept render is not a Blender source model; a Blender model is not a Unity prefab; a design document is not proof of implementation.

## Maintenance rules

Preserve the owner's newest decisions. Record unapproved ideas in Ideas/IDEA_INBOX.md. Update PROJECT_STATE.md, Documentation/DECISIONS.md and ProjectManagement/PROGRESS_LOG.md after meaningful work. Report changed paths and validation honestly. No destructive history or branch operations without owner approval. Do not store credentials. Avoid redundant backups and copies.
