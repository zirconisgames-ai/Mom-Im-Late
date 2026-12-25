# Asset Pipeline and Catalogue Rules

## Production objective

Build a reusable, permanent 3D asset library before assembling the first full level. Assets should be created and organized in Blender 5.3.1, then exported/imported into Unity for runtime use. Reuse canonical assets rather than recreating or duplicating common objects.

The asset pipeline has two equally important goals:

1. Preserve the desired detailed, clean, colorful stylized 3D visual quality.
2. Avoid storing the same geometry, textures, materials and animation data repeatedly.

Do not reduce visual quality pre-emptively to save space. First build a modular asset system, then measure its real size and runtime cost.

## Initial building target

The initial target is **at least 11 distinct urban building types**. This is a minimum first collection, not the final catalogue limit.

Five concept types currently form the starting set:
1. MIL_Building_Residential_Apartment_01
2. MIL_Building_Commercial_Bakery_01
3. MIL_Building_Commercial_Bookshop_01
4. MIL_Building_Commercial_Cafe_Corner_01
5. MIL_Building_Residential_Apartment_02

The four additional building designs shown in the owner-reviewed five-page PDF are approved as visual concepts. They are not yet confirmed as Blender source models, FBX exports or Unity prefabs.

Six more visually distinct urban building types are to be proposed for owner review. The school is a separate special building and is not included in the 11 urban types. Approximately 200 or more building types is a long-term aspiration, not a current delivery requirement.

## Architectural design guidance

- Buildings should be tall.
- Facade length may vary substantially; some buildings may be long.
- Avoid excessive building depth in general, but do not impose an arbitrary universal depth limit.
- Preserve the approved colorful stylized 3D cartoon visual family.
- Designers should propose sensible dimensions and structural variations. The owner reviews the designs; provisional examples are not binding specifications.
- The Corner Café concept at 5 × 5 m is accepted.
- Keep the Apartment 01 reference distinct from new designs; do not silently alter its approved color or other binding details.
- New building types should be visually identifiable. Reusing the same construction system must not make every facade look identical.

## MIL Modular Building System — approved architectural principle

The owner wants to create many visually distinct buildings by reusing a relatively small, high-quality catalogue of common architectural components. The buildings shown in the 2026-12-25 reference image (Apartment 01, Bakery, Bookshop, Corner Café and tall Apartment 02) share many architectural mechanisms and visual parts. This similarity is intentional and should guide the production system.

**Do not budget every finished building as if it were a completely independent model.** Separate the one-time cost of the shared component library from the incremental cost of each building's genuinely unique geometry, textures and details.

### Shared component families

Create reusable components where practical, including:

- Wall/facade modules and structural building sections.
- Windows in a small set of useful shapes and proportions.
- Window frames, glass, shutters and handles.
- Doors and entrance assemblies.
- Balconies, railings and supports.
- Flower boxes and reusable vegetation details.
- Cornices, decorative trims, plinths and facade borders.
- Roofs, parapets, roof access structures and rooftop details.
- Shopfronts, display windows, awnings, signs and entrance details.
- Reusable ventilation units, chimneys and small rooftop equipment.
- Common materials, shaders and texture sets.

A building can combine these components in different arrangements, proportions, colors and counts. Add a new component only when it creates a real visual or functional difference that cannot be achieved sensibly with existing components and supported variants.

### How reuse must work in the actual files

Visual similarity alone is not asset reuse. The actual Unity assets must reference the same canonical Mesh, Material and Texture assets.

Preferred pattern:

1. Model a component once in Blender and register it in the chosen Blender Asset Browser library.
2. Export/import that component as a canonical Unity asset once, preserving its identity and reusable mesh/material references.
3. Create a Unity Prefab for the component when a reusable GameObject assembly is useful.
4. Compose building prefabs from references to those canonical components. Use nested Prefabs and/or Prefab Variants where appropriate.
5. Keep genuinely unique parts as separate incremental assets, rather than copying all common parts into every building.
6. Verify after import that different building prefabs really reference the same Unity Mesh and Material assets. Do not assume Unity automatically deduplicates visually identical geometry exported independently from Blender.

The Blender-to-Unity linking/export procedure is not yet validated. Prove it with a small test set (for example one window, two building prefabs and several placed instances) before scaling up.

### Practical example: one window used by 200 buildings

Assume only for illustration that a canonical window mesh asset occupies 1 MB.

- If 200 buildings reference the exact same Mesh asset and Material/Texture assets, the 1 MB mesh data is stored once in the project/build, not 200 times. The 200 placements still have instance/object data such as transforms and renderer references, but that is not another full 1 MB mesh per placement.
- Moving, rotating or scaling the same mesh does not by itself create new mesh geometry. Scaling can distort proportions, so use it only where the result remains visually acceptable.
- Changing a material assignment or using a supported material variant does not automatically duplicate the mesh. New unique textures/material data can still add some size.
- If the shape is changed and exported as a genuinely new mesh asset, that new geometry adds its own incremental cost. It does not automatically require copying the entire building or all its textures.
- A one-millimetre edit is not a special Unity threshold. What matters is whether the final content continues to reference the same Mesh asset or whether a new Mesh asset is produced and stored.
- Two separately exported meshes that look almost identical are not guaranteed to be deduplicated by Unity. Preserve shared references deliberately.

