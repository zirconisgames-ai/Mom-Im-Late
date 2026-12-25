# Prefabs and Shared Asset References

## Purpose
Explain how reuse must be represented in the actual Unity project. This document is about asset identity and references, not only visual modeling.

## Unity asset types
- **Mesh:** stores the geometric shape of a model.
- **Material:** defines surface properties and references shaders/textures.
- **Texture:** stores image data used by materials.
- **Prefab:** a reusable GameObject hierarchy and component setup. A Prefab can reference Meshes, Materials, Textures and other Prefabs.
- **Prefab instance:** a placed use of a Prefab, with transform and permitted overrides.
- **Nested Prefab:** a Prefab used as a child inside another Prefab.
- **Prefab Variant:** a controlled Prefab variation based on another Prefab.

A Prefab is not a compressed container that automatically deduplicates all similar geometry. Its referenced assets must genuinely be shared.

## Correct shared-reference example
1. Import the canonical window mesh into Unity once.
2. Create or import a reusable window Prefab that references that Mesh and the intended shared Material.
3. Place instances of that window Prefab in multiple building prefabs, or compose building hierarchies using the same canonical Mesh asset.
4. Create two or more building prefabs with different layouts and other details.
5. Inspect their Mesh Filter and Renderer references in Unity. Confirm that all repeated windows point to the exact same Mesh asset and, where appropriate, the same Material asset.

If a hypothetical Mesh asset is 1 MB and 200 buildings refer to it, Unity does not need 200 separate 1 MB copies of that mesh in the build. There is still per-instance transform/object/renderer data and runtime rendering cost.

## Changes and new geometry
- Move, rotate or scale a Mesh instance: no new mesh geometry is created by that transform.
- Change a GameObject's transform in a building prefab: the shared Mesh remains the same.
- Assign an existing shared Material: no new texture or mesh is needed.
- Create a new Material: adds its own serialized data; it may reference shared textures.
- Create a new texture: adds texture data unless it is already an existing shared asset.
- Edit the actual vertex geometry and save/export a new Mesh: this creates new mesh data.
- A tiny geometric edit has no special Unity threshold. Unity does not classify edits based on whether they are one millimetre. The important question is whether the final object still references the original Mesh asset or a separately stored new Mesh.
- If an FBX export contains embedded/copied geometry for each building, repeated objects may become independent meshes. Do not assume Unity will automatically identify and merge visually similar meshes.

## Blender-to-Unity handoff
The owner selected Blender Asset Browser. The exact method for preserving reusable components through export/import is not yet proven.

Possible workflow to test:
- Keep canonical source components in a reusable Blender library.
- Use linked/asset-library instances where appropriate during authoring.
- Export canonical component geometry in a controlled way.
- Import the canonical Mesh assets into Unity once.
- Build Unity Prefabs from references to those imported assets.
- Ensure assembled building exports do not silently create new mesh copies for every repeated component.

Do not declare a specific FBX export arrangement final until tested in the current Blender and Unity versions.

## Materials and per-instance color
Avoid duplicating full Material assets for every building simply to change one color. Evaluate shared material variants, material property blocks, vertex colors or texture-based options as appropriate for the URP shader and batching setup. Validate both the visual result and compatibility with GPU instancing/SRP Batcher; do not assume every method is interchangeable.

## Validation checklist
- [ ] One canonical component is imported to Unity.
- [ ] Two different building prefabs reference that same Mesh.
- [ ] Repeated instances keep the same asset reference.
- [ ] Shared Material and Texture references are preserved.
- [ ] Unique variants create only the additional assets actually required.
- [ ] The Android build contains no unintended duplicate imports.
- [ ] Runtime renderer/draw-call cost is measured separately from file size.

## Key principle
**Reuse means reusing the same asset reference. A copy that merely looks identical is still another asset.**
