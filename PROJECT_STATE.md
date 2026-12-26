# Project State — Mom, I'm Late!!!

**Last updated:** 2026-12-26  
**Current production priority:** Establish and pass the detailed stylized-3D asset quality gate with one Apartment 01 prototype; validate the Blender Asset Browser and Blender-to-Unity workflow; then continue the distinct building catalogue and modular road kit before the owner assembles Chapter 2 — Metropoli, Level 1 manually in Blender.  
**Current Unity baseline:** Unity 6 / Editor 6000.6.5f1 / URP 17.2.1 reported by the owner.  
**Primary 3D creation environment:** Blender 5.3.1.

## Latest effective owner decisions — 2026-12-25

- Blender 5.3.1 is the primary environment for modeling assets and manually assembling maps. Unity remains the runtime/game engine for gameplay, physics, collision, UI, scene management and Android builds.
- The intended workflow is to assemble the level visually in Blender and import the already-composed map into Unity.
- The owner will build Chapter 2, Level 1 personally. AI agents must not determine or construct its building placement, street layout, school placement or spawn placement on the owner's behalf.
- The map is a finite, closed rectangular area. Its exact dimensions are intentionally undecided and will be determined by the owner while assembling it. The player spawn and school are both inside the boundary. The area outside the boundary must remain empty.
- Tall, strategically placed buildings form the visible maze boundary and block distant sightlines. Unity must also provide reliable collision geometry/barriers so the player cannot leave the playable area through gaps or exploits.
- The initial urban asset target is **at least 11 distinct building types**. The school is a separate special building and does not count toward the 11.
- Five building concepts currently form the starting set: Apartment 01, Bakery, Bookshop, Corner Café and Apartment 02. The four concepts in the PDF supplied on 2026-12-24 are approved as visual direction. They are not yet confirmed as actual Blender source models, FBX exports or Unity prefabs.
- The first Claude task is to propose six additional visually distinct building types and present them for owner review. Long-term expansion toward approximately 200 building types is an aspiration, not a current production requirement.
- Buildings should be tall, may have short or very long facades, and should generally avoid excessive depth. Do not treat unapproved example dimensions as fixed rules. The 5 × 5 m Corner Café is accepted.
- The road kit follows the initial building set. Road designers may propose sensible measurements and modular types; the owner will review the results. Road surface and sidewalks should be integrated in the modules where practical.
- The owner selected Blender Asset Browser as the asset-library workflow.
- Current preferred workflow proposal: a reusable Blender asset-library file and a separate Blender file for the owner's Level 1 assembly. Validate the actual Asset Browser linking/placement workflow before treating the exact file layout as implemented.
- Props such as trees, lamps, fire hydrants, benches and signs are a later priority. The final protagonist model/rig/animations are also later; a simple 1.70 m dummy is sufficient as a temporary scale reference.
- **AI contributor permissions (updated 2026-12-26):** Claude, Codex and ChatGPT are all authorized to modify the canonical repository and perform implementation work when assigned. Claude may perform both GitHub/documentation coordination previously handled by ChatGPT and implementation previously handled by Codex. Assign one active writer per task/file set and coordinate to avoid conflicts. See `AI_Context/AGENT_ROLES.md` and `AI_Context/AI_COLLABORATION.md`.

## New Chapter 2 Level 1 visual reference and gameplay refinements — 2026-12-25

- Recorded the owner-uploaded five-page file as **[C2_L01 Gameplay Reference — Attempt 01](References/Gameplay/Chapter_2_Level_1/README.md)**. The original PDF is now uploaded and verified in GitHub at [C2_L01_immagini.pdf](References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf) (13,563,921 bytes; five pages).
- Page 2 shows the full city from an elevated isometric angle; page 3 shows the top-down plan with home/start, school, proposed item positions, route alternatives A/B/C and dead ends. The overall labyrinth structure and route topology are accepted as the current baseline. Improve the existing model; do not replace the maze or redesign its route network without explicit owner approval.
- Page 1 shows exit from home, approach toward the roundabout and school gate; page 4 shows the school/courtyard; page 5 shows the street canyon.
- The first attempt is not accepted as final visual quality. The protagonist looks too small relative to the buildings; building and road detail are insufficient; road markings and signage need substantial improvement.
- Latest camera behavior: preserve the default elevated height and downward angle, but lock both vertical parameters. The player rotates the camera horizontally through finger swipes. Character turns must not auto-rotate or recenter the camera. The camera may track player position while keeping its viewing direction independent from character steering.
- All future gameplay reference images must be landscape/horizontal, preferably 16:9; portrait gameplay views are not acceptable.
- HUD: joystick bottom-left; minimap above the joystick; compact but legible current time top-left; objective list beneath it, hollow circles for uncollected items and filled circles for collected items; yellow school-bell/deadline time top-right; pause symbol farther right.
- Future gameplay reference sets must be stored as sequentially numbered separate files. Never overwrite Attempt 01 when creating Attempt 02 or later.
- These decisions are recorded in D-035–D-039 and the relevant gameplay, level-design and visual specifications.

