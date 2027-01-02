## 2027-01-01 — Record subsequent Apartment 01 vegetation refinement

- Compared the current repository state with the owner's recent project-session information.
- The owner reported a subsequent 2026-12-29 refinement of the Apartment 01 vegetation in the existing Blender source: individual leaves were replaced with more compact vegetation masses.
- The owner reported that the corrected Blender script completed successfully and saved the change in the original `MIL_Building_Residential_Apartment_01.blend` source. This records the reported source update, not an independent visual inspection in this check.
- The latest vegetation result remains pending the owner's visual approval. The FBX and Unity Prefab still represent the earlier vegetation revision; no updated export/import or Prefab refresh is verified.
- Earlier counts/details for the previous vegetation pass are retained as historical evidence and are not applied to the latest revision.
- No new building, Asset Browser proof, Level 1 map, Android build or device test is claimed. No Unity local project files were accessed or modified.

## 2026-12-26 — Repository verification and reference-file reconciliation

- Re-read the current project state, decision register, progress history, collaboration policy, agent roles, evidence rules, documentation index and asset-pipeline index from GitHub.
- Fetched `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf` successfully from the current default branch. The five-page canonical PDF remains present despite a later cleanup commit whose message refers to removing a corrupted upload; that cleanup did not make this canonical path unavailable.
- Reconciled the earlier same-day progress entry that said the PDF binary was not yet in GitHub: that statement described the earlier point in time and was superseded by the later upload entry/commit `3323676907786b7f0cd69c182897449fbb0df2a6`.
- Repository history contains commit `98d73dc1c6b4442f006c36175c61430c32e8bf5a` titled `Add Attempt 01 gameplay photo: C2_L01_camera_di_gioco.jpg (owner request)`, but the expected path `References/Gameplay/Chapter_2_Level_1/C2_L01_camera_di_gioco.jpg` returned 404. The photo's actual path and contents were not verified and are not counted as stored.
- No Blender/Unity implementation, compilation, playable-level test, Android build or device-performance test was verified.
- Confirmed D-034 and the collaboration documents consistently reserve repository write access to ChatGPT alone.

## 2026-12-25 — Chapter 2 Level 1 Attempt 01 PDF uploaded and verified

- The owner manually uploaded the original five-page PDF to `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf`.
- Verified the file in the GitHub `main` branch: 13,563,921 bytes, five-page source document.
- The upload commit is `3323676907786b7f0cd69c182897449fbb0df2a6` (`Add files via upload`).
- Updated the Attempt 01 README, the central References index and PROJECT_STATE.md to link the actual filename and report the binary as uploaded and verified.
- The PDF was not renamed, compressed, duplicated or replaced. Future attempts must remain separate, sequentially numbered files.
- This update records a reference upload only. It does not indicate that the map was rebuilt, that Blender/Unity assets were created, or that gameplay was implemented or tested.

## 2026-12-25 — Chapter 2 Level 1 Attempt 01 reference and updated gameplay presentation rules

- At the time this entry was first written, the five-page PDF binary had not yet been uploaded. This status was superseded later on 2026-12-25 by the separate upload recorded in the entry above (commit `3323676907786b7f0cd69c182897449fbb0df2a6`); the canonical PDF is retrievable from the current branch as rechecked on 2026-12-26.
- Preserved the five-page sequence: house exit/roundabout/school gate gameplay views; full isometric city view; top-down maze plan; school courtyard; elevated street-canyon view.
- Owner assessment: overall maze structure and route topology are good and should be preserved. Future iteration should improve the existing model rather than redesigning the labyrinth.
- Identified visual weaknesses for the next concept: protagonist appears too small relative to buildings; buildings lack variety and quality; road surface, lane markings, pedestrian crossings and road signage need more coherent detail.
- Updated the camera rule: default elevated height and downward tilt remain fixed; horizontal camera rotation is controlled manually by finger swipe; character turns do not automatically rotate/recenter the camera. Camera may track player position but viewing direction stays independent from character steering.
- Confirmed landscape/horizontal gameplay only, preferably 16:9. Portrait gameplay renders are no longer acceptable.
- Recorded the new HUD layout: joystick bottom-left; minimap above joystick; compact readable time top-left; objective list below with hollow/filled state circles; yellow bell/deadline time top-right; pause button farther right.
- Established sequential reference versioning: Attempt 01 remains preserved; future attempts are added as new numbered files.
- Updated README, project state, gameplay spec, level-design standard, visual direction/guidelines, decision register and reference index.
- Repository reference PDF was optimized for storage while retaining all five pages; the page images were downsampled to 96 dpi. The original conversation upload remains unchanged in the chat. The repository copy is a visual review reference, not a high-resolution source asset.
- No Blender scene, production building model, road kit, Unity scene/prefab, playable level or Android build was created or tested by this documentation/reference update.

