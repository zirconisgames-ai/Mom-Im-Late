# World Design

## Chapter 2 — Metropoli, Level 1

The level is a fixed, authored and deterministic 3D urban maze. The same level uses the same roads, buildings, obstacles and collectible placements for every player.

The owner will personally assemble the first map in Blender 5.3.1. AI agents must not choose the map dimensions, building positions, roads, school position or spawn position, and must not assemble the first map on the owner's behalf.

## Level boundary and layout ownership

- The playable area is a finite, closed rectangle.
- Exact dimensions and proportions are intentionally undecided; the owner will determine them during manual Blender assembly.
- Player spawn is inside the rectangle.
- The school is also inside the rectangle.
- The entire area outside the boundary must remain empty.
- Tall buildings are arranged strategically around the playable area to enclose the maze and block distant sightlines.
- Visual enclosure by buildings is not sufficient for anti-exploit protection: Unity must also use continuous collision geometry and/or invisible barriers where needed to prevent the player leaving the playable area.
- Do not infer the final map size or layout from concept illustrations or provisional examples.

## Production sequence

1. Establish and validate the Blender Asset Browser workflow.
2. Complete the initial set of at least 11 urban building types; the school is a separate special building.
3. Create a modular road kit, with sidewalks integrated where practical.
4. Owner manually assembles Level 1 in Blender: rectangle/boundary, buildings, roads, intersections, roundabouts, school and spawn.
5. Add secondary props such as trees, lamps, hydrants, benches, signs and bins.
6. Create the final protagonist model, rig and animations; a simple 1.70 m dummy may be used as a temporary scale reference.
7. Export the assembled map and assets into Unity for gameplay implementation and validation.

## Apartment building

- Apartment 01 is an ordinary residential apartment building, not a special landmark.
- The protagonist starts outside the apartment building, but the spawn is inside the overall Level 1 boundary.
- The school must not be visible from the spawn point.
- Apartment 01 has an approved main facade color #FED8B1 (RGB 254, 216, 177), three floors and exactly two windows per floor on the main facade. Do not silently change these approved details.
- Other dimensions/details must be checked against the selected reference before being treated as final.

## School

- The school is a separate special building and does not count among the 11 urban building types.
- Classical high-school appearance.
- Located inside the closed Level 1 boundary.
- Enclosed by walls and/or other suitable blockers.
- One intended correct entrance, approached through a courtyard road.
- A gatekeeper NPC waits at the school gate.
- The school must not be visible from the spawn point.

## Roads, buildings and navigation

- Use coherent streets, sidewalks, intersections, curved sections, roundabouts, branches and dead ends.
- Avoid making the entire city a uniform 90-degree grid.
- Building facades may be short or very long; buildings should be tall and generally avoid excessive depth.
- Road and building dimensions are designer proposals until approved by the owner.
- Wrong routes should be readable and may require meaningful backtracking.
- Only one correct school approach is intended for the initial level.
- No river.
- No moving traffic or ambient pedestrian crowds in the initial version.

## Scale and camera

- Real-world scale is the starting assumption.
- Protagonist height is 1.70 m.
- High third-person camera, slightly behind and close to the player, angled down.
- No visible sky in the official target framing.
- The protagonist sits toward the lower portion of the frame and is visibly running.

## Existing concept artifacts

The four additional building designs in the owner-reviewed 2026-12-24 PDF are approved as visual concepts. They are not yet production-ready Blender or Unity assets. Their measurements and topology should be retained as concept specifications unless the owner approves a revision.
