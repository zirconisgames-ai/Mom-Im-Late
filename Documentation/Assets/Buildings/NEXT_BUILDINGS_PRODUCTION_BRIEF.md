# Next Urban Building Production Brief

**Date:** 2026-12-29  
**Status:** Owner-requested production direction. The Pharmacy and Salumeria/Macelleria are owner-named examples; the remaining typologies below are proposals, not yet individually approved.  
**Primary authoring:** Blender 5.3.1. **Runtime target:** Unity 6 / URP / Android.

## 1. Objective

Use the completed Apartment 01 source model as the first quality and workflow benchmark, then build a varied catalogue of recognizable Mediterranean urban buildings. Do not restart, overwrite or cosmetically alter Apartment 01. Treat it as a reference for craftsmanship, scale and asset organization—not as a template to duplicate with a different sign and facade color.

The minimum initial target remains **11 distinct urban building types**. The school is a separate special building and does not count toward the 11.

## 2. Current catalogue and proposed additions

The repository already records these five starting concepts:

1. Apartment 01 — source model exists locally; architecture accepted as the first building baseline.
2. Bakery — approved concept direction; production model not yet verified.
3. Bookshop — approved concept direction; production model not yet verified.
4. Corner Café — approved concept direction; production model not yet verified.
5. Apartment 02 — approved concept direction; production model not yet verified.

Six candidates would bring the initial catalogue to 11:

6. **Pharmacy** — explicitly requested by the owner; make this the next building prototype.
7. **Salumeria / Macelleria (Italian delicatessen and butcher)** — explicitly named by the owner as a desired city business.
8. Alimentari / Minimarket — proposed.
9. Fruttivendolo / Greengrocer — proposed.
10. Clothing and footwear shop — proposed.
11. Barbershop / Hair salon — proposed.

Only items 6 and 7 are explicitly owner-named. Items 8–11 remain proposals and must not be described as owner-approved designs. The owner may replace them.

**Production order:** model the Pharmacy first and deliver it for owner review before mass-producing the remaining candidates. Prepare a short visual/concept proposal for the Salumeria/Macelleria and the other four candidates, but do not silently lock their designs or dimensions.

## 3. Visual direction

Follow `Documentation/ART_QUALITY_STANDARD.md` and the approved Mediterranean streetscape direction.

- High-quality, polished, colorful stylized 3D suitable for a mobile game.
- Neither photorealism nor crude minimalist low-poly. Do not use plain boxes with flat-color facades.
- Architectural identity must be immediately readable from silhouette, facade rhythm, materials, signage and shopfront design.
- Use real geometry for visible architectural depth: recessed shopfronts, window/door frames, sills, lintels, cornices, balcony slabs/railings where appropriate, roof edges and entrances.
- Each typology must have its own functional facade language. A pharmacy must read as a pharmacy; a delicatessen must read as a delicatessen. Do not make every shop the same building with interchangeable signs.
- Keep the shared Mediterranean architectural language coherent, but vary facade widths, heights, floor arrangements, rooflines, openings and details.
- Buildings are independent modules. There are no zoning or adjacency rules; any typology may sit next to any other at the owner's discretion.
- Keep depth controlled where practical. Designers must propose dimensions and explain them; do not copy Apartment 01 dimensions onto every typology.
- Do not add large amounts of decorative vegetation. Where plants are included, use restrained, clearly recognizable simple plant silhouettes—not isolated hyper-detailed leaves and not smooth melted blobs. The owner has not finalized the vegetation palette; do not treat the latest Apartment 01 vegetation pass as visually approved.

Color suggestions for new businesses may be presented as proposals, not fixed decisions. Preserve the already approved concept identities: ochre bakery, deep green/teal bookshop, terracotta Corner Café, peach Apartment 01 and lavender Apartment 02.

## 4. Technical and asset rules

- Blender version: **5.3.1**.
- Scale: **1 Blender unit = 1 metre**.
- Provide a stable root named according to the asset ID, at world origin with identity rotation and unit scale. Keep a clean, understandable child hierarchy.
- Suggested IDs:
  - `MIL_Building_Commercial_Pharmacy_01`
  - `MIL_Building_Commercial_Delicatessen_01`
  - `MIL_Building_Commercial_Greengrocer_01`
  - `MIL_Building_Commercial_MiniMarket_01`
  - `MIL_Building_Commercial_Clothing_01`
  - `MIL_Building_Commercial_Barbershop_01`
