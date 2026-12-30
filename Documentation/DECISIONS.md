# Decision Register

This file records explicit owner-approved decisions. A proposal is not an approval. Newer owner instructions override older decisions where they conflict. Superseded decisions remain in the history.

| ID | Date | Decision | Status / notes |
|---|---|---|---|
| D-001 | 2026-12-21 | The game is a 3D urban maze in elevated third-person view, focused on reaching school on time; it is not an endless runner. | APPROVED |
| D-002 | 2026-12-21 | Immediate game priority is Chapter 2, Level 1; Chapter 1's five tutorial levels follow. | APPROVED |
| D-003 | 2026-12-21 | Chapter 2 Metropoli is planned as 100 fixed deterministic levels. | APPROVED |
| D-004 | 2026-12-21 | Gameplay starts at 06:35; full time credit by 07:50; deadline/failure at 07:55. | APPROVED; time conversion still requires testing |
| D-005 | 2026-12-21 | Score is 0–10; stars are based on improvement over personal best; XP is cosmetic only. | APPROVED; formulas unresolved |
| D-006 | 2026-12-21 | Initial foundation uses normal running; no sprint, jump, shops, leaderboards, procedural maps, interiors or moving vehicles. | APPROVED |
| D-007 | 2026-12-21/22 | Initial environment contains no traffic or pedestrian crowds; only protagonist and gatekeeper are planned people. | APPROVED |
| D-008 | 2026-12-22 | Official visual target: colorful stylized 3D mobile-game scene, elevated close third-person camera, no visible sky, running protagonist low in frame, one book ahead. | APPROVED |
| D-009 | 2026-12-22 | Protagonist is a 16-year-old boy, 1.70 m tall; red hoodie and blue backpack are the current base concept. | APPROVED |
| D-010 | 2026-12-22 | Earlier proposal to build school first, then courtyard/entry road, then roads/intersections/buildings. | SUPERSEDED as the immediate production sequence by D-016–D-023; school remains a separate special building inside Level 1 |
| D-011 | 2026-12-22 | Residential Apartment 01 facade #FED8B1, three floors, two windows per floor on the main facade, reduced depth. | APPROVED; exact full model dimensions require reference review |
| D-012 | 2026-12-22 | Character upgrade concepts: shoes, lighter pants/hoodies, lighter backpack and humorous underwear upgrade improve speed. | APPROVED concept; detailed balance unresolved |
| D-013 | 2026-12-23 | GitHub repository is the canonical cross-assistant memory for project ideas, decisions, specifications and verified progress. | APPROVED |
| D-014 | 2026-12-23 | Canonical documentation uses clear technical English and vendor-neutral AI onboarding. | APPROVED |
| D-015 | 2026-12-23 | Maintain concise latest-work state and a progress history. | APPROVED |
| D-016 | 2026-12-25 | Blender 5.3.1 is the primary environment for creating/organizing 3D assets and manually assembling maps; Unity 6 remains the runtime/game engine for gameplay, physics, collisions, UI, scene management and Android builds. | APPROVED |
| D-017 | 2026-12-25 | The owner will manually assemble Chapter 2, Level 1 in Blender. AI agents must not choose or build its layout, building placement, road network, spawn or school placement on the owner's behalf. | APPROVED |
| D-018 | 2026-12-25 | Level 1 is a finite, closed rectangular area of owner-determined dimensions. Spawn and school are both inside the boundary. The area outside the boundary remains empty. | APPROVED; exact dimensions/layout intentionally undecided |
| D-019 | 2026-12-25 | Tall buildings strategically enclose the urban maze and block sightlines. Unity must also use reliable collision geometry/barriers to prevent exiting the playable area. | APPROVED |
| D-020 | 2026-12-25 | Initial target is at least 11 distinct urban building types. The school is a separate special building and does not count among the 11. | APPROVED |
| D-021 | 2026-12-25 | Current initial building concept set is Apartment 01, Bakery, Bookshop, Corner Café and Apartment 02. The four new PDF concepts are approved as visual direction, not as finished production assets. Six additional types are to be proposed by Claude for owner review. | APPROVED / IN PROGRESS |
| D-022 | 2026-12-25 | Long-term aspiration is approximately 200 building types; this is not a current delivery target. | PLANNED |
| D-023 | 2026-12-25 | Buildings should be tall; facade length may vary, including long facades, while excessive depth should generally be avoided. The Corner Café's 5 × 5 m concept is accepted. Unapproved example measurements are not fixed requirements; designers propose dimensions and the owner reviews them. | APPROVED |
| D-024 | 2026-12-25 | Road modules should integrate the carriageway and sidewalks where practical. Designers propose a useful variety of straight segments, curves, junctions, roundabouts and dead ends; exact dimensions are proposals for owner review. | APPROVED |
| D-025 | 2026-12-25 | Blender Asset Browser is the chosen workflow for browsing and placing reusable assets. | APPROVED; working demonstration still required |
| D-026 | 2026-12-25 | The current simple protagonist appearance is accepted as a provisional visual starting point; final character modeling, rigging and animation remain later work. | APPROVED as provisional direction |
| D-027 | 2026-12-25 | All connected AI assistants may perform any project task, including repository edits, when instructed by the owner. No permanent role assignments; coordinate to avoid concurrent conflicting edits. | APPROVED |
| D-028 | 2026-12-25 | Create many distinct buildings from a shared modular architectural kit. Reuse canonical Mesh, Material and Texture assets by reference; use nested Prefabs/Prefab Variants where appropriate; add unique mesh data only for genuinely different geometry. Visual similarity alone does not guarantee asset deduplication. | APPROVED PRINCIPLE; Blender-to-Unity reference workflow still requires a real test |
| D-029 | 2026-12-25 | Current complete-game download preference: ideally below 1.0 GB for all planned chapters and required content combined. Approximately 1.1–1.2 GB may be tolerable; above approximately 1.2 GB triggers an optimization/re-scope review. The earlier 2 GB figure remains a provisional outer ceiling, not the target. | CURRENT OWNER TARGET; explicitly subject to future revision; not a measured build result |
| D-030 | 2026-12-25 | The initial release is offline. Do not implement multiplayer, networking or online-only services now. The game must be playable offline after required content is installed. A future online mode remains out of current scope. | APPROVED |
| D-031 | 2026-12-25 | Preserve detailed, clean, colorful stylized 3D quality while targeting very fluid Android performance. Do not lower visual quality pre-emptively; use shared assets, measured compression and profiling to find the balance. | APPROVED DIRECTION; device/FPS acceptance targets still to be defined |
| D-032 | 2026-12-25 | Always measure and report download size, installed storage, runtime RAM/GPU memory and frame performance separately. LOD/culling are not to be presented as automatic download-size reductions. | APPROVED TECHNICAL RULE |

