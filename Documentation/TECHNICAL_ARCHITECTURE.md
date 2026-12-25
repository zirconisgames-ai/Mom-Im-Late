# Technical Architecture — Blender Authoring and Unity Runtime

## Known environment

- Platform target: Android.
- Runtime/game engine: Unity 6.
- Known editor executable: C:\\Program Files\\Unity\\Hub\\Editor\\6000.6.5f1\\Editor\\Unity.exe
- Known editor version: 6000.6.5f1.
- Render pipeline: URP; package version 17.2.1 was reported.
- Local Unity project path: C:\\Users\\Bruno\\Documents\\GitHub\\Mom-Im-Late
- 3D creation and level-authoring environment: Blender 5.3.1.
- Local project state has not been independently inspected during this documentation update. Verify before modifying or synchronizing it.

## Product constraints: storage, visuals and offline operation

### Complete-game download target

The owner's current preferred target is for the **complete planned game** to require ideally less than **1.0 GB** of total download, including all planned chapters, buildings, characters/skins, audio and other required content.

- Ideal complete-game download: less than 1.0 GB.
- Approximate tolerance range: 1.1–1.2 GB, if the content justifies it.
- Above approximately 1.2 GB: trigger a serious optimization/re-scope review and present the trade-offs to the owner.
- 2 GB: provisional outer ceiling from the earlier discussion, not the target and not permission to approach it.

The owner described these as current preferences that can be revised. Do not silently convert them into a final immutable contract.

The budget applies to the complete planned game, not only to the initial app package. If all planned chapters are eventually present on the device, count the total unique content required for the complete game even if Google Play delivers some content in separate asset packs. Staging downloads can improve the first-install experience, but it does not reduce the cumulative bytes the player must download to obtain every chapter.

Do not confuse the size of the uploaded Android App Bundle (AAB), the device-specific compressed download, the installed storage size and the runtime memory footprint. Google Play generates optimized APK splits for a device from an AAB. Play Asset Delivery can distribute game assets through install-time, fast-follow or on-demand packs; deferred packs still count toward the player's cumulative content/download experience. The delivery method is not selected yet.

Official references:
- Android App Bundles: https://developer.android.com/guide/app-bundle/
- Play Asset Delivery: https://developer.android.com/guide/playcore/asset-delivery
- Android game-size guidance: https://developer.android.com/games/optimize/game-size

### Visual quality and target performance

The owner wants a detailed, clean and colorful stylized 3D mobile game. It must not look pixelated, visibly impoverished or excessively simplified. The target is not AAA realism or GTA 6-level production; the target is attractive, readable and sufficiently detailed mobile-game presentation.

Visual quality must not be reduced pre-emptively solely because the game contains many buildings. Build an efficient modular asset pipeline and measure it before deciding that a visual feature must be removed.

The game must feel very fluid on Android. No numeric FPS target or minimum-device specification has been finalized. Define a representative low/mid-range Android device test set and agree measurable frame-time/FPS goals before final performance acceptance.

### Offline scope

The initial game is offline. Do not add multiplayer, networking, servers, online accounts or online-only gameplay systems now.

Offline operation removes networking dependencies and multiplayer complexity, but it does not remove local rendering, memory, CPU, GPU or storage costs. The game must remain playable without a network connection after its required game content is installed. A future online mode is out of current scope and must not complicate the present architecture.

If a future content-delivery method requires a chapter download, that chapter is not available offline until its download completes. Any such plan must be made explicit and must still respect the owner's cumulative full-game size target.

## Division of work between applications

### Blender 5.3.1

Use Blender as the primary environment for:
- Modeling buildings, roads, intersections, props, school and character.
- Organizing reusable assets with Asset Browser.
- Manually assembling the owner's Chapter 2, Level 1 map.
- Preparing scene objects and grouping for export to Unity.

### Unity 6

Keep Unity as the runtime/game engine for:
- Player input and movement.
- Camera and runtime gameplay.
- Physics and collision.
- Collectible and objective logic.
- Timer, scoring and progression.
- UI, menus, pause, victory/defeat and settings.
- Loading the assembled level and managing runtime state.
- Android compilation, packaging and device testing.
- Runtime profiling, LOD/culling configuration and asset/memory validation.

Blender is not replacing Unity as the mobile runtime engine. The intended pipeline is Blender authoring/assembly followed by export/import into Unity.

## Blender asset-library design and Unity asset identity

The owner selected Blender Asset Browser. A reusable asset-library .blend and a separate level-assembly .blend are the proposed working arrangement. Validate the workflow with one real test asset before treating file layout, catalog organization or linked-library behavior as implemented.

