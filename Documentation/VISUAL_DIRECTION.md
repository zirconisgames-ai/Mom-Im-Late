# Visual Direction and Official Reference Hierarchy

## Authority order

1. **Building/art-style reference:** definitive architectural language and overall 3D cartoon rendering target.
2. **Gameplay screenshot reference:** starting camera composition, perspective and gameplay-art baseline, updated by the latest manual camera-control and landscape rules below.
3. **C2_L01 Attempt 01 reference:** current maze-layout/topology baseline for Chapter 2, Level 1. The map structure is accepted as a basis to improve, not as a final visual-quality target.
4. **Main-menu storyboard:** separate provisional menu inspiration; it does not define gameplay camera or map layout.

Owner-supplied originals and versioned attempts are stored under the References directory. Do not replace source references with internet images or generated substitutes.

## Reference 1 — Defining building and overall art style (MANDATORY)

The approved building reference depicts a stylized 3D cartoon urban building with warm peach/orange facade; cream/off-white rounded architectural trim; blue window frames and glazing; small balconies with dark railings, flower boxes and greenery; a red-orange shop awning; street-level planters; flat roof with a low parapet and small rooftop utility details. Rendering is bright, polished and colorful, with clean geometry, rounded forms, soft light and saturated but controlled colors.

**Binding rule:** this building defines the visual language of the entire game. Streets, sidewalks, school, protagonist, other buildings, vegetation, street furniture, collectibles, lighting, materials and UI art must feel coherent with this stylized world. Avoid photorealism, gritty realism, low-poly minimalism or unrelated cartoon styles. Other buildings should vary architecturally; do not duplicate this exact building everywhere.

## Reference 2 — Gameplay composition and default camera (MANDATORY)

The original gameplay screenshot defines an elevated third-person view behind the protagonist, angled downward to show roads and upcoming navigation. The character is toward the lower part of the frame; nearby buildings and sidewalks form the street corridor. No visible sky or horizon.

The latest owner camera-control decision modifies how this camera behaves:

- Keep the initial elevated height and downward viewing angle as the normal starting view.
- Lock camera height/elevation and vertical tilt; the player cannot change either.
- Let the player rotate the camera horizontally with a finger swipe.
- Character steering must not automatically rotate the camera. The camera's horizontal direction changes only when the player deliberately swipes.
- The camera can track the protagonist's position to maintain framing, but the camera's viewing direction must remain independent from the character's turn direction.

## Reference 3 — Chapter 2 Level 1 layout and first visual attempt

**Source:** [Foto di prova del gameplay — 1° tentativo](../References/Gameplay/Chapter_2_Level_1/README.md).

This five-page file records the current first visual attempt:
- **Page 1:** three gameplay views labelled “Uscita di casa”, “Verso la rotonda” and “Cancello della scuola”.
- **Page 2:** the full city/maze in elevated isometric view.
- **Page 3:** a top-down plan showing “CASA (partenza)”, “SCUOLA”, object locations, three colored route alternatives A/B/C and 18 marked dead ends; the drawing also prints route lengths and an approximate city size.
- **Page 4:** the school building and enclosed courtyard/approach.
- **Page 5:** a closer elevated view of the street canyon and surrounding buildings.

**What is accepted:** the overall maze composition and road-network topology shown on pages 2–3. Preserve the existing model and improve its visual execution. Do not replace the labyrinth with an unrelated layout or change its route logic without owner approval.

**What still needs improvement:** the character appears too small relative to nearby buildings; buildings and road surfaces are visually under-detailed; the road lacks enough coherent markings and road-sign information; the gameplay examples are portrait/vertical rather than landscape; and the camera currently reads as a fixed/automatically aligned view rather than a player-rotated view. These are known weaknesses, not approved final features.

The first attempt is a baseline, not the final art target. Future reference images must be landscape/horizontal, preferably 16:9, and show the latest approved camera and HUD.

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

## Reference 4 — Main menu (PROVISIONAL)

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