## Latest storage, modular-asset and performance decisions — 2026-12-25

- The owner's current preferred target is for the **complete planned game** (all planned chapters, buildings, characters/skins, audio and other required content combined) to require ideally less than **1.0 GB of download**.
- Approximately **1.1–1.2 GB** may be tolerable if the content justifies it. Above approximately **1.2 GB** should trigger a serious optimization/re-scope review and a clear report to the owner.
- The earlier **2 GB** figure remains a provisional outer ceiling, not the target. The owner explicitly described these size expectations as current thoughts that may be revised.
- The size target applies to the entire planned game, not only the initial installation. Splitting chapters into later downloads changes when data is downloaded, not the total bytes required to obtain every planned chapter.
- The first release is offline. Do not implement multiplayer, networking or online-only services now. A future online mode is outside the present scope.
- Visual target: detailed, clean, colorful stylized 3D; not pixelated or unnecessarily simplified. AAA/GTA 6-level visual complexity is not required.
- Performance target: very fluid on Android. No fixed FPS target or minimum device matrix has been approved yet; define and test these on representative devices.
- Adopt a modular building architecture: create a shared catalogue of windows, doors, balconies, railings, cornices, roofs, awnings, shopfronts, signs, materials and other recurring parts. Compose many distinct building Prefabs by referencing the same canonical Mesh, Material and Texture assets.
- A 1 MB example window reused by 200 buildings is still one shared mesh asset plus per-instance/reference data, not automatically 200 MB. Moving/rotating/scaling an instance does not create a new mesh. A genuinely different shape that is saved as a new mesh adds incremental mesh data. Similar appearance alone does not cause automatic deduplication; shared asset references must be preserved through Blender export and Unity import.
- The actual Blender-to-Unity shared-reference workflow is not yet validated. Test a small component kit and at least two building Prefabs before mass production.
- Distinguish download size, installed storage, runtime RAM/GPU memory and rendering performance. LOD and culling primarily reduce rendering work and do not automatically reduce package size; additional LOD meshes can increase stored content.
- Candidate optimizations include shared assets/materials, Android texture compression, mesh/audio compression, suitable LODs, frustum culling, tested occlusion culling, GPU instancing/SRP Batcher-compatible material organization and loading only the active level into runtime memory. Profile before enabling or standardizing them; some options can increase memory or CPU cost.

## Documentation architecture — 2026-12-25

The documentation repository has been reorganized into topic-specific files. Start from [Documentation/README.md](Documentation/README.md), then open the specialist specification for the relevant task.

- Asset authoring: [Documentation/ASSET_PIPELINE.md](Documentation/ASSET_PIPELINE.md) and [Documentation/Assets/README.md](Documentation/Assets/README.md).
- Modular buildings: separate documents for building system, component catalogue, Prefabs/shared references, materials/textures and geometry budget.
- Roads/environment: separate modular road-system and environment-prop specifications.
- Character/audio assets: separate character/skin and audio specifications.
- Unity: [Documentation/Unity/README.md](Documentation/Unity/README.md), including project baseline, Blender-to-Unity import and Android player configuration.
- Technical architecture: [Documentation/TECHNICAL_ARCHITECTURE.md](Documentation/TECHNICAL_ARCHITECTURE.md) and [Documentation/Technical/README.md](Documentation/Technical/README.md).
- Android: dedicated documents for size budget, texture/mesh/audio compression and profiling.
- Rendering: dedicated documents for LOD, frustum culling, occlusion culling and batching/GPU instancing.
- Runtime memory, Google Play delivery and offline requirements each have their own documents.

The root asset/technical files are indexes, not duplicate full specifications. Keep every specialist document focused on one responsibility and update the indexes when adding new subjects. This reorganization changes documentation only; it does not mean Unity scenes, prefabs or player settings were modified.

