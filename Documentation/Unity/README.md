# Unity Documentation Index

Unity 6 is the runtime/game engine. Blender 5.3.1 is the authoring and manual level-assembly environment.

This area contains Unity-specific workflow and project configuration requirements. It must not be interpreted as proof that the Unity project has already been updated or tested.

## Documents
- [Unity Project Baseline](UNITY_PROJECT_BASELINE.md) — reported editor/URP versions, known local path and what is verified versus unverified.
- [Blender-to-Unity Import Pipeline](BLENDER_TO_UNITY_IMPORT_PIPELINE.md) — preserve shared asset identity, scale, names, pivots, materials and collision when importing models/maps.
- [Android Player Configuration](ANDROID_PLAYER_CONFIGURATION.md) — Android build settings to inspect and measure before release.

## Responsibility split
- Blender: model and organize assets; manually assemble the owner's Chapter 2, Level 1.
- Unity: runtime gameplay, player movement, camera, physics, collision, UI, timer/scoring, level loading, LOD/culling, profiling and Android builds.

## Important status
The GitHub repository currently contains a placeholder at UnityProject/README.md. The local Unity installation/project was not opened or modified by the documentation update. Do not mark any Unity setting, scene, prefab, build or script as implemented unless verified in the actual Editor.
