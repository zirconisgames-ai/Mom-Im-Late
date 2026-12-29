# Current Tasks

## Highest priority — Apartment 01 completion and next building assets

- [x] Create and inspect the Apartment 01 Blender source as the first architectural quality benchmark; owner accepted the architecture as the first completed building.
- [x] Export and round-trip audit the Apartment 01 FBX: 54 objects (53 mesh + 1 Empty), 18 materials, 29,118 faces, zero invalid material indices.
- [x] Import the earlier FBX into Unity and create 18 URP materials from 36 PNG textures.
- [x] Create and verify `MIL_Building_Residential_Apartment_01.prefab`; the owner visually confirmed the building appears when placed into a Unity scene.
- [ ] Owner visually reviews the latest Apartment 01 vegetation revision. The source is saved, but this pass is not yet approved.
- [ ] After vegetation approval, re-export the current Blender source, refresh the Unity FBX import and update/rebuild the existing Prefab. Current Unity FBX/Prefab still contain the earlier vegetation.
- [ ] Verify the Blender 5.3.1 Asset Browser/shared-component workflow with one canonical component and at least two distinct building Prefabs.
- [ ] Build the Pharmacy as the next single building prototype, following `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`; submit renders and measured .blend evidence for owner review.
- [ ] After Pharmacy review, build the owner-requested Salumeria/Macelleria and then select the remaining proposed typologies needed to reach at least 11 urban building types.
- [ ] Create the separate special school building; it does not count among the 11.
- [ ] Design the modular road kit with integrated sidewalks where practical; designer proposes dimensions for owner review.
- [ ] Create `MIL_Railing_Pedestrian_Low_01`, a low black ornamental metal railing based on Streetscape Reference 01; propose dimensions for owner review.

## After initial asset approval

- [ ] Owner manually assembles Chapter 2, Level 1 in Blender.
- [ ] Keep spawn and school inside the closed rectangular boundary; leave exterior area empty.
- [ ] Review the completed map visually without changing its layout without owner permission.
- [ ] Add secondary environment props.
- [ ] Create final protagonist model, rig and animations.
- [ ] Export/import map and assets into Unity and implement gameplay.

## Awaiting owner decision or test

- [ ] Decide fourth mandatory collectible.
- [ ] Finalize time conversion after Unity play testing.
- [ ] Finalize scoring and star formulas.
- [ ] Owner determines exact Level 1 map dimensions and layout during Blender assembly.
- [ ] Review designer-proposed building and road dimensions.

## Validation

- [ ] Verify Blender Asset Browser placement/linking with an actual test asset.
- [ ] Verify Blender-to-Unity import on the actual project.
- [ ] Establish reproducible Unity compile/play-mode validation.
- [ ] Establish Android build and target-device performance checks.