The essential requirement is that repeated components remain genuinely shared after the Blender-to-Unity handoff:

- Import a canonical window mesh/material/texture once.
- Make building/component Prefabs reference those same imported assets.
- Place the same window in many buildings through references/instances, not independent full mesh copies.
- Create a new mesh only when a genuinely different shape is needed.
- Ensure near-identical meshes exported as separate independent files are not mistakenly assumed to be deduplicated by Unity.

Example: if a hypothetical 1 MB window Mesh is referenced by 200 buildings, the Mesh data is stored as one shared asset, not 200 copies of 1 MB. The 200 placements still have instance data and runtime/rendering overhead. If the window is changed into 200 genuinely different mesh assets, each unique mesh adds its own data. A small transform change does not create new geometry; a shape edit that results in a new mesh asset does.

Use:
- Nested Prefabs for reusable component assemblies where appropriate.
- Prefab Variants for controlled variations of a base Prefab where appropriate.
- Shared Materials and Textures for recurring surface appearance.
- Separate unique mesh assets only for real shape differences.
- A measured import test to validate actual Blender/FBX/Unity references.

Do not claim that Prefabs automatically deduplicate independently imported, visually similar meshes. Asset identity/reference sharing must be deliberately preserved.

## Technical principles

- Target mobile performance and a small total content footprint from the start.
- Prefer reusable assets and authored deterministic level layouts.
- Keep gameplay systems separated from presentation where practical.
- Use explicit, stable naming conventions for assets and generated roots.
- Avoid introducing packages or external dependencies without approval.
- Preserve Unity 6000.6.5f1 and URP configuration unless migration is explicitly approved.
- Do not modify or replace unrelated scenes/assets.
- Generated content must use clearly named roots and must not destroy unrelated objects.
- Use real-world scale as a starting point and record dimensions/pivots/orientation.
- Do not duplicate asset files or create redundant backups.
- Measure before optimizing; avoid optimizing one metric at the expense of another without profiling.

## Runtime rendering and memory optimization

Evaluate the following techniques on a representative Level 1 scene. None is automatically beneficial in every configuration; enable and tune them based on Android profiling.

### Level of Detail (LOD)

Use LOD Groups for suitable buildings, trees and props. Distant objects can switch to simpler meshes based on their screen-space size, reducing GPU geometry work.

LOD is primarily a rendering-performance technique, not an automatic package-size reduction. Additional LOD meshes can increase the download size and memory footprint if all versions are included. Keep lower LODs genuinely simpler and measure the added asset data against the rendering savings.

### Frustum culling

Unity's camera frustum culling excludes renderers outside the camera view. It is a standard baseline optimization. It reduces work for objects that are not in the camera view; it does not remove their assets from the build.

### Occlusion culling

The dense building layout may be a useful candidate for occlusion culling because buildings can hide other buildings and street sections. However, Unity's occlusion system has CPU processing and baked data/runtime-memory costs. Bake and profile a representative section of the city; keep it only if the total Android result improves and visibility remains correct.

### Shared materials, batching and instancing

- Share Material assets and shaders wherever possible.
- Use GPU instancing for repeated identical meshes/materials when the shader and device support it.
- Keep materials compatible with URP's SRP Batcher where appropriate.
- Evaluate static batching selectively. It can reduce draw calls but can also increase memory use and duplicate geometry; do not apply it blindly to every repeated building component.
- Do not use dynamic batching as an automatic default. Choose a method based on the actual rendering path and Unity 6 recommendations.
- Check draw calls, SetPass calls, CPU/GPU frame time and actual batching with Unity Profiler and Frame Debugger.
- Avoid excessive numbers of independent renderers for tiny decorative pieces, but do not merge everything into unique meshes if that destroys asset reuse.

### Texture, mesh and audio compression

- Set texture maximum sizes according to the asset's visible role and target camera distance.
- Use Android-supported texture compression formats after the minimum supported device/GPU matrix is known. Compare quality and runtime memory; do not choose ASTC/ETC2 blindly for an unknown device range.
- Reuse texture maps and atlases where appropriate.
- Use mesh compression/import settings where they reduce build size without unacceptable visual distortion. Mesh compression can reduce stored data without necessarily reducing runtime mesh memory.
- Use appropriate audio compression and load settings for music, voice and short effects. Test audible quality and memory usage.
- Remove unused assets and unnecessary duplicate imports from the final build.

### Texture mipmaps and streaming