## Previously approved game design

- The game is a 3D urban maze played from an elevated third-person camera. It is not an endless runner.
- Chapter 2, Metropoli, is planned as 100 fixed deterministic levels.
- Chapter 1 contains five tutorial levels and follows the completion of Chapter 2, Level 1.
- Gameplay starts at 06:35. Arrival by 07:50 earns full time credit; 07:55 is the deadline/failure time. Time conversion still requires play testing.
- Score is 0–10; stars are based on improvement over personal best; XP is cosmetic only. Exact formulas remain unresolved.
- Initial world has no traffic or pedestrian crowds; only the protagonist and school gatekeeper are planned people.
- Protagonist is a 16-year-old boy, 1.70 m tall, with red hoodie and blue backpack as the approved base concept.
- Collectibles currently include student card, daily book and transport card; the fourth required item remains undecided. The owner has asked not to make collectible objects a current asset-budget priority while their role is being reconsidered.

## Recent work reviewed — 2026-12-24/25

### Four-building concept PDF
The owner reviewed the five-page PDF containing:
- Bakery — 3.50 × 3.00 × 9.80 m concept.
- Bookshop — 4.50 × 3.00 × 12.50 m concept.
- Corner Café — 5.00 × 5.00 × 9.80 m concept.
- Apartment 02 — 4.00 × 2.50 × 15.20 m concept.

The owner likes and accepts the four designs as the initial visual direction. The PDF should be translated into English. Its stated 29k–44k triangle counts are concept complexity estimates requiring optimization and real-device validation. Do not claim these assets are production-ready.

### Apartment 01 blockout
A C# Unity Editor script named MilBlockoutApartment01.cs was supplied in the conversation. It builds a simple verification scene with an apartment blockout, a 1.70 m dummy, four camera views and dimension checks. It is a temporary verification tool, not a finished model or prefab. Its author stated that validation was simulated and not performed in the actual Unity editor; do not claim real Unity compilation or runtime success until tested.

### Character visual
The owner accepts the current simple character appearance as a provisional visual starting point. The simple dummy in the blockout is only a scale/reference object, not the final rigged, animated protagonist.

## Recent AI output reviewed — 2026-12-25

- A Claude Sonnet 5.6 Blender-generation script sample was reviewed as part of a model/power comparison. The received code excerpt was incomplete and ended mid-loop; no `.blend` or `.png` artifact was available for independent inspection. Claude's reported Blender execution and 14 checks therefore remain unverified and are not counted as completed asset work or tests.
- No implementation progress is inferred from this benchmark. The Blender Asset Browser proof, production building models, road kit and Level 1 assembly remain at their previously recorded statuses.

## Current implementation evidence

| Area | Status | Evidence |
|---|---|---|
| GitHub canonical memory | IMPLEMENTED | Current repository documentation and history. |
| Apartment 01 visual reference | APPROVED | Owner-approved project reference; original image binary still needs to be stored in References. |
| Four additional building concepts | APPROVED AS CONCEPTS | Five-page PDF supplied in conversation; no .blend/.fbx/prefab confirmed. |
| Blender Asset Browser pipeline | PLANNED | Owner selected this workflow; working demonstration not yet verified. |
| At least 11 urban building concepts | IN_PROGRESS / PLANNED | Five existing concepts; six additional concepts requested from Claude. |
| Road asset kit | PLANNED | Measurements and final module catalogue not yet approved. |
| Chapter 2 Level 1 visual reference | UPLOADED AND VERIFIED | Five-page Attempt 01 PDF is committed at `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf` (13,563,921 bytes); metadata and assessment are in the adjacent README. |
| Chapter 2 Level 1 map | OWNER TO ASSEMBLE | No final layout exists in the repository; owner will build it manually in Blender. |
| Apartment 01 C# blockout | SUPPLIED / NOT TESTED IN UNITY | Script provided in conversation; actual editor test not yet verified. |
| Final protagonist model and animations | PLANNED | Provisional appearance accepted; production model not yet available. |
| Android build / playable level | NOT VERIFIED | No reproducible compile, play-mode or device test result recorded. |
| Modular building-component library | PLANNED | Design principle documented; no production component set verified. |
| Android full-game size baseline | NOT MEASURED | No representative Android build/Play delivery report recorded. |
| Android performance baseline | NOT MEASURED | No Profiler/device FPS, CPU/GPU or RAM measurements recorded. |

