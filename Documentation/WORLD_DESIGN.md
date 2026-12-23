# World Design

## Chapter 2 — Metropoli, Level 1

The level is a large, authored 3D urban maze. Its layout must be deterministic: a given level uses the same roads, buildings, obstacles and collectible placements for every player.

## Build order

1. Build the school.
2. Build the enclosed school grounds/courtyard and the road leading to its single intended entrance.
3. Build the road network, intersections, roundabouts and branches.
4. Place residential/commercial buildings and visual blockers.
5. Place sidewalks, crossings, vegetation, street furniture and required objects.
6. Validate navigation, visibility, scale and mobile performance.

## Apartment building

- Ordinary residential apartment building; not a landmark or special building.
- It is the protagonist's starting location.
- The school must not be visible from the spawn point.
- One specific facade specification exists for `MIL_Building_Residential_Apartment_01`: main facade color exactly `#FED8B1` (RGB 254, 216, 177); three floors; exactly two windows per floor on the main facade; less depth than the initial model. Other dimensions and details require verification against the original reference before being treated as final.

## School

- Classical high-school appearance.
- Enclosed by walls and/or trees.
- One intended correct entrance, approached through a courtyard road.
- A gatekeeper NPC waits at the school gate.
- The school should be visually identifiable but occluded from the starting point by the urban layout.

## Roads and navigation

- Narrow roads and sidewalks; avoid excessive open walkable space.
- Coherent road topology, not randomly scattered or malformed road fragments.
- Use intersections, roundabouts, branches, curved sections and dead ends.
- Avoid a uniform 90-degree grid as the only layout language.
- Wrong routes should be legible and should meaningfully require backtracking.
- Only one correct school approach is intended for the initial level.

## Buildings and props

- Numerous tall, narrow, low-depth building blocks help form maze walls and occlude long sightlines.
- Buildings must retain plausible scale relative to the 1.70 m protagonist.
- Benches, shrubs, trees and other props should generally have restrained depth/footprint to preserve narrow routes.
- No river.
- No moving traffic or ambient pedestrians in the initial version.

## Scale and camera

- Real-world scale is the starting assumption.
- Protagonist height is 1.70 m.
- High third-person camera, slightly behind and close to the player, angled down.
- No visible sky in the official target framing.
- The protagonist sits toward the lower portion of the frame and is visibly running.

## Current visual reference

The owner selected an official screenshot on 2026-12-22. It must be treated as the concrete visual target. The screenshot itself should be committed to `References/Official_References/` when available. Do not recreate or substitute it from memory; ask the owner to reattach it if the file is unavailable.
