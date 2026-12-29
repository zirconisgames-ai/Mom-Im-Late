# Development Roadmap

## Phase 0 — Canonical project foundation
- [x] Establish GitHub as canonical project memory.
- [x] Record latest Blender-first workflow and owner-controlled Level 1 assembly.
- [ ] Add the original `Strada mediterranea colorata.webp` streetscape image binary to References when it can be committed unchanged; its approved visual specification is already documented.
- [ ] Inspect and verify local Unity project and repository synchronization.

## Phase 1 — Complete the Apartment 01 pipeline and extend the building catalogue

1. [x] Complete the first Apartment 01 architectural source model and accept it as the first-building quality benchmark.
2. [x] Export and round-trip audit the Apartment 01 FBX (54 objects: 53 meshes + 1 Empty; 18 unique materials; 29,118 faces; zero invalid material indices).
3. [x] Import the earlier FBX into Unity, create 18 URP Lit materials from 36 PNG textures, and create/verify the Apartment 01 Prefab.
4. [ ] Review and approve the latest simplified Apartment 01 vegetation pass. The current Blender source is saved; the visual treatment is not yet owner-approved.
5. [ ] After approval, refresh the FBX and Unity Prefab from the current Blender source. Existing Unity assets predate the latest vegetation edit.
6. [ ] Validate Blender 5.3.1 Asset Browser and actual shared Mesh/Material references before broad catalogue production.
7. [ ] Build a Pharmacy as the next single building prototype using `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`; owner review is the next quality checkpoint.
8. [ ] Build the owner-requested Salumeria/Macelleria after the Pharmacy review, then select remaining neighborhood typologies to reach at least 11 distinct urban building types. Additional proposed types are not approved until reviewed by the owner.
9. [ ] Produce the separate special school building; it does not count among the 11.
10. [ ] Create the modular road kit with integrated sidewalks where practical; dimensions remain proposals until owner review.
11. [ ] Model the low black ornamental pedestrian railing from Streetscape Reference 01 as a reusable environment asset; dimensions remain subject to owner review.
12. [ ] Record asset dimensions, pivot/orientation, geometry counts, materials and export status.

## Phase 2 — Owner assembles Chapter 2, Level 1

1. [ ] Owner creates the finite rectangular map boundary in Blender.
2. [ ] Owner places the buildings, roads, intersections, curves and roundabouts.
3. [ ] Owner places spawn and school inside the boundary.
4. [ ] Owner designs the route, branches, dead ends and collectible placement.
5. [ ] Review the completed map visually with the owner; do not alter its layout without permission.

## Phase 3 — Environment completion and Unity integration

1. [ ] Add secondary props: trees, lamps, fire hydrants, benches, signs, bins and other approved street furniture.
2. [ ] Create the final protagonist model, rig and required animations.
3. [ ] Export/import the assembled Blender map and assets into Unity.
4. [ ] Implement/validate movement, camera, collision boundaries, collectibles, timer, scoring and success/failure flow.
5. [ ] Test performance and controls on Android.

## Phase 4 — Chapter 1

Build the five tutorial levels after Chapter 2, Level 1 is complete and verified.

## Later expansion

Expand the road/building catalogue and develop further Metropoli levels. Approximately 200 building types is a long-term aspiration only. Additional cities and large-scale expansion remain deferred unless the owner reprioritizes them.
