# Progress Log

## 2026-12-25 — Blender-first asset workflow and Level 1 ownership

- **Owner decision:** Blender 5.3.1 is the primary environment for modeling and assembling the maps. Unity 6 remains the runtime/game engine for mobile gameplay and Android builds.
- **Owner decision:** Chapter 2, Level 1 will be assembled manually by the owner in Blender. The AI agents must not construct or decide its layout.
- **Map boundary:** finite closed rectangle, exact dimensions TBD by owner; spawn and school inside; outside area empty. Buildings provide visual enclosure/sightline blocking, with reliable Unity collision barriers also required.
- **Buildings:** at least 11 unique urban building types; school is separate. Five current concept types are Apartment 01, Bakery, Bookshop, Corner Café and Apartment 02. Four PDF concepts approved as visual direction, not as finished models. Claude is to propose six additional distinct types. Approximately 200 building types is a long-term aspiration only.
- **Architectural guidance:** all buildings should be tall, with varied facade lengths and generally limited depth. The 5 × 5 m Corner Café is accepted. Designers may propose dimensions; owner reviews them.
- **Road kit:** create after the initial building set. Carriageway and sidewalks integrated where practical. Designers propose module dimensions and variety; owner approves. No provisional example measurement becomes a fixed requirement without approval.
- **Blender workflow:** owner selected Blender Asset Browser. A reusable asset-library file and a separate Level 1 assembly file are the current proposed working arrangement; verify the workflow with one test asset before treating it as implemented.
- **Character:** current simple appearance accepted as provisional visual direction; final model/rig/animation is later. Use a simple 1.70 m scale dummy as needed.
- **AI collaboration:** supersedes the older single-writer policy. All connected agents can perform any task when instructed. No permanent agent roles; coordinate edits and avoid concurrent writes to the same files.
- **Existing Claude artifacts reviewed:** five-page PDF with four new building concepts; C# Apartment 01 blockout script and its preview images. The PDF is a concept document. The C# script was not verified in the actual Unity editor; do not claim successful Unity execution.
- **No new Blender model, FBX export, Unity prefab, playable map, or Android build was created or verified in this update.**

## 2026-12-24 — Scheduled repository and project-state review

- Read the live project state, progress log, decision register, gameplay/world/visual specifications, asset pipeline, task list, known issues and status/evidence rules.
- Confirmed that the three owner-approved original reference-image binaries were not yet stored in GitHub.
- No new Unity asset, playable level, compile result, play-mode result or Android build was verified.
- No implementation status was promoted.

## 2026-12-23 — Three official visual references and repository authority update

- Owner approved three visual references and clarified their authority: a mandatory apartment/building art-direction reference, a mandatory gameplay/camera reference and a provisional main-menu layout reference.
- The exact original reference-image binaries were not committed; only their specifications were documented.
- At that time, the owner requested ChatGPT to be the sole repository writer and other AI assistants to remain read-only. This historical collaboration rule is superseded by the 2026-12-25 decision D-027 allowing all connected agents to work when instructed by the owner.
- The repository documentation foundation and vendor-neutral AI onboarding were established.

## 2026-12-23 — Repository foundation

- Created the canonical documentation structure, decision register, project-state record, progress history and initial asset/content catalogues.
- No Unity implementation or Android build was verified.