## 2026-12-25 — Repository write-authority correction and Claude output evidence

- Owner reaffirmed that ChatGPT is the only AI authorized to write to this repository. All other assistants are read-only and may only inspect, analyze and propose changes. This supersedes D-027 and the earlier all-agents-write policy; the decision register and AI collaboration guidance were corrected accordingly.
- Reviewed a Claude Sonnet 5.6 Blender script excerpt during a model/power comparison. The excerpt available in the conversation was incomplete; no `.blend` or `.png` output was independently available. Reported execution and 14 checks were not verified and are not counted as implementation or testing progress.
- No Unity project, Blender asset, FBX, prefab, playable level or Android build was created or tested in this review.

# Progress Log

## 2026-12-25 — Documentation reorganized into focused specialist files

- Reorganized the previous mixed-topic asset and technical specifications into dedicated files grouped by responsibility.
- Added the central documentation map at Documentation/README.md.
- Added separate asset documentation for modular buildings, component catalogue, Prefabs/shared asset references, building materials/textures, geometry budget, modular roads, environment props, character/skin reuse and audio asset design.
- Added separate Unity documentation for the reported project baseline, Blender-to-Unity asset import and Android player configuration. This is documentation only; the actual Unity Editor/project was not opened or modified.
- Added separate technical documentation for complete-game size budget, texture/mesh/audio compression, Android profiling, LOD, frustum culling, occlusion culling, batching/instancing, runtime memory/level loading, Google Play delivery and offline requirements.
- Converted Documentation/ASSET_PIPELINE.md and Documentation/TECHNICAL_ARCHITECTURE.md into short indexes to avoid duplicate long specifications.
- Updated README.md and PROJECT_STATE.md to navigate the specialist documentation.
- Recorded the owner-approved single-purpose documentation rule as D-033.
- Verified that created/updated files can be fetched from the GitHub default branch. No Unity scene, prefab, script, Player setting, Android build or device test was modified or verified.

## 2026-12-25 — Modular building system, complete-game size target and Android performance principles

- **Owner clarification:** The intended size target applies to the complete planned game, not just the first installation. Preferred total download for all planned chapters and required content is below 1.0 GB. Approximately 1.1–1.2 GB may be tolerated; above approximately 1.2 GB requires a serious optimization/re-scope review. The earlier 2 GB value is a provisional outer ceiling, not the target. The owner may revise these preferences.
- **Offline scope:** Initial game is offline. No multiplayer, networking, servers or online-only systems are to be implemented now. The game must run offline after required game content is installed.
- **Visual/performance target:** Keep a detailed, clean, colorful stylized 3D presentation; do not make assets pixelated or unnecessarily simple just to save space. The game should be very fluid on Android. No exact FPS target or minimum device matrix has yet been approved.
- **Key owner insight:** Many different urban buildings share the same architectural mechanisms and parts. The project should create a shared modular component library and assemble distinct building Prefabs from canonical reused parts.
- **Shared-asset rule:** Unity must reference the same canonical Mesh, Material and Texture assets across building Prefabs and instances. A hypothetical 1 MB window mesh used 200 times remains one shared mesh asset plus per-instance data; it does not automatically become 200 MB. Transform changes such as moving, rotating or scaling do not create new geometry. A genuinely changed shape saved as a new mesh adds incremental unique mesh data. Unity does not automatically deduplicate separate, visually similar mesh imports.
- **Architecture direction:** Use Blender Asset Browser for source components, then preserve shared asset identity during Blender-to-Unity export/import. Use Nested Prefabs and Prefab Variants where useful. Test a small library (one window and at least two building Prefabs) before mass production.
- **Performance principles:** Consider LOD, frustum culling, measured occlusion culling, shared materials, GPU instancing/SRP Batcher-compatible setup, texture/mesh/audio compression and selective level loading. LOD/culling chiefly reduce rendering work and do not automatically reduce download size. Static batching can increase memory/duplicate geometry; measure instead of applying it indiscriminately.
- **Measurement rule:** Track compressed device-specific download size, installed storage, runtime RAM/GPU memory and CPU/GPU frame performance separately. User's example values of 1.5–2.5 MB per building are hypotheses, not measurements.
- **Documentation updated:** README.md, PROJECT_STATE.md, Documentation/ASSET_PIPELINE.md, Documentation/TECHNICAL_ARCHITECTURE.md and Documentation/DECISIONS.md. Official Unity and Android documentation links were added to the technical specifications.
- **No Blender model, FBX, Unity Prefab, Unity scene, playable level or Android build was created or tested in this documentation update.** Existing UnityProject folder remains a placeholder pending inspection of the local project.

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

