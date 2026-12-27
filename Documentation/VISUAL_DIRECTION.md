# Visual Direction and Official Reference Hierarchy

## Authority order

1. **Urban Streetscape Reference 01 — Mediterranean Colorful Street:** primary city-level reference for the appearance and coherence of streets, initial building families, sidewalks, road edges, greenery, street lamps and low black ornamental railing.
2. **Apartment 01 building reference:** specific architectural and dimensional reference for `MIL_Building_Residential_Apartment_01`; its exact constraints remain binding.
3. **Gameplay screenshot reference:** elevated third-person gameplay composition, camera and HUD rules.
4. **Chapter 2 Level 1 textual design baseline:** previously approved maze structure and route logic remain in project specifications. The original five-page Attempt 01 PDF was removed from GitHub on 2026-12-26 and is not a current repository asset.
5. **Main-menu storyboard:** separate provisional menu inspiration; it does not define gameplay camera or map layout.

See [References/README.md](../References/README.md) for the reference index. The approved streetscape image binary is currently supplied as a conversation attachment but has not yet been committed to GitHub. Do not replace it with an internet image or regenerated substitute.

## Reference 1 — Urban Streetscape Reference 01 (MANDATORY; OWNER-APPROVED 2026-12-27)

**Source record:** [Urban Streetscape Reference 01](../References/URBAN_STREETSCAPE_REFERENCE_01.md), supplied as `Strada mediterranea colorata.webp`.

This image is the primary art-direction reference for the city streetscape. It shows five distinct but coherent building identities: peach residential apartment, ochre bakery with red/cream striped awning, deep green/teal bookshop, terracotta corner café with awning, and lavender residential apartment. The street treatment includes paved sidewalks, curb transitions, asphalt, traditional dark street lamps, planted greenery and a low black ornamental metal pedestrian railing.

The owner explicitly approved the image as the visual target for the game. Its role is to define the appearance, quality and coherence of the city and its reusable asset families—not to dictate exact world dimensions or a complete level plan.

**Binding rule:** use this image as the city-wide visual guide. Do not copy the displayed straight row as the complete map. Chapter 2 Level 1 remains a navigable maze with connected roads, branches, intersections, curves/roundabouts and dead ends. Preserve the existing gameplay/layout constraints and owner control of placement.

The low black metal railing near the left street lamp is an approved reusable asset concept. Build it as a low pedestrian/streetscape railing, not a tall security fence. Exact dimensions and placement require review.

The presentation image shows sky and a lower street-level camera; this does not change the separate elevated gameplay camera rule or the no-visible-sky gameplay framing.

## Reference 2 — Defining Apartment 01 architecture and supporting art style (MANDATORY)

The approved building reference depicts a stylized 3D cartoon urban building with warm peach/orange facade; cream/off-white rounded architectural trim; blue window frames and glazing; small balconies with dark railings, flower boxes and greenery; a red-orange shop awning; street-level planters; flat roof with a low parapet and small rooftop utility details. Rendering is bright, polished and colorful, with clean geometry, rounded forms, soft light and saturated but controlled colors.

**Binding rule:** this building defines the specific architectural language and constraints for Apartment 01 and is a key part of the wider art direction. The owner-approved Urban Streetscape Reference 01 defines broader city-wide variety and streetscape composition. Streets, sidewalks, school, protagonist, other buildings, vegetation, street furniture, collectibles, lighting, materials and UI art must feel coherent with this stylized world. Avoid photorealism, gritty realism, low-poly minimalism or unrelated cartoon styles. Other buildings should vary architecturally; do not duplicate this exact building everywhere.

## Reference 3 — Gameplay composition and default camera (MANDATORY)

The original gameplay screenshot defines an elevated third-person view behind the protagonist, angled downward to show roads and upcoming navigation. The character is toward the lower part of the frame; nearby buildings and sidewalks form the street corridor. No visible sky or horizon.

The latest owner camera-control decision modifies how this camera behaves:

- Keep the initial elevated height and downward viewing angle as the normal starting view.
- Lock camera height/elevation and vertical tilt; the player cannot change either.
- Let the player rotate the camera horizontally with a finger swipe.
- Character steering must not automatically rotate the camera. The camera's horizontal direction changes only when the player deliberately swipes.
- The camera can track the protagonist's position to maintain framing, but the camera's viewing direction must remain independent from the character's turn direction.

## Reference 4 — Chapter 2 Level 1 maze and gameplay decisions (TEXTUAL BASELINE)

The owner previously reviewed a five-page Attempt 01 reference and approved its broad maze organization and route logic. The original PDF and its PDF-only README were removed from GitHub on 2026-12-26 at the owner's request because the file was large and not usefully viewable. Do not link to, depend on or claim that PDF is available.

The approved maze-structure and gameplay decisions remain documented in `PROJECT_STATE.md`, `GAMEPLAY_SPEC.md` and `LEVEL_DESIGN.md`. Preserve those decisions unless the owner explicitly changes them. The streetscape reference added on 2026-12-27 defines visual appearance, not the exact maze plan.

Known visual corrections from the first gameplay attempt remain relevant: improve protagonist-to-building scale readability, building detail, road treatment, markings and signage; use landscape presentation; and retain the manually controlled horizontal camera behavior.

## Character scale and readability

- Protagonist is a 16-year-old boy with normal human proportions.
- Nominal target height remains **1.70 m**.
- The first attempt makes him look undersized compared with the buildings and street environment. Improve the visible scale relationship; check door heights, windows, sidewalk widths and building-floor proportions against the 1.70 m character rather than arbitrarily enlarging the character alone.
- Keep the player clearly recognizable and readable at normal gameplay distance.
- Red hoodie and blue backpack remain the current base concept unless the owner changes them.

