# Project State — Mom, I'm Late!!!

**Last updated:** 2027-01-01  
**Current production priority:** Visually review the latest Apartment 01 vegetation revision, including the subsequent compact-mass refinement saved on 2026-12-29; if accepted, refresh its FBX and Unity Prefab from the current Blender source. The Apartment 01 FBX round-trip, 18 URP materials, 36 textures and Prefab assignment were already validated against the earlier pre-vegetation FBX. The next new building prototype is the Pharmacy, followed by the owner-requested Salumeria/Macelleria and other proposed neighborhood types under `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`. The owner remains responsible for manually assembling Chapter 2 — Metropoli, Level 1 in Blender.  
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
- Immediate asset task: produce and review one detailed Apartment 01 quality prototype under `Documentation/ART_QUALITY_STANDARD.md`. Only after the owner accepts this quality gate should production resume on the remaining distinct building catalogue. Long-term expansion toward approximately 200 building types is an aspiration, not a current production requirement.
- Buildings should be tall, may have short or very long facades, and should generally avoid excessive depth. Do not treat unapproved example dimensions as fixed rules. The 5 × 5 m Corner Café is accepted.
- The road kit follows the initial building set. Road designers may propose sensible measurements and modular types; the owner will review the results. Road surface and sidewalks should be integrated in the modules where practical.
- The owner selected Blender Asset Browser as the asset-library workflow.
- Current preferred workflow proposal: a reusable Blender asset-library file and a separate Blender file for the owner's Level 1 assembly. Validate the actual Asset Browser linking/placement workflow before treating the exact file layout as implemented.
- Props such as trees, lamps, fire hydrants, benches and signs are a later priority. The final protagonist model/rig/animations are also later; a simple 1.70 m dummy is sufficient as a temporary scale reference.
- **AI repository write authority (owner reaffirmation, 2026-12-27):** ChatGPT is the only AI authorized to write to this repository. Claude, Codex and every other AI assistant are read-only: they may inspect, analyze and propose, but must not edit files, upload content or create commits. This latest explicit owner instruction supersedes D-041. See `Documentation/DECISIONS.md`, `AI_Context/AI_COLLABORATION.md` and `AI_Context/AGENT_ROLES.md`.

## Chapter 2 Level 1 gameplay decisions — 2026-12-25

- The owner previously reviewed a five-page gameplay reference and approved its broad maze organization and route topology as a design baseline. The original PDF and its associated reference-folder notes were subsequently removed from GitHub at the owner's request on 2026-12-26 because the 13.6 MB PDF was not useful/viewable in the repository. Do not treat that removed PDF as an available project artifact or rely on it as the current visual-quality reference.
- Preserve the owner-approved maze organization and route logic already captured in the current level/gameplay specifications unless the owner explicitly changes them. The removal of the PDF does not itself revoke those recorded design decisions.
- The first visual attempt was not accepted as final visual quality: the protagonist looked too small relative to buildings, and building/road detail needed substantial improvement.
- Latest camera behavior: preserve the default elevated height and downward angle, but lock both vertical parameters. The player rotates the camera horizontally through finger swipes. Character turns must not auto-rotate or recenter the camera. The camera may track player position while keeping its viewing direction independent from character steering.
- All future gameplay reference images must be landscape/horizontal, preferably 16:9; portrait gameplay views are not acceptable.
- HUD: joystick bottom-left; minimap above the joystick; compact but legible current time top-left; objective list beneath it, hollow circles for uncollected items and filled circles for collected items; yellow school-bell/deadline time top-right; pause symbol farther right.
- Future reference material should be added only when it is useful, viewable and approved by the owner; do not retain large opaque files that cannot be inspected in the repository.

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
| Apartment 01 Unity import/material/Prefab pipeline | TESTED | FBX round-trip audit passed; 18 URP materials created; Prefab verification passed. This is the pre-vegetation FBX/Prefab and must be refreshed after the current Blender source is approved. |
| Apartment 01 latest vegetation revision | IN_PROGRESS / NOT VISUALLY APPROVED | A subsequent compact-mass refinement was saved to the original Blender source on 2026-12-29; `MIL_RebuildVegetation.py` reported `RESULT: SUCCESS`. The visual result has not yet been reviewed or approved. Earlier-pass object/leaf counts do not describe this latest revision. |
| Blender Asset Browser pipeline | PLANNED | Owner selected this workflow; working demonstration not yet verified. |
| Initial urban building catalogue (minimum 11 types) | IN_PROGRESS / PARTLY PROPOSED | Five starting concepts are recorded. Pharmacy and Salumeria/Macelleria are owner-named next candidates; four additional neighborhood typologies are proposals in `NEXT_BUILDINGS_PRODUCTION_BRIEF.md`, not yet individually approved. |
| Road asset kit | PLANNED | Measurements and final module catalogue not yet approved. |
| Chapter 2 Level 1 visual reference | REMOVED FROM GITHUB | The 13.6 MB Attempt 01 PDF and its folder README were deleted on 2026-12-26 at the owner's request because the file was not viewable/useful in GitHub. Previously approved maze decisions remain documented in the specifications. |
| Chapter 2 Level 1 map | OWNER TO ASSEMBLE | No final layout exists in the repository; owner will build it manually in Blender. |
| Apartment 01 C# blockout | SUPPLIED / NOT TESTED IN UNITY | Script provided in conversation; actual editor test not yet verified. |
| Final protagonist model and animations | PLANNED | Provisional appearance accepted; production model not yet available. |
| Android build / playable level | NOT VERIFIED | No reproducible compile, play-mode or device test result recorded. |
| Modular building-component library | PLANNED | Design principle documented; no production component set verified. |
| Android full-game size baseline | NOT MEASURED | No representative Android build/Play delivery report recorded. |
| Android performance baseline | NOT MEASURED | No Profiler/device FPS, CPU/GPU or RAM measurements recorded. |