## 2026-12-26 — Remove oversized unreadable gameplay PDF and reconcile repository indexes

- Deleted `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf` (13,563,921 bytes) at the owner's explicit request because it was not usefully viewable in GitHub.
- Deleted the PDF-only `References/Gameplay/Chapter_2_Level_1/README.md` and removed the Attempt 01 section from `References/README.md`. The now-empty `References/Gameplay/Chapter_2_Level_1/` directory is no longer expected to exist in GitHub.
- Updated `PROJECT_STATE.md` to mark the PDF as removed, preserve previously approved maze-topology decisions in text specifications, correct the current art-quality production sequence, and remove stale claims that the PDF remains stored or that ChatGPT is the sole writer.
- Updated `ProjectManagement/TASKS.md` and `ProjectManagement/ROADMAP.md`: Apartment 01 quality prototype and owner review now precede mass production of the building catalogue.
- Updated `ProjectManagement/KNOWN_ISSUES.md` and root `README.md` to reflect the current reference status, production priority and D-041 contributor permissions.
- Repository tree and key documentation were reviewed. No Unity scenes, scripts, Blender assets, prefabs or gameplay implementation were modified. No Unity/Blender build or runtime test was performed.


## 2026-12-27 — Restore exclusive ChatGPT repository write authority

- Re-read `PROJECT_STATE.md`, this progress log, `Documentation/DECISIONS.md`, `AI_Context/AI_COLLABORATION.md` and `AI_Context/AGENT_ROLES.md` on the default branch.
- Found a direct conflict: D-041 and the AI collaboration documents authorized Claude and Codex to write, while the owner's latest explicit instruction requires ChatGPT to be the only AI writer. The current owner instruction takes precedence.
- Added D-042 to supersede D-041 and updated the current-state and AI collaboration documents. The historical D-041 entry is retained and marked superseded.
- No new production asset, Blender source, FBX, Unity Prefab/scene, playable level, compilation, Android build or device test was verified. The Claude Blender script excerpt available in recent context remains incomplete and has no independently inspectable `.blend` or `.png` artifact; it is not counted as completed work.
- No Unity-local files were accessed or changed.

## 2026-12-27 — Owner approves Mediterranean streetscape reference and submits Claude Apartment 01 candidate

- Owner approved the ChatGPT-generated `Strada mediterranea colorata.webp` as the primary city-level streetscape/art-direction reference. Its five building identities, road/sidewalk treatment, trees/planters, street lamps and low black ornamental metal railing are now documented in D-043 and `References/URBAN_STREETSCAPE_REFERENCE_01.md`.
- The streetscape image is currently an attachment in the conversation; its binary is not yet committed to GitHub. The repository records its approved content and purpose without claiming to contain the image.
- Clarified in visual specifications that the streetscape is not a top-down level plan and must not be copied as one straight row for the full maze. Gameplay route structure and owner-controlled Level 1 assembly remain unchanged. The presentation image's sky/lower street-level camera does not change gameplay camera rules.
- Received Claude's Apartment 01 candidate file and five renders in the conversation. Static inspection shows a Blender 5.3 file structure and named building/component/material datablocks, but the .blend was not opened in Blender here. Candidate is visually promising, not yet approved as a production asset.
- Texture path strings include absolute paths under `/home/claude/apt/textures/`; verify that textures are packed or portable. Check the visible commercial ground-floor shopfront/red awning against Apartment 01's approved residential facade constraints before acceptance.
- Added explicit candidate-validation and low railing tasks to the task list/roadmap. No Unity import, Prefab creation, Android build or device test is claimed.

## 2026-12-27 — Free adjacency clarification and Apartment 01 production direction

- Owner corrected the interpretation of Streetscape Reference 01: the pictured building order is incidental and carries no zoning or adjacency rules. Any building typology may sit beside any other; road modules are not paired with building categories and have no fixed semantic sequences. Actual road joins must still be geometrically continuous.
- Clarified that free adjacency does not mean procedural level generation. Authored levels remain deterministic and the owner manually chooses the Level 1 layout.
- Owner selected Claude's `A01 three quarter` render and `MIL_Building_Residential_Apartment_01.blend` as the starting basis for the first production Apartment 01 asset. The owner's requested refinement is to remove the red entrance awning, retain accepted ground-floor openings, and correct/harmonize the first- and second-floor window assemblies.
- Claude's dimensions remain provisional values to measure and verify in Blender; the file has not yet been opened in Blender in this environment. No Unity import or Android performance test is claimed.
- Added D-044 and D-045 and updated the modular building, road, level-design, visual-direction, reference, art-quality, task and roadmap documents.

