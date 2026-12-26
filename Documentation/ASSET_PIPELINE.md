# Asset Pipeline — Index

This file is the short entry point for asset production. Detailed rules live in focused specialist documents.

## Main indexes
- [Art Quality Standard](ART_QUALITY_STANDARD.md) — required asset quality, modeling and visual validation gates.
- [All asset documentation](Assets/README.md)
- [Building assets](Assets/Buildings/MODULAR_BUILDING_SYSTEM.md)
- [Unity Prefabs and shared asset identity](Assets/Buildings/PREFABS_AND_SHARED_REFERENCES.md)
- [Blender authoring and import](Unity/BLENDER_TO_UNITY_IMPORT_PIPELINE.md)
- [Modular road asset system](Assets/Roads/ROAD_ASSET_SYSTEM.md)
- [Environment prop reuse](Assets/Environment/ENVIRONMENT_PROP_REUSE.md)
- [Character and skin reuse](Assets/Characters/CHARACTER_AND_SKIN_REUSE.md)
- [Audio asset design](Assets/Audio/AUDIO_ASSET_DESIGN.md)

## Current production status
- Blender 5.3.1 is the primary asset-authoring environment.
- Blender Asset Browser is the chosen source-library workflow; a real linked/reusable asset test is still required.
- The initial target is at least 11 distinct urban building types. The school is separate.
- A long-term catalogue of approximately 200 buildings is an aspiration, not a current delivery target.
- The modular component architecture is approved; the Blender-to-Unity shared-reference export/import workflow is not yet proven.
- The first proof should use one shared window/balcony/cornice set and at least two different building Prefabs.
- Do not claim assets exist until their source files are present. Do not claim a Blender model is a Unity Prefab until it is imported and validated.

## Production metadata
Each asset record should include stable ID/name, source path, dimensions, pivot/orientation, material/texture dependencies, collider notes, geometry/LOD information, license, file size and measured Android build contribution when available.

## Rules
- Reuse canonical assets rather than making identical independent copies.
- Keep visual diversity; reuse the construction system, not identical building layouts.
- Avoid redundant backups and duplicate files.
- Keep the owner responsible for Chapter 2, Level 1 layout assembly.