## Immediate production sequence

1. Review the latest Apartment 01 vegetation revision visually. It is saved in the current Blender source but has not yet been accepted by the owner.
2. After owner approval, re-export the updated Blender source to FBX, re-import it into Unity and refresh the existing Prefab. The current Unity FBX/Prefab still represent the earlier vegetation.
3. Validate the Blender Asset Browser/shared-component workflow with one real canonical component and at least two distinct building Prefabs. This remains unproven.
4. Produce the Pharmacy as the next distinct building prototype using `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`; submit it for owner review before batching more models.
5. After review, proceed with Salumeria/Macelleria and the remaining proposed typologies needed to reach at least 11 distinct urban building types. The school is separate.
6. Complete the modular road kit and reusable environment props after the initial building set is established.
7. Measure representative assets in Unity Android builds; record download contribution, installed storage, runtime memory and performance separately.
8. Owner manually assembles Chapter 2, Level 1 in Blender, including the enclosed rectangle, spawn, school, streets and roundabouts.
9. Import the assembled map and assets into Unity; implement gameplay, collisions, interface, success/failure flow and Android builds.
10. Build Chapter 1's five tutorial levels after Chapter 2, Level 1 is complete.

## Working constraints

- Give the owner precise, copy-paste-ready PowerShell instructions, preferably one action at a time.
- Do not ask the owner to repeat decisions already recorded here.
- Let the asset designer propose measurements and options; clearly distinguish proposals from approved constraints.
- Do not generate or assemble the first level map on behalf of the owner.
- Prefer free, reliable, simple tooling.
- Avoid redundant backups and duplicate copies.
- Never claim compilation, rendering, import, runtime behavior or device validation without performing the corresponding test.


## Apartment 01 source approval and FBX export — 2026-12-28

- The owner approved the current version of `MIL_Building_Residential_Apartment_01.blend` as the first completed building source model. No further aesthetic changes are authorized unless the owner explicitly requests them.
- Approved source file location: `C:\\Users\\Bruno\\Documents\\MIL_Rebuild_Source\\MIL_Building_Residential_Apartment_01.blend`.
- A Blender inspection reported the root object at zero location/rotation with unit scale, 53 mesh objects, and overall dimensions of approximately 5.277 × 5.334 × 10.032 m. These are the inspected model values, not newly approved design constraints for other buildings.
- FBX export was completed to `Assets/_Project/Art/Models/Buildings/Residential/MIL_Building_Residential_Apartment_01.fbx` (1,127,132 bytes; 54 selected objects). The export reported warnings concerning shared material slots.
- **Not yet verified at this 2026-12-28 export checkpoint:** importing that FBX into Unity, resulting hierarchy/material assignments, prefab creation, render appearance in Unity URP, compilation, runtime behavior or Android performance.
- The next concrete task is to inspect the exported FBX and import it into Unity, resolving only demonstrated technical issues. Do not modify the approved Blender source model without a new owner request.
- No Level 1 layout or placement decisions were made by AI; the owner retains responsibility for assembling that map.