## Immediate production sequence

1. Obtain six additional building concepts and translate the four-building PDF into English.
2. Validate a simple Blender 5.3.1 Asset Browser workflow with one real test asset.
3. Build a small modular component proof (for example one window, balcony and cornice) and verify that two or more building Prefabs share the same imported Mesh/Material/Texture references.
4. Measure the first component kit and representative building in the Unity Android build; record download contribution, installed storage and runtime memory separately.
5. Create and approve the first 11 urban building models as actual editable Blender files and suitable Unity exports.
6. Design and produce the modular road kit with integrated sidewalks where practical.
7. Owner manually assembles the entire Chapter 2, Level 1 map in Blender, including the enclosed rectangle, spawn, school, streets and roundabouts.
8. Add secondary environment props.
9. Produce the final protagonist model, rig and required animations.
10. Import the assembled map and assets into Unity; implement gameplay, collisions, interface, success/failure flow and Android builds.
11. Build Chapter 1's five tutorial levels after Chapter 2, Level 1 is complete.

## Working constraints

- Give the owner precise, copy-paste-ready PowerShell instructions, preferably one action at a time.
- Do not ask the owner to repeat decisions already recorded here.
- Let the asset designer propose measurements and options; clearly distinguish proposals from approved constraints.
- Do not generate or assemble the first level map on behalf of the owner.
- Prefer free, reliable, simple tooling.
- Avoid redundant backups and duplicate copies.
- Never claim compilation, rendering, import, runtime behavior or device validation without performing the corresponding test.


## Repository verification — 2026-12-26

- Re-read the current project state, progress history, decision register, AI collaboration policy, agent roles, status/evidence rules, documentation index and asset-pipeline index from the GitHub default branch.
- Independently fetched the canonical five-page file at `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf` from the current branch. The file is present and retrievable; the prior upload record remains valid. A later cleanup commit titled `Remove corrupted upload (binary transfer not supported); will be re-uploaded manually` does not make this canonical path unavailable.
- Repository history contains commit `98d73dc1c6b4442f006c36175c61430c32e8bf5a` titled `Add Attempt 01 gameplay photo: C2_L01_camera_di_gioco.jpg (owner request)`. The expected path `References/Gameplay/Chapter_2_Level_1/C2_L01_camera_di_gioco.jpg` could not be fetched (404), so the image is **not** counted here as a verified stored reference. Its actual repository path/content remains unresolved.
- No new Blender model, FBX, Unity Prefab, Unity scene, playable level, compilation, Android build or device test was verified in this review.
- The current single-writer rule (ChatGPT only) and D-034 remain consistent across the decision register and AI collaboration documents.


## Art-quality direction update — 2026-12-26

- The owner reviewed the second Claude visual attempt and the three graphics-technique tutorial videos. The attempt improved road markings, signs, labels and some facade accessories, but did not meet the required modeling quality for buildings or protagonist. Flat box-like facades and line-like windows are explicitly rejected as production-quality assets.
- The target remains the approved colorful, polished stylized 3D cartoon direction—not photorealism and not minimalist low-poly. The required improvement is in actual geometry, architectural depth, component craftsmanship, materials, shading, lighting and rendering quality.
- New canonical acceptance specification: [Documentation/ART_QUALITY_STANDARD.md](Documentation/ART_QUALITY_STANDARD.md). D-040 records this direction.
- Production sequence is changed: first create and review one detailed Apartment 01 quality prototype; do not mass-produce more building types or proceed to broad asset production until this quality gate passes. Keep the approved facade color (#FED8B1), three floors, two main-facade windows per floor, reduced depth and established design reference.
- The final protagonist must eventually be a fully designed 3D character with proper anatomy, clothing volume/details, hair/face, backpack and shoes. The 1.70 m dummy remains a temporary scale reference only.
- The three tutorial videos are technique references, not a requirement to copy every effect. Apply suitable modeling, shading, PBR, lighting and optimization techniques selectively. Displacement, subsurface scattering, volumetrics and costly real-time effects require a demonstrated visual benefit and Android profiling before adoption.
- Claude's immediate task is now a single Apartment 01 quality prototype and a concrete, evidence-based production workflow. Claude is authorized to modify GitHub and perform implementation work when assigned, alongside Codex and ChatGPT. The owner retains all Chapter 2 Level 1 layout decisions and assembly.
- No new production model, Blender execution, Unity import or Android performance test is claimed by this documentation update.
