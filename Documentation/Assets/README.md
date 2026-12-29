# Asset Documentation Index

This directory contains focused specifications for reusable game assets. Read only the subject-specific document relevant to the task.

## Buildings
- [Modular Building System](Buildings/MODULAR_BUILDING_SYSTEM.md) — overall rules for creating many distinct buildings from a shared architectural kit.
- [Next Building Production Brief](Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md) — owner-requested next typologies, Pharmacy-first handoff and modeling/deliverable rules.
- [Building Component Catalogue](Buildings/BUILDING_COMPONENTS.md) — reusable windows, doors, balconies, roof parts, shopfronts and component families.
- [Prefabs and Shared Asset References](Buildings/PREFABS_AND_SHARED_REFERENCES.md) — how Blender assets must become genuinely shared Unity Mesh, Material and Texture references.
- [Building Materials and Textures](Buildings/BUILDING_MATERIALS_AND_TEXTURES.md) — reusable material/texture strategy and controlled visual variation.
- [Building Geometry Budget](Buildings/BUILDING_GEOMETRY_BUDGET.md) — triangles, silhouette, detail density and render/collision mesh separation.

## Roads
- [Modular Road Asset System](Roads/ROAD_ASSET_SYSTEM.md) — reusable straight/curved roads, intersections, roundabouts, pivots and collision handoff.

## Environment props
- [Environment Prop Reuse](Environment/ENVIRONMENT_PROP_REUSE.md) — trees, lamps, benches, signs and secondary detail reuse.

## Characters
- [Character and Skin Reuse](Characters/CHARACTER_AND_SKIN_REUSE.md) — shared skeletons, animations, clothing, voices and incremental skin costs.

## Audio
- [Audio Asset Design](Audio/AUDIO_ASSET_DESIGN.md) — sound categories, reusable audio assets, unresolved direction and scope.

## Related technical documentation
- [Android size budget](../Technical/Android/ANDROID_SIZE_BUDGET.md)
- [Texture compression](../Technical/Android/TEXTURE_COMPRESSION.md)
- [Rendering and LOD](../Technical/Rendering/README.md)
- [Android profiling](../Technical/Android/ANDROID_PROFILING.md)

## Asset production rules
- Blender 5.3.1 is the primary authoring environment.
- Blender Asset Browser is the chosen library browser.
- Unity 6 is the runtime and prefab environment.
- A concept image is not a modeled asset; a Blender model is not a Unity-imported asset; an imported asset is not tested until verified in Unity and on Android.
- See [Asset Pipeline Index](../ASSET_PIPELINE.md) for the production sequence and status.