## Repository verification — 2026-12-26

- Re-read the current project state, progress history, decision register, AI collaboration policy, agent roles, status/evidence rules, documentation index and asset-pipeline index from the GitHub default branch.
- The owner subsequently requested removal of `C2_L01_immagini.pdf` because it was a large file that could not be viewed usefully in GitHub. It and its dedicated folder README were deleted in commits `63306e7` and `dc4501f`; the PDF must no longer be described as present or verified.
- Repository history contains commit `98d73dc1c6b4442f006c36175c61430c32e8bf5a` titled `Add Attempt 01 gameplay photo: C2_L01_camera_di_gioco.jpg (owner request)`. The expected path `References/Gameplay/Chapter_2_Level_1/C2_L01_camera_di_gioco.jpg` could not be fetched (404), so the image is **not** counted here as a verified stored reference. Its actual repository path/content remains unresolved.
- No new Blender model, FBX, Unity Prefab, Unity scene, playable level, compilation, Android build or device test was verified in this review.
- At that 2026-12-26 checkpoint, D-041 had expanded AI write permissions to Claude, Codex and ChatGPT. This historical state was superseded on 2026-12-27 by D-042, which restores ChatGPT as the sole AI repository writer.


## Art-quality direction update — 2026-12-26

- The owner reviewed the second Claude visual attempt and the three graphics-technique tutorial videos. The attempt improved road markings, signs, labels and some facade accessories, but did not meet the required modeling quality for buildings or protagonist. Flat box-like facades and line-like windows are explicitly rejected as production-quality assets.
- The target remains the approved colorful, polished stylized 3D cartoon direction—not photorealism and not minimalist low-poly. The required improvement is in actual geometry, architectural depth, component craftsmanship, materials, shading, lighting and rendering quality.
- New canonical acceptance specification: [Documentation/ART_QUALITY_STANDARD.md](Documentation/ART_QUALITY_STANDARD.md). D-040 records this direction.
- Production sequence is changed: first create and review one detailed Apartment 01 quality prototype; do not mass-produce more building types or proceed to broad asset production until this quality gate passes. Keep the approved facade color (#FED8B1), three floors, two main-facade windows per floor, reduced depth and established design reference.
- The final protagonist must eventually be a fully designed 3D character with proper anatomy, clothing volume/details, hair/face, backpack and shoes. The 1.70 m dummy remains a temporary scale reference only.
- The three tutorial videos are technique references, not a requirement to copy every effect. Apply suitable modeling, shading, PBR, lighting and optimization techniques selectively. Displacement, subsurface scattering, volumetrics and costly real-time effects require a demonstrated visual benefit and Android profiling before adoption.
- Claude's immediate task is now a single Apartment 01 quality prototype and a concrete, evidence-based production workflow. Claude is authorized to modify GitHub and perform implementation work when assigned, alongside Codex and ChatGPT. The owner retains all Chapter 2 Level 1 layout decisions and assembly.
- No new production model, Blender execution, Unity import or Android performance test is claimed by this documentation update.


## Repository cleanup — 2026-12-26

- Removed `References/Gameplay/Chapter_2_Level_1/C2_L01_immagini.pdf` (13,563,921 bytes) at the owner's request because it was not usefully viewable in GitHub. Removed its now-obsolete folder README and the dedicated Attempt 01 section from `References/README.md`.
- The approved maze-topology and gameplay decisions derived from the owner's earlier review remain recorded in the gameplay/level specifications; deleting the PDF does not delete those decisions.
- The folder `References/Gameplay/Chapter_2_Level_1/` is expected to disappear automatically because it no longer contains tracked files.
- This was a documentation/reference cleanup only. No Unity project, Blender asset or gameplay implementation was modified.


## Repository authority verification — 2026-12-27

- Re-read the current state, progress history, decision register and AI collaboration documents on `main`.
- Found that D-041 and both AI collaboration documents still authorized Claude and Codex to write. This conflicts with the owner's latest explicit instruction in the current request: ChatGPT is the sole AI repository writer; all other assistants are read-only.
- Corrected the decision register with D-042 and aligned the project state and AI collaboration documents. D-041 is retained as historical and marked superseded.
- No new Blender model, FBX, Unity Prefab, Unity scene, playable level, compilation, Android build or device test was verified in this review. The recent Claude Blender code excerpt remains incomplete in the available conversation and no independently inspectable `.blend`/`.png` artifact was supplied; no implementation progress is credited from it.

## New owner-approved streetscape reference — 2026-12-27

- The owner explicitly approved the ChatGPT-generated image supplied as `Strada mediterranea colorata.webp` as the primary city-level visual reference for Mom, I'm Late!!!. The five visible building identities are: peach residential apartment, ochre bakery with red/cream striped awning, deep green/teal bookshop, terracotta corner café and lavender residential apartment.
- The image also establishes the intended public-realm finish: paved sidewalks, curb transitions, asphalt, traditional dark street lamps, planted greenery and a low black ornamental pedestrian railing. The low railing near the left lamp is approved as a reusable asset concept; exact dimensions and placement are not yet fixed.
- Reference metadata and full interpretation are recorded in `References/URBAN_STREETSCAPE_REFERENCE_01.md`, `Documentation/VISUAL_DIRECTION.md` and D-043. The image binary itself remains a conversation attachment and is not yet committed to GitHub; do not claim it is stored there.
- The image is an art-direction/street composition reference, not a top-down map or exact building-placement plan. It does not replace the maze gameplay, existing approved route logic, the elevated no-sky gameplay camera, or the owner's control of Level 1 dimensions and manual assembly.

## Claude Apartment 01 candidate received — 2026-12-27

- The owner supplied five Claude renders and the file `MIL_Building_Residential_Apartment_01.blend` for review. The visible renders show substantial improvement over the earlier primitive-block attempt: recessed/deep window assemblies, cream trim, balcony slabs/railings, planters, facade relief, entrance details and rooftop parapet/equipment.
- Static inspection of the supplied 19 MB compressed file revealed a Blender 5.3 file header after decompression and named datablocks/components for windows, balconies, doors, awning, roof elements, plants, facade components and multiple materials. This is evidence of a structured candidate file, not proof that Blender successfully opens it or that its geometry/materials are production-ready.
- Texture path strings include absolute creator-machine paths under `/home/claude/apt/textures/` alongside relative `//textures/` paths. Portability/packing must be verified by opening the file on another machine and checking missing textures; pack resources or deliver the complete dependency set before approval.
- One front render appears to show a commercial ground-floor shopfront and red awning. Verify this against the approved Apartment 01 main-facade requirements (three floors, exactly two windows per floor, facade #FED8B1, reduced depth). Do not silently change the residential building into a mixed-use/shop building without owner approval.
- Candidate status: RECEIVED / VISUALLY PROMISING / NOT YET APPROVED AS PRODUCTION ASSET. Blender opening, exact geometry counts, texture portability, Blender Asset Browser behavior, Unity import and Android performance remain unverified.
- The .blend and five renders were supplied in the conversation and are not currently recorded as committed repository assets. No Unity or Android implementation is inferred from them.

## Owner clarification: free building/road adjacency and Apartment 01 starting point — 2026-12-27

- Building typologies have unrestricted adjacency. Any building type may be beside any other type; there are no mandatory commercial pairings, residential/commercial zoning rules or fixed groups. The streetscape image's displayed sequence is not a placement plan.
- Road modules are independent of building categories and have no prescribed semantic sequence. Any module combination may be used where the physical road/sidewalk/elevation connection geometry fits. This is no forced pairing, not procedural generation: levels remain fixed/deterministic, and the owner manually assembles Level 1.
- The owner considers Claude's `A01 three quarter` render almost visually correct and chooses it plus the submitted `MIL_Building_Residential_Apartment_01.blend` as the starting basis for the first production Apartment 01 asset. Keep the candidate's proposed dimensions as provisional values and measure them in Blender before finalizing.
- Required Apartment 01 refinements: remove the red fabric awning above the entrance and replace it with a restrained residential entrance detail if needed; keep the ground-floor openings/windows as shown; correct the visually unbalanced first- and second-floor window assemblies while preserving the general facade, balconies, planters and other accepted features.
- This is approval of the direction and starting candidate, not final production acceptance. Blender opening, texture packing/portability, geometry measurements and later Unity import remain to be verified.


## Additional Apartment 01 vegetation refinement — 2026-12-29 (recorded 2027-01-01)

- In a subsequent owner session on 2026-12-29, the owner ran another refinement on the existing Apartment 01 Blender source, replacing the earlier individual-leaf treatment with more compact vegetation masses.
- The owner reported that the corrected Blender script completed successfully and saved the change in the original source file: `C:\\Users\\Bruno\\Documents\\MIL_Rebuild_Source\\MIL_Building_Residential_Apartment_01.blend`.
- This is a source-file update only. The new vegetation appearance has not yet been visually approved by the owner, and no updated FBX, Unity import or refreshed Prefab is verified.
- The previously recorded counts and geometry description for the earlier vegetation pass are historical and must not be assumed to describe the latest compact-mass revision.
- Apartment 01's approved architecture remains unchanged and must not be cosmetically modified without a new owner request. D-046 remains applicable.
- No new building, Blender Asset Browser proof, Level 1 map assembly, Android build or device-performance test is claimed.

## 2026-12-29 — Apartment 01 Unity pipeline verified; vegetation revised; next-building scope

- The owner opened the newly created Unity project at `C:\\Users\\Bruno\\Documents\\GitHub\\Mom-Im-Late` using Unity 6 Editor 6000.6.5f1 / URP 17.2.1.
- The Apartment 01 FBX was re-imported in Blender for a round-trip audit: 54 total objects (53 mesh objects + 1 Empty), 18 unique materials, 29,118 faces and zero invalid material indices. Audited bounds were approximately 5.277 × 5.334 × 10.032 m.
- The 36 source PNG textures were present in Unity. A Unity Editor builder created 18 URP Lit materials using the corresponding albedo/normal pairs and the inspected metallic/roughness values; the log reported `MIL MATERIAL BUILDER COMPLETED: 18 materials`.
- A Unity Prefab was created at `Assets/_Project/Prefabs/Buildings/Residential/MIL_Building_Residential_Apartment_01.prefab`. The builder reported `MIL PREFAB VERIFICATION: PASS`, including renderer material-slot checks. The owner dragged the Prefab into a Unity scene and visually confirmed that the building appeared. Whether that scene instance was saved is unconfirmed.
- **Important source/runtime distinction:** the Unity FBX and Prefab were created from the earlier Apartment 01 source before the 2026-12-29 vegetation edits. They do not yet include the latest vegetation. Do not describe the current Blender revision as imported into Unity.
- The owner requested a simpler, reduced-quantity plant treatment for Apartment 01: recognizable basic plants, without highly detailed individual foliage or melted/blobby masses; the foliage color was temporarily deferred.
- The first vegetation pass rebuilt five plant mesh groups, retained 10 plant objects, removed one trailing plant, generated approximately 34 simple leaf shapes and assigned `MIL_Mat_Plaster_Peach` to nine flower material slots. These counts describe that earlier pass only, not the current source.
- The approved architectural model remains the quality benchmark. The vegetation revision is a pending visual review, not a fully accepted final treatment.
- The owner requested development of the next urban buildings, specifically naming a Pharmacy and Salumeria/Macelleria. A new handoff brief was added at `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`. It records the Pharmacy as the next single prototype, the Salumeria/Macelleria as the next owner-named candidate, and four other proposed typologies to complete the minimum initial 11. Those four additional types are proposals, not owner-approved decisions.
- Repository policy D-042 remains in force: ChatGPT is the sole AI repository writer. Claude may be given an asset-production brief for local deliverables outside the repository but must remain read-only for GitHub files, uploads and commits.
- No new building beyond Apartment 01, no Blender Asset Browser proof, no Android build/performance test, and no Chapter 2 Level 1 map assembly is claimed.


## Subsequent Apartment 01 vegetation refinement — 2026-12-29 (recorded 2027-01-02)

- The owner subsequently ran `MIL_RebuildVegetation.py` against the existing Apartment 01 Blender source. The reported result was `RESULT: SUCCESS`, and the change was saved in the original source file at `C:\\Users\\Bruno\\Documents\\MIL_Rebuild_Source\\MIL_Building_Residential_Apartment_01.blend`.
- This refinement replaced the earlier individual-leaf treatment with more compact vegetation masses. The current appearance has not yet been visually reviewed or approved by the owner.
- The updated vegetation has not been re-exported to FBX or refreshed in the Unity Prefab. The Unity FBX/Prefab remain based on the earlier vegetation revision.
- Do not carry forward the earlier pass's object/leaf counts as measurements of this compact-mass revision. No new geometry counts, FBX audit, Unity import, Prefab update, build or performance test is claimed.
- The approved Apartment 01 architecture remains unchanged. D-046 remains applicable.
