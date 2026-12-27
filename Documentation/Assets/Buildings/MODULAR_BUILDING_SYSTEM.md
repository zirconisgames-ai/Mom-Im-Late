# Modular Building System

## Purpose
Create a large catalogue of visually distinct urban buildings without authoring every building as an isolated, self-contained model. The same construction system should support apartments, bakeries, bookshops, cafes, corner buildings, taller residential blocks and future building families.

The owner sees structural and visual similarities among the building concepts reviewed on 2026-12-25. Those similarities are an opportunity: create a shared set of high-quality architectural parts, then combine, scale, recolor and supplement them to obtain distinct buildings.

## Owner targets and status
- Initial collection: at least 11 distinct urban building types.
- School: separate special building; it does not count among the 11.
- Long-term aspiration: approximately 200 or more building types. This is not a current delivery target.
- Preferred complete-game download: ideally below 1.0 GB; 1.1–1.2 GB may be tolerated; above approximately 1.2 GB triggers an optimization/re-scope review. The previous 2 GB figure is a provisional outer ceiling.
- These are current owner preferences, not measured build results, and may be revised.
- The component-library architecture is approved; the working Blender-to-Unity reuse pipeline is not yet demonstrated.

## Core rule
**Reuse the actual source assets, not merely their appearance.**

A building variant should reference canonical shared Mesh, Material and Texture assets whenever possible. Do not export a visually identical copy as a new independent mesh for every building and assume Unity will merge it automatically.

## Construction layers
1. **Structural modules:** wall sections, facade bays, corner pieces, floors, parapets and roof structures.
2. **Architectural components:** windows, doors, balconies, railings, shutters, awnings, shopfronts and stairs.
3. **Surface system:** shared materials, shaders and texture sets.
4. **Identity details:** shop signs, logos, canopies, rooftop equipment, flower boxes and distinctive decorations.
5. **Building prefab:** the final assembled building with a stable root, child hierarchy, colliders and LOD configuration.

## Controlled variety
Buildings must not all look identical. Variety can come from different facade bay arrangements, heights, widths, depths, component variants, architectural rhythm, balconies, rooflines, approved colors and limited unique details.

A new unique mesh is justified when an existing component cannot deliver the required silhouette or visual identity. Do not force reuse when it damages the design.

## Example
A single canonical rectangular window mesh can be placed in many building prefabs. Moving, rotating or scaling an instance does not create new mesh geometry. If the upper part is remodeled into an arch and exported as a new mesh, that is a distinct asset and adds incremental geometry data.

A hypothetical 1 MB window mesh referenced 200 times is not automatically 200 MB of mesh data. The project stores the shared mesh asset once, plus small instance/reference data. Runtime renderer, object and draw-call costs still exist and must be profiled.

## Required proof before mass production
Create one canonical window component, one balcony/railing component, two visually different building prefabs that reference the same components, and several placed instances. Verify in Unity that the prefabs reference the same Mesh, Material and Texture assets. Do not mass-produce hundreds of assets until the real export/import process preserves shared asset identity.

## Non-goals
- Do not create procedural/random buildings for gameplay levels unless explicitly approved.
- Do not generate or assemble the owner's Chapter 2, Level 1 layout.
- Do not pursue a fixed 200-building count before the initial 11 are validated.
- Do not lower visual quality pre-emptively to hit an unmeasured per-building MB estimate.

## Placement independence — no required neighboring typologies

Building assets are independent modules. There is **no zoning, adjacency or business/residential pairing rule**: any building typology may be placed next to any other typology at the owner's discretion. A perfume shop may sit beside an apartment, a clothing shop, a bakery or another unrelated building; no category is required to have a particular neighbor.

The streetscape reference demonstrates visual style and example assets only. Its pictured left-to-right sequence is not a placement rule, street block template or required commercial district.

The owner decides all actual building placements during manual Level 1 assembly. Do not generate rules that force particular building pairs or groups.