## 2026-12-28 — Apartment 01 approved and FBX exported

- Owner approved the current `MIL_Building_Residential_Apartment_01.blend` as the completed first building source model; no further aesthetic edits unless explicitly requested.
- The approved source is stored at `C:\Users\Bruno\Documents\MIL_Rebuild_Source\MIL_Building_Residential_Apartment_01.blend`.
- Blender inspection reported 53 mesh objects, root location/rotation zero and scale one, and overall dimensions approximately 5.277 × 5.334 × 10.032 m.
- FBX export completed to `Assets/_Project/Art/Models/Buildings/Residential/MIL_Building_Residential_Apartment_01.fbx`; reported file size 1,127,132 bytes and 54 selected objects.
- Export emitted warnings about shared material slots. This is an item to inspect, not proof of a broken export.
- Unity import, hierarchy/material validation, Prefab creation, URP visual review, compilation, runtime and Android/device tests have not been verified. No such success is claimed.
- The next task is Unity import and validation of this FBX. Do not alter the approved Blender source unless the owner requests it.
- No changes were made to the owner-controlled Chapter 2, Level 1 layout.


## 2026-12-29 — Apartment 01 Unity pipeline verified; vegetation revised; next-building brief added

- The new local Unity project was opened in Unity 6 Editor 6000.6.5f1 / URP 17.2.1.
- The Apartment 01 FBX was re-imported into Blender for round-trip inspection. Audit results: 54 total objects (53 meshes + 1 Empty), 18 unique materials, 29,118 faces, zero invalid material indices, bounds approximately 5.277 × 5.334 × 10.032 m.
- The project contained 36 PNG texture maps. A Unity Editor builder created 18 URP Lit materials from the albedo/normal pairs and inspected Blender metallic/roughness parameters. Log evidence: `MIL MATERIAL BUILDER COMPLETED: 18 materials`.
- Created `Assets/_Project/Prefabs/Buildings/Residential/MIL_Building_Residential_Apartment_01.prefab`. The Unity builder verified that all renderer material slots reference the intended project materials; log evidence: `MIL PREFAB VERIFICATION: PASS`. The owner dragged the Prefab into a Unity scene and confirmed that the building appeared. Scene-save status remains unknown.
- The FBX and Prefab in Unity are still based on the earlier Blender source, before the 2026-12-29 vegetation revisions. They must be refreshed after the owner accepts the latest Blender appearance.
- The owner requested fewer, simpler, clearly recognizable plants for Apartment 01. The latest Blender script successfully saved the source after rebuilding five vegetation mesh groups, retaining 10 plant objects, removing one trailing plant, generating approximately 34 simple leaf shapes and assigning the facade plaster material `MIL_Mat_Plaster_Peach` to vegetation/flower slots. The latest visual result is **not yet reviewed or approved**. Backup versions were disabled and no backup was created.
- The Apartment 01 architecture remains the first-building quality benchmark; the last vegetation pass is pending visual review and must not be presented as final-approved.
- Added `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`. The owner explicitly named a Pharmacy and a Salumeria/Macelleria as desired next city buildings. Four additional candidate types are clearly marked as proposals to reach the initial minimum of 11; they are not yet individual owner approvals. The brief directs the next single asset prototype to be a Pharmacy, then owner review before broader production.
- Claude remains read-only for canonical GitHub content under D-042. The handoff can request local Blender deliverables outside the repository; ChatGPT remains the only repository writer.
- No Blender Asset Browser proof, new building source beyond Apartment 01, new Unity Prefab for the latest vegetation, Android build/performance test or Level 1 map assembly is claimed.


## 2026-12-29 — Subsequent Apartment 01 compact-mass vegetation refinement (recorded 2027-01-02)

- The owner ran `MIL_RebuildVegetation.py` against the existing Apartment 01 Blender source. The script reported `RESULT: SUCCESS` and saved the update in the original source file: `C:\Users\Bruno\Documents\MIL_Rebuild_Source\MIL_Building_Residential_Apartment_01.blend`.
- The refinement replaced the earlier individual-leaf treatment with more compact vegetation masses. The owner has not yet visually reviewed or approved this result.
- The update affects the Blender source only. No new FBX export, Unity re-import or Prefab refresh is verified; the Unity FBX/Prefab still reflect the earlier vegetation revision.
- Earlier-pass counts (five plant mesh groups, 10 plant objects and approximately 34 simple leaf shapes) must not be attributed to this newer revision. No new geometry counts or tests are claimed.
- Apartment 01's approved architecture remains unchanged. No new building or Level 1 map progress is claimed.
