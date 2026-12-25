# Project State — Mom, I'm Late!!!

**Last updated:** 2026-12-25  
**Current production priority:** Build and validate the first Blender asset-library workflow, reach at least 11 urban building types, create a modular road kit, then let the owner assemble Chapter 2 — Metropoli, Level 1 manually in Blender.  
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
- All connected AI assistants may perform any project task, including repository edits, when instructed by the owner. There are no permanent fixed agent roles. Agents must coordinate to avoid conflicting edits and duplicated work.

## Previously approved game design

- The game is a 3D urban maze played from an elevated third-person camera. It is not an endless runner.
- Chapter 2, Metropoli, is planned as 100 fixed deterministic levels.
- Chapter 1 contains five tutorial levels and follows the completion of Chapter 2, Level 1.
- Gameplay starts at 06:35. Arrival by 07:50 earns full time credit; 07:55 is the deadline/failure time. Time conversion still requires play testing.
- Score is 0–10; stars are based on improvement over personal best; XP is cosmetic only. Exact formulas remain unresolved.
- Initial world has no traffic or pedestrian crowds; only the protagonist and school gatekeeper are planned people.
- Protagonist is a 16-year-old boy, 1.70 m tall, with red hoodie and blue backpack as the approved base concept.
- Collectibles currently include student card, daily book and transport card; the fourth required item remains undecided.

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

## Current implementation evidence

| Area | Status | Evidence |
|---|---|---|
| GitHub canonical memory | IMPLEMENTED | Current repository documentation and history. |
| Apartment 01 visual reference | APPROVED | Owner-approved project reference; original image binary still needs to be stored in References. |
| Four additional building concepts | APPROVED AS CONCEPTS | Five-page PDF supplied in conversation; no .blend/.fbx/prefab confirmed. |
| Blender Asset Browser pipeline | PLANNED | Owner selected this workflow; working demonstration not yet verified. |
| At least 11 urban building concepts | IN_PROGRESS / PLANNED | Five existing concepts; six additional concepts requested from Claude. |
| Road asset kit | PLANNED | Measurements and final module catalogue not yet approved. |
| Chapter 2 Level 1 map | OWNER TO ASSEMBLE | No final layout exists in the repository; owner will build it manually in Blender. |
| Apartment 01 C# blockout | SUPPLIED / NOT TESTED IN UNITY | Script provided in conversation; actual editor test not yet verified. |
| Final protagonist model and animations | PLANNED | Provisional appearance accepted; production model not yet available. |
| Android build / playable level | NOT VERIFIED | No reproducible compile, play-mode or device test result recorded. |

## Immediate production sequence

1. Obtain six additional building concepts and translate the four-building PDF into English.
2. Validate a simple Blender 5.3.1 Asset Browser workflow with one real test asset.
3. Create and approve the first 11 urban building models as actual editable Blender files and suitable Unity exports.
4. Design and produce the modular road kit with integrated sidewalks where practical.
5. Owner manually assembles the entire Chapter 2, Level 1 map in Blender, including the enclosed rectangle, spawn, school, streets and roundabouts.
6. Add secondary environment props.
7. Produce the final protagonist model, rig and required animations.
8. Import the assembled map and assets into Unity; implement gameplay, collisions, interface, success/failure flow and Android builds.
9. Build Chapter 1's five tutorial levels after Chapter 2, Level 1 is complete.

## Working constraints

- Give the owner precise, copy-paste-ready PowerShell instructions, preferably one action at a time.
- Do not ask the owner to repeat decisions already recorded here.
- Let the asset designer propose measurements and options; clearly distinguish proposals from approved constraints.
- Do not generate or assemble the first level map on behalf of the owner.
- Prefer free, reliable, simple tooling.
- Avoid redundant backups and duplicate copies.
- Never claim compilation, rendering, import, runtime behavior or device validation without performing the corresponding test.
