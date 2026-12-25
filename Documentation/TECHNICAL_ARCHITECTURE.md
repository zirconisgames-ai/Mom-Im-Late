# Technical Architecture — Blender Authoring and Unity Runtime

## Known environment

- Platform target: Android.
- Runtime/game engine: Unity 6.
- Known editor executable: C:\Program Files\Unity\Hub\Editor\6000.6.5f1\Editor\Unity.exe
- Known editor version: 6000.6.5f1.
- Render pipeline: URP; package version 17.2.1 was reported.
- Local Unity project path: C:\Users\Bruno\Documents\GitHub\Mom-Im-Late
- 3D creation and level-authoring environment: Blender 5.3.1.
- Local project state has not been independently inspected during this documentation update. Verify before modifying or synchronizing it.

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

Blender is not replacing Unity as the mobile runtime engine. The intended pipeline is Blender authoring/assembly followed by export/import into Unity.

## Blender asset-library design

The owner selected Blender Asset Browser. A reusable asset-library .blend and a separate level-assembly .blend are the proposed working arrangement. Validate the workflow with one real test asset before treating file layout, catalog organization or linked-library behavior as implemented.

## Technical principles

- Target mobile performance from the start.
- Prefer reusable assets and authored deterministic level layouts.
- Keep gameplay systems separated from presentation where practical.
- Use explicit, stable naming conventions for assets and generated roots.
- Avoid introducing packages or external dependencies without approval.
- Preserve Unity 6000.6.5f1 and URP configuration unless migration is explicitly approved.
- Do not modify or replace unrelated scenes/assets.
- Generated content must use clearly named roots and must not destroy unrelated objects.
- Use real-world scale as a starting point and record dimensions/pivots/orientation.

## Map transfer and collision

Export the map assembled in Blender as a coherent environment. Preserve object names and meaningful grouping for buildings, road modules, school, spawn, collectibles and boundaries. Use a deliberate collision approach in Unity; visual buildings alone may not close every gap in the playable perimeter.

## Validation

Never claim code compiles, a scene loads, a prefab renders correctly, a Blender asset imports correctly or an Android build works without running the corresponding check. Record application version, test steps, device/emulator where relevant and observed results.
