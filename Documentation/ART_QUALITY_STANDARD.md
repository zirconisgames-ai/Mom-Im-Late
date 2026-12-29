# Art Quality Standard — Production Modeling and Rendering

**Status:** OWNER-APPROVED DIRECTION — 2026-12-26  
**Applies to:** Buildings, protagonist, school, streets, props, materials and gameplay rendering.  
**Primary authoring:** Blender 5.3.1. **Runtime:** Unity 6 / URP / Android.

## 1. Quality objective

The target is **high-quality, detailed, polished stylized 3D**, not photorealism and not minimalist low-poly. Preserve the approved colorful cartoon/mobile-game art direction and the existing official building reference. Raise the actual asset quality substantially: convincing silhouettes, real three-dimensional architectural construction, carefully authored materials, lighting and polished presentation.

The goal is not to imitate any one tutorial or engine demo. The owner supplied three graphics-technique videos to communicate a general principle: visual quality comes from the correct modeling, shading, material, lighting and rendering workflow—not from writing a prompt that says “make it realistic” or adding a few decorative objects.

Do not apply every showcased technique blindly. Select techniques that materially improve this game's art style and can be supported efficiently by Blender and Unity URP on Android.

## 2. Explicit rejection criteria

An asset is not acceptable as a production-quality building if it is essentially:
- A plain rectangular box with a flat color.
- A facade with windows represented only by thin white lines or flat planes.
- A door represented by a colored rectangle with no frame, depth or hardware.
- A balcony represented by a flat strip or a few unconvincing bars.
- A roof represented by a featureless flat cap when the building design calls for parapets, roof trim or rooftop details.
- A repeated generic block whose only variation is facade color and window placement.

Likewise, a protagonist made from crude primitive shapes, with no convincing anatomy, clothing construction, face, hands, hair or designed footwear, is only a scale dummy—not a final character.

Road markings, signs, labels and HUD details can be useful, but they do not compensate for weak building or character modeling.

## 3. Building modeling requirements

Buildings must read as designed architecture, not colored primitives. Use genuine geometry and depth wherever the silhouette, shadow, close camera or visual importance benefits from it.

Relevant details, selected according to each building typology:
- Window openings or convincing recessed assemblies, frames, mullions, sills, lintels, glazing thickness/depth, handles where visible, and shutters/blinds where appropriate.
- Door recesses, jambs, frames, panels, thresholds, handles and steps.
- Balconies with real slab depth, supports, railings, posts, top rails, mounting details and planters where appropriate.
- Cornices, pilasters, facade bands, moldings, columns, ledges, corner trims and controlled facade relief.
- Roof construction appropriate to the design: parapets, coping, eaves, gutters, roof tiles or rooftop utility elements as appropriate.
- Shopfronts with recessed glazing, frames, display interiors/merchandise, signage, awnings with thickness and believable supports.
- Separate material identities for plaster, painted wood/metal, glass, stone, tile, concrete and other intended surfaces.
- Deliberate variation in facade rhythm, proportions, silhouette, roofline and typology. Shared components must not make all buildings look alike.

The approved Apartment 01 reference remains binding: warm peach facade #FED8B1, three floors, exactly two windows per floor on the main facade, reduced depth, blue windows, cream architectural trim, dark balcony railings, planters, blue entrance door, flat roof with parapet and rooftop utility details. Preserve these design constraints while substantially improving the model's depth and finish.

## 4. Character modeling requirements

The final protagonist is a 16-year-old boy, exactly 1.70 m tall in the agreed scale, with normal human proportions and the approved red hoodie / blue backpack direction.

The final production model must go beyond a primitive dummy:
- Designed head and face, ears, hair silhouette and readable facial features.
- Convincing torso, limbs, hands and feet with appropriate proportions.
- Clothing modeled as garments with volume, seams, cuffs, hems, folds and layered construction where visible.
- Backpack with body volume, pockets, straps, seams and hardware.
- Shoes with distinct upper, sole, laces/closures and material separation.
- Suitable topology and deformation for the required running animation.

A simple dummy remains acceptable only as a temporary scale reference. Do not silently promote it to the final protagonist.

## 5. Materials, shading and rendering

Use a deliberate stylized-PBR workflow where appropriate:
- Physically based material parameters with controlled base color, roughness and metallic response.
- High-quality UVs and authored textures where they provide meaningful surface identity or variation.
- Normal maps / bevel geometry / height or displacement only where justified by the target platform and visible result.
- Correct glass treatment, opacity and reflections within URP's practical limits.
- Soft, coherent lighting; readable contact and cast shadows; ambient occlusion where supported and measured.
- Consistent color management, exposure and contrast. Avoid washed-out materials, excessive gloss, noisy shadows and flat unlit presentation.
- Use geometry for silhouette and important parallax; use material/normal detail for fine surface information that does not need silhouette geometry.

Blender preview renders are for art-direction review. They are not proof that the same appearance, lighting or effects will work in Unity URP. Validate the actual imported asset in Unity using the intended gameplay camera and lighting.

## 6. Techniques: apply selectively, measure on device

