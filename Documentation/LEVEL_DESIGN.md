# Level Design Standard

## Chapter 2 — Metropoli

Metropoli is planned as 100 fixed, authored and deterministic levels. Every player sees the same map and object placement for a given level.

## Level 1 ownership

The owner will build Chapter 2, Level 1 manually in Blender 5.3.1. AI agents may create assets, improve tools and review the completed map, but must not invent or assemble the first level layout.

## Level boundary

- Finite, closed rectangular playable area.
- Exact dimensions and proportions chosen by the owner during assembly.
- Player spawn inside the boundary.
- School inside the boundary.
- Area outside the boundary remains empty.
- Buildings strategically enclose the city and limit long sightlines.
- Unity must provide reliable collision geometry/barriers to prevent exiting the playable area through gaps or exploits.

## Level brief template

Each level should specify:
- Level ID and title.
- Chapter and intended learning/challenge.
- Map dimensions and boundary.
- Spawn location and orientation.
- Goal location and valid school entrance.
- Road graph: nodes, segments, junctions, roundabouts and dead ends.
- Building/prop layout and visibility blockers.
- Required collectible IDs and exact placements.
- Time budget and difficulty assumptions.
- Intended route and alternative/wrong routes.
- Collision and navigation constraints.
- Camera occlusion checks and sightline requirements.
- Completion/failure conditions.
- Performance budget and target device.
- Test checklist and status.

## Level 1 gameplay constraints

- Start outside an ordinary residential apartment building, while remaining inside the overall rectangular map boundary.
- Immediate left/right route decision.
- School not visible from spawn.
- Narrow, coherent streets and sidewalks.
- Multiple route choices, branches and potential dead ends.
- Curved roads and roundabouts where appropriate.
- One correct approach to the school.
- School courtyard/entrance and gatekeeper.
- Initial world has no traffic or pedestrian crowds.
- Required collectibles must be integrated into route design.
- The current official gameplay reference shows a single book collectible in front of the protagonist.

Do not invent a finished map layout or claim Level 1 is playable until the owner has assembled it and it has been imported and tested.