| D-033 | 2026-12-25 | Organize project documentation into focused, single-purpose files with short index documents; split large mixed-topic documents rather than continually expanding them. | APPROVED |
| D-034 | 2026-12-25 | ChatGPT is the only AI authorized to write to the Mom, I'm Late!!! GitHub repository. All other AI assistants are read-only and may inspect, analyze and propose changes, but must not modify or commit repository content. | SUPERSEDED by D-041 on 2026-12-26 |

| D-035 | 2026-12-25 | Gameplay camera starts at the approved elevated height and downward angle, both vertically locked. Player manually rotates the camera horizontally by swiping; character turns must not automatically rotate or recenter the camera. Camera may track player position while keeping viewing direction independent from movement direction. | APPROVED |
| D-036 | 2026-12-25 | Gameplay is landscape/horizontal only; the phone is held horizontally. All future gameplay mockups and screenshots must be landscape, preferably 16:9, never portrait. | APPROVED |
| D-037 | 2026-12-25 | HUD layout: movement joystick bottom-left; minimap above it; compact readable timer top-left; objective list directly below with hollow/filled circles for uncollected/collected items; yellow school-bell/deadline time top-right; pause symbol farther right. | APPROVED; exact styling and dimensions to be tested |
| D-038 | 2026-12-25 | The maze topology and overall composition in C2_L01 Gameplay Reference Attempt 01 are accepted as the current baseline. Improve the existing model's visual quality without redesigning the road network or route logic unless the owner explicitly requests it. | APPROVED; concept geometry is not yet a tested Blender/Unity level |
| D-039 | 2026-12-25 | Store useful, owner-approved gameplay-reference attempts as sequentially numbered, separate files. Do not overwrite retained references; the owner may explicitly remove an obsolete or unusable reference. | APPROVED; original Attempt 01 was explicitly removed by the owner on 2026-12-26 |