Therefore, the recommended policy is **a curated library of reusable base shapes plus a manageable set of genuinely useful mesh variants**, not one universal window and not hundreds of unnecessary near-duplicate windows.

### Prefabs, meshes and what actually gets reused

- A Prefab is a reusable GameObject setup. A Prefab instance stores its instance/override data and references to its assets.
- Multiple Prefabs can reference the same Mesh, Material and Texture assets.
- Nested Prefabs are useful when a building is assembled from reusable component Prefabs.
- Prefab Variants are useful when a building is a controlled variation of a common base Prefab.
- A Prefab file is not a separate full copy of every referenced mesh and texture merely because it references them.
- Creating a new Prefab does not, by itself, guarantee reuse: the geometry/material references must actually point to the existing shared assets.
- Avoid exporting a complete, self-contained copy of every repeated window, door or balcony inside every building FBX if those components are intended to be shared in Unity.

### Material and texture reuse

- Share Material assets when buildings use the same surface appearance.
- Reuse shader setups and texture maps.
- Use texture atlases when they are beneficial for the specific asset family and UV workflow; an atlas is not automatically smaller or better in every case.
- Use material variants or other tested per-instance variation methods for controlled color changes.
- Avoid creating a new full-resolution texture for every minor facade color variation when a shared texture/material approach can achieve the same result.
- Track texture dimensions, formats, alpha channels and compression settings. Textures can occupy substantially more space than simple low-poly meshes.

## Modelling and mobile geometry guidance

The four building concepts in the 2026-12-24/25 material were estimated at approximately 29,000–44,000 triangles each, with a large proportion attributed to leaves and flowers. Those are concept estimates, not measured production assets or approved performance limits.

The proposal to target fewer than 5,000 triangles per building was a suggested first optimization experiment, not an unconditional final polygon cap. Do not sacrifice visible silhouette or important details just to meet an arbitrary count. Produce a representative test building, inspect it from the real gameplay camera and profile it on Android before fixing budgets.

Use geometry where it changes silhouette or remains visible at gameplay distance. Consider simpler geometry, baked details, shared components or texture details for small decorative features. Keep collision meshes much simpler than render meshes.

## Building prefab composition and rendering trade-offs

- Keep a clear building root and stable child/component naming.
- Reuse shared source meshes/materials as the default.
- Do not automatically combine every component into a unique mesh for every building: this can destroy mesh reuse and create extra geometry data.
- Do not automatically keep every tiny component as a separate Renderer either: too many renderers/material switches can increase CPU and draw-call costs.
- Choose per-building mesh combining, static batching, GPU instancing or SRP Batcher-compatible material organization only after measuring the representative scene in the actual URP project.
- Static batching can increase memory use and may duplicate geometry; never apply it indiscriminately to repeated assets.
- GPU instancing is a candidate for repeated identical meshes with compatible materials/shaders; confirm shader and device support.
- Keep visual mesh and collision representation separate where that produces simpler, more reliable physics.

## Road asset family

Produce the road kit after the initial building set. Road modules should include carriageway and sidewalks integrated where practical. Designers propose the module dimensions and a useful variety, potentially including:
- Straight segments of multiple lengths.
- Curved segments.
- T-junctions and four-way junctions.
- Roundabouts.
- Dead-end/cul-de-sac pieces.
- Other modules justified by the level-building workflow.

Specific dimensions, road widths, sidewalk widths and catalogue size are design proposals until approved by the owner. Do not assume a provisional example such as a 2 m short segment is a fixed requirement.

Road modules should also reuse common surface materials, markings, curbs and sidewalk details where practical. Repeated road placements should reference canonical assets rather than contain separate duplicate meshes.

## Other planned asset families

- Special buildings: school and related school-ground elements.
- Environment props: trees, shrubs, lamps, hydrants, benches, bins, signs, fountains and obstacles. These are lower priority than the initial buildings and road kit.
- Collectibles: student card, daily book and transport card; fourth item unresolved. Their current inclusion/importance is not a fixed production priority.
- Characters: temporary 1.70 m scale dummy first; final protagonist model, rig and animations later; school gatekeeper.
- Character skins should reuse a common rig, compatible animation clips and common body/garment parts where possible. A skin should not duplicate the whole character controller or animation system. Genuinely different body meshes, clothing meshes, textures, voice lines and animations still have incremental costs.
- Audio: reuse common effects and ambience where suitable; compress music, voice and effects according to quality and runtime requirements. The choice between gameplay music and a more realistic city soundscape remains open.