Potential techniques include bevels and weighted normals, modular mesh construction, high-to-low baking, normal/roughness/AO maps, trim sheets, texture atlases, decals, instancing, LODs, frustum/occlusion culling, light baking and carefully selected URP lighting/shadow features.

Choose by visual benefit and measured cost. Techniques such as displacement, subsurface scattering, volumetric fog, complex transparency, high-cost real-time reflections or many dynamic lights must not be added merely because they appear in tutorials. They may be unsuitable or too expensive for the target Android devices. Prefer baked or authored alternatives where they achieve the same look at lower runtime cost.

Do not claim LOD, culling or instancing reduces download size automatically. Track download size, installed storage, runtime RAM/GPU memory and frame performance separately.

## 7. Quality-gate workflow

Do not mass-produce the 11+ building catalogue or proceed to broad map assembly until a representative asset demonstrates the required quality.

1. Read the current approved references and relevant building specification.
2. Produce a short technical proposal: modeling approach, reusable components, material/texture plan, expected geometry, and Android risks.
3. Build **one representative Apartment 01 quality prototype**. This is a quality test, not permission to redesign the approved building or its dimensions.
4. Deliver the editable .blend source, a clean neutral-background beauty render, close-up detail renders, and a wireframe/topology or component breakdown. Keep the deliverables outside the canonical repository until the owner reviews them.
5. Show the building beside a correctly scaled 1.70 m reference character/dummy and a door-height reference. Include front, side, rear and three-quarter views.
6. Review silhouette, architectural depth, component craftsmanship, materials, UVs, shading, proportions, visual coherence and asset reuse. Identify what is actual geometry versus texture/material detail.
7. Only after owner approval, validate the asset through Blender Asset Browser and export/import it into the actual Unity URP project.
8. Inspect the imported asset in the intended gameplay camera, test collisions separately, and profile on a representative Android device before accepting production status.
9. Once the quality gate passes, use the validated component/material workflow to produce the remaining distinct building types efficiently.

## 8. Required evidence and handoff

Every prototype handoff must state:
- Exact files created and their locations.
- Blender version and whether Blender actually executed the script.
- Whether the .blend opens successfully.
- Whether renders were actually produced, with all requested views.
- Polygon/triangle counts and texture dimensions/format, measured rather than guessed.
- Material slots, texture dependencies and reused canonical components.
- What is geometry, what is texture/material detail, and what is only a render effect.
- Known visual defects and Android performance risks.
- Tests actually performed versus proposed or simulated.

A script is not a model. A render is not an editable source model. A Blender model is not a Unity-imported asset. A Unity import is not proof of Android performance. Never report an unperformed test as passed.

## 9. Agent and owner boundaries

- The owner controls approvals and manually assembles Chapter 2, Level 1. AI agents must not choose or place the level's buildings, streets, school, spawn or route layout.
- ChatGPT is the only AI authorized to edit the canonical GitHub repository or create commits. Claude, Codex and all other assistants are read-only for repository content. An owner-assigned agent may deliver local prototype assets outside the repository, but must not edit/upload/commit repository files. See `AI_Context/AGENT_ROLES.md` and `AI_Context/AI_COLLABORATION.md`.
- Apartment 01 is now the first owner-accepted architectural source-model benchmark. Its 2026-12-29 vegetation revision still requires owner visual review, and its Unity FBX/Prefab must be refreshed after approval. The next distinct building prototype is the Pharmacy; follow `Documentation/Assets/Buildings/NEXT_BUILDINGS_PRODUCTION_BRIEF.md`.
- Do not create redundant backups or duplicate copies. Keep prototype outputs in a clearly separate review location until approved.

## 10. Current Apartment 01 candidate — owner-directed first production asset

The owner has selected Claude's `A01 three quarter` render and supplied `MIL_Building_Residential_Apartment_01.blend` as the starting basis for the first production Apartment 01 asset. Do not discard the candidate and restart without a demonstrated reason.

Required refinement pass:
- Remove the red fabric awning above the residential entrance. Prefer a restrained cream architectural doorway surround/ projecting drip cornice and a small wall light, not another shop-style canopy.
- Keep the ground-floor window/opening design as shown in the selected render unless a measured specification conflict is discovered and reported.
- Correct the first- and second-floor window assemblies. The current visible mismatch between balcony-style full-height glazed doors and the smaller cross-mullioned window makes the facade rhythm feel unbalanced. Coordinate their outer proportions, frame depth, mullion treatment and alignment while retaining the approved balcony/planter design intent.
- Preserve the Apartment 01 binding requirements: facade #FED8B1, three floors, exactly two window assemblies per floor on the main facade, reduced depth, blue glazing, cream trim, dark balcony railings, planters, blue entrance door and flat roof/parapet with rooftop utility details.
- Use Claude's proposed dimensional values as the working baseline, but measure and verify the actual Blender object dimensions before declaring them final. Do not invent missing dimensions from perspective renders.

This candidate is the start of the production asset workflow, not yet a production-approved asset. Verify Blender opening, texture portability/packing, measured geometry, view consistency and subsequent Unity import.