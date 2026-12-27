# Visual Guidelines

## Target style

Colorful, polished, stylized 3D cartoon mobile-game visuals aimed at teenagers. Keep forms readable from an elevated third-person camera. The world should feel like a coherent city rather than a collection of randomly placed props.

## Camera and composition

- Elevated third-person camera, slightly behind and close to the protagonist.
- Strong downward angle; no visible sky in the normal gameplay framing.
- Default height/elevation and vertical tilt are fixed.
- The player manually rotates the camera horizontally with a finger swipe.
- Do not auto-rotate the camera when the character turns.
- The camera may track player position, but its viewing direction must remain independent of character steering.
- Protagonist remains clearly visible in the lower part of the frame and visibly runs.

## Screen orientation

- Gameplay is landscape/horizontal only; prefer 16:9 for reference renders.
- Do not deliver portrait/vertical gameplay mockups.
- The phone is intended to be held horizontally.

## Character proportions

- Protagonist height: 1.70 m.
- Normal body proportions.
- Red hoodie and blue backpack are the current base concept.
- In the first Level 1 test the character appears too small relative to buildings. Correct the world/character visual scale relationship while preserving nominal human height and checking nearby architectural dimensions.

## Environment and building quality

- Buildings are tall and relatively shallow in depth, with variable facade lengths and recognizable typology.
- Increase building variety and architectural detail without departing from the approved art style.
- Use actual shared canonical components and materials where reusable.
- Buildings define streets and block long views; school must not be visible from spawn.
- Props such as benches, shrubs and trees should not consume excessive route width.
- No river.
- No moving traffic or pedestrians in the initial scene.

## Road and signage quality

The first gameplay attempt's road geometry is a useful baseline, but the visual road treatment is too sparse. Improve:
- Asphalt material and surface variation.
- Curbs, sidewalk paving and road-edge transitions.
- Coherent road center/edge lines.
- Logically placed zebra crossings.
- Stop/give-way lines, turn arrows and roundabout lane markings where appropriate.
- Street and directional signs with consistent placement and scale.
- Readability of road markings and signs from the elevated gameplay camera.

No road marking or sign should be placed decoratively at random. Each element must correspond to the geometry and intended traffic direction. Do not add moving vehicles or pedestrian crowds.

## HUD layout

- Bottom-left: movement joystick.
- Immediately above the joystick: minimap.
- Top-left: compact but legible current time.
- Under current time: objective list with hollow circles for uncollected items and filled circles for collected items.
- Top-right: school-bell/deadline time in yellow.
- Farther right: pause symbol/button.
- Keep the HUD compact and outside the main play-space sightlines.

## Specific material/color constraint

For MIL_Building_Residential_Apartment_01, the main facade color is exactly #FED8B1 (RGB 254,216,177). Three floors, exactly two windows per floor on the main facade, and reduced building depth are specified.

## Reference provenance

- Urban Streetscape Reference 01 defines city-level building/street appearance; the Apartment 01 reference defines that building's specific facade requirements; the gameplay screenshot defines camera composition.
- The original five-page Chapter 2 Level 1 Attempt 01 PDF was removed from GitHub on 2026-12-26 because it was not usefully viewable. Previously approved maze decisions remain in textual specifications and must not be treated as depending on that deleted file.
- Preserve retained original references. Add future gameplay reference attempts as separate numbered files; do not overwrite or silently replace an earlier retained reference.

## City streetscape reference — owner-approved 2026-12-27

Use [Urban Streetscape Reference 01](../References/URBAN_STREETSCAPE_REFERENCE_01.md) as the primary guide for city appearance. The desired initial streetscape combines:
- Peach residential apartment with balconies and blue windows.
- Ochre bakery with red/cream striped awning and visible shopfront identity.
- Deep green/teal bookshop with visible books and signage.
- Terracotta corner café with corner architecture and striped awning.
- Lavender residential apartment with balconies and blue windows.
- Paved sidewalks, clear curbs, asphalt, traditional dark street lamps, planted greenery and a low black ornamental metal railing.

The image is an art-direction/street composition reference, not a complete plan. Do not copy its straight row as the full maze. Maintain road branches, intersections, turns, roundabouts and dead ends under the owner's level-design decisions.

The low black railing near the left lamp is an approved reusable prop concept. It must remain low and leave pedestrian/player routes clear.

The reference image's sky and presentation camera do not alter gameplay framing: gameplay remains elevated third-person with no visible sky in the normal view.
