# Blender-to-Unity Import Pipeline

## Purpose
Move Blender-authored assets into Unity without losing scale, names, pivots, material intent or the shared component references needed by the modular building system.

## Current authoring decisions
- Blender 5.3.1 is the main 3D authoring and manual map-assembly application.
- Blender Asset Browser is the selected source asset browser.
- Unity 6 is the runtime engine.
- The owner will manually assemble Chapter 2, Level 1 in Blender.
- The exact library-file and export arrangement remains subject to a real proof test.

## Required asset identity
The same window/door/balcony component used by multiple building designs should become one canonical Unity Mesh asset where reuse is intended. Building prefabs must reference that same imported Mesh rather than each containing a separate copy of the geometry.

Do not rely on Unity to deduplicate independently exported meshes just because they look alike.

## Candidate workflow to prove
1. Create a canonical component in the Blender asset library.
2. Place/link the component into two building source files or building assemblies.
3. Export/import the canonical component into Unity once.
4. Create a reusable Unity Prefab referencing the canonical Mesh and shared Material.
5. Compose two different building Prefabs using references to that same component.
6. Inspect Mesh Filter, Mesh Renderer, Material and Texture references in Unity.
7. Confirm that both building Prefabs point to the exact same imported asset.
8. Build an Android test and inspect build-size contribution.

The final export method may use FBX or another justified workflow. Do not declare the pipeline final until this test passes in the current Blender/Unity versions.

## Scale and transforms
- Use a consistent metric scale.
- Record object dimensions and origin/pivot conventions.
- Apply/retain transforms deliberately so objects import at expected dimensions.
- Confirm forward/up axis mapping in the real export/import test.
- Use named roots and child objects.
- Avoid changing scale conventions midway through catalogue production.

## Materials and textures
- Prefer shared material/texture assets where appropriate.
- Verify shader conversion to URP; Blender materials do not transfer as identical Unity shaders automatically.
- Treat Blender material appearance as an authoring reference, not proof of final Unity appearance.
- Validate color, roughness/smoothness, normals, alpha and texture import settings in Unity.

## Collision
Do not use detailed decorative render geometry as the default collider. Use simple collision shapes/meshes appropriate to the gameplay. Verify the player cannot pass through gaps in building boundaries or road objects.

## Level map handoff
Preserve meaningful groups and stable names for buildings, roads, school, spawn, boundaries and other map elements. The owner's assembled layout must remain unchanged unless the owner explicitly requests layout edits. Use collision barriers where visual buildings alone do not form a continuous boundary.

## Validation checklist
- [ ] Correct physical scale and orientation.
- [ ] Stable object names and pivots.
- [ ] Shared canonical Mesh references preserved.
- [ ] Shared Material and Texture references preserved.
- [ ] URP material appearance checked.
- [ ] Colliders work and remain lightweight.
- [ ] Repeated instances do not accidentally import duplicate geometry.
- [ ] Android size/performance contribution measured.

## Status
The pipeline is specified but not yet demonstrated or verified.