## Building variety and quality

- Increase the variety of visible building typologies, silhouettes, facade rhythms, heights, shopfronts, rooflines and colors while keeping a coherent city-wide art direction.
- Improve modeling quality and architectural depth/definition. Avoid large blank facades or generic low-detail blocks.
- Use the approved modular building-component system: shared canonical windows, doors, balconies, railings, cornices, awnings, shopfronts, materials and textures. Reuse actual asset references; visual similarity alone is not asset reuse.
- Preserve the established stylized, clean, colorful mobile-game finish.
- Do not invent or assemble the owner's final building placements in Blender.

## Road and street-detail quality

The road network structure is accepted, but its current visual detailing is insufficient. Improve the quality and consistency of:
- Asphalt surface, curb geometry, sidewalk paving and clear road-to-sidewalk transitions.
- Center lines and edge markings where appropriate.
- Zebra crossings placed logically at pedestrian crossing points and junction approaches.
- Stop lines, give-way/yield markings and turning arrows where the junction geometry requires them.
- Roundabout lane guidance and approach markings.
- Street signs and directional/regulatory signs placed consistently and legibly, without visual clutter.
- Junction identity and road continuity: each marking/sign must make sense for the road shape and player navigation.

Do not add moving traffic, parked vehicles or pedestrian crowds; they remain outside the initial scope. Use the actual gameplay camera distance to determine which details need geometry and which can be clean texture/material details.

## Gameplay display orientation and HUD

- All new gameplay renders and screenshots must be horizontal/landscape (preferably 16:9). Do not provide portrait gameplay images.
- The phone is held horizontally during gameplay.
- Required HUD composition: movement joystick at bottom-left; minimap directly above it; small but readable current time at top-left; objective list under the time using hollow circles for uncollected items and filled circles for collected items; yellow school-bell/deadline time at top-right; pause symbol farther right.
- The HUD must not cover the protagonist, road choices, crossings or important road signs.

## Reference 5 — Main menu (PROVISIONAL)

The main-menu storyboard is only a provisional separate direction. It does not define the gameplay camera, HUD or maze. Keep menu decisions separate from gameplay revisions.

## Shared world constraints

- Colorful, polished stylized 3D mobile game for a teenage audience.
- Real-world scale is the starting assumption.
- Protagonist height 1.70 m.
- Narrow, logically connected streets and sidewalks.
- Nearby buildings block distant sightlines; school not visible from spawn.
- No river.
- No moving traffic or pedestrians in the initial scene.
- The game must remain visually clean and readable on Android.

## Asset provenance and versioning

Store exact owner-provided references and clearly label their purpose and approval status. Keep every gameplay-reference attempt as a separate sequentially numbered file. Never overwrite an earlier attempt: Attempt 01 remains the record of the first test, Attempt 02 is added as a new file, and so on. A newer attempt may become the latest visual baseline only after the owner reviews it.


## Updated production quality bar — 2026-12-26

The owner explicitly requires a substantial quality improvement over the second Claude visual attempt. The target remains the approved colorful stylized 3D cartoon art direction, but buildings and the final protagonist must be detailed, deliberately modeled assets—not primitive blocks with flat color and line-like windows. Real architectural depth, convincing components, carefully authored materials, coherent lighting and polished shading are required. Road markings, traffic signs, shop names and HUD details are useful but do not compensate for weak building or character models. Use the dedicated [Art Quality Standard](ART_QUALITY_STANDARD.md) as the production acceptance specification. Do not interpret “higher quality” as photorealism or indiscriminately add expensive effects from tutorials; preserve the approved style and validate the actual Unity URP / Android result.

## New owner-approved city-level visual direction — 2026-12-27

The owner selected the ChatGPT-generated streetscape image `Strada mediterranea colorata.webp` as the visual reference that most accurately represents the intended game. Its five building identities and public-realm details are binding visual guidance for the initial city asset set. See `References/URBAN_STREETSCAPE_REFERENCE_01.md` for the full breakdown.

Claude's Apartment 01 candidate renders show meaningful improvement in architectural depth and component detail. They are a candidate for review, not final production approval. Specifically verify:
- The main facade still satisfies the approved Apartment 01 specification (three floors and exactly two windows per floor on its main facade).
- The ground-floor shopfront/red awning visible in one render is not silently treated as an approved Apartment 01 design change.
- The 1.70 m scale reference is proportionate.
- All material/texture dependencies are portable and packed or supplied; the Blender file must not depend on unavailable absolute paths from the creator's machine.
- Actual Blender opening, measured geometry, export/import and Android tests are still required before production approval.

## Free building and road adjacency — owner clarification 2026-12-27

The streetscape image's left-to-right sequence is not prescriptive. Any building type may be placed beside any other building type; do not enforce business pairings, residential/commercial zoning or fixed groupings. Road modules are not reserved for a building category and have no required semantic sequence. Only physical geometry at road joins must fit. The owner chooses placements manually. This is freedom of adjacency, not procedural map generation; authored levels remain fixed and deterministic.
## Apartment 01 first production candidate — owner clarification 2026-12-27

The owner considers Claude's `A01 three quarter` render almost visually correct and selects it as the primary visual basis for the first Apartment 01 production asset. Use the supplied Claude `.blend` as the working source rather than restarting from scratch.

The owner-requested refinement is limited and specific: remove the red fabric awning above the entrance; replace it with a restrained residential architectural treatment if needed; retain the ground-floor openings/windows as currently shown; correct the visual imbalance in the first- and second-floor window assemblies. Coordinate the upper window proportions, frames and glazing divisions without casually redesigning the rest of the building. Preserve the approved Apartment 01 constraints and verify Claude's proposed dimensions in Blender before locking them.