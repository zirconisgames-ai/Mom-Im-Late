# Building Component Catalogue

## Purpose
Define the reusable architectural pieces from which building prefabs can be composed. This is a catalogue specification, not a claim that the listed assets have already been modeled.

## Structural components
- Straight facade/wall modules.
- External and internal corner modules.
- Ground-floor/shopfront facade modules.
- Upper-floor facade modules.
- Floor bands and facade borders.
- Plinth/base modules.
- Cornices and horizontal trims.
- Flat roof slabs, parapets and roof-access structures.
- Balcony slabs and supports.
- Optional side-wall and rear-wall variants.

## Openings and facade elements
- Rectangular windows in useful aspect ratios.
- Narrow/tall windows.
- Wide windows and commercial display windows.
- Arched windows where the visual style requires them.
- Window frames, glass, shutters and optional sills.
- Entrance doors and secondary doors.
- Shopfront doors and display-window assemblies.
- Ventilation grilles and small utility openings.

## External architectural details
- Balcony railings and posts.
- Flower boxes and planter brackets.
- Awnings/tents with reusable frame and fabric parts.
- Signboards, shop signs and mounting brackets.
- Gutters, downpipes and small roof equipment.
- Air-conditioning/utility units.
- Chimneys, antennas and rooftop details.

## Component variation strategy
Prefer a small family of real base meshes plus controlled variants:
- Transform variation: position, rotation and scale when the resulting proportions remain acceptable.
- Material variation: reuse shared materials or use an approved per-instance variation method.
- Mesh variant: create a new canonical Mesh only when geometry/silhouette materially differs.
- Detail attachment: add a separate reusable component for optional handles, flower boxes, signs or other parts.

Do not create a new mesh for every tiny positional adjustment. Conversely, do not distort a base mesh beyond acceptable proportions just to avoid a new variant.

## Naming examples
- MIL_Wall_Facade_Bay_01
- MIL_Wall_Corner_Outside_01
- MIL_Window_Rect_01
- MIL_Window_Narrow_01
- MIL_Window_Arched_01
- MIL_Door_Entrance_01
- MIL_Balcony_Slab_01
- MIL_Balcony_Railing_01
- MIL_Awning_Storefront_01
- MIL_Cornice_Flat_01
- MIL_Roof_Parapet_01
- MIL_ShopSign_Mount_01

## Component record
For each real component, record stable ID/name, Blender source file and collection, Unity Mesh/Prefab path when created, dimensions/pivot/orientation, material/texture references, triangle/vertex count, sharing status, collider and LOD policy, source/license/provenance, file size and measured build contribution, and implementation status.

## First proof kit
Do not model the full catalogue immediately. First validate one simple window, one visibly different window variant, one balcony/railing assembly, one cornice/parapet detail and one shared facade material. Compose two building prefabs from these pieces and verify that the same canonical assets are referenced in Unity.
