# Technical Architecture — Initial Baseline

## Known environment

- Platform target: Android.
- Engine: Unity 6.
- Known editor executable: `C:\Program Files\Unity\Hub\Editor\6000.6.5f1\Editor\Unity.exe`.
- Known editor version: 6000.6.5f1.
- Render pipeline: Universal Render Pipeline (URP), template package version 17.2.1 was reported.
- Project path: `C:\Users\Bruno\Documents\GitHub\Mom-Im-Late`.
- Project was created from a blank URP template with an initially empty sample scene.
- The local state has not been independently inspected during this repository documentation task. Verify before modifying or synchronizing.

## Technical principles

- Target mobile performance from the start.
- Prefer reusable prefabs and deterministic authored level data.
- Keep gameplay systems separated from presentation where practical.
- Use explicit, stable naming conventions for assets and generated roots.
- Avoid introducing packages or external dependencies without approval.
- Preserve the existing Unity version and URP configuration unless migration is explicitly approved.
- Do not modify or replace scenes/assets unrelated to the requested task.
- Generated content must use clearly named roots and must not destroy unrelated objects.

## Planned asset naming examples

- `MIL_Road_Straight_20`
- `MIL_Road_Straight_100`
- `MIL_Intersection_Cross`
- `MIL_Building_Residential_Apartment_01`

These are naming examples/specifications, not proof that the assets already exist.

## Planned content organization

The Unity project is expected to use a clear structure for scripts, art, materials, prefabs, scenes, audio, UI and game data. Exact folder layout and runtime architecture should be finalized after inspecting the current project and defining the first playable requirements.

## Validation

Never claim code compiles, a scene loads, a prefab renders correctly, or an Android build works without running the corresponding check. Record Unity editor version, test steps, device/emulator where relevant, and observed results.