## Blender Asset Browser workflow

The owner selected Blender Asset Browser for browsing and placing reusable assets. The workflow must be demonstrated with at least one real test asset before marking the library pipeline implemented.

A separate reusable asset-library .blend and level-assembly .blend are the proposed working arrangement. Keep linked/reusable source geometry where practical and avoid needless duplication. Actual paths and linking strategy are to be confirmed through the test.

The test must establish that a component used in multiple buildings remains one canonical reusable source through the Blender-to-Unity handoff. If the export method creates independent copies, revise the export/import workflow before mass-producing assets.

## Naming and catalogue record

Use stable descriptive names prefixed with MIL_. Examples:
- MIL_Road_Straight_Short
- MIL_Road_Straight_Medium
- MIL_Intersection_Cross
- MIL_Building_Residential_Apartment_01
- MIL_Window_Rect_01
- MIL_Window_Arched_01
- MIL_Balcony_Railing_01

Avoid baking unapproved dimensions into names. Each asset record should include:
- Stable asset ID/name.
- Category and intended use.
- Dimensions and scale.
- Pivot/orientation conventions.
- Materials and color specifications.
- Shared source Mesh/Material/Texture references.
- Collider/collision notes for Unity.
- Triangle count and LOD/performance notes where relevant.
- File size of source/export asset and its measured contribution to the Android build where available.
- Source/provenance and license.
- Status: proposed, approved, in progress, modeled, exported, imported or tested.
- Blender source path and Unity import/prefab path when they exist.

## Export and validation

For each approved asset, provide editable Blender source and a Unity-compatible export (FBX unless a better justified format is approved). Preserve scale, orientation, object names, material assignments and collection organization where possible.

Test actual Blender-to-Unity import before scaling up production. Record:
- Mesh and texture asset sizes.
- Triangle/vertex counts.
- Material and Renderer counts.
- Dimensions, pivots and collision setup.
- Whether repeated building components reference the same imported Mesh/Material assets.
- LOD levels where used.
- Measured impact on a representative Android build and scene.

Do not claim an asset is Unity-ready until it has been imported and checked. Do not infer the final game size by multiplying an assumed MB figure per building.

## Reuse and integrity

- Reuse canonical assets rather than creating duplicate renamed copies.
- Do not create redundant backup assets.
- Do not claim a catalogue item exists until its actual source file is present.
- Track third-party licenses and attribution before inclusion.
- Keep first-party generated assets distinguishable from imported assets.
- The owner's 1.5–2.5 MB examples for a detailed building are planning hypotheses, not measured costs. Measure the actual assets before using per-building estimates.

## Current asset-size target

The current owner preference is for the **complete planned game** (all planned chapters, buildings, characters, skins, audio and other required content together) to require ideally less than 1.0 GB of download. Approximately 1.1–1.2 GB may be tolerable if the content justifies it; above approximately 1.2 GB should trigger a serious size review and optimization proposal. A 2 GB figure is an outer provisional ceiling from the earlier discussion, not the target and not permission to aim near it.

These are product goals, not verified build results. They may be revised by the owner. They apply to the cumulative content needed for the complete game, not only the initial installation package. Moving chapters into later downloads does not make their bytes disappear from the total content budget.

## Size and performance accounting

Always distinguish:
1. **Download size:** compressed bytes the player actually downloads from Google Play, including any required asset packs/downloads.
2. **Installed storage:** space occupied on the device after downloaded assets are installed/extracted.
3. **Runtime memory:** RAM and GPU memory while the game is running.
4. **Rendering performance:** CPU/GPU frame time, draw calls, overdraw and achieved frame rate.

LOD, frustum culling and occlusion culling primarily reduce rendering work; they do not automatically reduce the packaged download size. Separate LOD meshes can even add asset data unless the complete asset set is optimized. Texture/mesh/audio compression and removal of unused or duplicated assets can reduce package size. Texture mipmap streaming primarily controls texture memory residency, not the total number of source assets in the package.

Maintain a measured size ledger by category and by complete Android build. Do not use estimates as measured facts.

## References

- Unity LOD for meshes: https://docs.unity3d.com/es/current/Manual/LevelOfDetail.html
- Unity occlusion culling: https://docs.unity3d.com/es/current/Manual/OcclusionCulling.html
- Unity GPU instancing: https://docs.unity3d.com/ru/current/Manual/GPUInstancing.html
- Unity build-size reduction and mesh compression: https://docs.unity3d.com/ru/current/Manual/ReducingFilesize.html
- Google Play App Bundles: https://developer.android.com/guide/app-bundle/
- Google Play Asset Delivery: https://developer.android.com/guide/playcore/asset-delivery

## Status

The modular building system and size target are approved design principles. The actual component catalogue, Blender-to-Unity shared-reference export workflow, Android size ledger, LOD setup and device performance results are **not yet implemented or verified**.