Mipmaps/texture streaming can reduce how much texture data must be resident in GPU memory for the current camera view. This is a runtime memory technique; it does not mean the project's complete texture source content is removed from the downloadable build.

### Level loading and object lifetime

The game is expected to contain fixed authored levels. Load only the active level's scene/content into runtime memory when practical, then unload it before or after transitioning to another level. This can control peak RAM/GPU memory. It does not reduce the total amount of content delivered to the device if every level is included in the complete game.

Addressables or asset-pack delivery may be considered later if the actual project needs controlled content loading or staged delivery. Do not introduce this architecture prematurely. Any separate pack/bundle dependencies must be checked for duplicated shared assets across bundles.

## Character and skin reuse

Where compatible:
- Share the character skeleton/rig.
- Reuse animation clips and the same movement/controller systems.
- Reuse common body or clothing meshes when the design allows it.
- Share materials and texture sets where possible.
- Store only genuinely new body/clothing geometry, textures, voice recordings and animation clips for a skin that differs.

A skin that changes only clothing/material appearance should not duplicate the character controller, rig and all common animations. A skin with unique body proportions, geometry, motion or voice has a real additional asset cost. Do not assign arbitrary MB estimates before the first character/skin set exists and is measured.

## Audio direction

The choice between gameplay music and a more realistic city soundscape is not finalized. Candidate sounds include footsteps/running, ambience, school bell, gate and interaction sounds, plus possible music. Reuse common effects and compress each category appropriately. Audio is part of the complete-game size budget, but no final soundtrack or voice-line count has been approved.

## Download size, installed storage, RAM and FPS: separate measurements

Maintain separate figures:

1. **Compressed download size:** bytes the player actually downloads from Google Play, for the relevant device configuration and all required packs/downloads.
2. **Installed storage:** space occupied on the device after installation/extraction.
3. **Runtime RAM/GPU memory:** memory used while the game runs, including peak usage during level load.
4. **Rendering performance:** CPU/GPU frame time, draw calls, overdraw and achieved frame rate.

A small download does not guarantee low RAM or high FPS. A high FPS result does not guarantee a small download. LOD and culling do not automatically shrink the package. Asset compression and reuse can reduce stored/downloaded data, while loading one level at a time can reduce runtime memory.

## Measurement plan and budget gates

Before committing to large-scale asset production:

1. Build a minimal Android baseline from the actual Unity project and record its delivered/download size.
2. Import one representative detailed building and a small reusable component kit.
3. Create at least two building Prefabs that reference the same window, balcony, railing, material and texture assets.
4. Verify shared asset references in Unity; inspect the build output to ensure repeated components were not duplicated.
5. Build a representative city slice with repeated buildings, roads, camera, lighting and audio.
6. Measure build-size contribution, installed size, peak RAM/GPU memory, CPU/GPU frame time, draw calls and FPS on target Android devices.
7. Use the measured results to set practical per-category and per-asset budgets before producing the remaining catalogue.

Maintain a size ledger for:
- Base application/code/Unity runtime.
- Common shaders/materials/textures.
- Building component library and unique building details.
- Road kit.
- Props/vegetation.
- Protagonist, rig, animations, skins and voices.
- Audio/music/effects.
- Level scenes/data and other content.

Do not invent allocations for these categories until the representative build has been measured. Revisit the total-game target if measured estimates show the desired content cannot fit; report the trade-offs to the owner rather than silently reducing quality.

## Map transfer and collision

Export the map assembled in Blender as a coherent environment. Preserve object names and meaningful grouping for buildings, road modules, school, spawn, collectibles and boundaries. Use a deliberate collision approach in Unity; visual buildings alone may not close every gap in the playable perimeter.

## Validation

Never claim code compiles, a scene loads, a prefab renders correctly, a Blender asset imports correctly or an Android build works without running the corresponding check. Record application version, test steps, device/emulator where relevant and observed results.

## References

- Unity LOD: https://docs.unity3d.com/es/current/Manual/LevelOfDetail.html
- Unity occlusion culling: https://docs.unity3d.com/es/current/Manual/OcclusionCulling.html
- Unity GPU instancing: https://docs.unity3d.com/ru/current/Manual/GPUInstancing.html
- Unity build-size and mesh-compression guidance: https://docs.unity3d.com/ru/current/Manual/ReducingFilesize.html
- Google Play App Bundles: https://developer.android.com/guide/app-bundle/
- Google Play Asset Delivery: https://developer.android.com/guide/playcore/asset-delivery
- Android game-size optimization: https://developer.android.com/games/optimize/game-size