- Reuse actual canonical Mesh, Material and Texture datablocks where it makes sense. Do not create independent duplicates of identical recurring components merely because they appear in another building. However, do not force reuse when it damages the silhouette or proportions.
- The Blender Asset Browser/shared-component workflow is not yet fully validated. Be explicit about which components are genuinely shared datablocks, which are linked instances, and which are unique geometry. Do not claim the pipeline is proven until demonstrated.
- Prefer shared URP-compatible materials and textures. Add a new material/texture only when the design needs a genuinely distinct surface. Keep color-space and normal-map interpretation correct.
- Keep texture resources packed or portable; no dependencies on inaccessible creator-machine absolute paths.
- Optimize geometry for the actual elevated gameplay camera and Android, but do not invent a universal polygon cap. Measure polygons/triangles, object/renderer counts, dimensions, material slots and texture sizes.
- Avoid unnecessary interior geometry. Model visible shop display/interior elements only where they materially improve the storefront seen by the player.
- Keep vegetation and tiny decorative props subordinate to the architecture.
- Do not construct or place buildings into the owner's Chapter 2, Level 1 map. The owner controls all map layout and placement.

## 5. Reference use

Inspect the latest local source file if it is accessible:

`C:\Users\Bruno\Documents\MIL_Rebuild_Source\MIL_Building_Residential_Apartment_01.blend`

This is the current Apartment 01 reference source. It was modified on 2026-12-29 for a vegetation revision that is **not yet visually approved**. Use its architecture, proportions, craftsmanship and organization as a benchmark, but do not copy its unapproved vegetation pass as a final style reference.

If the file is not accessible in the environment where you run, stop and ask the owner to attach the current file. Do not silently use an older copy or claim to have inspected a file you cannot access. Do not modify or overwrite Apartment 01.

## 6. Deliverables for the Pharmacy prototype

Create deliverables outside the canonical GitHub repository, in a review folder such as:

`C:\Users\Bruno\Documents\MIL_Rebuild_Source\Building_Prototypes\`

Deliver:

1. Editable Blender source: `MIL_Building_Commercial_Pharmacy_01.blend`.
2. Clean 16:9 beauty renders: front, rear, left, right and three-quarter views.
3. A close-up of the storefront/signage and one roof/detail view.
4. A wireframe or component breakdown image.
5. A correctly scaled 1.70 m human reference in a separate review-only collection or render setup; exclude it from the exported building.
6. A measured technical report: overall dimensions, polygon/triangle count, object/mesh count, materials, texture names/dimensions, file size and shared-component evidence.
7. A clear list of what is completed, what is merely proposed, and what remains untested.

The source .blend must contain the building collection cleanly separated from any optional render-only camera, lights, background, scale mannequin or staging objects. Do not let presentation objects leak into the building export.

## 7. Review and handoff rules

- Do not produce a batch of low-quality buildings. The Pharmacy is the next quality checkpoint.
- Do not export/import to Unity or create Unity Prefabs unless the owner explicitly asks after reviewing the Blender asset.
- Do not write, upload, commit or push to the canonical GitHub repository. The current repository policy (D-042) makes ChatGPT the sole repository writer; Claude is read-only for repository content. Local prototype deliverables outside the repository are the scope of this assignment.
- Do not create redundant backups or duplicate copies. Do not overwrite any approved source.
- Never claim Blender execution, renders, geometry audits or file creation unless those operations actually completed and the outputs exist.
- Return the exact output paths, Blender version, execution log summary, measured geometry/material data, preview images and remaining issues.

## 8. Required response before modeling

First confirm:
1. Whether the current Apartment 01 source file is actually accessible.
2. Which source documents and references you inspected.
3. Your proposed Pharmacy dimensions, facade layout, color direction and unique components.
4. Which Apartment 01 components/materials you can genuinely reuse and which need new geometry.
5. How you will verify the generated .blend and keep presentation-only objects out of the export.

Then build the Pharmacy prototype and provide the complete review handoff. Do not modify the existing Apartment 01 file.