| D-040 | 2026-12-26 | Raise the production art-quality bar: detailed, polished stylized 3D assets built with genuine modeling, considered materials/shading and appropriate lighting/rendering; reject primitive box buildings and placeholder-like character models as production assets. Establish a representative Apartment 01 prototype as a quality gate before mass-producing buildings. Apply advanced rendering techniques selectively and validate the actual Blender-to-Unity URP result and Android cost. | APPROVED DIRECTION; quality prototype and technical pipeline still need to be produced and tested |

| D-041 | 2026-12-26 | Authorize Claude, Codex and ChatGPT as full project contributors. Claude may perform both GitHub/documentation coordination previously handled by ChatGPT and implementation previously handled by Codex. All may edit the canonical repository and commit/push assigned work. Coordinate one active writer per task/file set; destructive history operations and substantial destructive changes still require explicit owner approval. | SUPERSEDED by D-042 on 2026-12-27 |

| D-042 | 2026-12-27 | ChatGPT is the only AI authorized to write to the Mom, I'm Late!!! GitHub repository. Claude, Codex and all other AI assistants are strictly read-only: they may inspect, analyze and propose changes, but must not edit repository files, upload content or create commits. | APPROVED; supersedes D-041 and restores the exclusive-write rule from D-034 |
| D-043 | 2026-12-27 | The owner approves the ChatGPT-generated image `Strada mediterranea colorata.webp` as the primary city-level streetscape/art-direction reference. Its five building identities (peach apartment, bakery, bookshop, terracotta corner café, lavender apartment), detailed stylized 3D quality, sidewalks/curbs/asphalt, dark street lamps, greenery and low black ornamental pedestrian railing guide the initial urban asset families. The image is a visual/street composition reference, not an exact level plan or fixed building-placement blueprint; maze gameplay topology and owner-controlled Level 1 assembly remain in force. | APPROVED; original image binary is currently attached in conversation and is not yet committed to GitHub |
| D-044 | 2026-12-27 | Building placement has no mandatory adjacency, zoning or business/residential pairing rules: any building typology may be placed beside any other at the owner's discretion. Road modules are also reusable independently of building category; there are no prescribed road-type sequences or building-to-road pairings. Physical road connections must still align geometrically at compatible connection interfaces. The streetscape reference defines asset appearance, not an ordered placement plan. | APPROVED |
| D-045 | 2026-12-27 | Use Claude's `A01 three quarter` render and `MIL_Building_Residential_Apartment_01.blend` candidate as the starting basis for the first production Apartment 01 asset, retaining Claude's proposed dimensional values as provisional measurements to verify in Blender. Keep the overall design and accepted ground-floor openings; remove the red fabric awning above the entrance and replace it with a restrained residential entrance detail; correct and visually coordinate the first- and second-floor window assemblies while retaining the approved three-floor/two-window-per-main-facade constraints, #FED8B1 facade and established balconies/planters. | SUPERSEDED by D-046; historical candidate-stage direction |
| D-046 | 2026-12-28/29 | The owner approved the current Apartment 01 Blender source as the completed architectural model on 2026-12-28. Later vegetation edits are a separate pending visual-review revision and do not revoke the architectural approval. Do not make further aesthetic changes to the approved architecture without a new owner request. The latest vegetation revision is not yet visually approved and is not yet reflected in the Unity FBX/Prefab, which remain based on the earlier source. | APPROVED; architecture accepted, vegetation revision pending owner review |

## Change procedure

When a decision changes:
1. Add a new dated decision or mark the old one superseded; do not silently erase the history.
2. Update the canonical domain specification.
3. Update open questions and roadmap/tasks as needed.
4. Explain the effect on existing implementation and content.



